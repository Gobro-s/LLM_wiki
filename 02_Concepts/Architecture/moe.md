# Mixture of Experts (MoE)

> 작성일: 2026-06-23

## 개념

일반 Transformer의 FFN을 **N개의 전문가(Expert) FFN**으로 교체하고,  
각 토큰마다 **라우터(Router)**가 어떤 전문가를 활성화할지 선택하는 구조.

```
일반 FFN:        입력 → FFN → 출력
MoE FFN:         입력 → Router → Expert 1, 2 (선택) → 가중합 → 출력
                              → Expert 3, ... (비활성화)
```

## 핵심 메커니즘

```python
# 라우터 (Gating Network)
gates = softmax(x @ W_gate)          # 각 전문가에 대한 확률
top_k_gates, top_k_idx = topk(gates, k=2)  # 상위 2개 선택

# 선택된 전문가만 실행
output = sum(gate * expert(x) for gate, expert in top_k)
```

**일반적 설정:** 총 8~64개 전문가 중 2개 활성화 (Top-2)

## 장점

### 1. 파라미터 효율성
```
Mixtral 8x7B 예시:
- 총 파라미터: 47B
- 추론 시 활성 파라미터: 12.9B (2/8 활성화)
- 성능: ~70B 모델 수준
- 속도: ~13B 모델 수준
```

**"싸게 크게"** — 컴퓨팅은 줄이고, 파라미터(용량)는 늘린다.

### 2. 전문화
각 전문가가 다른 종류의 지식을 담당:
- 전문가 A: 수학/논리 텍스트에 주로 활성화
- 전문가 B: 코드에 주로 활성화
- 전문가 C: 창작 문장에 주로 활성화

## 단점 및 과제

### 부하 불균형 (Load Imbalance)
- 인기 있는 전문가만 계속 선택 → 나머지는 낭비
- 해결: **Auxiliary Loss** 추가로 균등 분배 유도

### 메모리 사용량
- 모든 전문가를 VRAM에 올려야 함
- 47B 모델 → 94GB+ 필요 (BF16 기준)
- 해결: 전문가를 다른 GPU에 분산 (Expert Parallelism)

### 학습 불안정
- 초기에 일부 전문가만 학습되는 "Collapse" 발생 가능
- 해결: 학습 초기 노이즈 추가, 온도 스케줄링

## 주요 MoE 모델

| 모델 | 전문가 수 | 활성 수 | 총 파라미터 |
|------|---------|--------|-----------|
| Switch Transformer | 최대 2048 | 1 | 1.6T |
| GLaM (Google) | 64 | 2 | 1.2T |
| Mixtral 8x7B | 8 | 2 | 47B |
| Mixtral 8x22B | 8 | 2 | 141B |
| GPT-4 (추정) | 8 | 2 | ~1.8T |
| DeepSeek-V3 | 256 | 8 | 671B |
| Llama 4 Scout | 16 | 2 | 109B |

## DeepSeek MoE 혁신

DeepSeek-V3에서 사용한 **Fine-grained MoE**:
- 256개 전문가 중 8개 활성화
- 전문가를 더 작게, 더 많이 만들어 세분화
- 특정 전문가를 항상 활성화 (Shared Expert)
- 결과: 모델 용량 극대화, 비용 최소화

## 구현 팁

```python
# Hugging Face Transformers로 Mixtral 로드
from transformers import AutoModelForCausalLM

model = AutoModelForCausalLM.from_pretrained(
    "mistralai/Mixtral-8x7B-Instruct-v0.1",
    device_map="auto",
    load_in_4bit=True  # 4비트 양자화로 메모리 절약
)
```

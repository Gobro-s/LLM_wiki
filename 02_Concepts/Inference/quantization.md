# 양자화 (Quantization)

> 작성일: 2026-06-23

## 개요

LLM의 가중치를 **더 낮은 비트 수로 표현**하여 메모리와 연산 비용을 줄이는 기법.

```
FP32 (4 bytes) → FP16 (2 bytes) → INT8 (1 byte) → INT4 (0.5 bytes)
메모리 ÷2            메모리 ÷2         메모리 ÷2
```

## 왜 필요한가

**Llama 3 70B 예시:**
```
FP32:  70B × 4 bytes = 280 GB  (불가능, 일반 서버도 힘듦)
FP16:  70B × 2 bytes = 140 GB  (A100 80GB × 2+ 필요)
INT8:  70B × 1 byte  =  70 GB  (A100 80GB × 1 가능)
INT4:  70B × 0.5 bytes = 35 GB  (RTX 4090 24GB × 2 가능)
2-bit: 70B × 0.25 bytes = 17.5 GB (RTX 4090 단일 가능)
```

## 양자화 방식

### Post-Training Quantization (PTQ)

학습 완료 후 가중치를 변환. 추가 학습 불필요.

#### GPTQ
- GPT 모델에 특화된 PTQ 방식
- 레이어별로 역헤시안 행렬로 오차 최소화
- 4-bit에서 성능 손실 최소화
- Hugging Face `auto-gptq` 라이브러리

#### AWQ (Activation-aware Weight Quantization)
- 활성화(Activation)가 큰 채널의 가중치는 덜 양자화
- GPTQ보다 빠르고 성능 유사 또는 우위
- `autoawq` 라이브러리

#### GGUF / llama.cpp
- CPU 실행에 최적화
- Q2_K, Q3_K, Q4_K, Q5_K, Q6_K, Q8_0 등 다양한 정밀도
- Ollama, LM Studio 등에서 사용

### Quantization-Aware Training (QAT)

학습 중 양자화를 시뮬레이션. 정밀도 손실 최소화.
- 비용 높음 (재학습 필요)
- 최고 품질

### GGUF 포맷 비트별 특성

| 포맷 | bits/weight | 메모리 (7B) | 품질 |
|------|------------|------------|------|
| F16 | 16 | 14 GB | 원본 |
| Q8_0 | 8 | 7 GB | ≈원본 |
| Q6_K | 6 | 5.5 GB | 매우 좋음 |
| Q5_K_M | 5 | 4.5 GB | 좋음 |
| Q4_K_M | 4 | 4 GB | **권장** |
| Q3_K_M | 3 | 3 GB | 보통 |
| Q2_K | 2 | 2.5 GB | 낮음 |

## 혼합 정밀도 (Mixed Precision)

중요한 레이어는 높은 비트, 덜 중요한 레이어는 낮은 비트:
- 첫/마지막 레이어 (embedding, lm_head): FP16 유지
- 중간 레이어: INT4

**SpQR, QuIP#**: 극단적 압축(2-3bit)에서도 성능 유지 연구

## 실무 가이드

### Ollama로 로컬 실행
```bash
# Q4_K_M 버전 자동 다운로드
ollama pull llama3.1:8b       # 기본값 (Q4_K_M)
ollama pull llama3.1:8b-q8_0  # 고품질
ollama pull llama3.1:70b      # 70B (약 40GB)
```

### Hugging Face BitsAndBytes (bitsandbytes)
```python
from transformers import AutoModelForCausalLM, BitsAndBytesConfig

quantization_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_compute_dtype=torch.bfloat16,
    bnb_4bit_use_double_quant=True,  # 이중 양자화
    bnb_4bit_quant_type="nf4",       # NormalFloat4
)

model = AutoModelForCausalLM.from_pretrained(
    "meta-llama/Llama-3.1-8B-Instruct",
    quantization_config=quantization_config,
    device_map="auto",
)
```

## KV Cache 양자화

추론 시 KV Cache도 양자화 가능:
- INT8 KV Cache: 메모리 절반, 성능 손실 미미
- vLLM, TensorRT-LLM에서 지원

## 성능 손실 가이드

```
INT8:  손실 거의 없음 (<1% 성능 저하)
INT4:  약간 손실 (1-3% 성능 저하) — 대부분 허용 가능
INT3:  눈에 띄는 손실 (특히 작은 모델)
INT2:  큰 손실, 연구 단계
```

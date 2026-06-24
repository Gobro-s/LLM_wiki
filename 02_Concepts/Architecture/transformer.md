# Transformer 아키텍처

> 작성일: 2026-06-23 | 논문: "Attention Is All You Need" (Vaswani et al., 2017)

## 핵심 아이디어

RNN/LSTM의 문제: **순차 처리** → 병렬화 불가, 장거리 의존성 소실  
Transformer의 해결: **Attention으로 모든 위치를 동시에 연결**

## 전체 구조

```
[Encoder]                        [Decoder]
입력 임베딩                       출력 임베딩 (shift right)
    +                                 +
위치 인코딩                       위치 인코딩
    ↓                                 ↓
┌─────────────────┐           ┌──────────────────────┐
│ Multi-Head      │           │ Masked Multi-Head    │
│ Self-Attention  │           │ Self-Attention       │
│      +          │     ┌────→│      +               │
│ Add & Norm      │     │     │ Add & Norm           │
│      ↓          │     │     │      ↓               │
│ Feed Forward    │─────┘     │ Cross-Attention      │
│      +          │           │ (Encoder 출력 사용)  │
│ Add & Norm      │           │      +               │
└─────────────────┘           │ Add & Norm           │
    × N                       │      ↓               │
                              │ Feed Forward         │
                              │      +               │
                              │ Add & Norm           │
                              └──────────────────────┘
                                    × N
                                     ↓
                               Linear + Softmax
                                     ↓
                                출력 확률 분포
```

## LLM은 Decoder-only

현재 GPT, Claude, Llama 등 대부분의 LLM은 **Decoder-only** 구조 사용:
- Encoder 없음
- Causal (인과적) Self-Attention: 현재 위치 이전 토큰만 볼 수 있음
- 왼쪽 → 오른쪽으로 텍스트 생성

## Self-Attention 상세

### Q, K, V 계산

```python
# 입력: X (시퀀스 길이 × 임베딩 차원)
Q = X @ W_Q  # Query
K = X @ W_K  # Key
V = X @ W_V  # Value

# Scaled Dot-Product Attention
scores = Q @ K.T / sqrt(d_k)  # 유사도 계산
scores = masked_fill(scores, mask, -inf)  # Causal mask
weights = softmax(scores)      # 확률로 변환
output = weights @ V           # 가중합
```

### 직관적 이해
- **Q (Query)**: "나는 무엇을 찾고 있나?"
- **K (Key)**: "나는 어떤 정보를 제공할 수 있나?"
- **V (Value)**: "실제로 전달할 내용"
- Q와 K의 유사도 → 각 V에 얼마나 집중할지 결정

## Multi-Head Attention

```
입력
 ↓
Head 1: Q1,K1,V1 → Attention1  (다른 측면 학습)
Head 2: Q2,K2,V2 → Attention2  (다른 측면 학습)
...
Head h: Qh,Kh,Vh → Attentionh

→ Concat → Linear → 출력
```

여러 "관점"에서 동시에 Attention 계산 → 표현력 증가

## Feed-Forward Network (FFN)

각 Attention 레이어 뒤에 위치:

```python
# 각 토큰에 독립적으로 적용 (position-wise)
output = max(0, x @ W1 + b1) @ W2 + b2

# 일반적 크기: d_model=4096, d_ff=16384 (4배)
```

FFN이 모델 파라미터의 ~2/3을 차지 → "사실 저장소" 역할

## Positional Encoding

Attention은 위치 정보가 없음 → 별도로 추가

### 원래 방식 (사인파)
```
PE(pos, 2i)   = sin(pos / 10000^(2i/d_model))
PE(pos, 2i+1) = cos(pos / 10000^(2i/d_model))
```

### RoPE (Rotary Position Embedding) — 현재 주류
- LLaMA, Mistral, Qwen 등에서 사용
- 회전 행렬로 상대 위치 표현
- 긴 컨텍스트로 확장이 용이

### ALiBi — 선형 편향
- Attention score에 위치 기반 페널티 추가
- 학습 길이를 넘어도 일반화 가능

## 핵심 하이퍼파라미터

| 파라미터 | 설명 | GPT-3 예시 |
|---------|------|-----------|
| d_model | 임베딩 차원 | 12288 |
| n_layers | Transformer 블록 수 | 96 |
| n_heads | Attention 헤드 수 | 96 |
| d_head | 헤드당 차원 (d_model/n_heads) | 128 |
| d_ff | FFN 내부 차원 | 49152 |

## 변형 아키텍처

| 변형 | 차이점 | 예시 |
|------|--------|------|
| GQA (Grouped Query Attention) | KV 헤드 수 줄임 → 메모리/속도 | LLaMA 3 |
| MQA (Multi-Query Attention) | KV 헤드 1개 | Falcon |
| MoE | FFN을 전문가들로 대체 | GPT-4, Mixtral |
| FlashAttention | IO 최적화 Attention 계산 | 대부분 |

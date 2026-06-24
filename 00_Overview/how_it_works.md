# LLM 작동 원리

> 작성일: 2026-06-23

## 1. 토크나이제이션 (Tokenization)

LLM은 텍스트를 직접 처리하지 않고 **토큰** 단위로 변환한다.

```
"Hello, world!" → [15496, 11, 995, 0]
"안녕하세요"     → [23236, 75265, 21410]
```

### BPE (Byte Pair Encoding)
- 가장 많이 사용되는 방식 (GPT 계열)
- 자주 등장하는 글자 쌍을 반복적으로 병합
- 영어: 평균 1토큰 ≈ 0.75단어
- 한국어: 평균 1토큰 ≈ 0.5글자 (영어보다 토큰 많이 소모)

## 2. 임베딩 (Embedding)

토큰 ID를 고차원 벡터로 변환한다.

```
토큰 ID 15496 → [0.23, -0.87, 0.41, ..., 0.12]  (4096차원)
```

- **의미가 비슷한 토큰**은 벡터 공간에서 가깝게 위치
- 위치 정보(Positional Encoding)도 함께 더해짐

## 3. Transformer 블록

임베딩 벡터가 N개의 Transformer 블록을 통과한다.

```
각 블록 = LayerNorm → Multi-Head Self-Attention → LayerNorm → Feed-Forward Network
```

### Self-Attention 핵심 아이디어

"이 토큰이 다른 어떤 토큰에 얼마나 주목해야 하는가"를 학습

```
예: "그 은행에서 돈을 뽑았다"
'은행' 토큰이 '돈', '뽑았다'에 높은 attention → 금융 기관으로 해석
'나무' 문맥이면 '강가', '풀'에 높은 attention → 강가의 언덕으로 해석
```

**Q, K, V 행렬:**
- Q (Query): "나는 무엇을 찾고 있나?"
- K (Key): "나는 어떤 정보를 갖고 있나?"
- V (Value): "실제로 전달할 정보"

```
Attention(Q,K,V) = softmax(QK^T / √d_k) × V
```

## 4. 다음 토큰 예측

마지막 레이어의 출력을 어휘 크기(~100K)의 확률 분포로 변환

```python
logits = output @ vocab_embedding.T   # (1, vocab_size)
probs = softmax(logits / temperature)  # 확률 분포
next_token = sample(probs)             # 토큰 샘플링
```

### Temperature

| Temperature | 효과 |
|-------------|------|
| 0.0 | 항상 가장 확률 높은 토큰 (결정론적) |
| 0.7 | 일반적인 대화에 적합 |
| 1.0 | 학습 시 분포 그대로 |
| 1.5+ | 창의적이지만 일관성 낮아짐 |

## 5. 학습 과정

```
1. 사전학습 (Pre-training)
   - 인터넷 텍스트 수조 토큰으로 "다음 토큰 예측" 학습
   - Loss: Cross-Entropy (예측 분포 vs 실제 토큰)

2. 지도 파인튜닝 (SFT)
   - 사람이 작성한 고품질 (질문, 답변) 쌍으로 학습
   - 모델을 "지시 따르기" 형태로 조정

3. RLHF
   - 보상 모델(RM) 학습: 좋은 답변 vs 나쁜 답변 순위
   - PPO로 LLM이 보상을 최대화하도록 강화학습
```

## 6. 추론 (Inference)

```
입력 프롬프트 토크나이즈
        ↓
KV Cache에 저장 (이전 토큰들의 Key, Value)
        ↓
새 토큰 하나 생성
        ↓
KV Cache에 추가
        ↓
반복 (EOS 토큰 또는 최대 길이까지)
```

**KV Cache**: 이전에 계산한 Key/Value를 저장해 재계산 방지 → 속도 향상

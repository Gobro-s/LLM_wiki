# 샘플링 전략 (Sampling Strategies)

> 작성일: 2026-06-23

## 개요

LLM은 다음 토큰의 확률 분포를 출력한다. **어떻게 이 분포에서 토큰을 선택하느냐**가 샘플링 전략이다.

## Greedy Decoding

```python
next_token = argmax(logits)  # 가장 확률 높은 토큰 선택
```

- 빠르고 결정론적
- 창의성 없음, "가장 평균적인" 응답
- 반복 루프에 빠지기 쉬움

## Temperature Sampling

```python
probs = softmax(logits / temperature)
next_token = random.choice(vocab, p=probs)
```

| Temperature | 효과 |
|-------------|------|
| 0.0 | Greedy와 동일 (가장 확률 높은 것만) |
| 0.3~0.5 | 사실 기반, 일관성 높음 (코드, 데이터) |
| 0.7~0.9 | 일반 대화, 균형 |
| 1.0 | 원래 분포 그대로 |
| 1.2+ | 창의적이지만 비일관적 |

**직관:** Temperature ↑ → 분포가 평탄해짐 → 낮은 확률 토큰도 뽑힐 기회

```
T=0.5:  [강아지: 70%, 고양이: 25%, 물고기: 5%]
T=1.0:  [강아지: 50%, 고양이: 35%, 물고기: 15%]
T=2.0:  [강아지: 40%, 고양이: 38%, 물고기: 22%]
```

## Top-k Sampling

```python
top_k_probs, top_k_tokens = topk(probs, k=50)
top_k_probs = softmax(top_k_probs)  # 재정규화
next_token = random.choice(top_k_tokens, p=top_k_probs)
```

- 상위 k개 토큰만 후보로 남기고 나머지 제거
- k=50이 일반적
- **문제:** 확률이 집중된 상황에서도 항상 k개 후보 → 너무 넓을 수 있음

## Top-p Sampling (Nucleus Sampling)

```python
sorted_probs = sort(probs, descending=True)
cumulative = cumsum(sorted_probs)
cutoff = argmax(cumulative >= p)  # 누적 확률 p% 도달점
next_token = random.choice(sorted_probs[:cutoff])
```

- 누적 확률이 p를 초과하는 최소 집합에서 샘플링
- p=0.9가 일반적
- 확률이 집중되면 후보 적게, 분산되면 후보 많이 → **동적 조정**

```
"서울의 수도는" → [대한민국: 99%, 기타: 1%] → p=0.9면 1개만 후보
"내가 좋아하는" → [음식: 15%, 색깔: 14%, ...] → 여러 개 후보
```

## Min-p Sampling

```python
min_prob = p * max(probs)
filtered = probs[probs >= min_prob]
next_token = random.choice(filtered)
```

- 최대 확률의 p배 이상인 토큰만 후보
- Top-p보다 더 안정적이라는 평가
- 최근 오픈소스 모델에서 선호

## Beam Search

```
각 단계에서 상위 B개 후보 유지
모든 후보 경로를 끝까지 탐색
가장 높은 누적 확률의 시퀀스 선택
```

- B=4~8이 일반적
- **장점:** 전체적으로 좋은 시퀀스 탐색
- **단점:** 느림, 창의성 없음, 반복 문제
- LLM에서는 보통 안 씀 (대화는 단순 샘플링이 더 자연스러움)

## 반복 패널티 (Repetition Penalty)

```python
# 이미 생성한 토큰의 확률 낮추기
for token in generated_tokens:
    logits[token] /= repetition_penalty  # > 1.0이면 페널티
```

- repetition_penalty=1.1~1.3이 일반적
- 반복 루프 방지

## 실무 권장 설정

| 용도 | Temperature | Top-p | 비고 |
|------|-------------|-------|------|
| 코드 생성 | 0.2 | 0.95 | 정확성 중요 |
| 사실 QA | 0.3 | 0.9 | 일관성 중요 |
| 일반 대화 | 0.7 | 0.9 | 균형 |
| 창작/브레인스토밍 | 1.0 | 0.95 | 다양성 중요 |
| 번역 | 0.3 | 0.9 | 정확성 중요 |

## API 설정 예시

```python
# OpenAI
response = client.chat.completions.create(
    model="gpt-4o",
    messages=[...],
    temperature=0.7,
    top_p=0.9,
    max_tokens=1024,
    frequency_penalty=0.3,  # 반복 패널티
    presence_penalty=0.0,
)

# Anthropic
response = client.messages.create(
    model="claude-sonnet-4-6",
    messages=[...],
    temperature=0.7,
    top_p=0.9,
    max_tokens=1024,
)
```

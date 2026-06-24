# DPO — Direct Preference Optimization

> 작성일: 2026-06-23 | 논문: Rafailov et al., 2023

## 개요

RLHF의 복잡한 보상 모델 + PPO 파이프라인을 **단일 지도학습 목표**로 대체한 정렬 기법.

```
RLHF: SFT → RM 학습 → PPO 강화학습  (복잡, 불안정)
DPO:  SFT → DPO 직접 학습           (단순, 안정적)
```

## 핵심 아이디어

보상 모델을 명시적으로 학습하지 않고, **정책(Policy) 자체에서 암묵적 보상을 추출**한다.

```
r(x, y) = β × log[π_θ(y|x) / π_ref(y|x)]
```
- π_θ: 학습 중인 모델 (Policy)
- π_ref: 기준 모델 (SFT 모델)
- β: KL 페널티 강도

## 학습 목표

```
선호 응답 (y_w): π_θ가 π_ref보다 상대적으로 더 높이 평가
비선호 응답 (y_l): π_θ가 π_ref보다 상대적으로 더 낮게 평가

Loss_DPO = -log σ(β × log[π_θ(y_w|x)/π_ref(y_w|x)]
                 - β × log[π_θ(y_l|x)/π_ref(y_l|x)])
```

## 데이터 형식

```json
{
  "prompt": "Python으로 피보나치 수열을 구현해줘",
  "chosen": "def fibonacci(n):\n    if n <= 1:\n        return n\n    return fibonacci(n-1) + fibonacci(n-2)\n\n# 메모이제이션으로 최적화...",
  "rejected": "피보나치 수열은 복잡해요. 그냥 라이브러리를 쓰세요."
}
```

## DPO vs RLHF 비교

| 항목 | RLHF (PPO) | DPO |
|------|-----------|-----|
| 복잡도 | 높음 (3단계) | 낮음 (2단계) |
| 안정성 | 불안정 (PPO 민감) | 안정적 |
| 메모리 | Policy + RM + Ref | Policy + Ref |
| 성능 | 보통 더 높음 | RLHF와 비슷 또는 좋음 |
| 구현 난이도 | 높음 | 낮음 |

## DPO 변형

### IPO (Identity Preference Optimization)
- DPO의 과적합 문제 개선
- 선호도 마진에 상한선 도입

### KTO (Kahneman-Tversky Optimization)
- 쌍(pair)이 아닌 단일 응답에 "좋음/나쁨" 레이블
- 데이터 수집 더 쉬움

### SimPO (Simple Preference Optimization)
- 참조 모델 없이 학습 가능
- 메모리 요구량 감소

### ORPO (Odds Ratio Preference Optimization)
- SFT와 DPO를 단일 단계로 통합
- 참조 모델 불필요

## 구현 예시

```python
from trl import DPOTrainer, DPOConfig

dpo_config = DPOConfig(
    model_name_or_path="meta-llama/Llama-3.1-8B-Instruct",
    beta=0.1,              # KL 페널티
    max_length=1024,
    per_device_train_batch_size=4,
    learning_rate=5e-7,
    num_train_epochs=3,
)

trainer = DPOTrainer(
    model=model,
    ref_model=ref_model,
    args=dpo_config,
    train_dataset=dataset,
)
trainer.train()
```

## 실무 팁

- β는 보통 0.01~0.5 사이 (작을수록 SFT에서 크게 벗어남)
- 선호/비선호 응답 품질 차이가 클수록 학습 효과 큼
- 데이터 1K~10K 쌍이면 의미 있는 정렬 가능
- Chosen/Rejected 응답 길이 차이가 너무 크면 길이 편향 발생 주의

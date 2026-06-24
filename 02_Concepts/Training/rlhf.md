# RLHF — 인간 피드백 강화학습

> 작성일: 2026-06-23 | 논문: InstructGPT (Ouyang et al., 2022)

## 개요

**RLHF (Reinforcement Learning from Human Feedback)**는 LLM이 인간의 선호도에 맞는 응답을 생성하도록 훈련하는 기법이다. ChatGPT, Claude, GPT-4 등 현대 LLM 정렬의 핵심.

## 3단계 파이프라인

### 1단계: SFT (Supervised Fine-Tuning)

```
사전학습 모델 + 고품질 (지시, 응답) 데이터셋
    ↓
지도 학습으로 기본 instruction following 능력 부여
    ↓
SFT 모델
```

- 데이터: 수천 ~ 수만 개의 인간 작성 (질문, 답변) 쌍
- 목적: 모델이 지시를 따르는 형태로 "워밍업"

### 2단계: 보상 모델 학습 (Reward Model Training)

```
SFT 모델로 같은 질문에 대해 여러 응답 생성
    ↓
인간 평가자: 응답 쌍을 비교해 선호도 레이블 부여
    ↓
보상 모델 (RM) 학습: 좋은 응답 → 높은 점수
```

```python
# 보상 모델: 응답의 "좋음" 점수 출력
reward = RM(prompt + response)  # scalar

# 학습: 선호 응답(y_w)이 비선호(y_l)보다 높은 점수 받도록
loss = -log(sigmoid(RM(y_w) - RM(y_l)))
```

- 평가 기준: 도움이 되는가, 무해한가, 정직한가 (HHH)

### 3단계: PPO 강화학습

```
SFT 모델 (Policy)이 응답 생성
    ↓
보상 모델이 점수 계산
    ↓
PPO 알고리즘으로 높은 보상을 받는 방향으로 Policy 업데이트
    ↓
KL divergence 페널티: SFT 모델에서 너무 멀어지지 않도록 제약
```

```
최종 보상 = RM(응답) - β × KL(Policy || SFT모델)
```

β는 SFT에서 얼마나 벗어날지 제어 (너무 크면 보상 해킹 방지)

## RLHF의 한계

### 보상 해킹 (Reward Hacking)
- 모델이 "진짜 도움" 대신 "보상 점수"를 최대화하는 방향 학습
- 예: 확신에 차 보이는 말투, 아첨성 응답

### 인간 평가자 편향
- 평가자마다 다른 기준
- 긴 응답 선호 편향 (길면 더 좋아 보이는 착각)
- 권위 있어 보이는 응답 선호

### 비용
- 인간 레이블링이 매우 비쌈
- 대규모 강화학습 학습 비용

## RLHF 변형 기법

### DPO (Direct Preference Optimization)
- RM 없이 직접 선호도 데이터로 학습
- PPO 불필요, 더 안정적
- 현재 많은 곳에서 RLHF 대체

### RLAIF (AI Feedback)
- 인간 대신 AI가 피드백 제공
- Constitutional AI (Anthropic)에서 사용
- 확장성 높음

### REINFORCE / GRPO
- PPO 대신 더 단순한 RL 알고리즘
- DeepSeek-R1에서 GRPO 사용

## 구현 도구

- **TRL (Hugging Face)**: RLHF/PPO/DPO 구현체
- **OpenRLHF**: 대규모 RLHF 학습 프레임워크

```python
from trl import PPOTrainer, PPOConfig

ppo_config = PPOConfig(
    model_name="gpt2",
    learning_rate=1.41e-5,
    batch_size=128,
)
trainer = PPOTrainer(config=ppo_config, model=model, ref_model=ref_model)
```

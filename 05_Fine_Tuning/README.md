# 05. Fine-Tuning — 파인튜닝

## 폴더 구조

| 폴더 | 내용 |
|------|------|
| [PEFT](./PEFT/) | LoRA, QLoRA, Adapter 등 효율적 파인튜닝 |
| [Datasets](./Datasets/) | 데이터셋 구성 및 포맷 |

## 파인튜닝 기법

| 기법 | 특징 |
|------|------|
| Full Fine-Tuning | 모든 파라미터 업데이트, 비용 높음 |
| LoRA | 저랭크 행렬로 효율적 업데이트 |
| QLoRA | 4-bit 양자화 + LoRA |
| Adapter | 모듈 삽입 방식 |
| Prompt Tuning | 소프트 프롬프트 학습 |
| Prefix Tuning | 레이어별 prefix 학습 |

## 학습 데이터 포맷

- Instruction-following (Alpaca 형식)
- Chat (ShareGPT 형식)
- DPO (선호/비선호 쌍)

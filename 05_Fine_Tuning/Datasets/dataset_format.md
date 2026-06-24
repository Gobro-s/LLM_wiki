# 파인튜닝 데이터셋 포맷

> 작성일: 2026-06-24

## 주요 포맷 비교

| 포맷 | 사용 목적 | 특징 |
|------|----------|------|
| **Alpaca (Instruction)** | 지시 따르기 학습 | 단순, 널리 사용 |
| **ShareGPT (Chat)** | 멀티턴 대화 학습 | 실제 대화 구조 |
| **DPO** | 선호도 학습 | chosen/rejected 쌍 |
| **ORPO** | 정렬 최적화 | SFT+DPO 통합 |

## Alpaca 포맷 (Instruction Following)

```json
{
  "instruction": "다음 텍스트를 한국어로 번역하세요.",
  "input": "Large language models are transforming AI.",
  "output": "대규모 언어 모델이 AI를 변화시키고 있습니다."
}
```

`input`이 없는 경우:
```json
{
  "instruction": "파이썬으로 피보나치 수열을 출력하는 코드를 작성하세요.",
  "input": "",
  "output": "def fibonacci(n):\n    a, b = 0, 1\n    for _ in range(n):\n        print(a)\n        a, b = b, a + b"
}
```

## ShareGPT 포맷 (Multi-turn Chat)

```json
{
  "conversations": [
    {"from": "human", "value": "LoRA가 뭔가요?"},
    {"from": "gpt", "value": "LoRA는 Low-Rank Adaptation의 약자로..."},
    {"from": "human", "value": "QLoRA와는 어떻게 다른가요?"},
    {"from": "gpt", "value": "QLoRA는 LoRA에 4-bit 양자화를 추가한 방법으로..."}
  ]
}
```

## DPO 포맷 (선호도 학습)

모델이 어떤 응답을 선호해야 하는지 쌍으로 제공:

```json
{
  "prompt": "기후 변화에 대해 설명해주세요.",
  "chosen": "기후 변화는 인간 활동으로 인한 온실가스 증가로...",
  "rejected": "기후 변화는 별로 심각하지 않습니다..."
}
```

## 데이터셋 로드 및 전처리

```python
from datasets import load_dataset
from transformers import AutoTokenizer

tokenizer = AutoTokenizer.from_pretrained("meta-llama/Meta-Llama-3-8B-Instruct")

# HuggingFace 데이터셋 로드
dataset = load_dataset("tatsu-lab/alpaca", split="train")

# 프롬프트 템플릿 적용
def format_alpaca(example):
    if example["input"]:
        prompt = f"### Instruction:\n{example['instruction']}\n\n### Input:\n{example['input']}\n\n### Response:\n"
    else:
        prompt = f"### Instruction:\n{example['instruction']}\n\n### Response:\n"
    return {"text": prompt + example["output"]}

dataset = dataset.map(format_alpaca)
```

## 데이터 품질 체크리스트

- [ ] 중복 제거 (deduplication)
- [ ] 길이 필터링 (max_length 초과 제거)
- [ ] 언어 필터링 (의도한 언어만)
- [ ] 유해 콘텐츠 필터링
- [ ] 정답 품질 검증 (사람 또는 GPT-4 평가)
- [ ] 훈련/검증 분할 (보통 90:10)

## 데이터 규모 가이드

| 목적 | 최소 샘플 수 |
|------|------------|
| 특정 응답 스타일 조정 | 100~500 |
| 도메인 지식 주입 | 1,000~10,000 |
| 완전한 행동 변화 | 10,000+ |
| 챗봇 성격 구성 | 500~2,000 |

## 공개 데이터셋

| 데이터셋 | 규모 | 용도 |
|----------|------|------|
| Alpaca (Stanford) | 52K | 지시 따르기 |
| OpenHermes | 1M | 다목적 instruction |
| UltraChat | 1.5M | 멀티턴 대화 |
| Orca-DPO | 12.8K | DPO 학습 |
| KoAlpaca | 21K | 한국어 instruction |

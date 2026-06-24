# 07. Evaluation — 평가 방법론

## 폴더 구조

| 폴더 | 내용 |
|------|------|
| [Benchmarks](./Benchmarks/) | MMLU, HumanEval, MT-Bench 등 |
| [Metrics](./Metrics/) | BLEU, ROUGE, 정확도 등 |

## 주요 벤치마크

| 벤치마크 | 평가 영역 |
|----------|----------|
| MMLU | 다분야 지식 (57개 과목) |
| HumanEval | 코드 생성 |
| GSM8K | 수학 추론 |
| MT-Bench | 멀티턴 대화 |
| LMSYS Chatbot Arena | 인간 선호도 비교 |
| BIG-Bench | 다양한 태스크 집합 |
| HellaSwag | 상식 추론 |

## 평가 방법

- 자동 평가 (정확도, F1, BLEU 등)
- LLM-as-Judge (GPT-4 평가)
- 인간 평가 (선호도, 품질)
- Red Teaming (안전성 테스트)

# LLM 평가 메트릭

> 작성일: 2026-06-24

## 텍스트 생성 품질 메트릭

### BLEU (Bilingual Evaluation Understudy)

번역·생성 텍스트와 참조 텍스트의 n-gram 겹침 비율:

```python
from nltk.translate.bleu_score import sentence_bleu, SmoothingFunction

reference = [["the", "cat", "is", "on", "the", "mat"]]
hypothesis = ["the", "cat", "sat", "on", "the", "mat"]

score = sentence_bleu(reference, hypothesis, smoothing_function=SmoothingFunction().method1)
# 0.0~1.0 (높을수록 좋음)
```

**한계**: 의미적 유사성을 반영 못함 ("강아지" ≠ "개" 로 처리)

### ROUGE (Recall-Oriented Understudy for Gisting Evaluation)

요약 품질 평가, 재현율(Recall) 중심:

```python
from rouge_score import rouge_scorer

scorer = rouge_scorer.RougeScorer(['rouge1', 'rouge2', 'rougeL'])
reference = "고양이가 매트 위에 앉았다"
hypothesis = "고양이가 매트에 앉아 있다"

scores = scorer.score(reference, hypothesis)
# rouge1: 1-gram 겹침
# rouge2: 2-gram 겹침
# rougeL: 최장 공통 부분 수열(LCS)
```

### BERTScore

임베딩 기반 의미적 유사도:

```python
from bert_score import score

references = ["고양이가 매트 위에 앉았다"]
hypotheses = ["고양이가 매트에 앉아 있다"]

P, R, F1 = score(hypotheses, references, lang="ko")
# 의미가 비슷하면 높은 점수 (0~1)
```

## LLM-as-Judge

GPT-4 또는 Claude 같은 강력한 LLM이 다른 모델의 응답을 평가:

```python
import anthropic

client = anthropic.Anthropic()

def llm_judge(question: str, answer: str) -> dict:
    prompt = f"""다음 질문에 대한 답변을 평가하세요.

질문: {question}
답변: {answer}

다음 기준으로 1~10점 평가하세요:
- 정확성: 사실적으로 올바른가
- 완전성: 질문에 충분히 답했는가
- 명확성: 이해하기 쉬운가

JSON 형식으로: {{"accuracy": N, "completeness": N, "clarity": N, "reason": "..."}}"""

    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=500,
        messages=[{"role": "user", "content": prompt}]
    )
    return json.loads(response.content[0].text)
```

**편향(Bias) 주의**:
- 자기 선호 편향: 같은 회사 모델 응답을 더 높게 평가
- 위치 편향: 먼저 나온 응답을 선호하는 경향
- 길이 편향: 긴 답변을 더 좋게 평가하는 경향

## RAG 평가 메트릭 (RAGAS)

```python
from ragas import evaluate
from ragas.metrics import (
    faithfulness,       # 답변이 검색 문서에 근거했는가
    answer_relevancy,   # 답변이 질문과 관련 있는가
    context_precision,  # 검색된 문서 중 관련 비율
    context_recall      # 관련 정보가 모두 검색됐는가
)

dataset = {
    "question": [...],
    "answer": [...],
    "contexts": [...],
    "ground_truth": [...]
}

result = evaluate(dataset, metrics=[
    faithfulness,
    answer_relevancy,
    context_precision,
    context_recall
])
```

## 코드 생성 평가

### pass@k

k번 생성 시도 중 1번 이상 테스트 통과하는 확률:

```python
# pass@1: 1번 생성으로 통과
# pass@10: 10번 중 1번 이상 통과
# pass@100: 100번 중 1번 이상 통과

# k가 클수록 모델 능력의 상한선을 보여줌
# pass@1이 실제 사용 경험에 가장 가까운 지표
```

## 메트릭 선택 가이드

| 태스크 | 권장 메트릭 |
|--------|------------|
| 번역 | BLEU, BERTScore |
| 요약 | ROUGE-L, BERTScore |
| 질의응답 | Exact Match, F1, LLM-Judge |
| 코드 생성 | pass@k |
| RAG | RAGAS (faithfulness + relevancy) |
| 오픈 대화 | LLM-Judge, 인간 평가 |

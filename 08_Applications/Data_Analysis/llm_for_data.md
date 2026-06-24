# LLM 데이터 분석 활용

> 작성일: 2026-06-24

## 활용 영역

| 영역 | 설명 |
|------|------|
| **자연어 → SQL** | 질문으로 데이터 조회 |
| **코드 생성** | pandas, 시각화 코드 자동 생성 |
| **인사이트 도출** | 데이터 패턴 해석, 보고서 작성 |
| **데이터 정제** | 이상치 탐지, 포맷 변환 |
| **텍스트 분석** | 감성 분석, 토픽 모델링 |

## Text-to-SQL

자연어 질문을 SQL 쿼리로 변환:

```python
import anthropic

client = anthropic.Anthropic()

schema = """
테이블: orders
컬럼: order_id, customer_id, amount, created_at, status
테이블: customers
컬럼: customer_id, name, email, region
"""

def text_to_sql(question: str) -> str:
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=500,
        system=f"당신은 SQL 전문가입니다. 다음 스키마를 기반으로 SQL을 생성하세요:\n{schema}",
        messages=[{
            "role": "user",
            "content": f"{question}\n\nSQL만 출력하세요."
        }]
    )
    return response.content[0].text

query = text_to_sql("지난달 서울 지역 고객 중 주문 금액이 100만원 이상인 사람은?")
# SELECT c.name, SUM(o.amount) as total
# FROM customers c JOIN orders o ON c.customer_id = o.customer_id
# WHERE c.region = '서울'
#   AND o.created_at >= DATE_TRUNC('month', CURRENT_DATE - INTERVAL '1 month')
# GROUP BY c.name
# HAVING SUM(o.amount) >= 1000000
```

## 데이터 분석 코드 생성

```python
# 프롬프트 예시
prompt = """
다음 CSV 데이터를 분석하는 파이썬 코드를 작성하세요:
- 파일: sales_2025.csv (columns: date, product, region, amount, quantity)
- 분석 목표:
  1. 월별 매출 추이 라인 차트
  2. 지역별 매출 파이 차트
  3. 상위 10개 제품 막대 차트
- matplotlib/seaborn 사용
- 한국어 폰트 설정 포함
"""
```

## Code Interpreter 패턴

LLM이 직접 코드를 실행하며 분석:

```python
# Claude, ChatGPT의 Code Interpreter 기능
# 파일 업로드 → 코드 생성 → 실행 → 결과 해석 → 반복

# 예시 워크플로우:
# 1. "이 CSV 파일의 기술통계를 알려줘" → df.describe() 실행
# 2. "이상치가 있는 컬럼은?" → IQR 방법으로 탐지
# 3. "결측치 처리하고 다시 분석해줘" → fillna/dropna 적용
# 4. "상관관계 히트맵 그려줘" → seaborn.heatmap 생성
```

## 텍스트 데이터 분석

### 감성 분석 (배치 처리)

```python
import pandas as pd
import anthropic

client = anthropic.Anthropic()

def analyze_sentiment_batch(reviews: list[str]) -> list[dict]:
    results = []
    for review in reviews:
        response = client.messages.create(
            model="claude-haiku-4-5-20251001",  # 배치 처리엔 빠른 모델
            max_tokens=100,
            messages=[{
                "role": "user",
                "content": f"""다음 리뷰의 감성을 분석하세요.
JSON으로만 응답: {{"sentiment": "positive/negative/neutral", "score": 0.0~1.0}}

리뷰: {review}"""
            }]
        )
        results.append(json.loads(response.content[0].text))
    return results

df = pd.read_csv("reviews.csv")
df["sentiment"] = analyze_sentiment_batch(df["review_text"].tolist())
```

### 정형화되지 않은 데이터 추출

```python
# 비정형 텍스트에서 구조화된 정보 추출
prompt = """다음 이메일에서 정보를 추출해 JSON으로 반환하세요:
- 발신자 이름
- 회사명
- 요청 사항
- 마감일 (없으면 null)

이메일:
안녕하세요, ABC회사의 김철수입니다.
다음 주 금요일까지 제안서 검토 부탁드립니다.
"""
```

## LLM 데이터 분석 한계

| 한계 | 대안 |
|------|------|
| 대용량 데이터 직접 처리 불가 | 샘플링 후 분석 또는 SQL/pandas 결과만 전달 |
| 계산 정확성 (수치 연산) | 코드 실행기(Code Interpreter) 사용 |
| 실시간 데이터 | API 연동 + Function Calling |
| 통계 전문 지식 | 도메인 전문가 검토 병행 |

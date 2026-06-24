# 사전학습 (Pre-training)

> 작성일: 2026-06-23

## 개요

LLM의 기반을 만드는 단계. **다음 토큰 예측(Next Token Prediction)** 목표로 수조 개의 텍스트를 학습한다.

## 학습 목표 (Objective)

### Causal Language Modeling (CLM) — GPT 계열
```
텍스트: "나는 오늘 밥을 먹었다"

입력: [나는] [오늘] [밥을]    → 예측: [먹었다]
입력: [나는] [오늘]          → 예측: [밥을]
입력: [나는]                 → 예측: [오늘]
```

**손실함수:** Cross-Entropy
```
Loss = -Σ log P(토큰_t | 토큰_1, ..., 토큰_{t-1})
```

### Masked Language Modeling (MLM) — BERT 계열
```
입력: "나는 [MASK] 밥을 먹었다"
목표: [MASK] = "오늘"
```
양방향 문맥 활용 → 이해 능력 우수, 생성엔 부적합

## 학습 데이터

### 구성 비율 (GPT-3 참고)

| 데이터 소스 | 비율 |
|-----------|------|
| Common Crawl (웹) | 60% |
| WebText (Reddit 추천) | 22% |
| Books | 8% |
| Wikipedia | 3% |
| 기타 | 7% |

### 데이터 품질 처리
1. **필터링**: 욕설, 중복, 너무 짧은 텍스트 제거
2. **중복 제거 (Deduplication)**: MinHash 등으로 유사 문서 제거
3. **품질 점수**: FastText로 "좋은 글"과 유사한 것만 선택

## 학습 인프라

### 병렬화 전략

```
텐서 병렬 (Tensor Parallelism):
- 하나의 행렬을 여러 GPU에 분할
- 한 레이어를 여러 GPU가 협력 처리

파이프라인 병렬 (Pipeline Parallelism):
- 레이어를 GPU에 순서대로 할당
- GPU 1: 레이어 1-8, GPU 2: 레이어 9-16...

데이터 병렬 (Data Parallelism):
- 같은 모델을 여러 GPU에 복사
- 다른 배치 데이터로 동시 학습
```

### 학습 비용 (참고)

| 모델 | GPU 수 | 학습 시간 | 비용 (추정) |
|------|--------|---------|-----------|
| GPT-3 (175B) | ~10K A100 | 수개월 | $5M+ |
| LLaMA 2 70B | 2K A100 | 수십 일 | $3M+ |
| DeepSeek-V3 | 2K H800 | 54일 | $6M |

## 스케일링 법칙 (Scaling Law)

### Chinchilla 법칙 (2022)

```
최적 학습 토큰 = 20 × 파라미터 수

예시:
- 7B 모델  → 140B 토큰 필요
- 70B 모델 → 1.4T 토큰 필요
- 70B 모델을 더 많이 학습 (2T+) → 소형이지만 강력
```

### 손실과 성능의 관계
```
Cross-Entropy Loss 감소 → 다운스트림 태스크 성능 향상
일반적으로 예측 가능한 멱함수 관계
```

## 학습 안정성

### 손실 스파이크 (Loss Spike)
- 학습 중 갑자기 손실이 급등하는 현상
- 원인: 비정상적 배치, 학습률 문제
- 해결: 그래디언트 클리핑, 문제 배치 건너뛰기

### 학습률 스케줄

```
Warmup → Linear Decay (또는 Cosine Decay)

일반적으로:
- Warmup: 전체 학습의 1~2%
- Peak LR: 1e-4 ~ 3e-4
- Min LR: Peak의 10%
```

### 주요 옵티마이저
- **AdamW**: 대부분의 LLM 표준
- **Lion**: 메모리 효율적 (Google)
- **Muon**: Softmax 안정성 향상

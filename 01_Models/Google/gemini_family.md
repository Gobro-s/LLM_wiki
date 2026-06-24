# Gemini 패밀리 (Google DeepMind)

> 작성일: 2026-06-23

## 모델 계보

### PaLM 시대 (전신)
- **PaLM** (2022): 540B, 540개 태스크에서 SOTA
- **PaLM 2** (2023): Bard 서비스 기반
- **Codey**: PaLM 기반 코딩 특화

### Gemini 1.0 (2023.12)
| 티어 | 특징 |
|------|------|
| **Ultra** | 최고 성능, MMLU 90%+ |
| **Pro** | 균형, Google 서비스 통합 |
| **Nano** | 온디바이스, Pixel 탑재 |

- GPT-4와 동급 또는 우위 주장
- 멀티모달 네이티브 (텍스트/이미지/오디오/비디오)

### Gemini 1.5 (2024.02~)
- **1.5 Pro**: **1M 토큰 컨텍스트** (업계 최장)
  - 책 전체, 코드베이스, 1시간 영상 한 번에 처리
- **1.5 Flash**: 빠르고 저렴
- **1.5 Flash-8B**: 초소형 온디바이스

### Gemini 2.0 (2024.12~)
- **2.0 Flash**: 실시간 멀티모달 스트리밍
- **2.0 Flash Thinking**: 추론 능력 강화 (o1 대응)
- 에이전트 특화 기능 강화

### Gemini 2.5 (2025~)
- **2.5 Pro**: 최고 성능, 코딩·수학 인간 초월 수준
- **2.5 Flash**: 가격 대비 최강 성능
- Deep Research 기능 통합

## 핵심 차별점

### 1M 토큰 컨텍스트
```
GPT-4o    : 128K 토큰 (~96,000 단어)
Claude 3  : 200K 토큰 (~150,000 단어)
Gemini 1.5: 1,000K 토큰 (~750,000 단어)
```

### 네이티브 멀티모달
- 처음부터 텍스트+이미지+오디오+비디오를 함께 학습
- 이미지 "이해" 수준이 높음 (OCR, 차트 해석 등)

## Google 생태계 통합

- **Google Search**: Gemini가 검색 결합 (AI Overviews)
- **Google Workspace**: Docs, Gmail, Sheets에 통합
- **Google Cloud (Vertex AI)**: 엔터프라이즈 API
- **NotebookLM**: 문서 기반 AI 연구 도구

## Gemma (오픈소스)

Google의 오픈소스 소형 모델:
| 모델 | 파라미터 | 특징 |
|------|---------|------|
| Gemma 2B | 2B | 온디바이스 |
| Gemma 7B | 7B | 일반 용도 |
| Gemma 2 9B/27B | 9B, 27B | 2024년 출시, 고성능 |
| CodeGemma | 7B | 코딩 특화 |

## API 접근

```python
import google.generativeai as genai

genai.configure(api_key="YOUR_API_KEY")
model = genai.GenerativeModel("gemini-2.5-pro")
response = model.generate_content("한국 AI 산업 현황을 분석해줘")
print(response.text)
```

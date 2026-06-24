# 오픈소스 LLM 개요

> 작성일: 2026-06-23

## 주요 모델 비교 (2025 기준)

| 모델 | 파라미터 | 컨텍스트 | 라이선스 | 특징 |
|------|---------|---------|---------|------|
| Mistral 7B | 7B | 32K | Apache 2.0 | 소형 고성능의 기준 |
| Mixtral 8x7B | 47B (12.9B active) | 32K | Apache 2.0 | MoE, 성능-비용 균형 |
| Mixtral 8x22B | 141B (39B active) | 65K | Apache 2.0 | 오픈소스 최강 (당시) |
| Qwen2.5 72B | 72B | 128K | Apache 2.0 | 알리바바, 다국어 강점 |
| DeepSeek-V3 | 671B (37B active) | 128K | MIT | 중국발, GPT-4급 성능 |
| DeepSeek-R1 | 671B | 128K | MIT | 추론 특화, o1 대항 |
| Phi-4 | 14B | 16K | MIT | Microsoft, 소형 최강 |
| Gemma 2 27B | 27B | 8K | Gemma | Google, 중간 규모 |
| Command R+ | 104B | 128K | CC-BY-NC | Cohere, RAG 특화 |

## Mistral AI

프랑스 스타트업, 오픈소스 철학 유지

### 모델 라인업
- **Mistral 7B** (2023.09): "소형 모델도 된다"는 증명
  - Sliding Window Attention으로 긴 컨텍스트 처리
  - Grouped Query Attention으로 속도 향상
- **Mixtral 8x7B** (2023.12): MoE 구조 대중화
- **Mistral Large**: 클로즈드 소스 고성능
- **Codestral**: 코딩 특화

## Qwen (알리바바)

- **Qwen2.5**: 7B~72B, 한국어 포함 29개 언어 강점
- **Qwen2.5-Coder**: 코딩 특화, 소형에서 강력
- **Qwen2.5-VL**: 비전-언어 모델
- 중국어 처리 능력 최고 수준

## DeepSeek (중국)

- **DeepSeek-V3**: GPT-4 수준, 비용은 1/10
- **DeepSeek-R1**: o1 수준 추론, 완전 오픈소스
  - 학습 비용 단 $6M (타사 대비 극히 저렴)
  - Chain-of-Thought 강화학습으로 추론 학습
  - 2025년 초 AI 업계 충격

## Phi (Microsoft)

"작지만 강하다"는 철학

- **Phi-2** (2.7B): 작은데 13B 급 성능
- **Phi-3** (3.8B~14B): 모바일 실행 가능
- **Phi-4** (14B): 수학·추론 특화, STEM 특화 데이터
- 학습 데이터 품질로 크기 한계 극복

## 오픈소스 LLM 선택 기준

```
로컬 실행 (4GB VRAM)  → Phi-3 Mini, Gemma 2B
로컬 실행 (8GB VRAM)  → Mistral 7B, Llama 3.1 8B
로컬 실행 (24GB VRAM) → Mixtral 8x7B, Qwen2.5 14B
서버 배포 (고성능)    → Llama 3.1 70B, Qwen2.5 72B
추론 특화             → DeepSeek-R1
다국어 (한국어 포함)  → Qwen2.5, EXAONE
```

## EXAONE (LG AI Research)

한국 대표 오픈소스 LLM:
- **EXAONE 3.5**: 7.8B, 2.4B, 한국어 특화
- Apache 2.0 라이선스
- 한국어 벤치마크 최고 수준

## 실행 도구

| 도구 | 특징 |
|------|------|
| **Ollama** | 가장 쉬운 로컬 실행 |
| **llama.cpp** | C++ 구현, 가장 빠름 |
| **vLLM** | 서버 배포, PagedAttention |
| **LM Studio** | GUI 인터페이스 |
| **text-generation-webui** | 풍부한 기능, 커뮤니티 |

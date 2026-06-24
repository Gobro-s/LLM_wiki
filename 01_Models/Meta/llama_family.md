# LLaMA 패밀리 (Meta AI)

> 작성일: 2026-06-23

## 개요

Meta의 오픈소스 LLM 계열. 연구·상업적 사용 모두 허용(라이선스에 따라 다름).  
오픈소스 LLM 생태계의 기반이 되는 모델.

## 모델 계보

### LLaMA 1 (2023.02)
- 7B ~ 65B 파라미터
- 연구 목적 공개, 상업 이용 불가
- 유출 후 오픈소스 커뮤니티에 퍼짐
- Alpaca, Vicuna 등 파생 모델 폭발적 증가

### LLaMA 2 (2023.07)
- 7B / 13B / 70B
- 상업적 이용 허용 (7억 MAU 이상 서비스 제외)
- Chat 버전 (RLHF 적용): Llama-2-70b-chat
- 컨텍스트: 4K 토큰

### Code LLaMA (2023.08)
- LLaMA 2 기반 코딩 특화
- 7B / 13B / 34B
- 100K 토큰 컨텍스트
- Python 특화 버전 별도 제공

### LLaMA 3 (2024.04~)
| 모델 | 파라미터 | 컨텍스트 |
|------|---------|---------|
| Llama 3 8B | 8B | 8K |
| Llama 3 70B | 70B | 8K |
| Llama 3.1 8B | 8B | 128K |
| Llama 3.1 70B | 70B | 128K |
| Llama 3.1 405B | 405B | 128K |
| Llama 3.2 1B/3B | 초소형 | 128K |
| Llama 3.3 70B | 70B | 128K |

- 128K 토큰 컨텍스트
- GPT-4급 성능 (70B 기준)
- 8개 언어 지원

### LLaMA 4 (2025~)
- MoE 아키텍처 적용
- Scout (17B active/109B total): 멀티모달
- Maverick (17B active/400B total): 고성능
- 10M 토큰 컨텍스트 (Scout)
- Behemoth (288B active): 학습 중

## 왜 LLaMA가 중요한가

```
LLaMA 공개
    ↓
연구자·개발자가 자유롭게 실험
    ↓
Alpaca, Vicuna, WizardLM, Orca, Mistral...
    ↓
소형 고성능 모델 생태계 형성
    ↓
로컬 실행, 프라이버시, 비용 0
```

## 파생 생태계

| 모델 | 기반 | 특징 |
|------|------|------|
| Alpaca | LLaMA 1 | Stanford, Instruction-tuned |
| Vicuna | LLaMA 1 | ShareGPT 데이터 |
| WizardLM | LLaMA 2 | 복잡한 지시 강화 |
| Mistral 7B | 독자 개발 | LLaMA 구조 채택 |
| Dolphin | LLaMA 3 | 무검열 파인튜닝 |

## 로컬 실행 방법

```bash
# Ollama 사용 (가장 간단)
ollama pull llama3.1:8b
ollama run llama3.1:8b

# llama.cpp 사용
./main -m llama-3.1-8b-instruct.Q4_K_M.gguf -p "안녕하세요"
```

## 라이선스 요약

| 버전 | 상업 이용 | 조건 |
|------|---------|------|
| LLaMA 1 | 불가 | 연구 전용 |
| LLaMA 2 | 가능 | MAU 7억 미만 |
| LLaMA 3+ | 가능 | Meta 브랜딩 불가 |

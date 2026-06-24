# LLM 용어집 (Glossary)

> 작성일: 2026-06-24

## A

**Attention (어텐션)**
입력 시퀀스의 각 토큰이 다른 토큰에 얼마나 집중해야 하는지 가중치로 표현하는 메커니즘. Transformer의 핵심.

**ANN (Approximate Nearest Neighbor)**
정확한 최근접 이웃 대신 근사값으로 빠르게 검색하는 알고리즘. 벡터 DB에서 활용.

## B

**BPE (Byte Pair Encoding)**
텍스트를 서브워드(subword) 단위로 분리하는 토크나이저 알고리즘. GPT 계열이 사용.

**BLEU**
번역 품질 평가 메트릭. 생성 텍스트와 참조 텍스트의 n-gram 겹침 비율.

## C

**Chain-of-Thought (CoT)**
LLM이 최종 답 전에 중간 추론 단계를 출력하도록 유도하는 프롬프팅 기법.

**Context Window (컨텍스트 창)**
LLM이 한 번에 처리할 수 있는 최대 토큰 수. Claude 3.7: 200K, Gemini 2.0: 1M.

**Constitutional AI (CAI)**
Anthropic이 개발한 AI 안전성 접근법. LLM이 원칙(헌법)을 기반으로 자기 비판.

## D

**DPO (Direct Preference Optimization)**
Reward Model 없이 선호/비선호 쌍 데이터로 직접 모델 정렬하는 방법.

**Decoding (디코딩)**
LLM이 다음 토큰을 선택하는 과정. Temperature, Top-p 등으로 제어.

## E

**Embedding (임베딩)**
텍스트, 이미지 등을 고차원 숫자 벡터로 변환한 표현. 의미적 유사성을 거리로 표현.

**ELO Rating**
체스에서 유래한 상대적 강도 평가 시스템. LMSYS Chatbot Arena에서 모델 비교에 사용.

## F

**Few-Shot Learning**
소수의 예시(예: 3~5개)를 프롬프트에 포함해 태스크를 수행하는 방식.

**Fine-Tuning (파인튜닝)**
사전학습된 모델을 특정 도메인/태스크 데이터로 추가 학습.

**Function Calling**
LLM이 외부 함수를 호출하도록 JSON 형태의 함수 호출 지시를 출력하는 기능.

## G

**Grounding**
LLM 응답을 검증 가능한 출처(문서, 데이터베이스)에 연결해 신뢰성을 높이는 방법.

**Guardrails**
LLM이 유해하거나 부적절한 출력을 내지 않도록 추가하는 안전 장치.

## H

**Hallucination (환각)**
LLM이 사실이 아닌 정보를 마치 사실인 것처럼 자신 있게 출력하는 현상.

**HNSW (Hierarchical Navigable Small World)**
벡터 DB에서 사용하는 고속 근사 최근접 이웃 인덱스 알고리즘.

**HyDE (Hypothetical Document Embeddings)**
RAG에서 쿼리 대신 가상 답변의 임베딩으로 검색해 성능을 높이는 기법.

## I

**In-Context Learning (ICL)**
모델 가중치를 업데이트하지 않고, 프롬프트 내의 예시만으로 새 태스크 학습.

**Instruction Tuning**
지시-응답 쌍 데이터로 파인튜닝해 지시 따르기 능력을 향상시키는 방법.

## K

**KV Cache**
Transformer Attention의 Key-Value 행렬을 캐싱해 반복 계산을 줄이는 최적화 기법.

## L

**LoRA (Low-Rank Adaptation)**
전체 가중치 대신 저랭크 분해 행렬만 학습하는 파라미터 효율적 파인튜닝 기법.

**LLM-as-Judge**
강력한 LLM(GPT-4, Claude)을 평가자로 사용해 다른 모델의 출력을 채점하는 방법.

## M

**MoE (Mixture of Experts)**
여러 전문가 네트워크 중 일부만 선택적으로 활성화하는 아키텍처. Mixtral, Gemini에 사용.

**MCP (Model Context Protocol)**
Anthropic이 제안한 LLM-도구 연결 표준 프로토콜.

## P

**Perplexity**
언어 모델이 텍스트를 얼마나 예측 잘 하는지 나타내는 지표. 낮을수록 좋음.

**Prompt Engineering**
LLM에서 원하는 출력을 얻기 위해 입력 프롬프트를 설계하는 기술.

## Q

**Quantization (양자화)**
모델 가중치를 FP32 → FP16 → INT8 → INT4 등으로 압축해 메모리와 속도를 최적화.

## R

**RAG (Retrieval-Augmented Generation)**
외부 문서를 검색해 컨텍스트로 주입한 뒤 생성하는 방식. 사실성과 최신성 향상.

**RLHF (Reinforcement Learning from Human Feedback)**
인간 피드백으로 학습한 Reward Model을 이용해 LLM을 강화학습으로 정렬하는 방법.

## S

**Scaling Law**
모델 크기, 데이터 양, 컴퓨팅이 늘어남에 따라 성능이 예측 가능하게 향상되는 법칙.

**SFT (Supervised Fine-Tuning)**
지시-응답 쌍 데이터로 지도 학습하는 파인튜닝의 첫 단계.

**System Prompt**
대화 시작 전 모델의 역할, 규칙, 컨텍스트를 설정하는 특수 프롬프트.

## T

**Temperature**
LLM 출력의 무작위성을 조절하는 파라미터. 0: 결정적, 1+: 창의적.

**Token (토큰)**
LLM이 처리하는 기본 단위. 영어는 약 1 단어 = 1.3 토큰, 한국어는 약 1 글자 = 1.5~2 토큰.

**Transformer**
Self-Attention 기반의 신경망 아키텍처. 2017년 "Attention Is All You Need"에서 제안.

## V

**Vector Database (벡터 DB)**
임베딩 벡터를 저장하고 의미적 유사도로 검색할 수 있는 특수 데이터베이스.

## Z

**Zero-Shot Learning**
예시 없이 태스크 설명만으로 수행하는 방식.

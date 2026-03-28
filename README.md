# mysql-rag-lab
MySQL 9.x버전부터 추가된 `VECTOR` type을 활용하여 하나의 DB로 RAG 파이프라인을 구축해 보는 실험용 repo입니다.


## Tech Stack

| Category | 헤더2 |
|-------|-------|
| Orchestration | LangChain (추후 LangGraph로 확장) |
| Database | TiDB Cloud (Colab을 사용을 위해 MySQL 호환 DB 활용) |
| Embedding | Qwen3-Embedding-0.6B |
| Inference | Qwen3-32B (via Groq API)|
| Observability | LangSmith|
| Language | Python 3.12|

---
## Project Structure
```
langgraph-mysql-rag-lab/
├── data/               # test용 RAW data
├── model/              # Finetuning한 모델
├── noteboooks/         # Colab에서 실행할 .ipynb 파일들
├── src/
│   ├── config.py       # 환경 변수 및 설정 로드 (Secrets 관리)
│   ├── database/       # TiDB Cloud 연결 및 SQLAlchemy 모델 정의
│   ├── embedding/      # 임베딩 생성 로직
│   ├── inference/      # 추론 모델 프롬프트 및 호출 로직
│   └── utils/          # 기타 유틸리티
│
├── .gitignore          # Git 제외 목록
├── README.md           # 프로젝트 readme
└── requirements.txt    # 설치 패키지 목록
```
---
## Roadmap

[ ] **Phase 1:** TiDB Cloud 연결 및 DB 구축, 데이터 적재, Model class 정의

[ ] **Phase 2:** Langchain을 통한 Qwen3 기반 로컬 임베딩 및 벡터 검색 구현

[ ] **Phase 3:** 추론 모델을 결합하여 기본 RAG 파이프라인 구축

[ ] **Phase 4:** reranking 추가, LangGrpah로 파이프라인 고도화(추가 질문 처리, Self-RAG 등)
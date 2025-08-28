# RAG 구축
- 기존의 RAG 시스템은 첨부파일의 Retrieval 평가가 낮았음

- PDF와 IMAGE, HWP 등 그밖의 다양한 첨부파일을 분석한 RAG 시스템을 구축하는 것을 목표로 한다.

* RAG를 독립적으로 성능 최적화 → MSP 전체 멀티에이전트 시스템에 흡수

### 1단계 → RAG 고도화

* PDF·DOCX·HTML·이미지 인제스트 → 텍스트·표·이미지 분리 저장
* 벡터 인덱싱 강화 (pgvector + 하이브리드 BM25/HNSW)
* 멀티모달 RAG (텍스트+이미지+표)까지 확장
* LangGraph 파이프라인 안정화 (load → retrieve → rerank → generate)

### 2단계 → META_LLM_MSP에 이식

* knowledge_list(→ vector_base)와 conversation_logs에 연결
* 에이전트 구조(research_agent, code_agent, writing_agent)가 RAG 호출 가능하게 통합
* provider/model 관리 구조(provider_table, ai_models, api_key_table)와 맞물리게 연결
* FastAPI + SCHEMAS + CRUD 일관성 유지



### Poetry 
(파이썬 패키지·의존성·가상환경·빌드·배포 관리 CLI 도구) 사용 설치
- pyproject.toml 기반 의존성 선언과 잠금(poetry.lock)
- 가상환경 자동 생성·관리
- 패키지 추가/제거/업데이트
- sdist·wheel 빌드와 PyPI 배포

스크립트 실행(poetry run, poetry shell)

**/RAG** (루트)디렉토리에서 시작해야 함
1) 초기화
`poetry init -n`

2) 의존성
`poetry add fastapi "uvicorn[standard]" sqlalchemy psycopg-binary alembic \
pydantic-settings python-multipart langchain langgraph rank-bm25 pgvector`

3) 셸 진입
`poetry shell`

4) 앱 스켈레톤
`mkdir -p app`
`printf "from fastapi import FastAPI\napp=FastAPI()\n@app.get('/health')\ndef h(): return {'ok':True}\n" > app/main.py`

5) 부팅 확인
`poetry run uvicorn app.main:app --reload`

- python 3.12 버전에서 사용중
- 설치는 pyproject.toml + poetry.lock로 관리하고 `poetry install` 로 끝
- 기본적으로 `requirements.txt`는 불필요. 다만 pip 전용 환경·레거시 배포 시 export해서 사용
- `poetry.lock` 은 꼭 Commit 할 것

### 요구 스택
FastAPI + SQLAlchemy + LangChain/LangGraph + pgvector
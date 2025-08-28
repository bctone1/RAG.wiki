# RAG 구축
- 기존의 RAG 시스템은 첨부파일의 Retrieval 평가가 낮았음

- PDF와 IMAGE, HWP 등 그밖의 다양한 첨부파일을 분석한 RAG 시스템을 구축하는 것을 목표로 한다.

- META_LLM_MSP의 전 단계로 RAG 고도화 작업은 여기서 진행한다


### Poetry (파이썬 패키지·의존성·가상환경·빌드·배포 관리 CLI 도구) 사용 설치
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
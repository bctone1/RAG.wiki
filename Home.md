

### Poetry (파이썬 패키지·의존성·가상환경·빌드·배포 관리 CLI 도구) 사용 설치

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
- 설치는 pyproject.toml + poetry.lock로 관리하고 poetry install로 끝.

### 요구 스택
FastAPI + SQLAlchemy + LangChain/LangGraph + pgvector
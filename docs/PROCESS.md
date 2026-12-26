# PROCESS.md

Short, distilled log. One line per entry. Update at the end of each milestone.

## Setup
- Backend: Python 3.12.10 from python.org (via winget) in `backend/.venv`. Always use `py -3.12`;
  the `python` first on PATH is MSYS2's. Setup commands are in CLAUDE.md.
- VS Code: `.vscode/launch.json` (debug API or tests), `.vscode/settings.json` (venv, Testing panel).
- GitHub CLI (`gh`) installed and logged in, so Claude can open PRs.
- Not set up yet: Node 20 for the frontend, AWS CLI with a limited IAM user or SSO (not root).

## Decisions
- Keep S3 private and use presigned URLs, so the bucket is never public.
- Fargate task in a public subnet with no NAT Gateway, to avoid roughly US$33/month.
- Smallest Fargate size (0.25 vCPU, 0.5 GB) to keep cost down.
- Use moto to fake S3 in unit tests, so tests run offline.
- Keep three docs: CLAUDE.md (standing instructions), PROCESS.md (distilled log), PROMPTS.md (raw archive).
- Learning first: the author hand-codes small key parts from a detailed guide; AI generates the rest.
- python.org Python, not MSYS2: PyPI has no wheels for MSYS2's platform (pydantic-core, pandas).
- Pin exact versions in `requirements.txt`, so the Docker image matches local.
- `httpx2` for FastAPI's TestClient: Starlette 1.11 deprecates plain `httpx`.
- Endpoints that call blocking libraries (boto3) use plain `def`; `async def` only if every slow call is awaited.
- Debug the API without `--reload`: breakpoints are not hit in the reloader's child process.

## Log
- 2026-11-26: repo created (Meetbels/AOLabs-Images), connected to Claude, docs files initialised, CLAUDE.md moved to repo root so Claude Code auto-loads it. Next: scaffold backend, `/health` endpoint, first pytest, debugger config.
- 2026-12-22: added a "Learning mode" section to CLAUDE.md (author hand-codes key parts from a guide). Next: unchanged.
- 2026-12-26: backend skeleton done. Generated: venv, pinned requirements, pytest config, VS Code debug/test config, .gitignore. Author hand-wrote `GET /health` and its test (passing). Covered: decorators register routes, TestClient vs app vs uvicorn, async vs blocking calls. Next: S3 list-images endpoint with boto3, tested offline with moto.

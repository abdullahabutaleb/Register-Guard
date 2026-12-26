# Local setup and external inputs

## Source-only checks

Use Python 3.11 and Node 22. Create an isolated virtual environment in this checkout.

```sh
python3.11 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
cd frontend
npm ci
npm run typecheck
npm run build
```

On Windows, use `.venv\Scripts\python.exe` and the corresponding PowerShell commands. Dependency installation requires network access. These commands do not make paid model requests.

## Full application

The release expects files at `data/plan/courses.csv`, `course_names_en.csv`, `prerequisites.csv` and `academic_rules.json`. Course matching also uses the reviewed alias file. Their redistribution has not been established for this personal edition. Obtain them through the authorized project owner and place them locally, outside Git publication. No replacement catalog is included.

With approved plan files and installed dependencies, run the FastAPI backend and Vite frontend from two terminals.

```sh
.venv/bin/python -m uvicorn src.api.app:app --host 127.0.0.1 --port 8000
cd frontend && npm run dev -- --host 127.0.0.1
```

Use the URL printed by Vite. Confirm `/api/v1/health`, the 61-course Catalog and a synthetic Core check before relying on the interface.

The source Dockerfile also needs the authorized plan files and Knowledge metadata in its build context. It cannot build from the public snapshot alone.

## Advisor and Knowledge

The full Advisor additionally requires backend-only OpenAI configuration, approved access, the exact pinned RG08 index and its private source policy artifacts. Keep all credentials, original syllabi, indexes and student information out of this repository. Do not switch `content_release` away from `review_pending` without the team's academic and release approvals.

The model can be unavailable or gated. Readiness and UI availability do not establish a successful live answer. The deterministic Core remains the sole eligibility authority.

## Static demonstration

The [official static course demo](https://loplop05.github.io/Register-Guard/) uses saved synthetic Core results. It does not run this repository's FastAPI backend or live Advisor. This personal edition does not create another deployment.

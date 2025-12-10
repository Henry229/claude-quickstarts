# Repository Guidelines

## Project Structure & Module Organization
- Core runtime: `autonomous_agent_demo.py` (entry point), `agent.py` (session flow), `progress.py` (tracking), `client.py` (Claude SDK wiring), `security.py` (bash allowlist), `prompts.py` plus `prompts/` assets.
- Tests: `test_security.py` (security hook coverage).
- Dependencies: `requirements.txt` (only `claude-code-sdk`). Generated projects are written under the path passed to `--project-dir`.

## Build, Test, and Development Commands
- Install dependencies: `pip install -r requirements.txt` (Python 3.10+ recommended).
- Run demo: `python autonomous_agent_demo.py --project-dir ./my_project [--max-iterations 3]`.
- Quick smoke (security) tests: `python test_security.py`.
- During runs, watch for `feature_list.json`, `claude-progress.txt`, and `init.sh` inside the generated project to gauge progress.

## Coding Style & Naming Conventions
- Language: Python; use 4-space indentation and type hints where feasible.
- Keep modules/functions snake_case; classes PascalCase; constants UPPER_SNAKE.
- Prefer small, single-purpose functions; document tricky logic with short docstrings or inline comments.
- Avoid expanding the dependency surface unless required; prefer stdlib.
- For prompts, keep Markdown concise and match existing tone in `prompts/*.md`.

## Testing Guidelines
- Primary tests use `python test_security.py`; add pytest-style functions when expanding coverage.
- New validation logic in `security.py` should include positive and negative cases mirroring existing patterns.
- If adding agent behaviors, include deterministic helper tests that avoid network calls.

## Security & Configuration Tips
- Bash commands executed by the agent are filtered by `security.py`; update `ALLOWED_COMMANDS` deliberately and extend tests before enabling new commands.
- Only `./init.sh` execution is whitelisted; retain the strict chmod and init validation unless justified.
- Set `ANTHROPIC_API_KEY` in your environment before running the demo.

## Commit & Pull Request Guidelines
- Follow conventional, descriptive commits (e.g., `fix: harden chmod validation`, `feat: add progress logging`). Include scope when helpful.
- PRs should: summarize changes, note testing performed (`python test_security.py`), link tracking issues, and add screenshots/log snippets when altering prompts or user-facing output.
- Keep diffs minimal and focused; align new docs with this guide and `README.md`.

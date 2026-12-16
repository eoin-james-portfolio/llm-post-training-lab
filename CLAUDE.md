# llm-post-training-lab

A small post-training pipeline for an open LLM (LoRA SFT, DPO, evaluation harness) that runs on one Apple-silicon laptop. `INTENT.md` overrides anything here that conflicts with it.

@INTENT.md

## Run
- Set up: `uv sync --dev` (a fresh worktree has no environment; the `VIRTUAL_ENV` mismatch warning is harmless)
- Test: `uv run pytest`
- Lint and types: `uv run ruff check . && uv run ruff format --check . && uv run ty check`
- CLI: `uv run lab` (`post_training.cli:main`)

## Layout
- `src/post_training/`: package; `configs/`: one YAML per run; `tools/`: analysis scripts; `tests/`
- `outputs/`, `data/`: git-ignored; `outputs/` lives in the main checkout and worktrees get a symlink
- `docs/`: `decisions.md`, `<stage>-results.md`, `guide/` (build-up guide), `blog/` (drafts)
- `NOTES.md`: the owner's own writing

## Rules
- Do not edit `NOTES.md`.
- Never commit run outputs or data. A result quoted in docs names the run directory and commit it came from; an unsaved measurement is marked "measured, not saved".
- Runs are config-driven: a new run is a new YAML under `configs/`, not edited code or hard-coded values.
- Quotable runs come from a clean commit on `main`. Branch or dirty-tree runs are scratch and never quoted. Every run writes `summary.json` with the resolved config.
- Run a smoke config end to end before a full run. Size full runs to under 30 minutes on the laptop, under `caffeinate -dims` on mains power. Ask before anything longer than one hour.
- Smoke and scratch runs use their own `output_dir`; never write into a quotable run's directory. Do not pull or switch the main checkout while a run started from it is in progress (crash-resume checks the commit).
- No paid APIs or API keys, no paid cloud, no billed review. Local models and laptop runs only.
- Publishing a blog post, release or repo setting is the owner's call.
- Conventional Commits; stage files by name. A new decision gets a section in `docs/decisions.md`.

## Done means
- `ruff check`, `ruff format --check`, `ty check` and `pytest` pass; paste the re-run output in the PR Evidence section.
- PR closes an issue; changes under `src/`, to experiments or to metrics are `/code-review`ed and the PR says so.
- Every number in the docs traces to a saved file in `outputs/`.

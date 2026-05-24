# AGENTS.md

This file is for AI coding agents working on Voicium.

Voicium is a local-first Ubuntu desktop dictation tool. It records microphone audio while a global
push-to-talk hotkey is held, transcribes audio with Whisper-compatible local runtimes, post-processes
the text, and copies or pastes it into the desktop session.

## Ground Rules

- Make small, focused changes.
- Read relevant code before editing.
- Do not refactor unrelated modules.
- Do not add dependencies without explicit maintainer approval.
- Do not remove user-facing behavior unless the task explicitly asks for it.
- Preserve local-first privacy expectations: do not introduce network calls in the dictation path.
- Treat microphone audio, transcripts, and history as user-private data.
- Keep code and docs in English unless editing Russian replacement examples or user-facing Russian dictation behavior.

## Project Map

- `src/voicium/cli.py`: CLI commands and argument parsing.
- `src/voicium/daemon.py`: push-to-talk daemon, tray integration, recording lifecycle, runtime settings.
- `src/voicium/audio.py`: microphone discovery and WAV recording through desktop audio tools.
- `src/voicium/transcription.py`: model profiles, downloads, `whisper.cpp` command construction, Transformers backend.
- `src/voicium/backend.py`: CPU/CUDA backend selection.
- `src/voicium/postprocess.py`: Russian punctuation commands, replacement dictionary, spacing cleanup.
- `src/voicium/paste.py`: clipboard and auto-paste behavior.
- `src/voicium/history.py`: SQLite transcription history.
- `src/voicium/config.py`: default config, TOML loading, runtime profile mapping.
- `src/voicium/healthcheck.py`: environment diagnostics.
- `tests/`: pytest coverage for the modules above.
- `scripts/build-deb.sh`: Ubuntu `.deb` packaging flow.
- `resources/systemd/voicium.service`: user service unit.

## Commands

Use these commands for normal development:

```bash
uv sync --frozen
uv run ruff check
uv run ruff format --check
uv run pytest
uv build
./scripts/build-deb.sh
```

Use these commands for manual runtime checks:

```bash
uv run voicium --help
uv run voicium healthcheck
uv run voicium config show
uv run voicium record-transcribe --duration 5 --lang ru
```

Use these commands only on systems where a daemon/service is intentionally being tested:

```bash
uv run voicium daemon
systemctl --user restart voicium.service
journalctl --user -u voicium.service -n 100 --no-pager
```

## Coding Conventions

- Python target is 3.12.
- Formatting and linting are enforced by `ruff`.
- Keep line length at 100 characters.
- Prefer dataclasses for small immutable config/request objects, matching existing style.
- Prefer explicit errors using existing exception types such as `TranscriptionError`, `AudioError`, `BackendError`, and `HistoryError`.
- Keep subprocess calls wrapped in small testable functions or injectable runners.
- Preserve deterministic tests; avoid tests that require real microphones, real clipboard access, GPU, network, or systemd.

## Language And Model Behavior

- The project currently focuses on Russian desktop dictation.
- Whisper profiles are multilingual where the underlying model is multilingual.
- The daemon currently applies Russian post-processing unconditionally.
- Do not claim full multilingual desktop behavior unless post-processing and language selection are actually updated.
- The `russian` model profile uses Hugging Face Transformers and optional dependencies.
- The `whisper.cpp` profiles should remain usable without installing Transformers extras.

## Privacy And Safety

- Do not upload audio, transcripts, config, history, or logs to external services.
- Do not add telemetry, analytics, crash reporting, or remote logging by default.
- Do not print transcript history in diagnostics unless the user explicitly requested history output.
- Model downloads are acceptable only through the existing explicit model download flow or existing lazy model availability behavior.
- Avoid storing bulky generated files in the repository.

## Testing Guidance

- For CLI or config changes, run the relevant tests and usually the full suite.
- For transcription command changes, update `tests/test_transcription.py` and avoid invoking real model inference.
- For daemon workflow changes, update `tests/test_daemon.py` with fake recorders/transcribers/paste inserters.
- For clipboard behavior, update `tests/test_paste.py`; do not require a real Wayland/X11 session.
- For packaging changes, run `./scripts/build-deb.sh` when feasible.

## Documentation Guidance

- Keep `README.md` accurate to the current code, not aspirational.
- Document user-visible config keys, CLI behavior, runtime profiles, and known limitations.
- If changing language behavior, update the README language support section.
- If changing packaging paths or service names, update installation docs.

## Before Finishing

- Run the smallest meaningful validation command for the change.
- Report any validation command that could not be run and why.
- Check `git diff` to ensure only intended files changed.
- Do not commit, tag, or push unless the maintainer explicitly asks.

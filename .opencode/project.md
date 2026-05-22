# Project

Voicium is a local-first Russian push-to-talk dictation daemon for Ubuntu desktop.

Core areas:
- `src/voicium/` contains the Python package.
- `tests/` contains pytest tests.
- `scripts/build-deb.sh` builds the Debian package.
- `resources/` and `docs/` hold packaging/runtime supporting files.

Runtime features include evdev global hotkeys, ffmpeg/PulseAudio or PipeWire recording, local transcription, Russian post-processing, clipboard integration, tray settings, and SQLite history.

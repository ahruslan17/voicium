# Voicium

<p align="center">
  <b>Local-first push-to-talk dictation for Ubuntu, powered by Whisper.</b>
</p>

<p align="center">
  Hold a hotkey, speak, release it, and get recognized text in your clipboard without sending audio to a cloud API.
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img alt="Ubuntu" src="https://img.shields.io/badge/Ubuntu-24.04-E95420?style=for-the-badge&logo=ubuntu&logoColor=white">
  <img alt="Whisper" src="https://img.shields.io/badge/Whisper-local%20STT-111827?style=for-the-badge">
  <img alt="CUDA" src="https://img.shields.io/badge/CUDA-optional-76B900?style=for-the-badge&logo=nvidia&logoColor=white">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge">
</p>

<p align="center">
  <img alt="uv" src="https://img.shields.io/badge/uv-package%20manager-DE5FE9?style=flat-square">
  <img alt="ruff" src="https://img.shields.io/badge/ruff-lint%20%2B%20format-D7FF64?style=flat-square">
  <img alt="pytest" src="https://img.shields.io/badge/pytest-test%20suite-0A9EDC?style=flat-square">
  <img alt="systemd" src="https://img.shields.io/badge/systemd-user%20service-111827?style=flat-square">
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-history-003B57?style=flat-square&logo=sqlite&logoColor=white">
</p>

## Overview

Voicium is a small Linux desktop daemon for private voice dictation. It records audio while a
push-to-talk key is held, transcribes it locally with Whisper-compatible models, post-processes the
result, and copies the text to the clipboard.

The current product focus is Russian dictation on Ubuntu GNOME, but the transcription stack uses
multilingual Whisper models. Other languages can be used by passing an explicit language code to the
CLI or by changing the config; Russian-specific post-processing remains enabled in the desktop daemon.

## Why Voicium

- Local-first by default: microphone audio is processed on your machine.
- Fast push-to-talk workflow: no browser tab, no cloud API key, no manual file upload.
- Ubuntu desktop integration: global hotkey, tray menu, clipboard, notifications, and systemd user service.
- Model/runtime choices: low-latency CPU mode, balanced mode, quality mode, and optional CUDA backend.
- Practical dictation features: Russian punctuation commands, replacement dictionary, transcript history, and repeat/copy from history.
- Hackable Python codebase: small modules, `uv`, `ruff`, `pytest`, and Debian packaging scripts.

## Demo Workflow

```text
Hold hotkey -> speak -> release hotkey -> local Whisper transcription -> clipboard -> paste anywhere
```

```mermaid
flowchart LR
    A[Hotkey down/up] --> B[Voicium daemon]
    B --> C[Microphone recorder]
    C --> D[Local Whisper runtime]
    D --> E[Post-processing]
    E --> F[Clipboard]
    F --> G[Focused app]
    B --> H[Tray settings]
    B --> I[SQLite history]
    D --> J[CPU]
    D --> K[CUDA when available]
```

## Status

Voicium is early software. It is usable as a personal Ubuntu dictation tool, but the public API and
packaging flow may still change before a stable release.

| Area | Status |
| --- | --- |
| Ubuntu 24.04 GNOME | Primary target |
| Wayland / X11 clipboard | Supported |
| Russian dictation | Primary workflow |
| Other Whisper languages | Supported through explicit language/profile settings |
| CUDA | Optional, best-effort acceleration |
| macOS / Windows | Not supported |

## Features

- Push-to-talk daemon with a global `evdev` hotkey listener.
- Local transcription through bundled or external `whisper.cpp` runtime.
- Optional Hugging Face Transformers backend for the legacy Russian profile.
- Runtime model selection from tray menu.
- Microphone selection from tray menu.
- Clipboard copy on Wayland and X11.
- Optional auto-paste with clipboard fallback.
- SQLite transcription history.
- NVIDIA/CUDA detection with CPU fallback.
- Healthcheck command for desktop dependencies.
- `.deb` package build for Ubuntu.
- GitLab CI for linting, tests, Python build, and package build.

## Language Support

Voicium uses Whisper-compatible models, so the underlying speech recognition is multilingual when a
multilingual profile is selected.

| Use case | Recommended setting |
| --- | --- |
| Russian dictation | Default config or `--lang ru` |
| English dictation | `--lang en` with a Whisper profile such as `small-q8_0` or `large-v3-turbo-q5_0` |
| Best multilingual quality | `large-v3-turbo-q5_0` profile |
| Russian-only quality profile | `russian` profile, requires Transformers dependencies |

Important current limitation: the desktop daemon always runs Russian post-processing after
transcription. This is useful for commands like `запятая`, `точка`, and `новая строка`, but it is not
yet a general multilingual post-processing system.

## Requirements

Target environment:

- Ubuntu 24.04 LTS;
- GNOME desktop;
- X11 or Wayland session;
- Python 3.12;
- microphone available through PulseAudio/PipeWire;
- `input` device permissions for global hotkeys;
- `uv` for source development.

Install common desktop dependencies:

```bash
sudo apt update
sudo apt install -y \
  ffmpeg \
  pulseaudio-utils \
  wl-clipboard \
  xclip \
  libnotify-bin \
  gir1.2-gtk-3.0 \
  gir1.2-ayatanaappindicator3-0.1 \
  python3-gi
```

Allow global hotkey access:

```bash
sudo usermod -aG input "$USER"
```

Log out and log back in after changing groups.

## Quick Start From Source

```bash
git clone <repo-url> voicium
cd voicium
uv sync --frozen
uv run voicium healthcheck
uv run voicium record-transcribe --duration 5 --lang ru
```

Run the daemon in the foreground:

```bash
uv run voicium daemon
```

Or use manual start/stop commands against a running daemon:

```bash
uv run voicium start
uv run voicium stop
uv run voicium status
```

## Install As Ubuntu Package

Build the package:

```bash
./scripts/build-deb.sh
```

Install or reinstall it:

```bash
sudo apt install --reinstall ./dist/deb/voicium_0.1.0_all.deb
```

The package installs:

| Path | Purpose |
| --- | --- |
| `/usr/bin/voicium` | CLI entrypoint |
| `/opt/voicium` | isolated Python runtime |
| `/usr/lib/systemd/user/voicium.service` | user daemon unit |
| `/usr/share/doc/voicium` | packaged documentation |

Enable the user service:

```bash
systemctl --user daemon-reload
systemctl --user enable --now voicium.service
systemctl --user status voicium.service
```

View logs:

```bash
journalctl --user -u voicium.service -n 100 --no-pager
```

## CLI Examples

Transcribe an existing WAV file:

```bash
voicium transcribe sample.wav --lang ru --profile small-q8_0
```

Record a short phrase and keep the audio file:

```bash
voicium record-transcribe --duration 5 --lang ru --keep-audio sample.wav
```

List microphone inputs:

```bash
voicium audio inputs
```

Inspect backend selection:

```bash
voicium backend select --backend auto
voicium backend cuda-smoke-test
```

Download models explicitly:

```bash
voicium models download small-q8_0
voicium models download medium-q5_0
voicium models download large-v3-turbo-q5_0
voicium models download russian
```

Inspect transcript history:

```bash
voicium history list --limit 20
voicium history copy 1
voicium history repeat 1
```

## Runtime Profiles

| Profile | Runtime | Best for |
| --- | --- | --- |
| `small-q8_0` | `whisper.cpp` | Default CPU quality/speed balance |
| `small` | `whisper.cpp` | Better small-model quality |
| `medium-q5_0` | `whisper.cpp` | Balanced quality on stronger machines |
| `large-v3-turbo-q5_0` | `whisper.cpp` | Best multilingual quality currently wired into Voicium |
| `russian` | Hugging Face Transformers | Russian-only quality profile |

Models are stored under:

```text
~/.local/share/voicium/models
```

The `russian` profile requires optional Transformers dependencies:

```bash
uv sync --extra transformers
```

## Configuration

Voicium follows the XDG config directory convention. By default, user config is stored at:

```text
~/.config/voicium/config.toml
```

If `XDG_CONFIG_HOME` is set, Voicium uses:

```text
$XDG_CONFIG_HOME/voicium/config.toml
```

Show the active default config:

```bash
voicium config show
```

Example config:

```toml
[general]
language = "ru"
mode = "push_to_talk"
history_enabled = true
save_audio = false

[hotkey]
backend = "evdev"
key = "KEY_RIGHTCTRL"

[audio]
input_device = "alsa_input.usb-Web-camera.analog-stereo"

[transcription]
backend = "auto"
model_profile = "small-q8_0"
runtime_mode = "small-q8_0"
preload_model = true

[paste]
auto_paste = false
restore_clipboard = false
restore_delay_ms = 500
fallback_to_clipboard = true
notify = true

[russian.replacements]
"опенкод" = "OpenCode"
"гитлаб" = "GitLab"
"докер" = "Docker"
"кубернетис" = "Kubernetes"
"пайтон" = "Python"
"постгрес" = "Postgres"
```

Package installation and reinstallation do not overwrite this user config.

## Clipboard And Privacy

Voicium prioritizes not losing recognized text.

- On Wayland, it uses `wl-copy`.
- On X11, it uses `xclip` or `xsel`.
- If auto-paste is disabled or unavailable, text remains in the clipboard.
- `auto_paste = false` by default, so Voicium only copies recognized text.
- When `auto_paste = true`, Voicium copies the text and then sends `Ctrl+V` to the active field.

Audio is transcribed locally by the selected runtime. Model downloads are fetched from their upstream
hosting locations when a model is missing or downloaded manually.

## Development

Set up the repository:

```bash
uv sync --frozen
```

Run quality checks:

```bash
uv run ruff check
uv run ruff format --check
uv run pytest
```

Build Python artifacts:

```bash
uv build
```

Build the Debian package:

```bash
./scripts/build-deb.sh
```

Build with CUDA support when the CUDA toolkit is installed:

```bash
VOICIUM_ENABLE_CUDA=1 ./scripts/build-deb.sh
```

If `VOICIUM_ENABLE_CUDA` is left as `auto`, the package build enables CUDA only when `nvcc` is
available; otherwise it builds the CPU package.

## Troubleshooting

Start with the built-in healthcheck:

```bash
voicium healthcheck
```

List microphones known to PulseAudio/PipeWire:

```bash
pactl list sources
pactl get-default-source
```

Check clipboard manually on X11:

```bash
printf 'hello' | xclip -selection clipboard
xclip -selection clipboard -o
```

Check NVIDIA state:

```bash
nvidia-smi
voicium backend select --backend auto
voicium backend cuda-smoke-test
```

Inspect daemon logs:

```bash
journalctl --user -u voicium.service -n 100 --no-pager
```

## Project Layout

```text
src/voicium/          Python package
tests/                pytest suite
scripts/build-deb.sh  Ubuntu package builder
resources/systemd/    systemd user service
docs/                 design and release notes
AGENTS.md             instructions for AI coding agents
```

## Contributing

Contributions are welcome, especially around desktop compatibility, language handling, packaging,
documentation, and tests.

Before opening a merge request or pull request:

```bash
uv run ruff check
uv run ruff format --check
uv run pytest
```

Please keep changes focused, avoid unrelated refactors, and document user-visible behavior changes in
this README when needed.

## Roadmap Ideas

- Separate language-specific post-processing from generic transcription.
- Improve auto language detection behavior for `whisper.cpp` profiles.
- Add screenshots or a short demo recording.
- Publish signed release artifacts.
- Add issue templates and a contribution guide.
- Expand installation docs beyond Ubuntu GNOME after real testing.

## Documentation

- [Ubuntu MVP Plan](docs/ubuntu-mvp-plan.md)
- [Advanced Architecture](docs/ubuntu-advanced-architecture.md)
- [Release Candidate Guide](docs/ubuntu-release-candidate.md)

## License

Voicium is distributed under the MIT License.

Whisper model files and third-party runtime components are provided by their respective upstream
projects and may have separate licenses. Review upstream model and runtime licenses before
redistributing packaged artifacts.

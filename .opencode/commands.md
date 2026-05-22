# Commands

Verified from project configuration and README:

```bash
uv sync --frozen
uv run ruff check
uv run ruff format --check
uv run pytest
uv build
./scripts/build-deb.sh
```

Build and install as an installed application through the Debian package:

```bash
cd /home/ruslan/personal/voicium
uv sync --frozen
./scripts/build-deb.sh
sudo apt install --reinstall ./dist/deb/voicium_0.1.0_amd64.deb
```

Build and install with NVIDIA CUDA acceleration after CUDA toolkit / `nvcc` is installed:

```bash
cd /home/ruslan/personal/voicium
uv sync --frozen
VOICIUM_ENABLE_CUDA=1 ./scripts/build-deb.sh
sudo apt install --reinstall ./dist/deb/voicium_0.1.0_amd64.deb
systemctl --user daemon-reload
systemctl --user restart voicium.service
voicium backend select --backend auto
voicium backend cuda-smoke-test
```

Current machine check on 2026-05-22: NVIDIA RTX 4060 driver is present, but `nvcc` is not installed.
Until CUDA toolkit is installed, `./scripts/build-deb.sh` builds CPU whisper.cpp even though the GPU
driver exists.

Voicium daemon is managed as a user systemd service, not a root system service. This preserves the
desktop session environment needed for tray, clipboard, hotkeys, and the user runtime socket.

The daemon has been enabled for user-session autostart and started with:

```bash
systemctl --user daemon-reload
systemctl --user enable --now voicium.service
```

Manage the installed daemon:

```bash
systemctl --user status voicium.service
systemctl --user restart voicium.service
systemctl --user stop voicium.service
systemctl --user disable --now voicium.service
journalctl --user -u voicium.service -n 100 --no-pager
```

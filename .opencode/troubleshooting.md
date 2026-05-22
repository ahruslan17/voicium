# Troubleshooting

## medium-q5_0 fails with `failed to initialize whisper context`

Observed on 2026-05-22 after switching to the Medium model with CUDA backend.

Symptoms:
- daemon logs only showed `pipeline.failed_total` before extra error logging was added;
- direct command failed with `error: Transcription failed: error: failed to initialize whisper context`;
- `~/.local/share/voicium/models/ggml-medium-q5_0.bin` existed, so the model was not missing.

Fix that worked:

```bash
voicium models download medium-q5_0
voicium transcribe /run/user/1000/voicium/recording.wav --profile medium-q5_0 --backend cuda
```

After re-downloading, `medium-q5_0` transcribed successfully with `/usr/lib/voicium/bin/whisper-cuda`.

Code note: `src/voicium/daemon.py` now prints `[voicium error] pipeline failed: ...` before logging `pipeline.failed_total`, so future daemon failures should be visible in `journalctl --user -u voicium.service -n 200 --no-pager` after rebuilding/reinstalling the package.

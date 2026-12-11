# Render Runbook

## One-time setup

1. Upload the original ZIP as `Stick3D-Pack-v22.zip` in the repository root.
2. Confirm the archive contains `Stick3D-Pack/engine/package-lock.json`, `Stick3D-Pack/tools/ci/prepare_audio.sh`, and `Stick3D-Pack/.github/workflows/render.yml`.
3. Commit the archive to the default branch.

## Per-video inputs

The selected folder `02-videos/<video>/` must include `voice.mp3`, `words.json`, and `script.json`. The requested composition must exist as `engine/src/videos/<CompId>.tsx` and export the Remotion module metadata expected by `engine/src/Root.tsx`.

The current sample folder `menipu-timbangan` in v22 contains planning documents and contact sheets only; it is not a render-ready episode.

## Workflow stages

- `prepare`: install FFmpeg/NumPy and generate `out/audio/mix.wav`.
- `render`: four independent GitHub-hosted runners render one frame quarter each.
- `assemble`: concatenate chunk MP4s, verify frame count, mux final audio, and publish the final artifact.

## Output

Artifact: `<video>-final`

- `<video>.mp4`
- `<video>-mix.wav`

Final artifact retention: 14 days. Chunk and intermediate audio artifacts retention: 7 days.

## Operational limits

Rendering uses Chromium software GL (`swangle`) and does not assume GPU access. Runtime may be substantial. The current pipeline requires a complete pack archive and per-episode render inputs before the first successful render.

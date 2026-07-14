# video-use — install record

Setup of [browser-use/video-use](https://github.com/browser-use/video-use), a
conversation-driven video editor skill, into this Claude Code environment.

Date: 2026-07-14 · Agent: Claude Code · OS: Ubuntu 24.04

## What was installed

| Component | Location / value |
|-----------|------------------|
| Repo clone (stable path) | `~/Developer/video-use` |
| Skill registration | `~/.claude/skills/video-use` → symlink to the clone |
| Python deps | `requests, librosa, matplotlib, pillow, numpy` (system `python` + repo `.venv` via `uv sync`) |
| ffmpeg / ffprobe | 6.1.1 via `apt-get install ffmpeg` |
| ElevenLabs key | written to `~/Developer/video-use/.env` (mode 600, gitignored, **not** in this repo) |

Helpers live at `~/Developer/video-use/helpers/` alongside `SKILL.md`:
`transcribe.py`, `transcribe_batch.py`, `pack_transcripts.py`, `timeline_view.py`,
`grade.py`, `render.py`. Invoke as `python <path>/helpers/<name>.py`.

## Verified

- All six helpers import their deps and expose a working CLI (`--help`).
- `ffprobe` / `ffmpeg` 6.1.1 on PATH.
- Grade presets round-trip.

## Known blocker — ElevenLabs egress

Transcription (Scribe) requires reaching `api.elevenlabs.io`. This session's
egress proxy denies CONNECT to that host (HTTP 403 — org network policy), so the
API key could not be validated and **transcription will not run here** until the
host is allowlisted for the environment. See `/root/.ccr/README.md`. Everything
else in the pipeline (cut / grade / overlay / subtitle / render) is local and works.

## Daily usage

`cd` into a footage folder, start `claude`, and say e.g. *"edit these into a launch
video"* or *"inventory these takes and propose a strategy."* Outputs land in
`<footage>/edit/`. Read `~/Developer/video-use/SKILL.md` for the full workflow.

## Reinstall (ephemeral environments)

```bash
test -d ~/Developer/video-use || git clone https://github.com/browser-use/video-use ~/Developer/video-use
cd ~/Developer/video-use && uv sync
pip install requests librosa matplotlib pillow numpy   # so bare `python` helpers work anywhere
apt-get install -y ffmpeg
mkdir -p ~/.claude/skills && ln -sfn ~/Developer/video-use ~/.claude/skills/video-use
printf 'ELEVENLABS_API_KEY=%s\n' "$KEY" > ~/Developer/video-use/.env && chmod 600 ~/Developer/video-use/.env
```

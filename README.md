# YouTube Livestream Processor

An experimental pipeline for downloading YouTube playlist videos, speeding up
low-motion sections, and uploading processed copies.

## How it works

1. **Download:** `download.py` lists the account's playlists through the
   YouTube Data API and uses Playwright to download videos from YouTube Studio.
2. **Process:** `process.py` uses auto-editor's motion detection to identify
   low-motion sections, adds the overlay below, and speeds those sections up
   16×. The configured motion threshold is 0.2 with a five-second margin.
3. **Upload:** `upload.py` uploads processed videos and attempts to add them to
   playlists through the YouTube Data API.

<img src="resources/overlay.png" alt="16x speed indicator used on sped-up sections" width="100">

The following example from [the original development discussion](https://github.com/AccelerationConsortium/ac-dev-lab/issues/223#issuecomment-2881981804)
shows edited footage with the 16× overlay. The author notes that the overlay
flickers and motion sensitivity may need tuning:

https://github.com/user-attachments/assets/06cb2b35-ec54-48c8-ae60-cf6dd2f6cc4d

The stages coordinate through `progress.json` and a file lock. The intended
state sequence is `downloading` → `downloaded` → `processing` → `processed`
→ `uploading` → `uploaded`.

> **Work in progress:** The stages are not currently an end-to-end working
> pipeline. The download call passes an ID where a video object is expected;
> processing and upload paths do not match the files produced by the preceding
> stages; and the destination playlist ID is a placeholder. Review and fix
> these before relying on a run. Uploads are configured as **public**.

## Requirements

- Python 3.11
- Google account credentials and OAuth credentials for the YouTube Data API
- `ffmpeg` with NVENC support
- `auto-editor`
- `yt-dlp`
- Playwright Chromium

The processing stage requires an NVIDIA GPU because `_edit_add_overlay` uses
`h264_nvenc`. Downloading launches a visible Chromium browser.

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m playwright install chromium
```

Copy `my_secrets_example.py` to `my_secrets.py`, then fill in the Google account
email, password and TOTP secret, and the YouTube OAuth token, refresh token,
token URI, client ID and client secret. `my_secrets.py` is ignored by Git; keep
it private.

Initialize the progress file before the first run (this **erases existing
progress**):

```bash
python -c "from progresslib import ProgressController; from pathlib import Path; ProgressController(Path('progress.json')).reset_progress()"
```

## Run

After addressing the limitations above, run the stages on separate terminals
or machines that share the repository, video directories, `progress.json`,
and its lock file:

```bash
python download.py
python process.py
python upload.py
```

Each stage exits when there are no items left in its current state; restart it
when new items are available. Downloaded files are placed in
`downloaded_videos/`, and processed output is intended for `processed_videos/`.

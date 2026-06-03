# veo_long — make long AI videos by stitching Veo clips

Google's **Veo** model makes gorgeous video, but a single clip maxes out at **8 seconds**.
`veo_long` gets around that the simple way: it generates clip 1, grabs that clip's **last
frame** with ffmpeg, feeds that frame back to Veo as the **first frame** of clip 2, repeats as
many times as you want, and finally glues all the pieces together into one continuous video.

Because each new clip literally *starts on the previous clip's final frame*, the joins are
seamless — so four 8-second clips become one smooth **32-second** video.

---

## What you need (one-time setup)

**1. Python 3.10+** and two packages:

```
pip install google-genai pillow
```

**2. ffmpeg** — this is the free tool that extracts the last frame and joins the clips.
"ffmpeg" is a command-line video Swiss-army-knife; you don't have to learn it, you just need
it installed so `veo_long` can call it. Pick your system:

```
# Windows (pick one)
winget install Gyan.FFmpeg
choco install ffmpeg
scoop install ffmpeg

# macOS
brew install ffmpeg

# Linux (Debian/Ubuntu)
sudo apt update && sudo apt install -y ffmpeg
```

To confirm it worked, open a fresh terminal and run `ffmpeg -version` — you should see version
text, not "command not found."

**3. A Google Cloud project with Veo access**, and the gcloud CLI:

- Create a Google Cloud project, enable the **Vertex AI API**, and turn on billing.
- Install the **gcloud CLI** (https://cloud.google.com/sdk/docs/install), then run once:

```
gcloud auth login
```

That login is all the auth this tool needs — it mints a short-lived token at runtime. **There is
no API key to paste and nothing secret stored in the script.**

- Finally, open `veo_long.py` and set your project id in the `CONFIGURE ME` block near the top:

```python
PROJECT = "your-gcp-project-id"   # <── your GCP project id
```

---

## How to use it

Each clip is a little block: `{seconds=8 frame1=... frame2=... prompt=...}`
(you can use `{ }`, `[ ]`, or `( )` — whatever you like).

- **seconds** — 4, 6, or 8 (Veo's per-clip limit)
- **frame1** — your starting image, OR `last` to continue from the previous clip's final frame,
  OR leave it out for a pure text-to-video opener
- **frame2** — *optional* ending image. If you give it, Veo smoothly **interpolates** frame1 → frame2
  for that clip. If you skip it, it's a normal first-frame animation.
- **prompt** — describe the motion (no quotes needed inside the block)

### Example — a 32-second video (4 × 8s)

```
python veo_long.py out.mp4 \
  "{seconds=8 frame1=start.png frame2=end.png prompt=the title card dissolves into the live scene}" \
  "{seconds=8 frame1=last prompt=camera glides slowly across the room}" \
  "{seconds=8 frame1=last prompt=a figure walks into frame and turns to face us}" \
  "{seconds=8 frame1=last prompt=pull back for a wide hero shot, triumphant}"
```

That makes clip 1 (interpolating `start.png` → `end.png`), then three more clips that each pick
up exactly where the last one ended, and writes the stitched `out.mp4`.

### Handy flags

- `--aspect 16:9` (default) or `--aspect 9:16` for vertical/phone video
- `--audio` to keep Veo's generated audio (off by default, so the 8-second joins don't click)
- `--keep` to keep the per-clip files instead of deleting them after the join
- `--specfile clips.txt` to read the clip blocks from a file (one per line)

Run `python veo_long.py --help` (or `man`) for the full reference.

It's **resumable**: if clip 3 of 8 fails, just run the same command again — the clips that already
finished are reused, and it picks up where it stopped.

---

## License

MIT License — Copyright (c) 2026 Trent Tompkins. See `LICENSE.txt`.

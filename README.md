# RelayVSR Batch Upscaler

A small desktop GUI that automates long-video upscaling with
[ComfyUI](https://github.com/comfyanonymous/ComfyUI) and the RelayVSR x4 workflow.

Long videos run out of VRAM when processed in one go. This tool splits the video into
short chunks, feeds them to a running ComfyUI instance one at a time, and merges the
results back into a single file. If the job is interrupted (power cut, crash, closing
the app), it resumes where it left off.

## Features

- Pick a video (or drag & drop it) - no manual splitting or merging
- Chunks are created in a work folder next to your video
- Progress bar with percentage and estimated time left
- **Resume support**: progress is saved in `state.json` after every step
- Detects ComfyUI failures (e.g. out-of-memory) and shows a short error message
- Works with any API-format workflow that has a `LoadVideo` and a `SaveVideo` node

## Requirements

- Windows (the code is plain Python and should also work on Linux/macOS)
- Python 3.8+ (not needed if you use the prebuilt `.exe`)
- [ffmpeg](https://ffmpeg.org/download.html) in your `PATH`, **or** `ffmpeg.exe` placed next to the program
- A running ComfyUI with the RelayVSR custom nodes and models installed
- `pip install requests numpy` (and optionally `tkinterdnd2` for drag & drop)
- `ffprobe` (ships with ffmpeg) must also be available

## Usage

1. Start ComfyUI.
2. Run `python relayvsr_batch_gui.py` (or the `.exe`).
3. Fill in:
   - **Video** - the file to upscale
   - **ComfyUI address** - usually `http://127.0.0.1:8188`
   - **Workflow (API .json)** - your workflow exported with *Export (API)*
   - **Chunk length** - seconds per chunk (see the VRAM note below)
4. Press **Start / Resume**.

To resume an interrupted job, start ComfyUI, select the **same video** and press
**Start / Resume** again. Finished chunks are skipped.

### Output

Next to your video, `<name>_work/` is created:

```
<name>_work/
  parts/        split chunks
  output/       upscaled chunks downloaded from ComfyUI
  state.json    progress (used for resuming)
<name>_upscaled.mp4   final merged video
```

Delete the `_work` folder to start a job from scratch. The intermediate files in
`parts/` and `output/` (and the uploaded copies in ComfyUI's `input/videos/`) are not removed
automatically.

## Workflow requirements

- It must be saved in **API format** (ComfyUI menu: *Export (API)*).
- It must contain one `LoadVideo` node and one `SaveVideo` node. The tool sets the
  input file and the output filename prefix of these nodes for every chunk.

## VRAM notes

Out-of-memory errors are almost always caused by the **input resolution** and the
**number of frames per chunk**. The model upscales x4, so a 1080p input needs far more
memory than an 8 GB GPU has. Tips:

- Downscale the source first (e.g. 720x576 / 854x480 worked on an RTX 3060 Ti, 8 GB)
- Use shorter chunks (2-5 s), especially for 50/60 fps videos
- Restart ComfyUI and close other GPU-heavy apps before a long run

## Smooth transitions between chunks (overlap)

Each chunk is processed independently by the model, so textures/grain can differ slightly
at chunk borders. To hide this, every chunk also contains `Overlap (s)` seconds of the
previous chunk. When merging, the overlapping frames are cross-faded (linear ramp from the
old chunk to the new one) instead of being hard-cut. Default overlap is 0.5 s; try 1 s if you
still see a change. Cost: chunks are `overlap` longer, so use slightly shorter chunk lengths
if VRAM is tight.

### Scene-cut aware splitting

Before splitting, the video is scanned once for scene cuts (`Scene cut threshold`, default
0.3; set 0 to turn it off). Whenever a cut falls inside the allowed chunk length, the chunk
ends exactly on that cut - no overlap or cross-fade is needed there because the next frame
belongs to a different shot. Where no cut is available, the chunk ends at the chunk length and
the overlap cross-fade is used. Chunk length is therefore a *maximum*; chunks can be shorter.
On very damaged film, flicker may cause false cuts (harmless) or missed ones - lower the
threshold (e.g. 0.2) to detect more, raise it to detect fewer.

Chunks are now cut frame-accurately and re-encoded near-lossless (CRF 8); the final video is
re-encoded once (CRF 12) with the original audio copied from the source. Work folders created
by older versions are not compatible - delete them first.

## Downscale first (optional)

Tick **Downscale first (convert_480p)** in the window to shrink the video before it is split
and upscaled (same ffmpeg settings as `convert_480p.bat`: Lanczos scale, CAS sharpen 0.4,
25 fps, x264 CRF 10 / slow). Width x Height default to 854x480; set width to `0` to keep the
aspect ratio automatically. A drop-down offers presets: 16:9 854x480 and, for 4:3 sources,
736x552 (same pixel count as 854x480, so similar VRAM use), 640x480 (lighter) and 768x576 (heavier). The smaller copy is saved in `<name>_work/pre/`, the original audio
is used for the final video, and the step is skipped on resume. Other values (CRF, preset,
sharpening, fps) can be changed in `relayvsr_gui_config.json` (`pre_crf`, `pre_preset`,
`pre_cas`, `pre_fps`; fps `0` = keep source).

## Supported input formats

The file dialog lists mp4, mov, mkv, webm, avi, ts, m2ts, mts, mpg, mpeg, vob, m4v, wmv, flv and 3gp
(anything ffmpeg can read works; use the *All files* filter or drag & drop for others). Splitting is
verified frame-accurate for .ts/.mpg too; if a fast seek is not exact for a file, the tool
automatically falls back to a slower exact method.

## Notes

- Progress inside a chunk is an estimate based on the previous chunks' duration.

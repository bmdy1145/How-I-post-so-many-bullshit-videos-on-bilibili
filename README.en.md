[中文](README.md) | [English](README.en.md)

# How I post so many bullshit videos on Bilibili

This repository documents the workflow I actually use to record and publish videos with OBS, and includes an OBS profile you can import directly.

## What this repository is

I publish two kinds of content:

- **Single-player game footage** — record while playing, upload right after;
- **Talk / other** — talking over the screen, also uploaded right after recording.

There is no editing step and no second transcoding pass: what OBS writes is essentially what gets uploaded. That is why recording parameters matter a lot to me — they decide the picture quality, audio quality, and file size Bilibili ends up serving.

Repository layout:

```
obs/profiles/      OBS profiles (ready to import)
docs/              Notes and parameter write-ups
```

New profile variants can be added under `obs/profiles/<name>/`; scene collections or FFmpeg scripts, if they become part of the workflow, will get their own directories.

## Workflow

1. **Get OBS** — OBS Studio is free on Steam ([store page](https://store.steampowered.com/app/1905180/)) or from [obsproject.com](https://obsproject.com/). The import steps below are written for the Windows build; menu locations are the same elsewhere.
2. **Import the profile** — import the whole `obs/profiles/2k-stereo-double-bitrate/` folder as an OBS profile.
3. **Fix machine-specific values** — output paths, encoders, and audio devices are bound to my machine. Change them after import.
4. **Record** — capture with game capture or window capture; tune parameters using the reference at the end.
5. **Upload** — upload the file to Bilibili directly, no post-processing.

## Importing the OBS profile

The Profile import/export menu exists **only in OBS 31.1.0 and newer**. Steps:

1. Open **Profile → Import Profile**.
2. Choose **Import Directory** and point at `obs/profiles/2k-stereo-double-bitrate/`.
   - Select the **folder itself**, not a file inside it.
   - The folder name becomes OBS's internal directory name (`2k-stereo-double-bitrate`); the display name comes from `Name=` in `basic.ini` (`2k 立体声但是双倍码率`).
3. Switch to the imported profile from the Profile menu.
4. If a profile with the same name exists, OBS shows "The profile already exists" — rename or remove the old one first.

> OBS 31.0.x and earlier have no such menu. Copy the folder manually into `%APPDATA%\obs-studio\basic\profiles\` and restart OBS.

## What you must change after import

Every item below is bound to my machine and **must** be checked:

| Location | Value in this repo | Change to |
|---|---|---|
| `basic.ini` → `[SimpleOutput] FilePath` | `C:\Users\YOUR_NAME\Videos` | Your Simple Output recording directory |
| `basic.ini` → `[AdvOut] FFFilePath` | `C:\Users\YOUR_NAME\Videos` | Your FFmpeg output directory (ignore if unused) |
| `basic.ini` → `[AdvOut] RecFilePath` | `G:/OBSVIDEO` | Your recording directory |
| `basic.ini` → `[AdvOut] RecEncoder` | `obs_nvenc_av1_tex` | Reselect for your GPU (without AV1 hardware the encoder is unavailable and recording errors out — it does not silently fall back) |
| `basic.ini` → `[AdvOut] AudioEncoder` / `RecAudioEncoder` | `ffmpeg_aac` / `ffmpeg_pcm_f32le` | Usually fine; reselect in OBS if the codec is missing |
| `basic.ini` → `[Audio] MonitoringDevice*` | `default` / `默认` | Your monitoring device |
| `service.json` → `settings.key` | empty string | Your own stream key (**never** commit your key) |

Also worth confirming:

- `[Video] BaseCX / BaseCY` = 2560×1600 (16:10). On a 16:9 monitor, change to 2560×1440 or 1920×1080, or you'll get black bars or cropping.
- With `[Video] FPSType=1`, the actual frame rate comes from `FPSInt=120`; the UI value `FPSCommon=60` is ignored. For 60 fps, set `FPSInt=60` or reapply the rate in the OBS UI.
- `[Video] ColorSpace=2100PQ` means **HDR** output. On SDR monitors or with SDR material, switch back to `ColorSpace=709`, `ColorFormat=NV12`, `ColorRange=Partial`, otherwise colors wash out or clip.

## What this profile is and isn't for

Good for:

- GPUs with AV1 encoding support (NVIDIA RTX 40 series and newer) recording 2K at high frame rates via NVENC AV1;
- segmented recording (time-based: `RecSplitFileTime` is in **minutes**, so 120 here means one split every 2 hours) to avoid huge single files;
- high-fidelity audio — lossless PCM while recording, uploaded without transcoding.

Not good for:

- GPUs without AV1 encoding — `obs_nvenc_av1_tex` is unavailable there and recording errors out; pick another encoder manually;
- live streaming as-is — only recording is tuned here (AV1 + lossless audio); the streaming encoder is still the default x264, so build a separate profile for whatever format Bilibili Live requires;
- HDR recording on an SDR monitor or with SDR source — switch back to the 709 color space first.

## File layout

| Path | Contents |
|---|---|
| `obs/profiles/2k-stereo-double-bitrate/basic.ini` | Main config: canvas, frame rate, encoders, splitting, HDR, audio |
| `obs/profiles/2k-stereo-double-bitrate/recordEncoder.json` | Recording encoder settings (VBR, bitrate, keyframe interval, …) |
| `obs/profiles/2k-stereo-double-bitrate/streamEncoder.json` | Streaming encoder settings (empty `{}` here) |
| `obs/profiles/2k-stereo-double-bitrate/service.json` | Streaming service info (Bilibili RTMP preset) |
| `docs/` | Extra notes |

## What is not included

Only the **profile** is included — not a Scene Collection. Scene files embed monitor hardware IDs and window titles, and are tightly coupled to a specific setup, so they aren't very reusable. After importing, create your own scene and sources.

## Caveats

- These settings are tuned for my machine. Behavior may differ on yours; record a short test clip after importing.
- Before committing, make sure `service.json` contains no stream key.
- All files are plain text and can be reviewed and diffed directly on GitHub.
- This setup records 2K / HDR / high bitrate, so **output files are large** — mind your disk space.

---

## Parameter-by-parameter reference

> Following the section order of `basic.ini`. This part alone explains why the profile is set up this way.

### `[General]`

- `Name=2k 立体声但是双倍码率`: display name in OBS. Rename it from the Profile menu if you like; it doesn't affect settings.

### `[Output]` / `[Stream1]`

- `Mode=Advanced`: advanced output mode, required to control recording and streaming encoders separately.
- `FilenameFormatting=%CCYY-%MM-%DD %hh-%mm-%ss`: filenames are `date hour-min-sec` to avoid collisions.
- `Reconnect=true`, `RetryDelay=2`, `MaxRetries=25`: auto-reconnect every 2 seconds, up to 25 attempts.
- `DelayEnable=false`: no stream delay buffer.

### `[SimpleOutput]`

Mostly placeholders since `Mode=Advanced`, but OBS still reads the recording path here:

- `FilePath=C:\Users\YOUR_NAME\Videos`: Simple Output recording directory — **change it**.
- `RecFormat2=mkv`: recording container. mkv survives power loss / crashes far better than mp4; if Bilibili insists on mp4, use OBS's "Remux Recordings" or switch the container.

### `[AdvOut]`

The core section.

- `Encoder=obs_x264`: streaming encoder; unused when not streaming.
- `RecEncoder=obs_nvenc_av1_tex`: **recording uses NVENC AV1**, requiring an AV1-capable GPU (RTX 40 series and newer).
- `RecFormat2=mkv`: recording container.
- `RecFilePath=G:/OBSVIDEO`: recording output directory — **change it**.
- `RecType=Standard`: standard recording, not FFmpeg output.
- `RecRescaleRes=1920x1080` with `RecUseRescale=false`: a rescale target is set but disabled, so recording stays at canvas resolution.
- `RecTracks=1`: a single audio track in recordings — enough for direct upload.
- `RecSplitFile=true`, `RecSplitFileType=Time`, `RecSplitFileTime=120`, `RecSplitFileSize=2048`: **segmented recording**. With `RecSplitFileType=Time`, `RecSplitFileTime` is in **minutes**, so 120 means one split every 2 hours; `RecSplitFileSize=2048` (MB, i.e. 2 GB) is ignored in Time mode. Set `RecSplitFileType=Size` to split by size instead.
  This stops long sessions from producing one huge file; you'll need to merge the segments afterwards.
- `RecFileNameWithoutSpace=true`: no spaces in filenames, avoiding path issues in some tools.
- `RecRB=true`, `RecRBTime=60`, `RecRBSize=512`: replay buffer on, up to 60 seconds / 512 MB.
- `AudioEncoder=ffmpeg_aac`: streaming audio encoder.
- `RecAudioEncoder=ffmpeg_pcm_f32le`: recording uses **32-bit float lossless PCM** — the audio half of "double bitrate". Uncompressed and faithful, at the cost of larger files. OBS does pass the `TrackN Bitrate` value to the recording track encoder, but lossless PCM ignores it; the bitrate only takes effect if you switch `RecAudioEncoder` to AAC.
- `Track1Bitrate=160`: track 1 at 160 kbps, active for streaming; with `RecTracks=1` the recording carries only track 1, and the value is ignored while the codec is PCM.

### `[Video]`

- `BaseCX / BaseCY = 2560 / 1600`: canvas 2560×1600 (16:10).
- `OutputCX / OutputCY = 2560 / 1600`: output matches canvas, no scaling.
- `FPSType=1`: integer FPS mode, which reads `FPSInt=120`; `FPSCommon=60` is ignored while `FPSType=1`. Set `FPSInt=60` if you want 60 fps.
- `ScaleType=bicubic`: scaling filter, only used when scaling happens.
- `ColorFormat=P010`, `ColorSpace=2100PQ`, `ColorRange=Full`: **10-bit HDR (PQ), full range**. For SDR, use `NV12` / `709` / `Partial`.
- `SdrWhiteLevel=300`, `HdrNominalPeakLevel=1000`: HDR luminance reference — SDR white at 300 nits, peak at 1000 nits.
- `AutoRemux=false`: no automatic remux to mp4; mkv is kept.

### `[Audio]`

- `SampleRate=48000`: 48 kHz, the video standard.
- `ChannelSetup=Stereo`: stereo.
- `MonitoringDeviceId=default`, `MonitoringDeviceName=默认`: monitoring uses the system default; change for headphone monitoring.
- `MeterDecayRate=23.53`, `PeakMeterType=0`: meter decay and peak meter type — UI preference only, doesn't affect output.

### `[Panels]` / `[Hotkeys]`

- `CookieId`: panel browser cookie identifier; safe to keep.
- `OBSBasic.SaveReplayBuffer`: replay buffer save hotkey binding; currently empty.

### `recordEncoder.json`

```json
{"rate_control":"VBR","bitrate":48000,"preset":"p6","multipass":"disabled","tune":"hq","keyint_sec":2,"bf":2,"max_bitrate":80000}
```

- **VBR**: variable bitrate — raises bitrate automatically in complex scenes.
- `bitrate: 48000` / `max_bitrate: 80000`: target 48 Mbps, peak 80 Mbps. The price of 2K quality — big files.
- `preset: p6`: NVENC preset; p1 is fastest/lowest quality, p7 slowest/best quality; p6 leans toward quality.
- `multipass: disabled`: single pass, speed first.
- `tune: hq`: quality-oriented tuning.
- `keyint_sec: 2`: keyframe every 2 seconds, easier seeking.
- `bf: 2`: two B-frames, balancing compression and latency.

### `service.json`

- `service: Bilibili Live - RTMP`, `server: rtmp://live-push.bilivideo.com/live-bvc/`: Bilibili Live ingest.
- `key: ""`: empty stream key. **Never commit your own key.**
- `bwtest: false`: no bandwidth test before going live.

### `streamEncoder.json`

- Contains `{}`; streaming encoder settings use defaults.

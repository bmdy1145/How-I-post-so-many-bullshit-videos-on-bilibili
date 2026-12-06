# Supplementary notes

Notes kept separate from the main README to keep it short.

## Directory conventions

```
obs/
  profiles/
    <profile-name>/    One OBS profile (basic.ini required, the other three optional)
docs/                  Explanations, notes, troubleshooting
```

To add a profile:

1. Create an ASCII-named folder under `obs/profiles/` (e.g. `4k-hdr-av1`); the folder name becomes the internal directory name in OBS;
2. Put `basic.ini` (required) plus `service.json`, `streamEncoder.json`, `recordEncoder.json` in it;
3. Set `Name=` in `basic.ini` to the display name (non-ASCII is fine);
4. Add a row to the file table in the README;
5. Import it yourself once to confirm no paths or devices are still bound to another machine.

## Why ASCII folder names

OBS uses the folder name as the internal profile directory. Non-ASCII directory names have caused path problems on some Windows + encoder-plugin combinations (OBS 31.1.0 fixed a crash importing a profile from a Unicode path). ASCII folder name plus a localized `Name=` in `basic.ini` is the safest arrangement.

## Troubleshooting

**The profile doesn't show up after import**

- Make sure you picked the folder itself and that it contains `basic.ini`;
- If a profile with the same name exists, OBS refuses silently-ish with "The profile already exists" — rename or delete the old one.

**Recording produces 0-byte files or an encoder error**

- GPU lacks AV1 support: change `RecEncoder` to `obs_nvenc_h264_tex` or `obs_x264`;
- Output directory missing or not writable: check `RecFilePath`.

**Washed-out or clipped image**

- `ColorSpace=2100PQ` is HDR; switch back to `709` on SDR.

**Frame rate is not the 60 you expected**

- With `FPSType=1`, OBS reads `FPSInt` (120 in this profile), not the UI's `FPSCommon`.

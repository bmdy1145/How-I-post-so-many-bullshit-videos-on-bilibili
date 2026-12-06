[中文](README.md) | [English](README.en.md)

# How I post so many bullshit videos on Bilibili

这个仓库记录我用 OBS 录制并发布视频的实际流程，另外放了一份可以直接导入的 OBS 配置文件。

## 这个仓库是什么

我主要做两类内容：

- **单机游戏实况**——玩着录，录完直接传；
- **杂谈 / 其他**——对着屏幕讲，同样录完直接传。

没有剪辑环节，也没有二次转码：OBS 录出来的文件基本就是最终上传的文件。所以我把「录制参数」看得很重，它们决定了上传到 B 站之后的画质、音质和文件大小。

仓库结构：

```
obs/profiles/      OBS 配置文件（可直接导入）
docs/              补充说明与参数笔记
```

以后如果有新的配置方案，会按 `obs/profiles/<方案名>/` 继续往下加；场景（Scene）、FFmpeg 脚本之类的如果以后用得上，也会在对应目录里扩展。

## 工作流程

1. **准备**：OBS Studio 可在 Steam 免费下载（[商店页面](https://store.steampowered.com/app/1905180/)），也可以去官网 [obsproject.com](https://obsproject.com/) 下载。本仓库的导入说明基于 Windows 版，其他平台操作位置相同。
2. **导入配置**：把 `obs/profiles/2k-stereo-double-bitrate/` 整个文件夹导入为 OBS 的配置文件。
3. **按需改路径与设备**：配置里的录制目录、编码器、音频设备绑定在本机，导入后要改成你自己的。
4. **录制**：用游戏采集或窗口采集录素材，参数按文末的逐项解读调整。
5. **上传**：录完直接把文件传 B 站，不做后期。

## 导入 OBS 配置

OBS **31.1.0 及以后**的版本，「配置文件」菜单里才有导入 / 导出功能。步骤：

1. 打开菜单 **配置文件（Profile） → 导入配置文件（Import Profile）**。
2. 选择 **导入文件夹**，指向仓库里的 `obs/profiles/2k-stereo-double-bitrate/`。
   - 注意选的是**文件夹本身**，不是里面的某个文件。
   - 导入后 OBS 内的目录名取自文件夹名（`2k-stereo-double-bitrate`），显示名取自 `basic.ini` 里的 `Name=`（`2k 立体声但是双倍码率`）。
3. 导入成功后，在配置文件菜单里切换到它。
4. 如果已经有同名配置，OBS 会提示「The profile already exists」，请先改名或删掉旧配置。

> OBS 31.0.x 及更早版本没有这个菜单，只能手动复制：把整个文件夹放到 `%APPDATA%\obs-studio\basic\profiles\` 下，重启 OBS。

## 导入后必须自己改的地方

以下每一项都绑定了本机环境，**必须**确认：

| 位置 | 配置里的值 | 你需要改成 |
|---|---|---|
| `basic.ini` → `[SimpleOutput] FilePath` | `C:\Users\YOUR_NAME\Videos` | 你的「简单输出」录制目录 |
| `basic.ini` → `[AdvOut] FFFilePath` | `C:\Users\YOUR_NAME\Videos` | 你的 FFmpeg 输出目录（不用 FFmpeg 输出可忽略） |
| `basic.ini` → `[AdvOut] RecFilePath` | `G:/OBSVIDEO` | 你的正式录制目录 |
| `basic.ini` → `[AdvOut] RecEncoder` | `obs_nvenc_av1_tex` | 按你的显卡重选（没有 AV1 硬件时该编码器不可用，录制会直接报错，不会自动降级） |
| `basic.ini` → `[AdvOut] AudioEncoder` / `RecAudioEncoder` | `ffmpeg_aac` / `ffmpeg_pcm_f32le` | 一般无需改；缺对应编码器时在 OBS 里重选 |
| `basic.ini` → `[Audio] MonitoringDevice*` | `default` / `默认` | 你的监听设备 |
| `service.json` → `settings.key` | 空字符串 | 你自己的推流密钥（**不要**把自己的 key 提交上来） |

建议一并确认的项目：

- `[Video] BaseCX / BaseCY` = 2560×1600（16:10）。显示器是 16:9 就改成 2560×1440 或 1920×1080，否则会有黑边或被裁切。
- `[Video] FPSType=1` 时实际帧率取 `FPSInt=120`，界面上的 `FPSCommon=60` 此时不生效。想要 60fps 请把 `FPSInt` 改成 60，或直接在 OBS 界面里重设。
- `[Video] ColorSpace=2100PQ` 是 **HDR** 输出。非 HDR 显示器 / 非 HDR 素材请改回 `ColorSpace=709`、`ColorFormat=NV12`、`ColorRange=Partial`，否则颜色会发灰或过曝。

## 这份配置适合什么、不适合什么

适合：

- 显卡支持 AV1 编码（NVIDIA RTX 40 系及更新），想用 NVENC AV1 录 2K 高帧率；
- 需要分段录制（按时间切，`RecSplitFileTime` 的单位是**分钟**，本配置 120 即每 2 小时切一段），避免单个文件过大；
- 音频要求高保真，录制用无损 PCM，后期不转码直接上传。

不适合：

- 没有 AV1 编码硬件——`obs_nvenc_av1_tex` 在这类机器上不可用，录制会报错，需要手动换编码器；
- 想拿它直接直播——这份配置只调好了录制（AV1 + 无损音频），推流编码器仍是默认的 x264，直播请按 B 站官方要求的编码格式另建配置；
- 想录 HDR 但显示器 / 素材是 SDR——必须先改回 709 颜色空间。

## 文件说明

| 路径 | 内容 |
|---|---|
| `obs/profiles/2k-stereo-double-bitrate/basic.ini` | 主配置：画布、帧率、编码器、分段、HDR、音频 |
| `obs/profiles/2k-stereo-double-bitrate/recordEncoder.json` | 录制编码器参数（VBR、码率、关键帧间隔等） |
| `obs/profiles/2k-stereo-double-bitrate/streamEncoder.json` | 推流编码器参数（本配置为空 `{}`） |
| `obs/profiles/2k-stereo-double-bitrate/service.json` | 推流服务信息（B 站 RTMP 预设） |
| `docs/` | 补充笔记 |

## 这份配置没有包含什么

只上传了**配置文件（Profile）**，没有上传场景（Scene Collection）。场景文件包含显示器硬件 ID、窗口标题等本机信息，且与具体软件强绑定，复用意义不大。导入后你需要自己新建场景、添加采集源。

## 注意事项

- 配置是照着我的机器调的，换机器后表现可能不同，导入后请先录一小段试看。
- 提交前检查 `service.json` 里没有填入你自己的推流密钥。
- 仓库内文件均为纯文本，可以直接在 GitHub 网页查看和对比。
- 本配置按 2K / HDR / 高码率录制，**文件体积很大**，注意磁盘空间。

---

## 参数逐项解读

> 按 `basic.ini` 的段落顺序，解释每个值得注意的项。只读这一段也能明白为什么这么配。

### `[General]`

- `Name=2k 立体声但是双倍码率`：OBS 里显示的配置名。想改名在 OBS 配置文件菜单里重命名即可，不影响参数。

### `[Output]` / `[Stream1]`

- `Mode=Advanced`：高级输出模式，才能分别控制录制与推流的编码器。
- `FilenameFormatting=%CCYY-%MM-%DD %hh-%mm-%ss`：文件名用「日期 时-分-秒」，避免重名。
- `Reconnect=true`、`RetryDelay=2`、`MaxRetries=25`：推流断线自动重连，每 2 秒一次，最多 25 次。
- `DelayEnable=false`：关闭推流延迟缓冲。

### `[SimpleOutput]`

本段大部分是占位（因为 `Mode=Advanced`），但 OBS 仍会读取其中的录制目录：

- `FilePath=C:\Users\YOUR_NAME\Videos`：简单模式录制目录，**改成你自己的**。
- `RecFormat2=mkv`：录制容器。mkv 在断电 / 崩溃时不会导致整个文件不可读；若 B 站上传要求 mp4，可用 OBS 的「重新封装录像」转换，或在设置里改成 mp4。

### `[AdvOut]`

核心段。

- `Encoder=obs_x264`：推流编码器。不直播时用不到。
- `RecEncoder=obs_nvenc_av1_tex`：**录制用 NVENC AV1**，需要支持 AV1 编码的显卡（RTX 40 系及更新）。
- `RecFormat2=mkv`：录制容器。
- `RecFilePath=G:/OBSVIDEO`：录制输出目录，**改成你自己的**。
- `RecType=Standard`：标准录制，不是 FFmpeg 输出。
- `RecRescaleRes=1920x1080` + `RecUseRescale=false`：填写了缩放目标但未启用，实际按画布原分辨率录制。
- `RecTracks=1`：录制只带 1 条音轨。直接上传用单轨足够。
- `RecSplitFile=true`、`RecSplitFileType=Time`、`RecSplitFileTime=120`、`RecSplitFileSize=2048`：**分段录制**。`RecSplitFileType=Time` 表示按时间切，`RecSplitFileTime` 的单位是**分钟**，所以这里是每 120 分钟（2 小时）切一段；`RecSplitFileSize=2048`（MB，即 2GB）在 Time 模式下不生效。要改成按体积切，把 `RecSplitFileType` 设为 `Size`。
  好处是长时间录制不会出现超大单文件，代价是录完需要合并。
- `RecFileNameWithoutSpace=true`：文件名不含空格，避免部分工具处理路径出错。
- `RecRB=true`、`RecRBTime=60`、`RecRBSize=512`：开启回放缓存，最多保留 60 秒 / 512 MB。
- `AudioEncoder=ffmpeg_aac`：推流音频编码器。
- `RecAudioEncoder=ffmpeg_pcm_f32le`：**录制用 32 位浮点无损 PCM**。这是「双倍码率」中的音频部分——不压缩、保真，代价是文件更大。OBS 会把 `TrackN Bitrate` 传给录制音轨编码器，但 PCM 是无损编码，会忽略码率参数；把 `RecAudioEncoder` 换成 AAC 后，这个码率才会真正生效。
- `Track1Bitrate=160`：音轨 1 的码率 160 kbps，推流生效；录制中因 `RecTracks=1` 只带音轨 1，用 PCM 时该值被忽略。

### `[Video]`

- `BaseCX / BaseCY = 2560 / 1600`：画布 2560×1600（16:10）。
- `OutputCX / OutputCY = 2560 / 1600`：输出与画布一致，不缩放。
- `FPSType=1`：帧率用「整数」模式，实际读取 `FPSInt=120`；`FPSCommon=60` 在 `FPSType=1` 时不生效。想要 60fps 就把 `FPSInt` 改成 60。
- `ScaleType=bicubic`：缩放算法，仅在发生缩放时生效。
- `ColorFormat=P010`、`ColorSpace=2100PQ`、`ColorRange=Full`：**10-bit HDR（PQ）全范围**。SDR 环境请改为 `NV12` / `709` / `Partial`。
- `SdrWhiteLevel=300`、`HdrNominalPeakLevel=1000`：HDR 亮度基准，SDR 白点 300 nits，峰值 1000 nits。
- `AutoRemux=false`：录完不自动转 mp4，保留 mkv。

### `[Audio]`

- `SampleRate=48000`：48 kHz，视频标准采样率。
- `ChannelSetup=Stereo`：立体声。
- `MonitoringDeviceId=default`、`MonitoringDeviceName=默认`：监听用系统默认设备，需要耳机监听时改掉。
- `MeterDecayRate=23.53`、`PeakMeterType=0`：音量表衰减与峰值表类型，属界面偏好，不影响成片。

### `[Panels]` / `[Hotkeys]`

- `CookieId`：面板浏览器 Cookie 标识，可保留。
- `OBSBasic.SaveReplayBuffer`：保存回放缓存的快捷键绑定，当前为空。

### `recordEncoder.json`

```json
{"rate_control":"VBR","bitrate":48000,"preset":"p6","multipass":"disabled","tune":"hq","keyint_sec":2,"bf":2,"max_bitrate":80000}
```

- **VBR**：可变码率，画面复杂时自动提高码率。
- `bitrate: 48000` / `max_bitrate: 80000`：目标码率 48 Mbps，峰值 80 Mbps。这是 2K 高画质的代价——文件很大。
- `preset: p6`：NVENC 预设，p1 最快、画质最低，p7 最慢、画质最好；p6 偏画质。
- `multipass: disabled`：单遍编码，速度优先。
- `tune: hq`：质量优先调优。
- `keyint_sec: 2`：关键帧间隔 2 秒，便于拖动定位。
- `bf: 2`：B 帧数量 2，在压缩率与延迟之间折中。

### `service.json`

- `service: Bilibili Live - RTMP`、`server: rtmp://live-push.bilivideo.com/live-bvc/`：B 站直播推流地址。
- `key: ""`：推流密钥为空。**填自己的 key 后不要提交到仓库。**
- `bwtest: false`：启动推流前不做带宽测试。

### `streamEncoder.json`

- 内容为 `{}`，推流编码器参数全部走默认。

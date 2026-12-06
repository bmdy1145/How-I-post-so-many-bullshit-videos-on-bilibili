# 补充说明

这里放仓库的补充笔记，与 README 正文分开维护，避免 README 过长。

## 目录约定

```
obs/
  profiles/
    <配置方案名>/      一份 OBS 配置文件（basic.ini 必需，其余三个可选）
docs/                  说明、笔记、排错记录
```

新增一份配置的步骤：

1. 在 `obs/profiles/` 下建一个用 ASCII 命名的文件夹（如 `4k-hdr-av1`），文件夹名会成为 OBS 里的目录名；
2. 放入 `basic.ini`（必需）以及 `service.json`、`streamEncoder.json`、`recordEncoder.json`；
3. 把 `basic.ini` 里的 `Name=` 设成想显示的名字（可以是非 ASCII）；
4. 在 README 的文件说明表里补一行；
5. 导入前先在本机试一次，确认没有绑定路径或设备。

## 为什么文件夹用 ASCII 名

OBS 导入时会用文件夹名当内部目录名，非 ASCII 目录名在部分 Windows 版本 + 某些编码器插件组合下出现过路径问题（OBS 31.1.0 修过一例「Unicode 路径导入崩溃」）。用 ASCII 文件夹名、把中文放在 `basic.ini` 的 `Name=` 里最稳。

## 常见问题

**导入后没有出现在配置文件列表里**

- 检查选的是不是文件夹本身，且文件夹里有 `basic.ini`；
- 同名配置已存在时 OBS 会直接拒绝，先改名或删旧配置。

**录制文件是 0 字节或报编码器不可用**

- 显卡不支持 AV1：把 `RecEncoder` 改成 `obs_nvenc_h264_tex` 或 `obs_x264`；
- 输出目录不存在或没权限：检查 `RecFilePath`。

**画面发灰或过曝**

- `ColorSpace=2100PQ` 是 HDR，SDR 环境要改回 `709`。

**帧率不是以为的 60**

- `FPSType=1` 时 OBS 读 `FPSInt`（本配置是 120），不是界面上的 `FPSCommon`。

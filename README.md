# Yui Live

**晚一分钟，听懂直播。**

Yui Live 是一款 Windows 日语直播字幕工具。它把画面和声音延迟 60 秒播放，利用这段时间收集更完整的对白，由 Whisper large-v2 听写，再通过本地模型或 API 翻译成中文。观看时，画面、声音和双语字幕在同一个窗口播放。

## 下载

[下载 Yui Live 1.1 轻量版 · Windows x64 · ZIP（1.44 GiB）](https://github.com/caesium250-jx/yuilivetrans/releases/download/v1.1/Yui.Live.zip)   
[查看最新版本和更新说明](https://github.com/caesium250-jx/yuilivetrans/releases/latest)

请下载 **Yui.Live.zip**，首次使用需要下载或导入模型。GitHub 自动生成的 Source code 压缩包只含仓库文件。

## 第一次使用

1. 把整个 ZIP 解压到可写的本地文件夹，双击 `Yui Live.exe`。建议使用 NTFS 或 exFAT 分区，并在解压前预留至少 12 GB 可用空间。
2. 从控制台顶部打开 **模型管理**，按需下载或导入模型。下载支持断点续传和校验，也可手动切换到镜像。
3. 在 **视频来源** 选择 **链接拉流**，粘贴公开的 YouTube 或哔哩哔哩直播间或视频链接。保持 60 秒延迟，点击 **启动采集**。
4. 采集成功后会自动进入 **延迟播放**。倒计时结束后即可观看。双击画面切换全屏，Esc 返回，M 切换静音。

如果网页链接无法解析，且视频允许共享，可以选择 **浏览器标签页**。启动采集后选中播放视频的标签页，勾选 **同时分享标签页音频**，观看期间保持采集页打开。

## 需要哪些模型

| 使用方式 | 首次下载 | 大小 |
| --- | --- | ---: |
| 日语听写与本地中文翻译 | Whisper large-v2 和 Sakura 7B | 约 8.40 GB |
| 仅显示原文或使用在线翻译 | Whisper large-v2 | 约 3.09 GB |
| 仅延迟播放 | 关闭「听写与翻译」 | 无需下载 |

已有完整版时，在 **模型管理 → 本机导入** 选择完整版所在文件夹或其中的 `models` 文件夹。模型将复制到轻量版目录，原文件保留。

## 运行说明

- 使用 64 位 Windows。按进程采集窗口声音需要 Windows 内部版本 20348 或更高。使用浏览器采集时，请选择支持标签页音频共享的浏览器。
- 识别强度建议先选「自动」。本地模式无需 API Key，初次下载完成后听写与翻译可离线运行。使用在线翻译时，字幕文本和相关上下文会发送给所选服务。
- 仅采集已获授权且允许共享的内容。使用窗口采集时，请勿最小化被采集的应用窗口。

## 模型与致谢

- [Whisper large-v2（Systran）](https://huggingface.co/Systran/faster-whisper-large-v2) · [faster-whisper](https://github.com/SYSTRAN/faster-whisper)
- [Sakura-GalTransl-7B-v3（SakuraLLM / GalTransl）](https://huggingface.co/SakuraLLM/Sakura-GalTransl-7B-v3.7) · Q5_K_S · [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) · 限非商业使用
- 随附组件及字体的来源和许可说明见程序目录下的 `_internal/notices`。

[作者 · 憨憨使徒](https://space.bilibili.com/12606474)

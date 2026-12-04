---
layout: default
title: "Nor Canvas 上线 Seed Audio 1.5 与 MiniMax H3 Lite模型"
description: "Nor Canvas 工作台今天新加了两个模型：字节跳动 Seed Audio 1.5，以及 MiniMax H3 Lite（海螺 H3 Lite）。前者用来做对白、环境声、配乐、配音和分轨；后者是 H3 系列的轻量视频档，适合先出短草稿。两者都已经可以直接在工作台里选，积分估价走现网报价接口，页面上会写「实际以生成为准」。"
---

# Nor Canvas 上线 Seed Audio 1.5 与 MiniMax H3 Lite模型

[Nor Canvas](https://norcanvas.com) 工作台今天新加了两个模型：字节跳动 Seed Audio 1.5，以及 MiniMax H3 Lite（海螺 H3 Lite）。前者用来做对白、环境声、配乐、配音和分轨；后者是 H3 系列的轻量视频档，适合先出短草稿。两者都已经可以直接在工作台里选，积分估价走现网报价接口，页面上会写「实际以生成为准」。

如果你已经打开过工作台，刷新一次页面（必要时强制刷新）后再看模型列表，当前工作台版本是 `20261204a`。型号说明也写在了[支持的模型](https://norcanvas.com/zh/blog/supported-models)里。

## Seed Audio 1.5：一段提示词里写下对白、音效和音乐

Seed Audio 1.5 在工作台里是四个流程，不要和旗舰视频模型混在一起选：

- 文生音频（`seed-audio-1.5-text-to-audio`）：用文字生成对白、环境声和乐器伴奏，最长 6 分钟。
- 视频配乐（`seed-audio-1.5-video-to-audio`）：给已有视频配上对白和声音，输出时长与视频一致。
- 视频配音（`seed-audio-1.5-video-dubbing`）：给视频里清晰的中文或英文语音配到目标语言，需要填写目标语言，例如 `zh`、`en`、`ja`。
- 音频分离（`seed-audio-1.5-audio-separation`）：把已有音频拆成独立音轨。

![画布音频工具里检索 seed 后出现的四个 Seed Audio 1.5 流程：audio-separation、text-to-audio、video-dubbing 和 video-to-audio。](https://upload.maynor1024.live/file/1796350876441_02-canvas-seed-audio-modes.png)

*画布里点工具栏「音频」后，检索 `seed` 可以看到 Seed Audio 1.5 的四个流程。文生音频也可以在「音频创作」里选；视频配乐、配音和分轨请到画布里操作。*

### 文生音频怎么用

打开工作台的「音频创作」，选中 `seed-audio-1.5-text-to-audio`，在「生成参数」里填「时长（秒）」。计费按输出时长，最长 360 秒。不填有效时长时，工作台会提示无法估价，这是正常的。

提示词里要把要说的话放在引号中，并写清是谁在说、语气和节奏，同时写上音效和音乐。例如：

> Woman (warm): "Come in, it is raining outside." Soft rain on a windowsill, a brief distant piano cue.

2026 年 12 月 4 日在现网工作台核对过：文生音频 10 秒，预计扣除 24 积分。

![音频创作页里 Seed Audio 1.5 文生音频的生成参数局部，时长 10 秒时底部显示「预计扣除 24 积分，实际以生成为准」。](https://upload.maynor1024.live/file/1796350876924_01-t2a-quote-24.png)

*文生音频在「音频创作」里选好型号并填写时长后，页面底部会给出估价。2026 年 12 月 4 日现网核对：10 秒预计扣除 24 积分，实际以生成为准。*

### 一次实际生成：时长设为 6 秒

同一天在现网「音频创作」里，对 Seed Audio 1.5 文生音频把「时长（秒）」设为 6 秒，页面估价是「预计扣除 15 积分，实际以生成为准」。这次实际点了一次生成。使用的提示词是：

> Soft ambient piano and a light rain bed. A warm voice says "Hello from Nor Canvas."

![Seed Audio 1.5 文生音频生成参数里的时长字段，已填写为 6 秒。](https://upload.maynor1024.live/file/1796351350212_02d-duration-6s-field.png)

*生成参数里的「时长（秒）」设为 6。计费按输出时长，这里是按 6 秒估价。*

![生成参数底部显示「预计扣除 15 积分，实际以生成为准」。](https://upload.maynor1024.live/file/1796351346373_02c-quote-15-credits.png)

*2026 年 12 月 4 日现网估价：6 秒文生音频预计扣除 15 积分，实际以生成为准。*

生成成功，积分从 20 扣到 5，与这次 15 积分的 6 秒估价一致。完成卡片上写着「59 KB · MP3 · Alloy」，也可以下载。

![生成完成后的音频播放器，尚未播放，显示「播放音频」和「59 KB · MP3 · Alloy」。](https://upload.maynor1024.live/file/1796351354879_05c-completed-player-idle.png)

*生成完成后出现音频播放器和下载入口。作业信息里是 `seed-audio-1.5-text-to-audio`，文件标注为 59 KB、MP3。*

需要说明的是：时长设定是 6 秒，也按 6 秒扣除了 15 积分，但下载到的成品并不是完整的 6 秒成片。工作台播放器结束时显示 0:02 / 0:02；用 ffprobe 核对这份下载文件，时长约为 2.43 秒（精确读数为 2.429388 秒），大小 60486 字节，格式是 MP3。设定时长和成品时长不符的问题正在修，这里只记录这次实操结果，先不要把它当成已经定下来的产品特性。

![播放结束时，工作台播放器显示 0:02 / 0:02。](https://upload.maynor1024.live/file/1796351352110_08-player-ended-0m02-of-0m02.png)

*播放结束时，界面显示 0:02 / 0:02，和下载文件约 2.43 秒的时长一致，短于设定并计费的 6 秒。*

![工作台播放器从待播放，到播放中 0:01 / 0:02，再到结束时 0:02 / 0:02 的过程。](https://upload.maynor1024.live/file/1796351351747_09-player-playing-sequence.gif)

*播放过程：从「播放音频」，到进行中的 0:01 / 0:02，再到结束时的 0:02 / 0:02。*

![下载音频的波形示意，标注 decoded duration 2.43s（UI 0:02），billed as 6s。](https://upload.maynor1024.live/file/1796351355752_09b-audio-waveform.gif)

*下载文件的波形。图上标注的是这次核对到的解码时长约 2.43 秒（播放器为 0:02），计费按 6 秒；这是本次实操记录，不是已经定论的产品特性。*

这次生成的音频可以直接试听或下载（约 2.43 秒，59 KB，MP3）：

<audio controls src="https://upload.maynor1024.live/file/1796351357634_06-generated-audio.mp3"></audio>

[下载这次生成的 MP3](https://upload.maynor1024.live/file/1796351357634_06-generated-audio.mp3)

![生成后积分余额显示为 5 积分。](https://upload.maynor1024.live/file/1796351355146_05b-credit-chip-after.png)

*生成后余额为 5 积分，与生成前 20 积分、按 6 秒扣除 15 积分相符。*

创作页当前的附件入口仍是「添加参考图」，只适合给文生音频加场景参考图。视频配乐、配音和分轨请到画布里操作：新建或打开画布，点工具栏「音频」，可以用「上传音频」或「从画布选择参考节点」。视频配乐和配音请填写视频时长（有效范围 4–360 秒），分轨是 2–360 秒。

同一天在画布里核对过的估价：

- 视频配乐 10 秒：预计扣除 141 积分
- 视频配音 10 秒（目标语言 `en`）：预计扣除 94 积分

![画布里 Seed Audio 1.5 视频配音的生成参数局部，目标语言为 en，底部显示「预计扣除 94 积分，实际以生成为准」。](https://upload.maynor1024.live/file/1796350872567_03-dubbing-quote-94.png)

*视频配音需要填写目标语言。2026 年 12 月 4 日在画布里核对：目标语言 `en`、10 秒，预计扣除 94 积分，实际以生成为准。*

分轨需要先提供有效时长（或上传音频）后才会出估价。

## MiniMax H3 Lite：先用 480P 出草稿，再按需开到 768P

MiniMax H3 Lite 和旗舰 MiniMax-H3 不是同一个型号。在「视频创作」里搜 `H3`，列表里能同时看到 `MiniMax-H3` 和 `MiniMax-H3-Lite`。Lite 只支持 4 到 15 秒，分辨率是 480P 或 768P；工作台里选 720p 时，会按 768P 计价。文生、首帧（可加尾帧），以及参考图、参考视频、参考音频都可以用。

![视频创作页检索 H3 后的型号列表，其中同时出现 MiniMax-H3 和 MiniMax-H3-Lite。](https://upload.maynor1024.live/file/1796350874367_04-h3-vs-h3-lite-picker.png)

*在「视频创作」里搜 `H3`，可以同时看到旗舰 `MiniMax-H3` 和轻量档 `MiniMax-H3-Lite`，两者不是同一个型号。*

用一段简单提示词即可试拍，例如：

> A quiet rainy street at dusk, camera slowly pushing in toward a warmly lit doorway.

2026 年 12 月 4 日在现网工作台核对过（16:9、10 秒）：

- MiniMax H3 Lite、480P：预计扣除 261 积分
- MiniMax H3 Lite、720p（按 768P 计）：预计扣除 417 积分
- 旗舰 MiniMax-H3、720p：预计扣除 780 积分

![MiniMax H3 Lite 生成参数局部，清晰度 480p、比例 16:9、时长 10 秒，底部显示「预计扣除 261 积分，实际以生成为准」。](https://upload.maynor1024.live/file/1796350875579_05-h3-lite-480p-quote-261.png)

*H3 Lite 选 480P、16:9、10 秒时，2026 年 12 月 4 日现网估价为预计扣除 261 积分，实际以生成为准。*

![MiniMax H3 Lite 生成参数局部，清晰度 720p、尺寸 1280×720、比例 16:9、时长 10 秒，底部显示「预计扣除 417 积分，实际以生成为准」。](https://upload.maynor1024.live/file/1796350878724_06-h3-lite-720p-quote-417.png)

*H3 Lite 在工作台里选 720p 时按 768P 计价。同一天核对：16:9、10 秒，预计扣除 417 积分，实际以生成为准。*

如果选了 1080P，或把时长拖到 16 秒及以上，工作台会提示暂时无法估价。Lite 本来就不支持这些规格，这时请改回 480P / 720p，并把时长控制在 4–15 秒。需要 2K 或更长镜头时，应改用旗舰 MiniMax-H3，不要把两个型号的参数套在一起。

## 使用时注意这几件事

1. 页面底部的「预计扣除 N 积分，实际以生成为准」以提交时的报价为准，生成失败通常不会扣上游费用，但仍以账单和资产页为准。
2. 已经打开过旧版工作台的话，先强制刷新，确认地址里带有 `v=20261204a`，再找新模型。
3. 更完整的名称和限制见：[支持的模型](https://norcanvas.com/zh/blog/supported-models)。直接打开工作台：[norcanvas.com](https://norcanvas.com)。

（文中 10 秒积分数字均来自 2026 年 12 月 4 日 norcanvas.com 工作台现网估价；另有一次 Seed Audio 1.5 文生音频按 6 秒估价 15 积分并实际生成。后续如有调整，以当时页面显示为准。）

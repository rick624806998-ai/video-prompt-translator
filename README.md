# 视频提示词跨模型转换

`video-prompt-translator` 是一个 Codex 技能。它把已有视频提示词、脚本或分镜转换成目标模型的写法，保留原稿的台词、镜头节奏、反转及参考素材用途。

支持 MiniMax H3、Seedance、Kling、MAGI-2、Muse Video、Wan 3.0、Grok Imagine 和 Vidu。Muse Video 和 Grok 1.6 默认读取本地规则。当前公开资料尚未核实这两个目标的专用提示词语法，技能会提供离线通用模板并标明所用规则。

## 安装

将仓库里的 `video-prompt-translator` 文件夹复制到本地的 `~/.codex/skills/`。也可在 Codex 中使用 `$skill-installer`，并提供此仓库的 URL 和目录 `video-prompt-translator`。

## 使用

> $video-prompt-translator 把这份 30 秒竖屏脚本转换成 MAGI-2、Seedance 2.5 和 MiniMax H3 版，保留原台词和无字幕要求。

技能会输出各模型的生成设置与可复制提示词。需要分多段生成时，也会给出各段时长和拼接位置。

[技能入口](video-prompt-translator/SKILL.md)

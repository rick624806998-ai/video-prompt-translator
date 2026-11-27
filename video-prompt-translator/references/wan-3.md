# Wan 3.0 万相

默认阿里云百炼 `wan3.0-video`。官方 API 无参考视频时，输出 2–30 整秒。有参考视频时，输入视频总时长加输出时长不超过 30 秒。也要核对模式、模型分支和分辨率的具体限制。

- 按 `input.media` 传入素材，跟随该入口文档用「图1」「视频1」「音频1」按素材类型指代。写清每项的参考职责及作用镜头。首帧/尾帧以实际媒体类型绑定。
- 长稿可用 `镜头1 [0–3秒]` 或 `0–3秒` 分段，描述景别、主体动作、声音和是否切镜。单镜头时可写「生成单镜头」，随后按时间列连续动作。讲解、音效、环境声和配乐按源稿分别写清，口播原文用引号。
- 要求具体时长时在入口设确定值，避免智能时长。用户要求精确控制原话和切点且入口可关 `prompt_extend` 时，可关闭自动改写；文档或网页参考的接口要求其为 `true`。台词只入音轨时保留 `audio: true`，提示词明确画面无字幕。

- [Wan 3.0 官方 Prompt 指南](https://help.aliyun.com/zh/model-studio/wan3-video-generation-prompt-guide)
- [Wan 3.0 官方调用指南](https://help.aliyun.com/zh/model-studio/wan3-video-generation-guide)
- [Wan 3.0 官方 API 参数](https://help.aliyun.com/zh/model-studio/wan3-video-generation-api-reference)

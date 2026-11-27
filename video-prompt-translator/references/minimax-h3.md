# MiniMax H3

默认采用旗舰 MiniMax-H3。MiniMax 官方 V2 API 为 4–15 秒，可设 `generate_audio`。首尾帧和普通多模态参考是两种输入组合，V2 API 要二选一。单独指定 H3 的其他变体时按变体核对时长和可用参数。

## 提示词

简短网页稿或普通 V2 API 可用自然语言。复杂多镜头以及本地 Base、Ref2VA 按 MiniMax 官方结构化指南写。结构段落用英文，原台词、歌词和画面文字保留原语言。

- Base 的文生稿用 `integrated_multimodal_description`、`overall_soundscape`、`non_diegetic_music`。首帧或首尾帧模式按 Base 指南在三段之前补一行帧对齐声明。
- 全参考稿使用 `subject_definitions`、`summary`、`retention_analysis`、`detailed_description`、`overall_soundscape`、`non_diegetic_music`。先定义编号和来源，再说明用途、保留范围和镜头。可用 `<Subject 1>` 定义来自 `<Picture 1>` 的人物、场景或物件。只有当图片本身是构图、分镜或帧锚点时才给它独立定义。音频和视频分别编号，如 `<Audio 1>`、`<Video 1>`。若界面或封装文档为素材分配了其他标签，遵循对应入口。
- 首镜写 `[Shot 1]`，开头不加时间码。之后用递增切点，如 `[Shot 2] At 00:03.500,`，同一镜内的停顿留在本镜。
- 说话人全片沿用 `(S1)` 等编号，台词用于 `<d>[Chinese] 活动只要一百二十八！</d>` 这样的块。画外音用 `says in an off-screen voiceover`，出现在画面中的对应角色嘴唇闭合。台词只在对应镜头出现；按原稿决定是否需要跨剪辑话音。用户指定无配乐时，`non_diegetic_music: N/A`。

- [官方 V2 API](https://platform.minimax.io/docs/api-reference/video-generation-v2-create)
- [MiniMax Base 提示词指南](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_base_en.md)
- [MiniMax 全参考提示词指南](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_ref_en.md)

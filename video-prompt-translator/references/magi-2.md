# MAGI-2

默认使用 Sand AI 正式版 MAGI-2，网页用 Higgsfield。单条 4–30 秒，支持 9:16 和原生音画，共用一个提示词。Preview、Sand API 和第三方入口各自核对参数。

- 多张图只提供外观、环境或摆台时，选 References。在 Higgsfield 用输入框的 @ 选择对应素材，正文按标签写 `Image 1`、`Image 2`、`Video 1`、`Audio 1`。逐项定义作用，编号和实际顺序一致；Sand API 另外按接口有序传入媒体。
- 先写全片固定的人物、场景、参考职责、色光和镜头质感，再按 `0–3s`、`3–7s` 等区间写景别、主要动作和切点。固定镜头里发生语气变化时，用同一秒段内的停顿描述。
- 对白原句放双引号，逐镜明确说话人和出镜同步或画外。声音最后补全环境声、同步音效和配乐要求。比如 `同一男声画外说："活动只要一百二十八！"`。若用户只要口播和现场声，开启 Sound，并写明无配乐及画面无字幕。
- 首尾帧仅用于本身就是指定帧的图片。编辑和延展按入口单独选模式。参考视频的总长限制与成片时长分别核对。

- [Sand AI MAGI-2 模型发布说明](https://sand.ai/blog/magi-2)
- [Higgsfield MAGI-2 提示词指南](https://higgsfield.ai/blog/magi-2-prompt-guide-10-prompts-and-settings-that-work)
- [Sand AI API 示例](https://platform.sand.ai/docs/create-generation/)

# Vidu

默认用 Vidu Q3。Q4 Preview 只在用户选择或用到其专有能力时使用。Q3 子型号和文生、图生、参考生接口的时长选项可能不同；例如常见 Q3 参考生为 3–16 秒，Q4 Preview 官方参考生为 3–16 秒。需要具体参数时以所选接口为准。

- 提示词按主体、场景、可见动作、镜头、声音写。多镜头注明秒段和切点，需停留时说明持镜到何时。讲解用引号，明确说话人、画外音及是否显示字幕。需要原生声音时选支持音画同出的模式，并在有 `audio` 字段的入口设为 `true`。
- API 的普通参考图片列表和命名主体两种入口分别处理。普通参考上传 `images` 后引用该入口提供的标签，若入口文档对标签有歧义，用素材顺序与图中内容写清职责。已建的命名主体在文档允许时用 `[@主体名]`，括号内名称必须对应实际传入的主体。Q4 Preview 的官方 API 参考生暂不支持命名主体调用，采用图片数组。Q4 Preview 的图生输入是一张首帧图。
- `sounds` 是部分接口的音频参考，不等同于播放原有整条音轨。需要口播还原到具体音轨时，分别说明需生成的片内音频和后期混音安排。使用 Q2 或更旧版本时按入口核验是否支持目标音频能力。

- [Vidu 官方型号表](https://platform.vidu.com/docs/model-map)
- [Vidu Q3 参考生视频 API](https://platform.vidu.com/docs/api-reference/video-models/vidu-q3/reference-to-video)
- [Vidu Q4 Preview 参考生视频 API](https://platform.vidu.com/docs/api-reference/video-models/vidu-q4-preview/reference-to-video)
- [Vidu Q4 Preview 图生视频 API](https://platform.vidu.com/docs/api-reference/video-models/vidu-q4-preview/image-to-video)

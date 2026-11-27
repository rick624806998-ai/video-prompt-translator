# Seedance

型号未指定时用 Seedance 2.5 火山方舟写法。2.5 单条 4–30 秒，2.0 单条最长 15 秒；Flash、不同入口或不同任务类型以当前配置为准。引用前先确定使用全模态参考还是首帧/首尾帧。

- 按目标界面或 API 文档绑定 `@图片1`、`@视频1`、`@音频1`，编号各自对应实际上传顺序。逐项说明素材给外观、场景、动作、构图、节奏或音色中的哪一项。API 中给媒体正确的 role。
- 使用统一的全局设定，再用秒段或「镜头 N」写景别、运镜、动作、对白与声音。用户给了明确切点时保留时间码，口播说完留镜的时间写进去。
- 火山指南推荐 `{台词}`、`<音效>`、`(音乐)`、`〖字幕〗`。角色、语言与出镜/画外写在台词块外。用户要求无字幕时不添加字幕块，并写「台词仅入音轨，画面无字幕」。比如 `男生画外说{活动只要一百二十八！}`。
- 分辨率、时长、画幅、有声开关和参考素材在网页设置或 API 参数中单列。不同地区和渠道有差异时，按用户的实际入口核对。

- [火山方舟 Seedance 2.5 指南](https://docs.volcengine.com/docs/ark/seedance-2-5-prompt-guide?lang=zh)
- [火山方舟 Seedance 2.5 参数与符号](https://console.volcengine.com/ark/region:cn-beijing/docs/seedance-2-5)
- [Seedance 2.0 指南](https://docs.volcengine.com/docs/ark/seedance-2-0-prompt-guide?lang=zh)
- [Seedance 2.0 发布说明](https://seed.bytedance.com/zh/blog/official-launch-of-seedance-2-0)

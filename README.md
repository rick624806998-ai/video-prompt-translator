# 视频提示词跨模型转换

`video-prompt-translator` 是一个通用的 [Agent Skill](https://agentskills.io/)。它把已有视频提示词、脚本或分镜转换成目标模型的写法，保留原稿的台词、镜头节奏、反转及参考素材用途。

支持 MiniMax H3、Seedance、Kling、MAGI-2、Muse Video、Wan 3.0、Grok Imagine 和 Vidu。Muse Video 和 Grok 1.6 默认读取本地规则。当前公开资料尚未核实这两个目标的专用提示词语法，技能会提供离线通用模板并标明所用规则。

## 安装

下载仓库后，使用内层的 [`video-prompt-translator/`](video-prompt-translator/) 文件夹。`SKILL.md` 和完整的 `references/` 一起安装，八份模型规则都在 `references/` 里。`agents/openai.yaml` 是 Codex 的可选界面配置。

| 工具 | 安装方式 |
| --- | --- |
| Codex | 把技能文件夹复制到 `~/.codex/skills/`。也可以调用 `$skill-installer`，指定本仓库中的 `video-prompt-translator` 目录。 |
| Claude Code | 把技能文件夹复制到 `~/.claude/skills/`，或项目里的 `.claude/skills/`。安装后可输入 `/video-prompt-translator`。 [Claude Code 文档](https://code.claude.com/docs/en/skills) |
| WorkBuddy | 在「添加技能 → 上传技能」导入本地技能包。使用 ZIP 时，把 `SKILL.md` 和 `references/` 一起打包。 [WorkBuddy 文档](https://www.codebuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market) |
| 豆包工作 | 在技能管理页导入本地技能。如果入口要求 ZIP，把 `SKILL.md` 和 `references/` 放在 ZIP 根目录。 [豆包技能接入指南](https://open.doubao.com/document/doubao-developer-guide/skill-integration-guide) |

其他支持 Agent Skills 的工具可以按各自的技能目录或导入方式加载这份文件夹。

## 使用步骤

1. **调用技能。** Codex 输入 `$video-prompt-translator`，Claude Code 输入 `/video-prompt-translator`。在 WorkBuddy 或豆包工作里从已安装技能中选中它，也可以在对话中明确说「请用 video-prompt-translator」。
2. **提供源稿和目标。** 粘贴原提示词、脚本或分镜，注明要适配的模型及版本。写上成片时长、画幅和必须保留的约束。有参考图、视频或音频时，说明每份素材的用途，如「图1只参考餐厅环境，图2只参考摆盘」。
3. **把结果用于视频模型。** 技能会给每个目标一份可复制的提示词，以及时长、画幅、音频设置和素材绑定说明。去对应的视频生成界面设置参数，按说明上传参考素材，再粘贴该模型的提示词。如果结果有分段，分别生成后按拼接时间表组接。

### 示例

**同一份脚本适配多个模型**

> 请用 video-prompt-translator 把下方 30 秒、9:16 的探店脚本转换成 MAGI-2、Seedance 2.5 和 MiniMax H3 三版。保留价格反转、原台词和无字幕要求。图1只参考餐厅环境，图2只参考五道菜的摆盘。若模型单条时长不足，请给出分段提示词和拼接时间表。

**直接使用本地规则**

> 请用 video-prompt-translator 把下方提示词转成 Muse Video 和 Grok 1.6 两版，只用本地规则。保留原台词和镜头顺序，标明需要在生成界面确认的设置。

[查看 SKILL.md](video-prompt-translator/SKILL.md)

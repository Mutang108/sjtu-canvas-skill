# SJTU Canvas Skill

让 Agent 把上海交通大学 Canvas 上的 **课程课件和课堂视频字幕** 整理成带页码、视频时间戳的复习笔记，适合补课、期末复习和快速回顾某一讲。

- 查找、下载课程文件（PDF / PPTX 等）。
- 获取课堂视频列表和平台字幕。
- 结合课件与字幕生成复习材料，定位老师讲解的具体位置。

## 安装

向支持 skill 和本地命令执行的 Agent（如 Hermes、Codex、OpenClaw）发送：

```text
安装 https://github.com/leinfinitr/sjtu-canvas-skill.git 这个 skill，
并使用它来帮助我复习上海交通大学 Canvas 上的课程。
请安装完整仓库，并检查 Python 3.12+、uv 和依赖是否就绪。
```

首次使用前，按 [凭证配置指南](docs/credentials.md) 在本地准备 Canvas API Token 和 Cookie。不要把凭证粘贴到对话中。

手动安装、命令行验证见 [CLI 手册](docs/cli.md)；课程资料如何存放见 [工作目录与输出说明](docs/workspace.md)。

## 在 Agent 中使用

告诉 Agent **课程名、讲次、课件名称和本地工作目录**；课程 ID、视频 ID 可以由它查询。

**综合复习多节课**

> 请使用 SJTU Canvas skill 帮我复习算法设计与分析第25–28讲。课件是 `hand15.pdf`，工作目录是 `~/courses/算法设计与分析`。如果课件不在本地，请先从 Canvas 下载。结合课件和这几讲的字幕，生成详细的中文复习笔记，包含知识结构、关键定义、证明思路、课件页码、视频时间戳、易错点和自测题。

**查找和下载课件**

> 请查看算法设计与分析的课程文件，把 `hand15.pdf` 下载到我的课程工作目录的 `materials/` 中。

**只获取字幕**

> 请查找算法设计与分析第28讲的视频，下载平台字幕到课程工作目录，并告诉我保存位置。

Agent 会调用工具获取资料，再用当前选定的模型整理笔记。CLI 的 `study-note` 命令生成的是保留课件与字幕原文的复习上下文，最终笔记由 Agent 完成。

### 可选模型服务：OrcaRouter

你可以继续使用 Agent 当前的模型，也可以选择 [OrcaRouter](https://www.orcarouter.ai/ref/ref_c7133ee212f94d67d796)。按 [接入指南](docs/orcarouter.md) 配置宿主 Agent 即可，提供 Hermes、Codex CLI 和 OpenClaw 的配置示例。

> 上述链接为本项目的推荐链接；通过它注册并消费，维护者可能获得分成。OrcaRouter 完全可选，费用和免费模型额度以平台当前说明为准。

## 常见问题

**Cookie 和 Canvas API Token 有什么区别？**

Token 用于课程、文件等 Canvas API；Cookie 用于课堂视频和字幕。当前 CLI 除顶层帮助外，统一检查 Token，视频功能还需要 Cookie。详见 [凭证配置](docs/credentials.md)。

**Cookie 失效怎么办？**

出现“未找到视频平台登录表单”或“未能从视频平台跳转中解析 tokenId”时，重新登录 Canvas，更新本地 `OC_COOKIE`。如果提示没有课堂视频入口，也可能是课程未开放或页面结构变化。

**课程没有视频，或视频没有字幕？**

课程可能未开放点播，字幕也可能尚未生成。Agent 应注明材料缺失，并基于可用课件整理；目前没有经过完整验证的自动语音转写后备流程。

**一定要购买大模型 API 吗？**

不需要为这个 skill 单独购买 API。它使用宿主 Agent 的模型配置；选择 OrcaRouter 时，需自行准备其账号与 API Key。仅安装 skill 不会切换 Provider。

**安装后提示找不到命令，或 Token 未配置？**

确认安装的是完整仓库，并按 [CLI 手册](docs/cli.md) 安装依赖。`TOKEN` 默认从 skill 仓库的 `.env` 或进程环境读取，仅放在课程目录中不会自动生效。

## 隐私与合规提醒

- 仅访问自己有权限的课程，遵守学校规定与课程资料使用要求，用于个人学习和复习。
- 不公开传播课程课件、视频、字幕或非公开笔记，不将课程内容用于未经授权的商业用途。
- Cookie、Canvas Token 和模型 API Key 都是敏感凭证，只保存在本地；不要放进公开仓库、截图、日志或对话。
- 使用云端 Agent / Provider 整理资料时，提供给模型的课件文本、字幕和对话会发送到对应服务及其上游模型服务商；请先确认课程资料允许这样处理。
- 凭证泄露后及时撤销 Token / API Key，并处理相关登录会话。详见 [安全说明](SECURITY.md)。

问题反馈：[Issues](https://github.com/leinfinitr/sjtu-canvas-skill/issues) · 参与开发与致谢：[贡献指南](CONTRIBUTING.md) · [MIT License](LICENSE)

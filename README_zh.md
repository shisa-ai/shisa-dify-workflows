# Shisa AI Dify 工作流

Shisa AI 官方发布的 Dify 工作流与示例。

> 本仓库由 Shisa AI 维护，不意味着 Dify 的认证、背书或支持（除非 Dify 另行明确声明）。
>
> 直接使用 Shisa AI API / SDK 仍是首选集成路径；Dify 只是可选的零代码 / 低代码途径。

## 状态

本仓库当前为**私有预览**。只有通过真实 Dify「导入 → 运行 → 再导出」验证的内容才会加入。

## 目录结构

| 路径 | 用途 |
|---|---|
| `workflows/` | **面向用户**、已验证、可直接导入的工作流。官方聊天机器人仍在验证中，当前为空。 |
| `internal/smoke-test/` | 用于回归验证 Shisa AI Tools 插件节点的内部测试工作流。**不面向用户，请勿当作示例应用。** |
| `drafts/` | 未验证的 DSL 草稿。在通过真实 Dify 导入与再导出之前，不得当作可安装应用。 |
| `docs/` | 安装与贡献文档。 |

## 相关插件

- [Shisa AI Model Provider for Dify](https://github.com/shisa-ai/dify-plugin-shisa-ai) —— LLM、语音识别（ASR）、语音合成（TTS）模型提供方。
- [Shisa AI Tools for Dify](https://github.com/shisa-ai/dify-plugin-shisa-ai-tools) —— 音色发现、原生语音生成、节点级 ASR、翻译工具。

两个插件相互独立，各自拥有独立的凭据配置。

## 快速开始（待已验证工作流发布后）

1. 从 GitHub Releases 安装插件包（Plugins → Install from GitHub）。
2. 使用 [Shisa Platform](https://platform.shisa.ai/) 的 API Key 配置凭据。
3. 在 **Studio → Import DSL** 中导入 `workflows/` 下的 DSL。
4. 运行应用并验证行为。

## 贡献规则

- 只有通过真实 **Dify 导入 → 运行 → 再导出** 的 DSL 才能进入 `workflows/`。
- 手写或未验证的 DSL 放入 `drafts/`，并明确标注。
- 禁止提交 API Key、`.env`、令牌、生成的安装包或生成的 SBOM。
- 本仓库内容的发布始终以受保护标签驱动。

## 许可证

[Apache-2.0](LICENSE)

# Shisa AI Dify Workflows

Official Shisa AI workflows and examples for Dify.

> This repository is maintained by Shisa AI. It does not imply certification,
> endorsement, or support by Dify unless separately stated by Dify.
>
> Direct use of the Shisa AI API and SDKs remains the primary integration path.
> Dify is an optional no-code / low-code route provided as a convenience.

## Status

This repository is currently **private and in preview**. Content is added only
after it has been verified through a real Dify import, execution, and re-export.

## Repository layout

| Path | Purpose |
|---|---|
| `workflows/` | **User-facing** workflows that are verified and ready to import. Currently empty while the official chatbot DSL is being validated. |
| `internal/smoke-test/` | Internal release-regression workflow used to verify the Shisa AI Tools plugin nodes. **Not user-facing; do not treat as a sample app.** |
| `drafts/` | Unverified DSL drafts. These must **not** be imported as installable apps until they pass a real Dify import and re-export. |
| `docs/` | Setup and contribution documentation. |

## Related plugins

- [Shisa AI Model Provider for Dify](https://github.com/shisa-ai/dify-plugin-shisa-ai) — LLM, speech recognition (ASR), and speech synthesis (TTS) model provider.
- [Shisa AI Tools for Dify](https://github.com/shisa-ai/dify-plugin-shisa-ai-tools) — voice discovery, native speech generation, per-node ASR, and translation tools.

Each plugin is a separate Dify plugin with its own credential configuration.

## Getting started (once a verified workflow is published here)

1. Install the plugin packages from their GitHub releases (Plugins → Install from GitHub).
2. Configure the plugin credentials with a [Shisa Platform](https://platform.shisa.ai/) API key.
3. Import a workflow DSL from `workflows/` through **Studio → Import DSL**.
4. Run the app and verify its behavior.

## Contribution rules

- Only DSLs that have passed a real **Dify import → execution → re-export** cycle are added to `workflows/`.
- Hand-written or unverified DSLs go to `drafts/` and are clearly labeled.
- Never commit API keys, `.env` files, tokens, generated packages, or generated SBOM output.
- Releases of any material in this repository remain tag-driven and protected.

## License

[Apache-2.0](LICENSE)

# Triptina integrations

Official integration packages for [Triptina](https://triptina.com), where you and your own AI assistant can create itineraries worth sharing. Turn travel details into a route on a map, days people can follow, practical advice and selected trip photos. Prepare a past trip or future plan, then publish a public itinerary when you want others to use it. You can also keep a journal or plan just for yourself.

Your assistant uses sources you permit and checks the saved result. New trips start private. Email, files and photos need their own source permissions; publication requires your request and the appropriate access.

This repository contains generated distribution sources. Triptina maintains one canonical authoring skill and generates the provider wrappers from it; the copies here are distribution outputs.

## Choose the package for your host

| Directory | Use |
| --- | --- |
| [`openai/`](openai/) | Portable OpenAI plugin with `plugin.json`, `mcp.json`, the skill and artwork. |
| [`claude/`](claude/) | Claude plugin with `.claude-plugin/plugin.json`, `.mcp.json`, the same skill and artwork. |
| [`skills/author-triptina/`](skills/author-triptina/) | Standalone skill and references. This form does not install a connection. |

Get version **0.3.0** from [this release](https://github.com/marcussammer/triptina-integrations/releases/tag/v0.3.0). Earlier versions remain in [all releases](https://github.com/marcussammer/triptina-integrations/releases). Use the archive matching your host; the formats are not interchangeable. For Claude chat/Cowork, use **Customize → Plugins → Add → Upload plugin** with the Claude archive. For a local Claude Code test from a checkout, use `claude --plugin-dir ./claude`. For the standalone Claude skill, use **Customize → Skills → Create skill → Upload a skill**. OpenAI hosts use their supported plugin or standalone-skill installation route. Availability depends on the host, plan and workspace settings.

The plugin wrappers declare `https://triptina.com/mcp`. Reuse an existing authorized connection or complete the host's connection consent. The standalone skill also supports direct REST when the host provides authenticated HTTP tools. Installing a package grants neither account access nor source access. See the [assistant starting guide](https://triptina.com/agent-guide) for current connection options.

These packages have local validation and fictional workflow evaluations. They are not claims of provider-directory approval or acceptance in every client. OpenAI's documented OAuth extension conflicts with the generic Agent Plugins 1.0.0 MCP schema; actual importer behavior remains a separate check. Claude's local manifest/directory checks do not replace actual host installation and consent testing.

`SHA256SUMS` records the bytes of every distributed source file except the checksum file itself. Each plugin directory is self-contained; keep its license and notice when copying or packaging it. The standalone ZIP contains the `author-triptina` folder, including its license and notice.

## License and policies

The authored integration materials use the [MIT license](LICENSE), copyright 2026 NGL Trips LLC. The [scope and branding notice](NOTICE.md) separately permits the unchanged logo to accompany the official package and reserves broader branding rights. This distribution does not include or license the Triptina application or customer data.

Service policies: [Privacy](https://triptina.com/privacy) and [Terms](https://triptina.com/terms). The connected service processes the travel information and sources people authorize; the absence of customer data in this static package is not a claim that the service processes no personal data.

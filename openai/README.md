# Triptina authoring package

Create itineraries worth sharing with your own AI assistant. Triptina brings together routes, days, activities, stays and selected photos so someone else can follow the trip and find useful ideas. The included `author-triptina` skill helps reconstruct past trips, develop future plans and prepare a public itinerary to publish. It also supports private journals, plans and corrections.

The skill works from sources you permit and checks what was saved. New trips start private. Preparing a public version does not publish it; you decide when it goes live.

The OpenAI portable plugin uses `plugin.json` and `mcp.json`. The generated Claude plugin uses `.claude-plugin/plugin.json` and `.mcp.json`. Both contain the same skill. The separate skill ZIP contains one `author-triptina` folder and does not install a connector. Use the artifact matching your host; these archives are not interchangeable. A working direct REST connection remains supported when the host provides suitable authenticated HTTP tools.

Install or upload through your host's supported plugin/skill controls. For a local Claude Code test, extract the Claude plugin archive into a directory and start Claude Code with `claude --plugin-dir /path/to/extracted-plugin`. Installing instructions does not grant Triptina access or connect email, files or photos. Reuse your existing connection; otherwise the host or the documented direct flow takes you to Triptina to approve access.

These are distribution packages for private installation and testing. Local validation does not establish directory approval, availability in every plan/workspace, successful account consent, or real-client acceptance. Public provider listing remains a separate operation.

The authored integration materials use the [MIT license](LICENSE), copyright 2026 NGL Trips LLC. The [scope and branding notice](NOTICE.md) separately permits the unchanged logo to accompany the official package while reserving broader branding rights. The Triptina application, service and customer data are outside this license grant.

Website: [triptina.com](https://triptina.com). Connection help: [assistant starting guide](https://triptina.com/agent-guide). Policies: [Privacy](https://triptina.com/privacy) and [Terms](https://triptina.com/terms).

The skill declares package version 0.3.1. Current server guidance revisions and the public update location are available at [guidance status](https://triptina.com/api/foundations/guidance). Installed static instructions require a host-supported update; guidance updates do not require a new account connection. If permitted feedback cannot be submitted or confirmed, offer a concise non-sensitive summary for the person to email to **contact@triptina.com**; do not send automatically.

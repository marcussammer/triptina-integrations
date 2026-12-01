# Triptina authoring package

Triptina helps your assistant record trips you took, develop future plans, and check saved itinerary changes. The included `author-triptina` skill works from the sources you permit, treats photos as useful evidence, preserves unknown details and distinguishes collected information from verified saves. New trips are private. Preparing an itinerary for sharing does not publish it.

The OpenAI portable plugin uses `plugin.json` and `mcp.json`. The generated Claude plugin uses `.claude-plugin/plugin.json` and `.mcp.json`. Both contain the same skill. The separate skill ZIP contains one `author-triptina` folder and does not install a connector. Use the artifact matching your host; these archives are not interchangeable. A working direct REST connection remains supported when the host provides suitable authenticated HTTP tools.

Install or upload through your host's supported plugin/skill controls. For a local Claude Code test, extract the Claude plugin archive into a directory and start Claude Code with `claude --plugin-dir /path/to/extracted-plugin`. Installing instructions does not grant Triptina access or connect email, files or photos. Reuse your existing connection; otherwise the host or the documented direct flow takes you to Triptina to approve access.

These are distribution packages for private installation and testing. Local validation does not establish directory approval, availability in every plan/workspace, successful account consent, or real-client acceptance. Public provider listing remains a separate operation.

The authored integration materials use the [MIT license](LICENSE), copyright 2026 NGL Trips LLC. The [scope and branding notice](NOTICE.md) separately permits the unchanged logo to accompany the official package while reserving broader branding rights. The Triptina application, service and customer data are outside this license grant.

Website: [triptina.com](https://triptina.com). Connection help: [assistant starting guide](https://triptina.com/agent-guide). Policies: [Privacy](https://triptina.com/privacy) and [Terms](https://triptina.com/terms).

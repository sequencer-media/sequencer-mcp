---
name: setup
description: Connect Sequencer after installation, check access, or help when Claude only has editing tools. Use this before the first media request if generation tools are missing.
---

# Connect Sequencer

Keep the original request. Give the user only the next action that applies. Never ask for passwords, tokens or sign-in codes.

1. Look for the bundled Sequencer connector first. Check `get_server_info` for the profile of each available Sequencer connection. Prefer `full` when both connections exist. `claude_directory` is Sequencer Editor and can stay connected for editing.
2. For `full`, check for `generate_image`, `generate_video` and `generate_audio` without calling them. Confirm sign-in with `get_model_catalog` using `{"modality":"image","limit":1,"includeGuidance":false}`. Expect success and authenticated to both be true. Only confirm capabilities that passed. If access is already working, skip setup.
3. If the full connector is signed out, use Claude’s Connect action. If it is connected but disabled, enable Sequencer in the chat’s Connectors menu. Never add a duplicate. For service errors, report the failed check and retry when requested.
4. If the full connector is missing, follow the relevant path below. After sign-in, repeat the read-only checks and resume the original request.

## Claude web, Desktop and Cowork

Offer [Add Sequencer to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Sequencer&connectorUrl=https%3A%2F%2Fmcp.sequencer.media%2F). Explain that this opens Claude’s prefilled custom connector dialog. Review the URL, add the connector and sign in. If asked, choose OAuth and Automatic registration (DCR). If the plugin already lists Sequencer under Connectors, choose Connect there. On Team or Enterprise, an owner may need to add it first. If the link is unavailable, offer the [setup guide](https://github.com/sequencer-media/sequencer-mcp/tree/main/plugins/sequencer#finish-setup).

## Claude Code

Use `/mcp` to authenticate the bundled server. If missing, check that the Sequencer plugin is enabled and reload it with `/reload-plugins`. Offer the [Claude Code setup guide](https://code.claude.com/docs/en/mcp) for a standalone connection.

Setup is read-only. Never start a generation, spend credits, or change a project to test access.

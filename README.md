# Sequencer MCP

[Sequencer](https://sequencer.media/plugin?source=github) connects AI assistants to image, video and voiceover generation, upfront cost quotes, and editable creative projects.

## Capabilities

- Discover available models and quote generation costs before spending credits.
- Generate images, videos and speech, then check job status and retrieve completed media.
- Browse the connected account's workspaces, projects and media.
- Assemble scenes and shots, edit timelines, and manage audio, overlays and transitions.
- Review creative work and export completed projects.

Available tools and models are discovered from the hosted server. Some operations consume Sequencer credits and require the user's approval and sufficient account balance.

## Install in Claude

In [Claude Plugins](https://claude.ai/plugins), choose **Add → Add marketplace** and enter the following repository name.

```text
sequencer-media/sequencer-mcp
```

Choose **Sequencer Studio → Add**, then open **Finish setup** or **Connectors** and sign in. If Sequencer is already connected, you can start a chat. Run `/sequencer-studio:setup` to check access without generating media.

This marketplace is maintained by Sequencer. The [Sequencer Studio plugin](plugins/sequencer) connects to the full service. The separate [Sequencer Editor](https://claude.ai/directory/sequencer-editor) listing supports editing existing projects.

## Connect

Sequencer is a hosted MCP server using **Streamable HTTP** and **OAuth**.

1. In your assistant's MCP settings, add a remote HTTP server named `sequencer`.
2. Set its URL to `https://mcp.sequencer.media/`.
3. Start the connection, sign in to your Sequencer account, and approve access in the browser.
4. Return to your assistant and enable the Sequencer tools.

Use a client that supports remote MCP connections and OAuth. Authorization gives the assistant access to the connected Sequencer account and its projects. Complete sign-in in the browser; credentials and access tokens belong in the client's secure authorization flow.

### GitHub Copilot in VS Code

Use **MCP: Add Server** to add the endpoint, or merge this entry into your workspace's `.mcp.json`:

```json
{
  "mcpServers": {
    "sequencer": {
      "type": "http",
      "url": "https://mcp.sequencer.media/"
    }
  }
}
```

Start the server and complete the Sequencer OAuth flow when prompted. See [VS Code's MCP setup guide](https://code.visualstudio.com/docs/agent-customization/mcp-servers) for client configuration.

## Use Sequencer

Example prompts:

- “List my Sequencer workspaces and projects.”
- “Compare image models and quote a product image before generating it.”
- “Create a three-shot product video. Show me the plan and total cost for approval first.”
- “Open my project, shorten the second shot, and export an MP4 after I approve the changes.”

For generation, have the assistant select an available model, quote the complete settings, and respect your approved spending limit. Wait for media and exports to finish before using their output links.

## Registry and support

This repository contains the Claude plugin, connection documentation and the registry manifest for the hosted Sequencer service.

- Registry name: `media.sequencer/sequencer`
- MCP endpoint: [mcp.sequencer.media](https://mcp.sequencer.media/)
- [Product, demos and platform setup](https://sequencer.media/plugin?source=github)
- [Support](https://sequencer.media/feedback)
- [Privacy policy](https://sequencer.media/privacy-policy)
- [Terms of service](https://sequencer.media/terms-of-service)

# Sequencer Studio for Claude

Create images, video and audio or edit Sequencer projects in Claude. This custom plugin includes the full Sequencer connector. The separate Sequencer Editor directory connector supports editing and can stay connected.

## Install

In [Claude Plugins](https://claude.ai/plugins), choose **Add → Add marketplace**, enter `sequencer-media/sequencer-mcp` and add **Sequencer Studio**. If you already added the plugin, continue with setup.

In Claude Code, install with these commands.

```text
/plugin marketplace add sequencer-media/sequencer-mcp
/plugin install sequencer-studio@sequencer-media
```

## Finish setup

1. In this plugin, open **Finish setup** or **Connectors**. If Sequencer says **Connected**, skip to step 3.
2. Choose **Add** or **Connect** and sign in to Sequencer. If the full connector is missing, [add it to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Sequencer&connectorUrl=https%3A%2F%2Fmcp.sequencer.media%2F). Confirm the prefilled URL is `https://mcp.sequencer.media/`. On Team or Enterprise, an owner may need to add it first.
3. In a new chat, enable Sequencer and run `/sequencer-studio:setup` to check access without spending credits.

If asked for a sign-in method, choose OAuth and Automatic registration. In Claude Code, use `/mcp` to authenticate the bundled server.

## Try it

- Check which video models I can use with Sequencer.
- Quote a five-second animation of my product photo. Wait for approval.
- Plan three shots for a short film using my Sequencer project.

## Account and data

You need a Sequencer account. Claude sends the content you choose to use with these tools to Sequencer. Sequencer processes requests and stores project files associated with your account as described in our [privacy policy](https://sequencer.media/privacy-policy).

Generation uses your Sequencer credits. Review the quote before approving paid work. Manage access in Claude under Customize > Connectors.

[Help and feedback](https://sequencer.media/feedback) · [Terms](https://sequencer.media/terms-of-service)

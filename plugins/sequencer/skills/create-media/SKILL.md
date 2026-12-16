---
name: create-media
description: Use when a user asks Sequencer to plan, price or generate images, video, music, voice or sound effects in Claude.
---

# Create media with Sequencer

Use the connected Sequencer tools. If the requested generation tool is missing or needs sign-in, follow the bundled setup skill before production. If only Editor is available in Claude web or Desktop, offer [Add Sequencer to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Sequencer&connectorUrl=https%3A%2F%2Fmcp.sequencer.media%2F) to open the prefilled dialog. Resume the original brief when connected. Sequencer Editor can still edit existing projects.

- For questions or planning, answer within that scope. For a quote, confirm the inputs and model settings with `get_model_catalog` and use `quote_generation`.
- For production, identify the workspace and any existing project. Preserve the requested model and references. Show the proposed output, settings and quoted total cost. Wait for explicit approval of the work and budget before starting paid jobs.
- Run only the approved work. Check existing job status before retrying. Report failures accurately. Share the completed media and project links returned by Sequencer.

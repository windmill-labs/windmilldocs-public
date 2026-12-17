---
slug: workspace-models-in-flows-agents-and-scripts
title: Run AI steps and scripts on the workspace AI settings
version: v1.908.0
tags: ['AI', 'Flow editor', 'TypeScript', 'Python']
description: AI agent and AI decision steps, saved agents, eval judges and scripts can run on the models enabled in the Windmill AI settings, instead of each naming an AI resource. Admins can turn this off per workspace or for the instance.
features:
  [
    'Pick "Workspace" in the provider picker of an AI agent or AI decision step, a saved agent or an eval judge; the flow definition stores the provider resource as $ai_settings.',
    'Scripts get connection options for the OpenAI or Anthropic client from wmill.getAiSettingsConnection (TypeScript) or wmill.get_ai_settings_connection (Python), with Vercel AI SDK and LangChain variants in TypeScript.',
    'The provider key, configured once by an admin in the AI settings, never reaches the job.',
    'Only models enabled in the AI settings are served, within their output limits; Google AI (Gemini) and AWS Bedrock still need an AI resource.',
    'Turn it off in the "Workspace models in flows, agents and scripts" card of the workspace or instance AI settings.',
  ]
docs: /docs/core_concepts/ai_generation#workspace-models-in-flows-agents-and-scripts
---

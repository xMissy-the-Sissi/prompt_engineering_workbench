# Superpowers setup for ChatGPT, Gemini, Muse, and Perplexity

Superpowers is maintained upstream at [obra/superpowers](https://github.com/obra/superpowers). This repository does not vendor or modify the upstream project; platform support and install commands can change, so check the upstream [installation guide](https://github.com/obra/superpowers#installation) before installing.

## At a glance

| Product | Upstream integration | Setup |
|---|---|---|
| Gemini CLI | Official extension | Install the extension from the upstream GitHub repository (below). This is for Gemini CLI, not the Gemini consumer web app. |
| Muse | Official plugin | Clone upstream and install/approve its plugin (below). |
| ChatGPT (web/Projects) | No official Superpowers plugin listed upstream | Use the manual-workflow option below; it is not an installation of the plugin. |
| Perplexity (web) | No official Superpowers plugin listed upstream | Use the manual-workflow option below; it is not an installation of the plugin. |

## Gemini CLI — official extension

Run in a terminal where Gemini CLI is installed:

```bash
gemini extensions install https://github.com/obra/superpowers
```

To update later:

```bash
gemini extensions update superpowers
```

This applies to Gemini CLI. The upstream README does not list an install for the Gemini consumer app.

## Muse — official plugin

Run in a terminal with Git and Muse installed:

```bash
git clone https://github.com/obra/superpowers.git
muse plugins install ./superpowers
muse plugins approve superpowers
```

Restart active Muse sessions so the startup hook can take effect. For updates, use:

```bash
muse plugins update superpowers
```

## ChatGPT and Perplexity — manual use, not a plugin install

The upstream project currently does not list a native integration for ChatGPT web/Projects or Perplexity web. This repository cannot install plugins into those hosted accounts. You can still use the public Superpowers skills manually where the product allows custom instructions or pasted context:

1. Open the [official skills directory](https://github.com/obra/superpowers/tree/main/skills) and choose the skill relevant to your task.
2. Read the skill's `SKILL.md` from the official repository and provide its instructions as context in the conversation, subject to that product's context and custom-instruction limits.
3. Be explicit that this is a manual adaptation. Do not claim that skills, hooks, subagents, or other coding-agent features are installed or automatically active.

For ChatGPT, custom instructions or a Project can hold a short pointer/workflow, but a URL alone does not load or execute repository skills. For Perplexity, paste relevant instructions into a thread or use its available spaces/customization features if enabled on your account. Product capabilities and limits vary; verify in each product's current settings.

## Source and updates

- Official upstream: [github.com/obra/superpowers](https://github.com/obra/superpowers)
- License: upstream identifies the project as MIT-licensed; see its current [LICENSE](https://github.com/obra/superpowers/blob/main/LICENSE).
- Recheck upstream before updating these instructions. This document is a setup guide, not a bundled copy of Superpowers.

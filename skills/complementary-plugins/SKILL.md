---
name: complementary-plugins
description: List and install plugins that complement the skill-this skill: gemini-skill-builder. Use on "what goes with this plugin", "related plugins".
---

# Complementary plugins

Plugins that split a job with `skill-this` or hand work to and from it.

| Plugin | Marketplace | What it adds | Repo |
|--------|-------------|--------------|------|
| `gemini-skill-builder` | `danielrosehill` | Gemini app skills: create, update, list, inspect and delete them by driving gemini.google.com/customize/skills in a browser (Google has no API for… | https://github.com/danielrosehill/Gemini-App-Skills-Claude-Plugin |

## Procedure

1. Show the table above. Mark any plugin already installed (`claude plugins list`).
2. For each one the user wants, install it:
   ```bash
   claude plugins marketplace add danielrosehill/Claude-Code-Plugins   # once per machine
   claude plugins install gemini-skill-builder@danielrosehill
   ```
3. If the user's setup discovers skills on demand instead of installing plugins (a skills catalogue or
   gateway), say so and don't install: search the catalogue for the plugin name instead.

## How they fit

- skill-this authors a Claude skill, gemini-skill-builder converts it into a Gemini app skill.

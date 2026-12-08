# Plotissimo for AI assistants

The Plotissimo skill: it lets an AI assistant make charts with [Plotissimo](https://www.plotissimo.com), the JavaScript
charting library. Ask for a chart of your data and the assistant writes a complete page, or the code for your project,
with the right chart type and options. The full user guide is packed into the skill, so the assistant can look up every
option.

This is Plotissimo 1.0.0. The skill is made from Plotissimo's public documentation with each release.

## Install

- **Claude** (claude.ai and the Claude app): download `plotissimo-plugin.zip` from this repository, then in Claude go to
  Customize > Plugins > Add > Upload plugin and choose it.
- **Claude Code**: `/plugin install plotissimo --marketplace mhooimeijer/plotissimo-ai`

## Contents

- `skills/plotissimo/SKILL.md`: how to write Plotissimo code, and how to work in a chat.
- `skills/plotissimo/references/llms-full.txt`: the user guide, the FAQ and the design principles.
- `.claude-plugin/plugin.json`: the plugin manifest for Claude.
- `plotissimo-plugin.zip`: the manifest and the skill as one file, for uploading to Claude.

## Licence

The files in this repository, the skill and its documentation, are MIT licensed (see `LICENSE`). The licence does
not cover the Plotissimo library itself, which is commercial software by N2 Management B.V. Without a licence key the charts work fully but show a small
watermark; on `localhost` and in a page opened from disk there is none. Licences: https://www.plotissimo.com/buy.html.
Questions: support@plotissimo.com.

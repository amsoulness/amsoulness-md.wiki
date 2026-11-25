# Create Amsoulness plugins with AI

Use the [full Amsoulness Plugin Development Guide](External-plugin-Docs) as the reference when asking an AI coding assistant to create plugins.

## Copy this prompt

```text
Help me create a plugin for Amsoulness / ASLNS using this guide:
https://github.com/amsoulness/amsoulness-md/wiki/External-plugin-Docs

Read the guide first. Use its real CommonJS Module API and message methods.
My feature: [describe what the command should do]
Command name: [name]
Access: [owner-only or public]
Return one complete JavaScript plugin file with its installation command.
Keep API keys in environment settings. Do not hardcode session strings or secrets.
Explain dependencies and any database requirements.
```

## Install and check

1. Review the generated source, especially external requests and owner permissions.
2. Put the JavaScript file at a raw GitHub or Gist URL.
3. From your owner account, send `.install <raw-url>` to your bot.
4. Test the command with the expected input and with missing/invalid input.

You can also place your reviewed plugin directly in the bot's `plugins/` folder before starting it. Use `.list` or `.menu` to check registration.

## Reuse in coding assistants

Save the development guide as a local project reference, for example `.claude/skills/amsoulness-plugin/SKILL.md` when configuring Claude Code. Ask the assistant to follow the Amsoulness guide and your repository's instructions. Generated code still needs review and testing.

[Plugin development reference](External-plugin-Docs) · [Plugin catalog](https://aslns.online/session/plugins)

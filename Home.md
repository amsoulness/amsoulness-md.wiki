# Amsoulness / ASLNS Wiki

Documentation for extending, customizing and running **Amsoulness**, a multi-session WhatsApp bot.

[Website](https://aslns.online) · [Get a session](https://aslns.online/session) · [Deploy your bot](https://aslns.online/session/deploy) · [Browse plugins](https://aslns.online/session/plugins) · [GitHub](https://github.com/amsoulness/amsoulness-md)

## Documentation

- [Create Plugins with AI](Create-plugins-with-AI) — generate a plugin using Amsoulness's development guide.
- [External Plugin Development Guide](External-plugin-Docs) — full plugin API, message handling, media and storage documentation.
- [Advanced Commands](Advanced%E2%80%90Commands) — prefixes, schedules, group management, aliases and additional linked bots.
- [Installation and configuration](https://github.com/amsoulness/amsoulness-md#installation) — setup, environment settings, session strings and hosting.

## Quick start

1. Open [the session page](https://aslns.online/session), select QR or pairing code and link your own WhatsApp account.
2. Copy your private `ASLNS~` session. The service also attempts to send it to the linked account's own number.
3. Choose a host on [the deployment page](https://aslns.online/session/deploy). Cloud services need persistent PostgreSQL storage.
4. Set `SESSION` privately in your host's environment settings. Never commit it to GitHub.
5. Start your bot and send `.menu` or `.settings`.

## Amsoulness 7.4.1

Includes chat-based bot linking with `.hatch`, `.alias`, labelled local sessions, eight languages, channel support and media/sticker fixes. Your [README](https://github.com/amsoulness/amsoulness-md#updated-to-741) contains the release details.

## Support

[Report a problem](https://github.com/amsoulness/amsoulness-md/issues) and include the command, error and hosting platform. Keep session strings, API keys and private phone numbers out of public issues.

Inspired by and based on [Raganork-MD](https://github.com/souravkl11/raganork-md) by Sourav K. These guides were adapted from its wiki for Amsoulness / ASLNS. Source license and notices: [LICENSE](https://github.com/amsoulness/amsoulness-md/blob/main/LICENSE), [NOTICE](https://github.com/amsoulness/amsoulness-md/blob/main/NOTICE), [CREDITS](https://github.com/amsoulness/amsoulness-md/blob/main/CREDITS.txt).

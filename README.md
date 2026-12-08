# Dinzxx Baileys

Dinzxx Baileys is a community fork of [WhiskeySockets/Baileys](https://github.com/WhiskeySockets/Baileys), a TypeScript library for interacting with WhatsApp Web. This repository contains the upstream monorepo source, including the Baileys library and its supporting packages.

> This is an unofficial, third-party project and is not affiliated with or endorsed by WhatsApp. WhatsApp may change its service at any time, so compatibility is not guaranteed.

## Compatibility

- **Message types:** Supports the message formats and features implemented by the Baileys version in this repository. “All messages” cannot be guaranteed; WhatsApp features and formats change over time, and some may not be available through the Web API.
- **International numbers:** Use a WhatsApp-registered phone number in international format when requesting a pairing code (country code and number, digits only, without `+`). Whether a number can link depends on WhatsApp and the account; the library cannot make an unregistered or restricted number work.
- **Session persistence:** Save each user's credentials privately and persistently. This can let the same client reconnect, but no library can guarantee a session will never be logged out or revoked.

Use the library only with accounts you own or are authorized to manage. Follow WhatsApp's terms, respect users' consent, and do not use it for spam or unsolicited bulk messaging.

## Source and setup

This is a fork of the upstream Baileys monorepo, not a thin wrapper around another Baileys npm package. The source is organized as a pnpm workspace. See the upstream project's contributor documentation and package READMEs for current APIs and setup details.

```bash
corepack enable
pnpm install
pnpm build
pnpm test
```

The main library source is in [`packages/baileys`](./packages/baileys). API behavior and available message types follow the code and protocol definitions in this repository; they may differ from other Baileys versions.

## Attribution and license

Dinzxx Baileys is based on the MIT-licensed [WhiskeySockets/Baileys](https://github.com/WhiskeySockets/Baileys) project. See the repository's license and upstream notices for attribution and license terms. This project is independent and unofficial.

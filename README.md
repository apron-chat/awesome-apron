# Awesome Apron [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<a href="https://apron.chat"><img src="https://raw.githubusercontent.com/shazow/apron/main/art/apron-logo.svg" align="right" width="120" alt="Apron logo"></a>

> Small, open chat protocol over WebSockets for self-hosted group chat.

[Apron](https://apron.chat) keeps the server authoritative and every frame self-contained JSON, so a basic server takes an afternoon and a bot takes a few lines. Any Apron client works with any Apron server.

## Contents

- [Specification](#specification)
- [Servers](#servers)
- [Clients](#clients)
- [Bots](#bots)
- [Bridges](#bridges)
- [Libraries](#libraries)
- [Tools](#tools)
- [Public Servers](#public-servers)

## Specification

- [Apron Chat Protocol](https://github.com/shazow/apron/blob/main/PROTOCOL.md) - The authoritative definition of the wire protocol.
- [Extensions](https://github.com/shazow/apron/blob/main/EXTENSIONS.md) - Optional features in common use, each advertised as a server capability.
- [Recipes](https://github.com/shazow/apron/blob/main/RECIPES.md) - Outlines for bots, bridges, federation, and more without changing the protocol.
- [JSON Schema](https://github.com/shazow/apron/blob/main/schema/apron.schema.json) - Informative schema of every frame, for validation and editor completion.
- [Conformance tests](https://github.com/shazow/apron/tree/main/tests/conformance) - Scripts that check a running server, or a client's sign-in, against shared fixtures.

## Servers

- [aprond](https://github.com/apron-chat/apron-server-go) - Reference server in Go with every capability, as a single binary on SQLite.
- [Apron on Cloudflare Workers](https://github.com/apron-chat/apron-server-cloudflare) - Whole chat in one SQLite Durable Object, sized to fit the Workers plan budgets.
- [Minimal Go server](https://github.com/apron-chat/apron-server-go/tree/main/examples/minimal) - Under 200 lines on the `apron/server` package, for gateways that keep their own state.
- [Minimal Python server](https://github.com/shazow/apron/tree/main/servers/python-minimal) - Single file, for trusted clients.
- [Minimal Bun server](https://github.com/shazow/apron/blob/main/servers/js-minimal/apron-server.js) - Single file with one room and in-memory history, and no dependencies.
- [Gingersnaps](https://github.com/countessellis/gingersnaps) - Rust server in the spirit of BBSs, newsgroups, and forums, with history and edits so far.

## Clients

- [Apron Web](https://github.com/apron-chat/apron-web) - SvelteKit web client that any static host can serve.
- [aproncli](https://github.com/apron-chat/apron-server-go/tree/main/examples/aproncli) - Command-line client that posts, follows history, and exports rooms as an archive.
- [SideTable](https://github.com/vrypan/SideTable) - Native macOS client with threads, Markdown, inline images, and file sharing.
- [Ladle](https://github.com/iammatthias/ladle) - Native iOS client in SwiftUI for several servers at once, with a reusable `ApronKit` package.
- [stupid social](https://github.com/stephancill/stupid-social) - iOS inbox that brings Apron chats together with Telegram, Bluesky, and other networks.
- [whisk](https://github.com/stevedylandev/whisk) - Terminal client in Go that stays connected to several servers at once.

## Bots

- [apron-pr-bot](https://github.com/apron-chat/apron-pr-bot) - GitHub Action that announces merged pull requests in a room and reacts once they deploy.
- [Assistant](https://github.com/apron-chat/apron-server-go/tree/main/examples/assistant) - Answers its mentions by streaming a reply from a command, such as a local model.

## Bridges

- [IRC bridge](https://github.com/apron-chat/apron-server-go/tree/main/examples/irc-bridge) - Links a room and an IRC channel both ways, with IRCv3 account tags.
- [Slack bridge](https://github.com/apron-chat/apron-server-go/tree/main/examples/slack-bridge) - Links a room and a Slack channel both ways, with each person as themselves on both sides.
- [Webhook bridge](https://github.com/apron-chat/apron-server-go/tree/main/examples/webhook-bridge) - Links a room to any service that sends and receives signed JSON webhooks.

## Libraries

- [apron-server-go/apron](https://github.com/apron-chat/apron-server-go/tree/main/apron) - Go packages for frames, a server engine, bots, network clients, archives, and conformance tests.

## Tools

- [link.apron.chat](https://github.com/apron-chat/link.apron.chat) - Client-agnostic links to servers, rooms, and messages that open in any registered app.
- [Apron Client Factory](https://github.com/smithersai/apron-client-factory) - Agent skill that generates native Swift and Rust clients to your choices.

## Public Servers

- [Apron demo](https://web.apron.chat) - Public server and web client, open to guests.
- [Graph Society](https://github.com/graphsociety/graphsociety.org) - Community site with a chat page on its own aprond server.

## Contributing

Contributions welcome! Read the [contribution guidelines](contributing.md) first.

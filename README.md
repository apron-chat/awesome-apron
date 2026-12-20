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
- [Minimal Python server](https://github.com/shazow/apron/tree/main/servers/python-minimal) - Single file, for trusted clients.
- [Minimal Bun server](https://github.com/shazow/apron/blob/main/servers/js-minimal/apron-server.js) - Single file with one room and in-memory history, and no dependencies.
- [Gingersnaps](https://github.com/countessellis/gingersnaps) - Rust server in the spirit of BBSs, newsgroups, and forums (WIP).
- [apron-server-turnkey](https://github.com/vrypan/apron-server-turnkey) - One executable for macOS and Linux that bundles aprond, Apron Web, SQLite, and automatic HTTPS.
- [iammatthias/apron-server-rust](https://github.com/iammatthias/apron-server-rust) - Rust server that follows the Cloudflare server's behavior, with no async runtime.
- [jerlendds/apron-server-rust](https://github.com/jerlendds/apron-server-rust) - Rust server aiming at every capability, with its state in Turso (WIP).
- [Space Galley](https://github.com/gunboatsss/space-galley) - Server with its state in SpacetimeDB and a Svelte web client, running on Bun or Cloudflare Workers.
- [(Example) Minimal Go server](https://github.com/apron-chat/apron-server-go/tree/main/examples/minimal) - Under 200 lines on the `apron/server` package, for gateways that keep their own state.

## Clients

- [Apron Web](https://github.com/apron-chat/apron-web) - Reference Apron client built with SvelteKit.
- [SideTable](https://github.com/vrypan/SideTable) - Native macOS client with threads, Markdown, inline images, and file sharing.
- [Ladle](https://github.com/iammatthias/ladle) - Native iOS client in SwiftUI for several servers at once, with a reusable `ApronKit` package.
- [stupid social](https://github.com/stephancill/stupid-social) - iOS inbox that brings Apron chats together with Telegram, Bluesky, and other networks.
- [whisk](https://github.com/stevedylandev/whisk) - Terminal client in Go that stays connected to several servers at once (WIP).
- [Apron Client Factory](https://github.com/smithersai/apron-client-factory) - Agent skill that builds a native macOS client in Swift or Rust to your specification.
- [(Example) aproncli](https://github.com/apron-chat/apron-server-go/tree/main/examples/aproncli) - Command-line client that posts, follows history, and exports rooms as an archive.

## Bots

- [apron-pr-bot](https://github.com/apron-chat/apron-pr-bot) - GitHub Action that announces merged pull requests in a room and reacts once they deploy.
- [Publicist Bot](https://github.com/apron-chat/apron-pub-bot) - Publishes messages picked by reaction as an RSS feed, and posts other feeds into rooms.
- [cassie-bot](https://github.com/toastdriven/cassie-bot) - Extensible bot framework on npm, configured in TOML with handlers for commands and replies.
- [Hermes × Apron](https://github.com/urchin-tidebot/hermes-apron) - Hermes agent plugin with an invitation-only server wrapper (WIP).
- [(Example) Assistant](https://github.com/apron-chat/apron-server-go/tree/main/examples/assistant) - Answers its mentions by streaming a reply from a command, such as a local model.

## Bridges

- [(Example) IRC bridge](https://github.com/apron-chat/apron-server-go/tree/main/examples/irc-bridge) - Links a room and an IRC channel both ways, with IRCv3 account tags.
- [(Example) Slack bridge](https://github.com/apron-chat/apron-server-go/tree/main/examples/slack-bridge) - Links a room and a Slack channel both ways, with each person as themselves on both sides.
- [(Example) Webhook bridge](https://github.com/apron-chat/apron-server-go/tree/main/examples/webhook-bridge) - Links a room to any service that sends and receives signed JSON webhooks.

## Libraries

- [apron-server-go/apron](https://github.com/apron-chat/apron-server-go/tree/main/apron) - Go packages for frames, a server engine, bots, network clients, archives, and conformance tests.

## Tools

- [link.apron.chat](https://github.com/apron-chat/link.apron.chat) - Client-agnostic links to servers, rooms, and messages that open in any registered app.
- [scene.apron.chat](https://github.com/apron-chat/scene.apron.chat) - Serves chat archives as read-only servers, for reading, client testing, and screenshots.
- [terminal.apron.chat](https://github.com/apron-chat/terminal.apron.chat) - Stand-alone viewer for live terminal embeds, to open in a browser or an iframe.

## Public Servers

- [Apron demo](https://web.apron.chat) - Public server and web client, open to guests.
- [Graph Society](https://github.com/graphsociety/graphsociety.org) - Community site with its own Apron web client, which supports forum views.

## Contributing

Contributions welcome! Read the [contribution guidelines](contributing.md) first.

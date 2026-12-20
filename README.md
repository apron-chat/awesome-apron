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

- [Apron Chat Protocol](https://github.com/shazow/apron/blob/main/PROTOCOL.md) - The authoritative definition of the wire protocol (JSON over WebSocket, mandatory core, optional capabilities, security considerations).
- [Extensions](https://github.com/shazow/apron/blob/main/EXTENSIONS.md) - Optional features in common use, beyond the protocol (settings, limits, media, permissions, custom emoji, and more).
- [Recipes](https://github.com/shazow/apron/blob/main/RECIPES.md) - Outlines for building on Apron without changing the protocol (bots, trusted federation, Slack bridge, welcome lobby, native passkeys).
- [JSON Schema](https://github.com/shazow/apron/blob/main/schema/apron.schema.json) - Informative schema of every frame (validation, editor completion).
- [Conformance tests](https://github.com/shazow/apron/tree/main/tests/conformance) - Checks for implementations against shared fixtures (running servers, client sign-in, wire fixtures).

## Servers

- [aprond](https://github.com/apron-chat/apron-server-go) - Reference server in Go (every capability, single binary, SQLite, serves a web client, automatic TLS, trusted federation).
- [Apron on Cloudflare Workers](https://github.com/apron-chat/apron-server-cloudflare) - Server that runs the public demo on Cloudflare Workers (one SQLite Durable Object, passkeys, private rooms, uploads to R2, live terminals, fits the Workers plan budgets).
- [Minimal Python server](https://github.com/shazow/apron/tree/main/servers/python-minimal) - Single-file server for trusted clients (one room, guest sign-in, in-memory history).
- [Minimal Bun server](https://github.com/shazow/apron/blob/main/servers/js-minimal/apron-server.js) - Single-file server for Bun (one room, guest sign-in, in-memory history, no dependencies).
- [Gingersnaps](https://github.com/countessellis/gingersnaps) - An Apron compatible system in the spirit of BBSs, newsgroups, and forums (guest and token sign-in, history, edits).
- [apron-server-turnkey](https://github.com/vrypan/apron-server-turnkey) - Run an Apron chat on macOS or Linux with one executable (bundles aprond and Apron Web, SQLite, automatic HTTPS).
- [iammatthias/apron-server-rust](https://github.com/iammatthias/apron-server-rust) - An unofficial Rust server for Apron, a small, open chat protocol over WebSockets (one binary, no async runtime, follows the Cloudflare server).
- [jerlendds/apron-server-rust](https://github.com/jerlendds/apron-server-rust) - A single Rust binary that implements every capability of Apron protocol v11 (Turso storage, serves a web client, automatic TLS).
- [Space Galley](https://github.com/gunboatsss/space-galley) - A small, self-hosted Apron chat server backed by SpacetimeDB (Svelte web client, threads, private rooms, uploads, admin panel, Bun or Cloudflare Workers).
- (Example) [Minimal Go server](https://github.com/apron-chat/apron-server-go/tree/main/examples/minimal) - Whole server on the `apron/server` package, for gateways that keep their own state (under 200 lines, commands, echo bot).

## Clients

- [Apron Web](https://github.com/apron-chat/apron-web) - Reference Apron client built with SvelteKit (static site, any host, runs web.apron.chat).
- [SideTable](https://github.com/vrypan/SideTable) - A macOS client for apron.chat (rooms, threads, Markdown, inline images, file sharing).
- [Ladle](https://github.com/iammatthias/ladle) - Native iOS client for the Apron chat protocol (multi-server, bearer-token sign-in, SwiftUI, reusable ApronKit package).
- [stupid social](https://github.com/stephancill/stupid-social) - Only the best parts of social (iOS, one inbox for Apron, Telegram, X, Instagram, Bluesky, and Spotify chats).
- [whisk](https://github.com/stevedylandev/whisk) - A TUI client for apron.chat (multi-server, rooms, history, edits, reactions, uploads, commands).
- [Apron Client Factory](https://github.com/smithersai/apron-client-factory) - Generate native Swift and Rust Apron chat clients with a local agent skill and Smithers (macOS, editable brief, offline-verified builds).
- [apron-tui](https://github.com/laraande/apron-tui) - A terminal client for the Apron chat protocol, written in Go (for terminal multiplexers on headless machines, passkey sign-in, live tail, capability check).
- (Example) [aproncli](https://github.com/apron-chat/apron-server-go/tree/main/examples/aproncli) - Command-line client (post, list and join rooms, follow history, export archives, raw requests).

## Bots

- [apron-pr-bot](https://github.com/apron-chat/apron-pr-bot) - GitHub Action that announces merged pull requests in a room (link previews, templates, reacts on deploy).
- [Publicist Bot](https://github.com/apron-chat/apron-pub-bot) - Bot that shares posts and links over RSS (publish by reaction, follow feeds into rooms, Cloudflare Worker).
- [cassie-bot](https://github.com/toastdriven/cassie-bot) - A flexible/extensible chat bot that speaks the Apron protocol (npm package, TOML config, custom handlers).
- [Hermes × Apron](https://github.com/urchin-tidebot/hermes-apron) - Native Apron Chat integration for Hermes, with LAN-only deployment and closed passkey enrollment (WIP, invitation-only server wrapper, replies, threads).
- (Example) [Assistant](https://github.com/apron-chat/apron-server-go/tree/main/examples/assistant) - Bot that answers its mentions with a command, such as a local model (streamed replies, room history).

## Bridges

- (Example) [IRC bridge](https://github.com/apron-chat/apron-server-go/tree/main/examples/irc-bridge) - Links a room and an IRC channel (both ways, IRCv3 account tags, relays what it missed).
- (Example) [Slack bridge](https://github.com/apron-chat/apron-server-go/tree/main/examples/slack-bridge) - Links a room and a Slack channel (both ways, each person as themselves, threads, edits, reactions).
- (Example) [Webhook bridge](https://github.com/apron-chat/apron-server-go/tree/main/examples/webhook-bridge) - Links a room to a network of webhooks (both ways, signed JSON, edits and deletions).

## Libraries

- [apron-server-go/apron](https://github.com/apron-chat/apron-server-go/tree/main/apron) - Go packages for the protocol (frames, server engine, bots, network client, archives, conformance tests).

## Tools

- [link.apron.chat](https://github.com/apron-chat/link.apron.chat) - Client-agnostic links to servers, rooms, messages, and users (opens any registered app, static, QR codes, llms.txt for agents).
- [scene.apron.chat](https://github.com/apron-chat/scene.apron.chat) - Serves chat archives as read-only servers (client testing, reproducible screenshots).
- [terminal.apron.chat](https://github.com/apron-chat/terminal.apron.chat) - Stand-alone viewer for live terminal embeds (any browser, embeddable in an iframe).

## Public Servers

- [Apron demo](https://web.apron.chat) - Public server and web client (open to guests, passkey sign-in).
- [Graph Society](https://github.com/graphsociety/graphsociety.org) - Community site with its own Apron web client (forum views).

## Contributing

Contributions welcome! Read the [contribution guidelines](contributing.md) first.

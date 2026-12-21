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

- [shazow/apron/PROTOCOL.md](https://github.com/shazow/apron/blob/main/PROTOCOL.md) - The authoritative definition of the wire protocol (JSON over WebSocket, mandatory core, optional capabilities, security considerations).
- [shazow/apron/EXTENSIONS.md](https://github.com/shazow/apron/blob/main/EXTENSIONS.md) - Optional features in common use, beyond the protocol (settings, limits, media, permissions, custom emoji, and more).
- [shazow/apron/RECIPES.md](https://github.com/shazow/apron/blob/main/RECIPES.md) - Outlines for building on Apron without changing the protocol (bots, trusted federation, Slack bridge, welcome lobby, native passkeys).
- [shazow/apron/schema/apron.schema.json](https://github.com/shazow/apron/blob/main/schema/apron.schema.json) - Informative schema of every frame (validation, editor completion).
- [shazow/apron/tests/conformance](https://github.com/shazow/apron/tree/main/tests/conformance) - Checks for implementations against shared fixtures (running servers, client sign-in, wire fixtures).

## Servers

- [apron-chat/apron-server-go](https://github.com/apron-chat/apron-server-go) - Reference server in Go (every capability, single binary, SQLite, serves a web client, automatic TLS, trusted federation).
- [apron-chat/apron-server-cloudflare](https://github.com/apron-chat/apron-server-cloudflare) - Server that runs the public demo on Cloudflare Workers (one SQLite Durable Object, passkeys, private rooms, uploads to R2, live terminals, fits the Workers plan budgets).
- [countessellis/gingersnaps](https://github.com/countessellis/gingersnaps) - An Apron compatible system in the spirit of BBSs, newsgroups, and forums (guest and token sign-in, history, edits).
- [vrypan/apron-server-turnkey](https://github.com/vrypan/apron-server-turnkey) - Run an Apron chat on macOS or Linux with one executable (bundles aprond and Apron Web, SQLite, automatic HTTPS).
- [iammatthias/apron-server-rust](https://github.com/iammatthias/apron-server-rust) - An unofficial Rust server for Apron, a small, open chat protocol over WebSockets (one binary, no async runtime, follows the Cloudflare server).
- [jerlendds/apron-server-rust](https://github.com/jerlendds/apron-server-rust) - A single Rust binary that implements every capability of Apron protocol v11 (Turso storage, serves a web client, automatic TLS).
- [gunboatsss/space-galley](https://github.com/gunboatsss/space-galley) - A small, self-hosted Apron chat server backed by SpacetimeDB (Svelte web client, threads, private rooms, uploads, admin panel, Bun or Cloudflare Workers).
- (Example) [apron-chat/apron-server-go/examples/minimal](https://github.com/apron-chat/apron-server-go/tree/main/examples/minimal) - Whole server on the `apron/server` package, for gateways that keep their own state (under 200 lines, commands, echo bot).
- (Example) [shazow/apron/servers/python-minimal](https://github.com/shazow/apron/tree/main/servers/python-minimal) - Single-file server for trusted clients (one room, guest sign-in, in-memory history).
- (Example) [shazow/apron/servers/js-minimal/apron-server.js](https://github.com/shazow/apron/blob/main/servers/js-minimal/apron-server.js) - Single-file server for Bun (one room, guest sign-in, in-memory history, no dependencies).

## Clients

- [apron-chat/apron-web](https://github.com/apron-chat/apron-web) - Reference Apron client built with SvelteKit (static site, any host, runs web.apron.chat).
- [vrypan/SideTable](https://github.com/vrypan/SideTable) - A macOS client for apron.chat (rooms, threads, Markdown, inline images, file sharing).
- [iammatthias/ladle](https://github.com/iammatthias/ladle) - Native iOS client for the Apron chat protocol (multi-server, bearer-token sign-in, SwiftUI, reusable ApronKit package).
- [stephancill/stupid-social](https://github.com/stephancill/stupid-social) - Only the best parts of social (iOS, one inbox for Apron, Telegram, X, Instagram, Bluesky, and Spotify chats).
- [stevedylandev/whisk](https://github.com/stevedylandev/whisk) - A TUI client for apron.chat (multi-server, rooms, history, edits, reactions, uploads, commands).
- [smithersai/apron-client-factory](https://github.com/smithersai/apron-client-factory) - Generate native Swift and Rust Apron chat clients with a local agent skill and Smithers (macOS, editable brief, offline-verified builds).
- [laraande/apron-tui](https://github.com/laraande/apron-tui) - A terminal client for the Apron chat protocol, written in Go (multi-server, runs in a terminal multiplexer, passkey sign-in, live tail, capability check).
- (Example) [apron-chat/apron-server-go/examples/aproncli](https://github.com/apron-chat/apron-server-go/tree/main/examples/aproncli) - Command-line client (post, list and join rooms, follow history, export archives, raw requests).

## Bots

- [apron-chat/apron-pr-bot](https://github.com/apron-chat/apron-pr-bot) - GitHub Action that announces merged pull requests in a room (link previews, templates, reacts on deploy).
- [apron-chat/apron-pub-bot](https://github.com/apron-chat/apron-pub-bot) - Bot that shares posts and links over RSS (publish by reaction, follow feeds into rooms, Cloudflare Worker).
- [toastdriven/cassie-bot](https://github.com/toastdriven/cassie-bot) - A flexible/extensible chat bot that speaks the Apron protocol (npm package, TOML config, custom handlers).
- [urchin-tidebot/hermes-apron](https://github.com/urchin-tidebot/hermes-apron) - Native Apron Chat integration for Hermes, with LAN-only deployment and closed passkey enrollment (WIP, invitation-only server wrapper, replies, threads).
- [stephancill/chat-agent](https://github.com/stephancill/chat-agent) - An Apron chat bot you `@mention` with a question (web search, threaded replies with sources, Cloudflare Workers, webhooks with no idle connection).
- [artlu99/pi-chatterbox](https://github.com/artlu99/pi-chatterbox) - A personal agent that lives in your Discord, Apron, Telegram or Slack (runs on your machine, long-term memory, crash-safe replies, voice replies, editable persona).
- (Example) [apron-chat/apron-server-go/examples/assistant](https://github.com/apron-chat/apron-server-go/tree/main/examples/assistant) - Bot that answers its mentions with a command, such as a local model (streamed replies, room history).

## Bridges

- (Example) [apron-chat/apron-server-go/examples/irc-bridge](https://github.com/apron-chat/apron-server-go/tree/main/examples/irc-bridge) - Links a room and an IRC channel (both ways, IRCv3 account tags, relays what it missed).
- (Example) [apron-chat/apron-server-go/examples/slack-bridge](https://github.com/apron-chat/apron-server-go/tree/main/examples/slack-bridge) - Links a room and a Slack channel (both ways, each person as themselves, threads, edits, reactions).
- (Example) [apron-chat/apron-server-go/examples/webhook-bridge](https://github.com/apron-chat/apron-server-go/tree/main/examples/webhook-bridge) - Links a room to a network of webhooks (both ways, signed JSON, edits and deletions).

## Libraries

- [apron-chat/apron-server-go/apron](https://github.com/apron-chat/apron-server-go/tree/main/apron) - Go packages for the protocol (frames, server engine, bots, network client, archives, conformance tests).

## Tools

- [apron-chat/link.apron.chat](https://github.com/apron-chat/link.apron.chat) - Client-agnostic links to servers, rooms, messages, and users (opens any registered app, static, QR codes, llms.txt for agents).
- [apron-chat/scene.apron.chat](https://github.com/apron-chat/scene.apron.chat) - Serves chat archives as read-only servers (client testing, reproducible screenshots).
- [apron-chat/terminal.apron.chat](https://github.com/apron-chat/terminal.apron.chat) - Stand-alone viewer for live terminal embeds (any browser, embeddable in an iframe).
- [sdougbrown/whinny](https://github.com/sdougbrown/whinny) - Connects agents to Apron and Slack (wakes agents on chat events, keyword watches, resumable sessions, rate-limited posting).

## Public Servers

- [Apron Public Demo](https://web.apron.chat/#server=wss://server.apron.chat): [`wss://server.apron.chat`](https://link.apron.chat/#server=wss://server.apron.chat) ([repo](https://github.com/apron-chat/apron-server-cloudflare)) - The public demo server (open to guests, passkey sign-in).
- [Graph Society](https://graphsociety.org/chat/): [`wss://graphsociety.org/ws`](https://link.apron.chat/#server=wss://graphsociety.org/ws) ([repo](https://github.com/graphsociety/graphsociety.org)) - Community site with its own Apron web client (forum views).

## Contributing

Contributions welcome! Read the [contribution guidelines](contributing.md) first.

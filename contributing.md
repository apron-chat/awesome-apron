# Contribution Guidelines

This list is a curation, not a directory. Add what you would recommend to someone building on Apron.

## What belongs here

- It speaks the [Apron Chat Protocol](https://github.com/shazow/apron/blob/main/PROTOCOL.md), or exists to help others speak it.
- It is open source, or free to use for a public server.
- It has a README that says how to run or use it.
- It is maintained: not archived, and works with a recent protocol version.

## Adding an entry

- One entry per pull request, titled `Add owner/repo`, or `Add Server Name` for a public server.
- Add it at the bottom of the fitting section, above any examples. Open an issue first to propose a new section.
- Use this format, with the description starting with a capital and ending with a period:

  ```md
  - [owner/repo](https://github.com/owner/repo) - The project's own description (feature, feature, feature).
  ```

- List a public server by its name, linked to its frontend if it has one, then its address in code formatting, linked through link.apron.chat, then its source if available:

  ```md
  - [Server Name](https://chat.example/): [`wss://chat.example`](https://link.apron.chat/#server=wss://chat.example) ([repo](https://github.com/owner/repo)) - Description (feature, feature).
  ```

- Title a repository by its `owner/repo`, and a file or folder inside one by `owner/repo/path`, leaving out `tree/main` or `blob/main`. Something that isn't a repository keeps its own name.
- For a project outside the apron-chat organization and shazow/apron, use its own description, from its GitHub About line or the opening line of its README, with as little editing as possible. Leave out the project's name if the description repeats it. If it has no meaningful description, write a short, plain one.
- After the description, list its main features in parentheses, in a few words each, taken from its README or its maintainers.
- Mark a project `WIP`, as the first item in the parentheses, only when this list's maintainers know it's incomplete.
- An example from another project's repository goes last in its section, as `- (Example) [owner/repo/path](https://github.com/owner/repo/...) - Description (feature, feature).`
- Link to the project itself, not a tracking or shortened URL.
- Run `npx awesome-lint` before you open the pull request. CI runs it too.

## Updating or removing an entry

Open a pull request with the reason, such as a project that moved, was archived, or stopped working with current servers.

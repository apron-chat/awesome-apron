# Contribution Guidelines

This list is a curation, not a directory. Add what you would recommend to someone building on Apron.

## What belongs here

- It speaks the [Apron Chat Protocol](https://github.com/shazow/apron/blob/main/PROTOCOL.md), or exists to help others speak it.
- It is open source, or free to use for a public server.
- It has a README that says how to run or use it.
- It is maintained: not archived, and works with a recent protocol version.

## Adding an entry

- One entry per pull request, titled `Add Name of Project`.
- Add it at the bottom of the fitting section. Open an issue first to propose a new section.
- Use this format, with the description starting with a capital and ending with a period:

  ```md
  - [Name](https://link) - What it does, and why someone would pick it.
  ```

- Describe the project, not the list or your opinion of it. Don't repeat the name in the description.
- Link to the project itself, not a tracking or shortened URL.
- Run `npx awesome-lint` before you open the pull request. CI runs it too.

## Updating or removing an entry

Open a pull request with the reason, such as a project that moved, was archived, or stopped working with current servers.

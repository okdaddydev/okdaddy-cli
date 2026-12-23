# okdaddy

Install [okdaddy](https://okdaddy.dev) components and blocks into your project with the
[shadcn](https://ui.shadcn.com) CLI, and keep each item's prompt next to the code it generated.

> **Early release.** The okdaddy API is not public yet, so `login` and `add` cannot reach a
> server at the moment. This version reserves the name and lets you read the interface.

## Usage

No install needed:

```sh
npx okdaddy login
npx okdaddy add glow-button
```

## Commands

| Command | What it does |
| --- | --- |
| `okdaddy login` | Signs in. Prints a code and a URL; you approve it in the browser. |
| `okdaddy add <item>` | Installs an item through `shadcn` and saves its prompt to `.okdaddy/prompts/<item>.md`. Takes `--yes` and `--overwrite`. |
| `okdaddy prompt <item>` | Prints an item's prompt. |
| `okdaddy mcp` | Runs the MCP server on stdio, so a coding agent can search okdaddy and install items. An agent starts it; you do not run it by hand. |
| `okdaddy whoami` | Shows the signed-in account. |
| `okdaddy logout` | Forgets the saved token. |

`add` needs a `components.json` in the working directory. Run `npx shadcn@latest init` first if
there is none; okdaddy adds its own namespaced registry to that file.

## Environment

| Variable | Purpose |
| --- | --- |
| `OKDADDY_TOKEN` | Use this token instead of the saved login. Meant for CI. |
| `OKDADDY_API_URL` | API origin. Defaults to `https://api.okdaddy.dev`. |
| `OKDADDY_HOME` | Where credentials are kept. Defaults to `~/.okdaddy`. |
| `OKDADDY_WEB_URL` | Site the MCP server reads the catalog from. Defaults to `https://okdaddy.dev`. |

The login token is written to `~/.okdaddy/credentials.json` with file mode `0600`.

## Use it from an AI agent

The same package is an MCP server. In Claude Code:

```sh
claude mcp add okdaddy -- npx -y okdaddy mcp
```

Cursor, VS Code, Windsurf and Codex take the same server in their own config; the **Add to
agent** button on any item page shows the exact block. The agent then has four tools:
`search_items`, `get_item`, `get_prompt` and `get_files`. Searching and reading an item
need no account; the prompt and the files use your `okdaddy login`, and each item pulled counts
as one unlock.

## Requirements

Node.js 20 or newer.

## License

MIT

## Issues and questions

This repository is the public home of the `okdaddy` CLI: its documentation and its issue
tracker. Open an issue here for a bug, a confusing message, or a command you wish existed.
The CLI is built from the okDaddy monorepo and published to npm as
[`okdaddy`](https://www.npmjs.com/package/okdaddy).

- Site — [okdaddy.dev](https://okdaddy.dev)
- Docs — [docs.okdaddy.dev](https://docs.okdaddy.dev)
- Discord — [discord.gg/QHM6P8zG4](https://discord.gg/QHM6P8zG4)
- Security — write to support@okdaddy.dev, not a public issue

## Licence

MIT © okDaddy

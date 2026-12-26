# AGENTS.md

Short rules for AI agents. People follow the same rules. If this page and the documents disagree, the
documents win; then correct this page.

## What this is

An [MCP](https://modelcontextprotocol.io) server for [NetBox](https://netboxlabs.com/docs/netbox/): an AI assistant
reads and changes the records of machines and networks through it. A few general tools take the type of an object;
there is not one tool for each type.

What it offers: the [README](README.md). Do not copy versions into other pages.

## Who decides

The maintainer. Open an issue before you add a tool, a setting or a dependency.

## Neighbours

- [sluis](https://github.com/truvity/sluis) gives the sign-in. Its small proxy checks the token in front of this
  server. The server itself checks nobody, so its MCP endpoint listens on loopback only.
- [mcp](https://github.com/opwerm/mcp) holds what other MCP servers of the same maintainer share. This server does
  not use it.
- [netboxlabs/netbox-mcp-server](https://github.com/netboxlabs/netbox-mcp-server) is the one by NetBox Labs. It only
  reads. This one is our own code.

## Check

```sh
devbox run -- just check
```

It needs no NetBox and no account. CI runs the same recipe.

## How a change lands

- Branch from `master`, open a pull request. The job `build` must be green. Squash merge, no force push.
- A merge releases nothing. A release is a tag `v*`: it publishes the image and the chart.
- A test of a behaviour counts only after you have broken the thing it names and seen it fail.

## Only the maintainer

- Tags. Only 1.x and later: tags 0.x would overwrite charts of another repository.
- Changes to `LICENSE` and to `.github/workflows`.

## Never in this repository

- Host names, addresses, account names, tokens, real inventory data, also not in tests. Use example names.
- A way to write the types that let NetBox run code or call out (scripts, webhooks and the others in the README), or to
  read users and tokens. That list is a safety border, not a gap.

## Before you act, read the page

| Before you | Read |
|---|---|
| add a tool | [docs/development.md](docs/development.md#adding-a-tool) |
| change what may be written | [docs/architecture.md](docs/architecture.md#the-safety-boundary) |
| change how a request is served or a caller is checked | [docs/design/cimd-auth.md](docs/design/cimd-auth.md) |
| change the chart | [docs/development.md](docs/development.md#the-chart) |

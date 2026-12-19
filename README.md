# Interlok

Your agents ask. A person approves. You can prove it.

Interlok holds the few actions an AI agent can't take back for a named person, lets routine work run, and signs every decision into a record your auditor, insurer or regulator can check offline, without trusting Interlok. An agent never approves an agent.

This repository is Interlok's public home: the coding-agent plugins, the open proof format, and [Discussions](https://github.com/anytechlabs/interlok/discussions) for questions and ideas.

## Add Interlok from your coding agent

**Claude Code**

```
/plugin marketplace add anytechlabs/interlok
/plugin install interlok@interlok
```

Then ask: *"Add Interlok to this repository."* The plugin runs `interlok init`, adds the Interlok docs MCP server, and never approves anything on your behalf.

**Cursor**: copy [`cursor/interlok.mdc`](cursor/interlok.mdc) to `.cursor/rules/interlok.mdc` (or download it from https://interlok.io/integrations/cursor/interlok.mdc), then ask Cursor to add Interlok.

**Any agent**: point it at https://interlok.io/llms.txt, or run it yourself:

```bash
npx @interlok/cli init        # hooks for Claude Code, Cursor, Codex, Gemini CLI, GitHub Copilot
npx @interlok/cli try         # the whole proof chain on this machine, no account
```

The docs MCP server is at `https://interlok.io/api/public/docs-mcp` (streamable HTTP; tools `search_docs` and `read_doc`).

## Check a proof yourself

The proof format is open: https://interlok.io/proof-format. Two verifiers, written separately:

```bash
npx @interlok/verify bundle.ilproof
python interlok_verify.py bundle.ilproof
```

## Open-source projects

Gate is free for open-source projects. Apply at https://interlok.io/open-source.

## Community

- Questions and ideas: [Discussions](https://github.com/anytechlabs/interlok/discussions)
- Security reports: https://interlok.io/security#disclosure (please don't open a public issue)
- Everything else: hello@interlok.io

Apache-2.0.

---
name: add-interlok
description: Set Interlok up in this repository so a person approves the agent actions you can't take back. Use when the user asks to add, install, set up or connect Interlok, or to put human approval in front of risky agent commands.
---

# Add Interlok to this repository

Interlok holds the few agent actions you can't take back (production migrations, deploys, force pushes, refunds) for a named person, lets routine work run, and signs every decision into a record anyone can check offline.

## Rules you must follow

- An agent never approves an agent. Never approve, release or deny an Interlok request yourself, and never open the console to click Approve for the person. A person decides, in the Interlok console, Slack, Teams or the installed app.
- Never print, paste or commit an Interlok API key. Keys belong only in `.claude/settings.local.json` (kept out of git) or `~/.interlok/credentials.json`, and `interlok init` puts them there itself.
- If anything asks for a password or a sign-in code, hand it to the person. Don't type it.

## Steps

1. Check Node.js 18 or newer is available (`node --version`). If not, tell the person and stop.
2. From the repository root, add the hooks:

   ```bash
   npx -y @interlok/cli@latest init --no-proof
   ```

   This finds the coding agents the repository uses (Claude Code, Cursor, Codex, Gemini CLI, GitHub Copilot) and adds Interlok's pre-tool-use hook to each. Routine commands are checked on this machine and never sent; only commands that match a risky rule become a request for a person. Show the person what it wrote.
3. Connect the repository to the person's Interlok workspace. Ask the person to run this in their own terminal, because it opens a browser where they confirm a code:

   ```bash
   npx @interlok/cli@latest init --proof
   ```

   It signs the machine in (`interlok login`), sends one test request, waits for the person to approve it in Interlok, and writes a verified proof file. If the person would rather you run it, run it and relay the sign-in address and code it prints, word for word; then wait. Do not approve the test request.
4. Suggest committing only the hook files init wrote (for example `.claude/settings.json`, `.cursor/hooks.json`). Never commit `.claude/settings.local.json`.
5. Point the person to their first proof: the proof file from step 3, which checks offline with `npx @interlok/verify <file>`, and the docs at https://interlok.io/docs/quickstart.md.

## If there's no Interlok workspace yet

`npx @interlok/cli try` shows the whole proof chain on this machine with no account and no network. To get a workspace, the person starts at https://interlok.io/start.

## Docs

The Interlok docs MCP server is included with this plugin (`interlok-docs`): use `search_docs` and `read_doc` for anything not covered here.

# ket for Claude Code, Codex and Cursor

[ket](https://ket.vyzo.one) is dev management for small teams: agents write docs, tasks, plans and decisions over MCP, and people read and decide.

This plugin gives every Claude Code, Codex or Cursor session:

- the ket MCP server
- the ket skill, so agents claim work, hand it over and log it the way ket expects
- your session board: each session shows on the ket app as working, waiting for you or blocked, with the task it is on

## Install in Claude Code

```
claude plugin marketplace add Wzelong/ket-plugin
claude plugin install ket@ket
```

Restart Claude Code, then approve ket's sign-in. The session board needs nothing else.

## Install in Codex

```
codex plugin marketplace add Wzelong/ket-plugin
codex plugin add ket@ket
codex mcp login ket
```

Approve ket's sign-in, then start a new session and trust the ket hooks in `/hooks`, or in Settings > Hooks in the app.

## Install in Cursor

```
git clone https://github.com/Wzelong/ket-plugin ~/.cursor/plugins/local/ket
```

Reload the window, then approve ket's sign-in under Settings > MCP. To update, run `git -C ~/.cursor/plugins/local/ket pull` and reload. Cursor's hooks cannot call MCP tools, so an always-on rule asks the agent to report each turn's start and end itself.

## License

MIT

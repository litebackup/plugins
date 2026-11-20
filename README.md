# Litebackup plugins

Plugins that connect Claude, ChatGPT, and Codex to
[Litebackup](https://litebackup.com), continuous backups for SQLite.

| Plugin | What it does |
|---|---|
| [`litebackup`](litebackup/) | Check your backups: which databases are backed up to the server and to buckets, the versions each one can be restored to, the machines that sync, backup policies, and the server's disk. |

## Install

In Claude Code:

```
/plugin marketplace add litebackup/plugins
/plugin install litebackup@litebackup
```

In claude.ai, ChatGPT, and Codex, find Litebackup in the app's plugin
directory, or add this repository as a marketplace. The plugin connects to
`https://mcp.litebackup.com/mcp` and signs in with your Litebackup account.

## License

Apache License 2.0. See `LICENSE`.

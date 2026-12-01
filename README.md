# Litebackup plugins

Use Claude, ChatGPT, or Codex to work with your SQLite databases.
[Litebackup](https://litebackup.com) adds continuous backups, live read replicas,
and automatic failover while your app keeps its SQLite driver.

| Plugin | What it does |
|---|---|
| [`litebackup`](litebackup/) | Check which databases have reached your bucket, find a version to restore, or query rows in Live or a backup. Writes require permission and apply to Live. |

## Install

In Claude Code:

```
/plugin marketplace add litebackup/plugins
/plugin install litebackup@litebackup
```

The connector is available at `https://mcp.litebackup.com/mcp`. In a client
that supports remote MCP servers, add that URL and sign in with your
Litebackup account.

## License

Apache License 2.0. See `LICENSE`.

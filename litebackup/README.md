# Litebackup

Check backups and query rows in live SQLite databases or retained backup versions
from Claude, ChatGPT, or Codex. [Litebackup](https://litebackup.com) adds continuous
backups, live read replicas, and automatic failover to the SQLite files your app uses.

## What it does

- Lists your databases with the newest version on the server and in buckets,
  and which ones are behind or overdue.
- Lists the versions a database can be restored to, and gives the
  `litebackup restore` command for the one you pick, or `litebackup revert`
  to roll the database back to it.
- Shows which machine writes a database, the machines that sync, the backup
  policies, the users and invites, and the server's disk and free-space reserve.
- For admins: undeletes a deleted database before it is purged, and creates
  or revokes invite links for new users. These need the "allow changes" permission when
  you connect.

Use `read_sql` to read rows from a live database or a retained backup version.
With write permission, `write_sql` can change live rows and tables in your
namespace. Restoring a file runs on the machine that holds the database.

## Use it

In Claude Code, install it with:

```
/plugin install litebackup --marketplace litebackup/plugins
```

In other clients that support remote MCP servers, add
`https://mcp.litebackup.com/mcp` and sign in with your Litebackup account.
The sign-in page lists the permissions the client requests. Try one of these questions.

- "Are all my databases backed up to a bucket?"
- "Which versions of app.db can I restore from yesterday afternoon?"
- "How much free space is left on my Litebackup server?"

The skills in this plugin tell the assistant how to check backup health
(`check-backups`), find a version to restore (`find-a-version`), and get
started (`connect-litebackup`).

## What it sends and where

The plugin has one connector, the Litebackup MCP server at
`https://mcp.litebackup.com/mcp`. It runs no programs on your computer and
contacts no other service.

- Your app sends each tool call, with the arguments the assistant chose (such
  as a database name, SQL statement, or bound parameters), to `mcp.litebackup.com`, which passes
  it to your Litebackup instance.
- The instance answers with backup information: database names, version
  numbers and times, machine labels, user emails and invites (admins only), policy
  settings, and disk sizes. SQL queries also return column names and row values to your app.
- Sign-in uses OAuth through `api.litebackup.com`. Your app keeps the access
  token; you can revoke it from your Litebackup account at any time.

Litebackup keeps a log of each call (time, tool, instance, and account) to
operate and secure the service. See the
[privacy policy](https://litebackup.com/privacy).

## Support

[litebackup.com/support](https://litebackup.com/support) and the
[MCP documentation](https://litebackup.com/mcp).

## License

Apache License 2.0. See `LICENSE`.

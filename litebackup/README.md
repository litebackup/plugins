# Litebackup

Check your Litebackup SQLite backups from Claude, ChatGPT, or Codex.
[Litebackup](https://litebackup.com) backs up SQLite databases continuously,
first to a Litebackup server and then to your own buckets. This plugin
connects to the Litebackup instances on your account and answers questions
about their backups.

## What it does

- Lists your databases with the newest version on the server and in buckets,
  and which ones are behind or overdue.
- Lists the versions a database can be restored to, and gives the
  `litebackup restore` command for the one you pick.
- Shows which machine writes a database, the machines that sync, the backup
  policies, the users, and the server's disk and free-space reserve.
- For admins: undeletes a deleted database before it is purged, and creates
  invite links for new users. These need the "allow changes" permission when
  you connect.

It does not restore, delete, or purge databases, change backup policies, or
read the contents of your databases. Restoring runs on the machine that holds
the database.

## Use it

In Claude Code, install it with:

```
/plugin install litebackup --marketplace litebackup/plugins
```

In other apps, add it from the plugin directory. Then connect Litebackup when your app asks. You sign in
with your Litebackup account; the sign-in page lists what the connection may
do. Then ask, for example:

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
  as a database name or a name prefix), to `mcp.litebackup.com`, which passes
  it to your Litebackup instance.
- The instance answers with backup information: database names, version
  numbers and times, machine labels, user emails (admins only), policy
  settings, and disk sizes.
- Sign-in uses OAuth through `api.litebackup.com`. Your app keeps the access
  token; you can revoke it from your Litebackup account at any time.

Litebackup keeps a log of each call (time, tool, instance, and account) to
operate and secure the service. See the
[privacy policy](https://litebackup.com/privacy).

## Support

[litebackup.com/support](https://litebackup.com/support) and the
[MCP documentation](https://litebackup.com/docs/mcp).

## License

Apache License 2.0. See `LICENSE`.

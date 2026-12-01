---
name: find-a-version
description: Find the version of a SQLite database to restore with Litebackup, and give the exact restore or revert command. Use when the user lost data, made a bad migration or delete, wants a database as it was at a point in time, or asks what versions of a database exist.
---

# Find a version to restore

The plugin lists versions; it does not restore them. Restoring runs on the
machine that holds the database, with the `litebackup` command, and writes a
new file next to the current one. It never overwrites.

## Steps

1. If the account has more than one instance, call `list_instances` and ask
   which one, unless the user named it.
2. If the user did not give the exact database name, call `list_databases`
   with a prefix from what they said, and ask them to pick one.
3. Work out the moment they want, such as "before 14:00 today" or "before the
   migration". Ask for the time zone if it matters and is unclear.
4. Call `list_database_versions` for the database. Follow `next` until you
   pass the moment they want. Pick the newest version at or before it.
5. Tell them the version number and its time. Mention the version before and
   after it, so they can choose another.
6. Say whether the bucket holds the version: `archived` is when the primary
   bucket's object of it was recorded. Without it, the primary bucket does
   not hold the version: most such versions were synced between archive
   passes and restore only until history pruning removes them from the
   server's disk, though one kept in a bucket the database used before still
   restores from there.

## Restore command

Give the command to run on the machine that holds the database:

```
litebackup restore <name> <new-file> --version <number>
```

or, by time:

```
litebackup restore <name> <new-file> --time <RFC 3339 time>
```

Suggest an absolute path beside the original, such as
`/var/lib/app/app-restored.db`; the path must be absolute.
Restore checks the file with `quick_check` before it reports success. Tell
them to compare it with the current database before they roll it back.

## Roll back

To roll back, revert. On the machine that writes the database, with the
app's SQLite connections closed:

```
litebackup revert <name> --version <number>
```

It publishes that version's content again as a new newest version, so every
later version stays restorable. It refuses an open file (`still_open`), a
replica or a failover standby, and a file holding writes the server does not
have yet (`conflict`), which it leaves as it is.

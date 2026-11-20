---
name: find-a-version
description: Find the version of a SQLite database to restore with Litebackup, and give the exact restore command. Use when the user lost data, made a bad migration or delete, wants a database as it was at a point in time, or asks what versions of a database exist.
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

## Restore command

Give the command to run on the machine that holds the database:

```
litebackup restore <name> --version <number> --to <new-file>
```

or, by time:

```
litebackup restore <name> --time <RFC 3339 time> --to <new-file>
```

Suggest a new file name beside the original, such as `app-restored.db`.
Restore checks the file with `quick_check` before it reports success. Tell
them to compare it with the current database before they replace anything.

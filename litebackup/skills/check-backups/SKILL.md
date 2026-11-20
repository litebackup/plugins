---
name: check-backups
description: Check whether Litebackup has the user's SQLite databases backed up. Use when the user asks if their backups are working, if a database is safe, why a database is behind, or for a health check of their Litebackup server, its buckets, its disk, or its machines.
---

# Check backups

Litebackup keeps each version of a database on the server first, then copies
it to the instance's buckets after the archive delay. `synced_server` is the
newest version on the server and `synced_cloud` the newest in a bucket; a
version number of 0 means there is none yet.

## Steps

1. If the account has more than one instance, call `list_instances` and ask
   which one, unless the user named it. Pass `instance` to every later call.
2. Call `show_server`. If `configured` is false, say so, give the
   `setup_url`, and stop: nothing is backed up until setup is finished.
3. Call `list_databases` with the user's prefix, if they gave one. Follow
   `next` until there are no more pages, or until you have 200 databases,
   and say how many you did not check.
4. Put each database in one of three states:
   - **Never backed up:** `synced_server.version` is 0. No machine has
     synced it, so there is no backup anywhere. List these first, with when
     the database was created.
   - **Only on the server:** `synced_cloud.version` is below
     `synced_server.version`. With `archive_due` in the future it is waiting
     for the archive delay, which is expected; with `archive_due` in the
     past it is overdue, so list it next.
   - **Backed up to a bucket:** `synced_cloud.version` is above 0 and equal
     to `synced_server.version`.

   Then, for any state:
   - No `synced_server` time in the last day for a database the user
     expects to change: its machine may have stopped syncing.
5. If the user is an admin, call `show_disk_usage` (it refuses other
   users). Report free space against `reserve_bytes`. Below the reserve, the
   server refuses new uploads.
6. If any database looks stopped, call `list_machines` and report machines
   whose `last_seen` is old.

## Answer

Start with one sentence: backed up, waiting, or needs attention. A database
that was never backed up always needs attention. Then list
only the databases that need attention, each with its name, the two
versions, and the times. Give sizes in GB or MB and times in the user's
words ("3 hours ago"). Do not paste raw JSON.

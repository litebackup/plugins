---
name: check-backups
description: Check whether Litebackup has the user's SQLite databases backed up. Use when the user asks if their backups are working, if a database is safe, why a database is behind, or for a health check of their Litebackup server, its buckets, its disk, or its machines.
---

# Check backups

Litebackup keeps each version of a database on the server first, then copies
it to the instance's buckets after the archive delay. A database is safe in a
bucket once its `synced_cloud` version is at or near its `synced_server`
version.

## Steps

1. If the account has more than one instance, call `list_instances` and ask
   which one, unless the user named it. Pass `instance` to every later call.
2. Call `show_server`. If `configured` is false, say so, give the
   `setup_url`, and stop: nothing is backed up until setup is finished.
3. Call `list_databases` with the user's prefix, if they gave one. Follow
   `next` until there are no more pages, or until you have 200 databases,
   and say how many you did not check.
4. For each database, compare `synced_server` with `synced_cloud`:
   - Equal versions: backed up to a bucket.
   - `synced_cloud` behind, with `archive_due` in the future: waiting for
     the archive delay, which is expected.
   - `synced_cloud` behind, with `archive_due` in the past: overdue. List
     these first.
   - No `synced_server` time in the last day for a database the user
     expects to change: its machine may have stopped syncing.
5. If the user is an admin, call `show_disk_usage` (it refuses other users). Report free space against `reserve_bytes`. Below
   the reserve, the server refuses new uploads.
6. If any database looks stopped, call `list_machines` and report machines
   whose `last_seen` is old.

## Answer

Start with one sentence: backed up, waiting, or needs attention. Then list
only the databases that need attention, each with its name, the two
versions, and the times. Give sizes in GB or MB and times in the user's
words ("3 hours ago"). Do not paste raw JSON.

---
name: connect-litebackup
description: Set up the Litebackup plugin after installing it. Use when the user has just installed Litebackup, asks how to connect it, or asks what it can do.
---

# Connect Litebackup

1. The Litebackup connector signs in with the user's Litebackup account. The
   sign-in page describes the access it requests. Read access can return rows
   from live databases and backups. Write access can change live data. Admins
   with write access can also undelete databases and manage invite links.
2. Once connected, call `list_instances`. If there are none, the account has
   no Litebackup instance yet; point the user to https://litebackup.com/docs.
3. Call `show_server` for each instance and report its name, its version,
   and whether setup is finished.
4. Tell the user, in three short lines, what they can ask:
   - "Are my databases backed up to a bucket?"
   - "What versions of app.db can I restore from yesterday afternoon?"
   - "Which machines have stopped syncing?"

If a tool answers that the user is not a user of an instance, an admin of
that instance has to invite them first.

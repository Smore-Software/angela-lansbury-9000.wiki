<img width="474" alt="image" src="https://github.com/calebdinsmore/angela-lansbury-9000/assets/8718319/47b31a35-d4a3-40be-9689-ed51f5ce0aa1">


## /channel-auto-delete config

> Note: rerunning this in the same channel will overwrite the channel's configuration. You don't need to run `/auto-delete stop` before running this to reconfigure a channel.

**Arguments**:
- `delete` (One of: "all", "photo", "text")
  - Determines what messages to automatically delete. Selecting "photo" will only delete messages with photo attachments or embeds, "text" only messages containing just text, and "all" is self-explanatory.
- `delete_after`
  - Amount of time in **minutes** to allow a message to remain before deleting.

## /channel-auto-delete stop

Stops auto-deletions in the current channel.




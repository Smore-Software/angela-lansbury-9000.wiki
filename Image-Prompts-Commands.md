<img width="517" alt="image" src="https://github.com/calebdinsmore/angela-lansbury-9000/assets/8718319/264b8c99-b5fd-456b-892d-590f74b44a0f">

These commands enable users to have more control over Angela's image prompt behavior and cut down on the frequency of Angela's prompting.

## /image-prompts set-enabled

Enable or disable Angela's prompts for images you submit. Note that this does not disable the feature globally–only on a per-user basis.

**Arguments:**
* `enabled`
  * Options: ✅, ❌

## /image-prompts add-channel-default

Configure default deletion behavior for a specific channel. An example use case for this is to set Angela to keep all your images posted in a memes channel and/or to set her to delete all your images in a baby pictures channel.

**Arguments:**
* `channel`
  * Options: any channel in the current server
* `delete-after`
  * Options: 1d, 7d, 14d, 30d, keep

## /image-prompts reset-channel

Remove any channel default configuration set up in the `add-channel-default` command above.

**Arguments:**
* `channel`

## /image-prompts show-settings

Display any settings you've configured using any of the above commands.


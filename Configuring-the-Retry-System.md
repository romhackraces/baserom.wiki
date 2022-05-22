The [retry_config](https://github.com/romhackraces/baserom/tree/main/common/retry_config) folder in the UberASM folder has all the settings for the retry system, but the two main ones will be:

    settings.asm 
    tables.asm 

Additional documentation for the retry system will be in [Help](https://github.com/romhackraces/baserom/tree/main/Docs/retry_docs). 

**IMPORTANT: You must reapply UberASM every time you make configuration changes to the retry system.**

## Changing the Prompt Visuals

By default, the RHR baserom uses the minimal style retry.

![Retry System Without Box](https://i.imgur.com/qtGU3bA.png)

If you would like to change the Retry System's prompt visuals, in `settings.asm`, you can change `!no_prompt_box` to re-enable the black box and `!no_exit_option` to show the exit option.

## Changing to Fast (Instant) Retry or No Retry

Within `settings.asm` you can also change the prompt type with the `!default_prompt_type` option (currently set to 1) with the following configuration options:

    0 = prompt & play the vanilla death song when players die.
    1 = prompt & play only the sfx when players die (music won't be interrupted).
    2 = no prompt & play only the sfx (the fastest option; like "yes" is chosen automatically). 
        In this option, you can press start then select to exit the level.
    3 = no retry prompt/respawn (as if "no" is chosen automatically, use this if you only want the multi-midway feature).
---
name: change-every-email
description: Change something in all the emails of an online store on Flow House at once, such as a sale strip in every flow, the footer, or a coupon that changed. Use when the person asks to announce a sale in the automations, to put in or take out a banner, to update the footer everywhere, or to replace a code or a sentence in every message.
---

# Change every email at once

Nobody should open thirty emails to change one line. Pick the right tool, show what will change, and do it after the yes.

## Which way

- **The same piece in many emails**, such as a sale strip, a shipping notice or a footer: a universal block. It is the same everywhere, and changing it changes all of them.
- **A code, a date or a sentence that is already written**: find it and replace it.

## A strip or a footer

1. Call `list_saved_blocks`. If there is already one for this, change it instead of making another.
2. Agree on the words. One short line for a strip, up to 45 characters: the offer and when it ends. Use only offers that the person says or that `get_brand` has.
3. Save it with `save_universal_block`. For a sale, fill in `show_from` and `show_until`: outside those dates the emails go out without it, and nobody needs to remember to take it out.
4. Put it in the emails with `place_universal_block`. A strip goes at the start, a footer at the end. "flows" covers every automation at once.
5. The first call changes nothing. Say in one or two lines how many emails get it, and that the flows that are on start sending it right away. Wait for the yes, and call again with `confirm`.

To end it early, use `place_universal_block` with `take_out_of`. To change the words later, `save_universal_block` with the same id changes every email together.

## A code or a sentence that changed

1. Call `find_in_messages` with the text exactly as it is written, and say where it is.
2. Ask what goes in its place, if the person did not say. For a coupon, remember that the new code has to work in the store first.
3. Call `replace_in_messages`. The first call shows the before and the after of each place. Read a few, and warn if a sentence would sound wrong.
4. After the yes, call it again with `confirm`. To change only some places, send their ids in `only`.
5. Say how many texts changed, and that it can be undone for 30 days.

What has already gone out does not change, and neither does an A/B test that is running.

Answer in the language the person is using, and write in the language that `get_brand` returns.

If an answer says that this connection does not have a permission yet, show the person where to turn it on, which came with the answer. Say what it allows, and go on with what can be done without it.

If the Flow House tools are not available, say that Flow House still needs to be connected: in Claude, open Plugins, open Flow House, and connect it in the Connectors tab. Someone who has no account yet can create one for free on the Flow House site.

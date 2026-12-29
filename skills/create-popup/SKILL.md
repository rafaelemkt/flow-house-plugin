---
name: create-popup
description: Create or change a sign-up pop-up, form or bar for the site of an online store on Flow House, in the look of the brand. Use when the person asks for a pop-up, a form that collects emails or phone numbers, a welcome or exit offer, a coupon for new people, or wants more sign-ups from the site.
---

# Create a pop-up

One offer, one request, and as few words as possible.

## Steps

1. Call `list_popups` to see what is already on the site and how many people sign up in it. Two pop-ups that show at the same moment get in each other's way.
2. Call `get_brand` for the photos, the facts and the voice, and `list_coupons` for the coupons that exist.
3. Agree on what people get for signing up. Never invent a discount. For a code that is different for each person, use one from `list_coupons`, or offer to make one with `create_coupon`.
4. Create it with `create_popup`. It is created turned off.
5. Give the person what came in `see_it`: it opens their own site with the pop-up, before anybody else can see it. Read `to_review` and say what still needs a check.
6. Ask if you should put it on the site. If yes, use `set_popup_status`: the first call only says what would happen, and the second one takes the `confirm` code, after a clear yes.
7. Check with `list_flows` if a welcome flow is waiting for who signs up. If there is none, offer to create one that delivers what the pop-up promised.

## What works

- A title of up to 8 words about what the person gets, one short sentence, the email, and a button that says what happens.
- A discreet way out, such as "No, thanks".
- Showing it after 5 to 10 seconds, or halfway down the page. On the phone, after some scrolling.
- Leaving out who is already a contact, and waiting some days before showing it again to who closed it.
- One question with two or three answers, after the email, when the answer will change what the person receives. Save it, so it can start a flow or build a segment.
- Asking for the phone number in a step of its own, after the email.

## Changing one that exists

Open it with `get_popup`, which gives the codes of the blocks, and change it with `update_popup`. If it is already on the site, the site keeps the old version until the new one is published with `set_popup_status`.

Write it in the language that `get_brand` returns. Talk with the person in the language they are using.

If an answer says that this connection does not have a permission yet, show the person where to turn it on, which came with the answer. Say what it allows, and go on with what can be done without it.

If the Flow House tools are not available, say that Flow House still needs to be connected: in Claude, open Plugins, open Flow House, and connect it in the Connectors tab. Someone who has no account yet can create one for free on the Flow House site.

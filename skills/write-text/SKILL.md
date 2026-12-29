---
name: write-text
description: Write a text message (SMS) campaign for an online store on Flow House and save it as a draft. Use when the person asks for an SMS, a text to customers, a last-day reminder, or a shorter version of an email for the phone.
---

# Write a text message

A text is read in seconds and costs per message. Say one thing, and make it easy to act.

## Steps

1. Call `get_store` and look at how many people accept texts. If nobody does, say so, and suggest an email or a pop-up that asks for the phone number.
2. Call `get_brand` for the facts, the pages and the coupons.
3. Choose who gets it, with `list_segments` and `count_people`. Texts work best with people who bought, or who asked to be told.
4. Write it and save it with `create_sms_draft`.
5. The text shows up in a card in the conversation, with who gets it and how many characters it has, so do not write it again. Say why this text and this group in a line or two. Ask what to change, and use `update_sms_draft` for that. In a place without cards, include the text, how many people get it and where to open it.

## How to write it

- Start with the name of the store, so the person knows who is writing.
- One offer or one piece of news, one page to open, and how to stop: "Reply STOP to opt out."
- Stay under 160 characters, with the page and the way to stop included. Longer texts cost more. So do emoji, accents and photos, so use them only when they earn it.
- Suggest a time between 10 am and 8 pm where the customers live.
- Use only offers that exist. Never invent a deadline.

Example: "Copperjay: the Saturday roast is back. Order by Thursday, 5 pm, and it ships fresh." After it come the page of the roast and "Reply STOP to opt out."

It is saved as a draft, and nothing goes out. When the person wants to schedule or send it, follow the send-campaign skill. Answer in the language the person is using, and write the text in the language that `get_brand` returns.

If the Flow House tools are not available, say that Flow House still needs to be connected: in Claude, open Plugins, open Flow House, and connect it in the Connectors tab. Someone who has no account yet can create one for free on the Flow House site.

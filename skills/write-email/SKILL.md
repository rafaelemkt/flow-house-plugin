---
name: write-email
description: Write an email campaign for an online store on Flow House, in the store's own brand, and save it as a draft. Use when the person asks for an email, a newsletter, a launch, a sale announcement, a win-back message or a change in one of those drafts.
---

# Write an email

Write one email that sells one idea, and leave it as a draft for the owner to review.

## Steps

1. Call `get_brand`. Everything you say about the store comes from there or from the person. If the store has not finished its setup, show the person where to finish it, which came with the answer, and stop.
2. If the person did not say what the email is about, suggest three ideas in one line each, taken from the products, the calendar (`get_calendar`) and what already sold (`get_results`). Wait for the choice.
3. Choose who gets it. Look at `list_segments`, and use `count_people` to check a group before suggesting it. Say in one line why this group.
4. Read the email craft guide, in the references folder of this skill, then write. If the email needs a product that is not in the brand, find it with `list_products`. To show a whole collection, give its address in the products block, and each email goes out with what is in stock that day. If it needs a photo from the store's site, add it with `add_image`.
5. Save it with `create_email_draft`. Use `blocks` for a designed email. Use `letter` when it should read like a note from the founder: a thank you, a question, a win-back. When the person wants the look of a saved template, find it with `list_templates` and send its id in `template`. If `get_brand` brought `email_kinds`, send in `kind` the one this email honestly is: people who turned that kind off are left out.
6. Read `to_review` in the answer. Fix what you can with `update_email_draft`, and tell the person about the rest.
7. The email itself shows up in a card in the conversation, with its subject and who gets it, so do not write its text again. Reply in up to three lines with what you chose and why, and what is left to check. Ask what to change. In a place without cards, include the subject, the preview line, how many people get it and where to open it.

For changes, use `update_email_draft` with only the fields that change. If somebody already edited the email inside Flow House, its content cannot be replaced from here: tell the person what to change, or work on a copy, with `copy_campaign`.

If the person likes a design and wants to use it again, save it with `save_template`.

## Rules

- Never invent a price, a discount, a review, a deadline, a stock level or a result. If a fact would make the email better and it is not in the brand, ask for it.
- Show a coupon only when it already exists in the store. When there is one, say it at the top of the email.
- Write in the language that `get_brand` returns, even if the conversation is in another one.
- It is saved as a draft, and nothing goes out. When the person wants to test, schedule or send it, follow the send-campaign skill.

If the Flow House tools are not available, say that Flow House still needs to be connected: in Claude, open Plugins, open Flow House, and connect it in the Connectors tab. Someone who has no account yet can create one for free on the Flow House site.

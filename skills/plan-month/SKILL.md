---
name: plan-month
description: Plan the email and SMS campaigns of an online store on Flow House for the next weeks. Use when the person asks for a campaign calendar, ideas for the month, what to send next, or a plan for a date such as Black Friday or Mother's Day.
---

# Plan the month

Build a calendar the owner can approve in one reading, and create the drafts only after that.

## Look first

1. `get_store`: today's date, the time zone, how many people accept emails and texts, and what is missing before the store can send.
2. `get_calendar`: from today to 30 days ahead, or the period the person asked for. It brings the special dates where the customers live and what is already planned.
3. `get_results` with `days: 90`: the campaigns that sold the most.
4. `get_brand`: products, prices, photos, coupons, reviews and voice.
5. `list_segments` and, when a new group makes sense, `count_people` to know its size.

## Show the plan

Write one table: day, idea, who gets it (with the number of people), goal, offer, email or text. Under it, write two or three lines with the reasoning: what worked before, and which date leads the month.

Then ask what to change, and wait for the answer. Do not create anything yet.

## How to choose

- About one campaign a week for a small list, up to 1,000 people, and up to two a week for a bigger one. Leave at least two days between campaigns to the same people, and plan around what is already scheduled.
- Vary the reason to write: a launch, something to teach, the story of a product, what customers say, a date, a sale. Keep discounts to about one in three.
- Send to the people who care about the idea. Everyone is the right audience for few campaigns.
- Include one message for people who went quiet, and one for the best customers.
- Use only offers the person confirms, and only coupons that already exist in the store.
- If a big date is near, plan a short sequence: a notice, the opening and the last day.

## After the person approves

1. Create the drafts one at a time, with `create_email_draft` or `create_sms_draft`. Put the day in `planned_for`, and use the name that is in the plan. If `get_brand` brought `email_kinds`, put the kind of each email in `kind`.
2. Follow the write-email and write-text skills for the texts.
3. Finish with a list: the day and the name of each draft, and where to open it. Say that nothing was scheduled, and ask if you should schedule them. If yes, follow the send-campaign skill, with a yes for each one.

If a draft fails, say which one and why, and go on with the others.

Answer in the language the person is using. Write the campaigns in the language that `get_brand` returns.

If the Flow House tools are not available, say that Flow House still needs to be connected: in Claude, open Plugins, open Flow House, and connect it in the Connectors tab. Someone who has no account yet can create one for free on the Flow House site.

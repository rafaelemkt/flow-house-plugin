---
name: store-report
description: Report on how an online store is doing with its email and SMS on Flow House. Use when the person asks how the week, the month or a campaign went, what sold, what got worse, why sales or clicks changed, or wants a weekly or monthly report.
---

# Store report

Give the owner a report that takes a minute to read and ends in one thing to do.

## Steps

1. Choose the period. "This week" is `days: 7`, "this month" is `days: 30`. When the person names dates, use `from` and `to`. With no period, use 30 days and say so.
2. Call `get_results` for that period. It already brings the period before, so one call is enough.
3. Call `list_flows` with the same number of days, to see which automations sold and which are off.
4. If one campaign or flow stands out, for good or bad, open it with `get_campaign` or `get_flow` and look for the reason: who got it, the subject, the offer, what got the most clicks. When the person asks about one campaign, find it by name with `list_campaigns` and open it.
5. For one number over time, or one number split by channel, by campaigns and flows, or by message, use `get_metric`. It answers questions such as which message brought the most orders this month.
6. Write the report.

## The report

- Start with one sentence that answers the question: up or down, by how much, and the main reason.
- `get_results` also draws a card in the conversation, with the sales, the chart of the days, the clicks and what sold the most. The person already sees it, so do not repeat those numbers. Follow it with a small table of what the card does not show, with this period, the period before and the change: emails sent, click rate, open rate, unsubscribe rate, people who left the list.
- `next_to_other_stores` puts the clicks and orders of the store next to the average online store. When the person asks if the numbers are good, answer with it. Otherwise, bring it up only when something is below the average, in one line.
- In a place without cards, start the table with store sales, sales from Flow House, share of the store's sales and people who joined the list.
- **What sold**: up to three lines. Each one has the name, the money it brought and why it worked.
- **What needs care**: up to three lines.
- **Do this next**: one thing only, the one worth the most, with the reason. Offer to do it now: a campaign, a fix in a flow, a pop-up or a segment.
- End with where to see it in Flow House, from `open`.

## Rules

- Use only numbers that came from the tools, in the store's currency. When a number is missing, say it is not there yet.
- With fewer than 200 emails sent or fewer than 5 orders in the period, say the sample is small, and do not draw conclusions from the rates.
- Some mail apps open messages on their own, so trust sales and clicks before opens.
- A sale counts for the last message the person opened or clicked before buying. Say this if the person asks why the totals differ from Shopify or another tool.
- Answer in the language the person is using.

If the Flow House tools are not available, say that Flow House still needs to be connected: in Claude, open Plugins, open Flow House, and connect it in the Connectors tab. Someone who has no account yet can create one for free on the Flow House site.

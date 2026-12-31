---
name: check-flows
description: Review the automations (flows) and pop-ups of an online store on Flow House and say what to fix first. Use when the person asks about welcome, abandoned cart, checkout, post-purchase or win-back emails, why an automation sells little, what is missing, or how to grow the list.
---

# Check the flows

Automations bring money every day, so a small fix here is worth more than a new campaign. Find the few changes that matter.

## Steps

1. Call `list_flows` with `days: 90`, and `list_popups`.
2. Open each flow that is on with `get_flow`. Look at the waits, the number of messages, the subjects, the texts and the numbers of each message.
3. Compare with the five that most stores need: welcome, abandoned cart or checkout, viewed a product and left, after the purchase, and people who went quiet. Note which are missing or off.
4. Write the review, and offer to make the first fix now.

## The review

- One sentence: how much the flows sold in the period, and the biggest gap.
- A table: flow, on or off, messages, sales, and what to do. Put the missing ones in it too.
- **Fix first**: up to five changes, the one worth the most first. For each, say where it is, what is wrong, and the new version, written out.

## What to look for

- A cart or checkout flow that waits more than four hours for the first message.
- A welcome that takes more than a few minutes to arrive, or does not deliver what the pop-up promised.
- One message where two or three would work: a reminder, an answer to the most common doubt, and the last call.
- A discount in the first message, when a reminder would do.
- A message that many people open and few click: the button or the offer is the problem. Few opens: the subject is.
- Flows for customers who already bought that still talk like the first visit.
- A pop-up with many views and few sign-ups: say what a better offer or a shorter form would be.

With fewer than 100 messages sent in a flow, say that there is little data and judge the text, not the rates.

## Rules

- Change something only after the person agrees with it. Then use `update_flow_message` for one email or text, `update_flow` for the waits, the splits or the start, and `update_popup` for a pop-up. What is missing is made with the create-flow and create-popup skills.
- When only one message is the problem, it can be turned off alone, with `off` in `update_flow_message`: people pass through it, and the rest of the flow goes on. Offer this before pausing the whole flow.
- A change in a flow that is on is live at once. The tool says what would change and brings a code: show it, wait for a yes, and call again with `confirm`.
- Use only facts from `get_brand` in the texts you suggest.
- Answer in the language the person is using, and write the messages in the language that `get_brand` returns.

If an answer says that this connection does not have a permission yet, show the person where to turn it on, which came with the answer. Say what it allows, and go on with what can be done without it.

If the Flow House tools are not available, say that Flow House still needs to be connected: in Claude, open Plugins, open Flow House, and connect it in the Connectors tab. Someone who has no account yet can create one for free on the Flow House site.

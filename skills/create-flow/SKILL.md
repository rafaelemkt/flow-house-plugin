---
name: create-flow
description: Build or change an automation (flow) of an online store on Flow House, with its emails, texts, waits and splits. Use when the person asks to create a welcome, abandoned cart, post-purchase, win-back or birthday flow, to automate a message, to add or change a step, or to turn a flow on or off.
---

# Create a flow

Build the automation turned off, show it, and turn it on only when the owner says so.

## Steps

1. Call `list_flows`. If there is already a flow for the same moment, offer to improve it instead of making a second one. When the person looks after more than one store and another of them already has a good flow for this, offer `copy_to_store`: it arrives as a draft, with the brand of the new store.
2. Call `get_brand` for the facts, the products, the photos and the voice. When the flow starts with a tag, a list, a segment or an event of the store, or only for one collection, call `describe_audience` too, because it has their exact names.
3. Tell the person the plan in a few lines: what starts it, each message, and the waits. Ask if it is right. If the person already described all of it, go on.
4. Create it with `create_flow`. Follow the write-email and write-text skills for the messages.
5. Read `to_review` in the answer. Fix what you can with `update_flow_message`, and tell the person about the rest.
6. The steps show up in a card in the conversation, so do not list them again. Say in a line or two why it is built this way, and ask if you should turn it on.

To turn it on or pause it, use `set_flow_status`. The first call only says what would happen. Show that in plain words, wait for a clear yes, and then call again with the `confirm` code.

## What works

| Flow | Starts when the person | Messages |
| :- | :- | :- |
| Welcome | signs up in a pop-up, or accepts emails | Three: what was promised, right away. The best products, 2 days later. What customers say, 4 days after that |
| Abandoned checkout | reaches the checkout and stops | Three: a reminder after 1 hour. The answer to the most common doubt, the next day. A last call, 2 days later |
| Abandoned cart | puts something in the cart | Two: after 2 to 4 hours, and the next day |
| Looked and left | looks at a product | One, after 4 to 24 hours |
| After the purchase | places an order | How to use it, a question about how it went some days after it arrives, and what goes well with it |
| Win-back | goes 60 to 90 days without an order | Two: a note from the owner, and a reason to come back |

Adjust the days to what the store sells. Coffee runs out in a month, and a sofa does not.

## Rules

- One idea and one button in each message. In a cart or checkout flow, a button without a destination takes each person back to their own cart, and the cart block shows what they left there.
- The first reminder does not need a discount. Offer one only in the last message, and only if the person agrees.
- Let the flow stop when the person buys, except in the ones that start with an order.
- Texts go only to people who accept them, and always say how to stop.
- Never invent a price, a discount, a review, a deadline or a number.
- Write the messages in the language that `get_brand` returns, and talk with the person in the language they are using.

## Changing one that exists

Open it with `get_flow`, which gives an id to every step. Use `update_flow_message` for one email or text, and `update_flow` for the start, the waits, the splits or the order of the steps. In a flow that is on, a change is live at once, so the tool asks for a yes first.

If an answer says that this connection does not have a permission yet, show the person where to turn it on, which came with the answer. Say what it allows, and go on with what can be done without it.

If the Flow House tools are not available, say that Flow House still needs to be connected: in Claude, open Plugins, open Flow House, and connect it in the Connectors tab. Someone who has no account yet can create one for free on the Flow House site.

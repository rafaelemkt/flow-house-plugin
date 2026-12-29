---
name: set-up-store
description: Get an online store ready on Flow House and keep its brand up to date. Use when the person asks what is missing to start sending, how to set up the sending domain, to change the brand voice, colors, facts or promises, to add a photo, to look up products, or wants a check of the account.
---

# Set up the store

Find what stops the store from sending or makes its emails weaker, and fix what can be fixed from here.

## Steps

1. Call `get_store` for the overview, and `get_sending_setup` for the sender, the domains and the number for texts.
2. Call `get_brand` and read it as a new customer would. Is it clear what the store sells, how it talks, and what it promises?
3. Give a short list: what is ready, what is missing, and what to do first. Put the most important on top. Each item that is done inside Flow House goes with where to open it.
4. Offer to do now what can be done from here.

## What can be done from here

- The voice, the description, the facts, the promises and the colors: `update_brand`. Each field replaces what was there, so bring what should stay.
- A photo from the store's own site: `add_image`. Only photos the store has the right to use.
- A product that is not in the brand: find it with `list_products`.
- The first campaigns, flows and pop-ups: offer the write-email, create-flow and create-popup skills.

## The sending domain

If the store has no domain yet, ask which one it sends from and add it with `set_up_domain`. The answer brings the records to create. Show them in a table, exactly as they came: type, name and value. They go where the domain was bought.

When the person says it is done, call `set_up_domain` again with the same domain. It looks for the records and says which ones it found. It can take from minutes to a day. `get_sending_setup` shows them again at any time.

## Rules

- Facts and promises come from the person or from the store's site. Never write one that sounds good and nobody confirmed.
- By law, the footer says where the business is. The person types that in Flow House.
- The plan and the payment are changed only by the person, in Flow House.
- Answer in the language the person is using. Write the brand texts in the language that `get_brand` returns.

If an answer says that this connection does not have a permission yet, show the person where to turn it on, which came with the answer. Say what it allows, and go on with what can be done without it.

If the Flow House tools are not available, say that Flow House still needs to be connected: in Claude, open Plugins, open Flow House, and connect it in the Connectors tab. Someone who has no account yet can create one for free on the Flow House site.

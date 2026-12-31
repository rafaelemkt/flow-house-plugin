---
name: find-customers
description: Find groups of customers in an online store's Flow House base, count them and save them as a segment. Use when the person asks who bought, who stopped buying, who are the best customers, who abandoned a cart, how many people fit something, or wants a segment or an audience.
---

# Find customers

Turn a question in plain words into a group of people the store can write to.

## Steps

1. Call `describe_audience` once. It says which tags, countries, states, cities, products, collections, lists, campaigns and own data exist, and the exact values that conditions accept.
2. Turn the question into conditions and check the size with `count_people`. If a word has more than one meaning ("inactive", "good customers"), choose the most useful one, say which you chose, and go on.
3. Reply with the number of people, how many of them accept emails, and the conditions in plain words.
4. If the person asked for a segment, or agrees to one, save it with `create_segment`, with a name that says who they are.
5. Suggest what to send to them, and offer to write it.

To change one that exists, use `update_segment`. If a flow or a scheduled campaign uses it, the change decides who gets those messages, so the tool asks for a yes first. For a fixed group, which people join by a pop-up or a flow and stay in, use `create_list`. `delete_item` deletes a list or segment that nothing uses, after a yes.

If the count is zero, loosen one condition at a time and say which one was emptying the group.

## Groups worth knowing

| Group | In plain words |
| :- | :- |
| Best customers | Three or more orders, or the highest total spent |
| About to leave | Bought before, and opened nothing for 60 days |
| Never bought | Joined more than 30 days ago, with no order |
| Almost bought | Started a checkout or a cart in the last 14 days, with no order after it |
| New people | Joined in the last 7 days |
| One order only | Bought once, more than 45 days ago |
| Fans of a collection | Bought or looked at anything from it in the last 90 days |

Adjust the days to what the store sells. Coffee runs out in a month, and a sofa does not.

## Rules

- These tools give totals. If the person wants to see who the people are, send them to the segment in Flow House, where the list is.
- A segment updates by itself: people enter and leave as they fit. Say this when you save one.
- Saving a segment contacts nobody.
- Answer in the language the person is using, and name the segment in it too.

If an answer says that this connection does not have a permission yet, show the person where to turn it on, which came with the answer. Say what it allows, and go on with what can be done without it.

If the Flow House tools are not available, say that Flow House still needs to be connected: in Claude, open Plugins, open Flow House, and connect it in the Connectors tab. Someone who has no account yet can create one for free on the Flow House site.

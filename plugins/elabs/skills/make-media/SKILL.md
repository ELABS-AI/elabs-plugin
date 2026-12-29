---
name: make-media
description: Make images with E-Labs through its MCP tools. Use when the customer asks to create or generate a picture with E-Labs, or asks what an E-Labs model costs. Always shows the price first; the customer approves every order in their own browser.
---

# Make media with E-Labs

## When to use

- The customer wants a new image made by E-Labs, or wants to know what a model costs.
- Do not use it for ordinary text answers, or for files already on the customer's computer.

## Choose a model

1. Call `list_models`. Offer only the models it returns; do not promise others. Add `search` with words from the request if that helps.
2. If there are several, show two or three by name with what each is good at. Let the customer pick. If they have no preference, suggest the best match and say why.

## Show the price first

1. Call `get_price` with the chosen `variantId`, the `prompt` and the `settings`.
2. Tell the customer the price before anything is ordered. Say that it is the highest the order can cost.
3. Do not call `create_media` until the customer has agreed to that price in this chat.

## Hand over the approval link

1. Call `create_media` with `variantId`, `prompt`, `settings` and a `requestId` (see below).
2. Give the customer the approval link the tool returns. Ask them to open it and approve the price there.
3. You can never approve an order yourself. Do not open or approve the link on the customer's behalf.

## Poll until done

1. Call `get_order` with the `orderId` every few seconds until the order is finished.
2. Tell the customer what is happening in plain words: waiting for approval, making it, done, or failed.
3. Failed work costs nothing. Say so.

## Download at once

1. When the order is done, the result comes with private links that stay valid for one hour.
2. Download the files straight away and tell the customer where they are saved.
3. If a link has expired, check the order with `get_order`. If there is still no working link, tell the customer and point them to support@elabsai.com.

## requestId

- New work: use a new `requestId`.
- Repeating the same request (for example after a dropped connection): use the same `requestId`, so E-Labs does not make a second order.

## Publishing

- Call `publish_asset` only when the customer has ticked the publish box for that asset. Never publish on your own initiative.
- Use `list_my_assets` to show the customer what they have already made.

## Privacy

Send only the prompt and settings the customer gave you. Do not send other files or personal details.

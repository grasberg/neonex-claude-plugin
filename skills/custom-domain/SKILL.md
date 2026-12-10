---
name: custom-domain
description: Find, price, buy and connect a domain name for a Neonex site, or change DNS records on a Neonex domain. Use when the user asks about domain availability or prices, wants their own domain on a Neonex website, or needs DNS records such as MX, TXT or CNAME added or removed.
---

# Domains on Neonex

Work through the `neonex` MCP server on the customer's own account. If its tools are missing or return an authentication error, ask the customer to connect Neonex and sign in (in Claude Code: `/mcp`, choose `neonex`).

## Search and price

- `search_domains` checks availability and retail price for a keyword or a full name. Pass `tlds` without dots, for example `["se", "com"]`.
- `get_domain_pricing` returns registration, renewal and transfer prices per TLD.

Prices are in EUR. Show the registration price together with the renewal price, since the customer pays the renewal each following year.

## Buy

A purchase spends the customer's money and a registered domain cannot be returned. Call `buy_domain` only when the customer has named the exact domain and accepted the price you showed.

- Set `maxPriceCents` to the price the customer accepted, so a changed price stops the purchase.
- Set `years` (1 to 5) to what the customer chose.
- Pass `siteId` to connect the domain to that site as part of the purchase.

`get_account_summary` shows the credit balance and the spending limits that apply to this connection. `buy_domain` returns one of three outcomes:

- **Registered:** report the domain and what was charged.
- **`status: "approval_required"`:** give the customer the `approvalUrl` and wait for them to approve in the Neonex dashboard. Check with `get_approval_status`.
- **`status: "payment_required"`:** give the customer the `checkoutUrl`. Check with `get_payment_status` after they have paid. Neonex completes the registration once payment arrives.

While a purchase is pending, do not call `buy_domain` again for the same domain. If a response was interrupted, look at `list_domains`, `list_approvals` and `list_payments` to see what happened before doing anything else.

## Connect to a site

`attach_domain` takes a `domainId` from `list_domains` and a `siteId` from `list_sites`. It points the domain's address records at Neonex and turns on HTTPS. The certificate is issued when the domain first receives traffic, so the site can take a few minutes to answer on the new name. Only domains listed by `list_domains` can be attached.

## DNS records

Neonex handles `A`, `AAAA`, `CNAME`, `TXT` and `MX` records. Each call needs the `domainId` from `list_domains`.

1. Call `list_dns_records` first and read what exists.
2. To add a record, call `create_dns_record` with `type`, `name` (`@` for the domain itself), `value`, and `priority` for `MX`. `ttl` is 60 to 86400 seconds and defaults to 300. Existing records are kept.
3. To remove a record, call `delete_dns_record` with the `recordId` from the list. To change a record, add the new one and then delete the old one.

Changing or deleting records can stop the website or the customer's email. Before a delete, or a change to the domain's own address or mail records, state exactly which record is affected and get the customer's go-ahead. Add verification records such as a `TXT` value exactly as the customer or their provider gave them.

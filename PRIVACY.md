# Privacy Policy: TuTicketSite plugin and connector

> DRAFT. Items marked [TODO] must be completed and reviewed by TuTicketSite before
> this is submitted to the directory.

This policy covers the TuTicketSite plugin for Claude and the TuTicketSite
connector (the MCP server at `https://api.tuticketsite.com/mcp`). It does not
replace the privacy policy of TuTicketSite itself. [TODO: link to the TuTicketSite
privacy policy on tuticketsite.com once it exists.]

## Who operates the connector

TuTicketSite. [TODO: legal name and address of the company.]
Contact for privacy questions: [TODO: privacy contact email].

## What the connector accesses

When you use the connector, Claude acts on your TuTicketSite account with your
permissions. It can read and change the data described in the README, such as
events, tickets, orders, buyers' names and emails, bookings, and sales.

## Signing in

You sign in with your TuTicketSite account through an OAuth flow. The plugin does
not ask for, store or see your password. The connector receives only a signed
access token that lasts about one hour. You can revoke access at any time by
removing the connector from Claude or ChatGPT.

## What is logged

The connector writes one log line per tool call. It records the tool name, the
result status, your user identifier, the site identifier and a request identifier.
It does not record the arguments of the call. [TODO: confirm this matches the
production configuration before publishing.]

## Where the data is processed

TuTicketSite runs the connector on Cloudflare Workers and stores data in Neon
(Postgres). Payments are handled by Mercado Pago; the connector can read sales and
settlements but cannot move money. [TODO: confirm the list of processors and any
others, such as email delivery providers.]

## Retention

[TODO: how long log lines and access tokens are kept.]

## Your choices

- Remove the connector in Claude or ChatGPT to stop all access.
- Delete data through TuTicketSite as you would from the dashboard; Claude asks you
  to confirm before deleting.

## Changes

Changes to this policy are published in this repository.

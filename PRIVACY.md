# Privacy Policy: TuTicketSite plugin and connector

> DRAFT. Items marked [TODO] must be completed by TuTicketSite before this is
> submitted to the directory.

This policy covers the TuTicketSite plugin for Claude and the TuTicketSite
connector (the MCP server at `https://api.tuticketsite.com/mcp`). It does not
replace the privacy policy of TuTicketSite itself. [TODO: link to the TuTicketSite
privacy policy on tuticketsite.com once it exists.]

## Who operates the connector

Agustin Gandara, for TuTicketSite.
Contact for privacy questions: admin@tuticketsite.com

## What the connector accesses

When you use the connector, Claude acts on your TuTicketSite account with your
permissions. It can read and change the data described in the README, such as
events, tickets, orders, buyers' names and emails, bookings, and sales.

## Signing in

You sign in with your TuTicketSite account through an OAuth flow. The plugin does
not ask for, store or see your password. The connector receives only a signed
access token that lasts about one hour. [TODO: confirm the token lifetime.] You
can revoke access at any time by removing the connector from Claude or ChatGPT.

## What is logged

The connector writes one log line per tool call. It records the tool name, the
result status, your user identifier, the site identifier and a request identifier.
It does not record the arguments of the call, because they can contain personal
data. Our logging code does not write secrets, tokens, passwords or request
bodies.

## Who processes the data

- **Cloudflare**: runs the connector and the TuTicketSite API.
- **Neon**: stores the account and site data in a Postgres database, and handles
  sign-in.
- **Resend**: sends the ticket emails to buyers, with the buyer's name and email.
- **Mercado Pago**: handles ticket and product payments. The connector can read
  sales and settlements but cannot move money.
- **Sentry**: receives error reports to fix bugs. Personal-data collection is
  turned off in the configuration.

## Retention

- **Connector and API logs** (Cloudflare Workers Logs): kept for up to 7 days.
- **Error reports** (Sentry): [TODO: retention period].
- **Access tokens**: expire about one hour after they are issued.
- **Account and site data** (Neon): kept while the account exists. [TODO: retention after account deletion, and backups.]

## Your choices

- Remove the connector in Claude or ChatGPT to stop all access.
- Delete data through TuTicketSite as you would from the dashboard; Claude asks you
  to confirm before deleting.
- Ask us what data we hold about you, or ask us to delete it, at
  admin@tuticketsite.com.

## Changes

Changes to this policy are published in this repository.

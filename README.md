# TuTicketSite for Claude

Run your [TuTicketSite](https://tuticketsite.com) account by talking to Claude:
events and tickets, store products, classes and spaces with bookings, sales,
check-ins and your published site page.

This plugin connects Claude to the TuTicketSite connector, the remote MCP server
at `https://api.tuticketsite.com/mcp`. You sign in with your TuTicketSite
account the first time a tool is used (OAuth); there is no key to copy. Claude
then acts with your own account and permissions, the same as you would in the
TuTicketSite dashboard.

## What the connector can do

The connector's tools can do the following. Each group is described in plain
words so you know what Claude can do in your name before you install it.

- **Read**: your events, tickets, orders and buyers, store products, bookings,
  seat maps, sales and settlements, and your site page.
- **Create and edit**: events, tickets, store products, bookable classes and
  spaces, seat maps, your site page draft, and bookings you load by hand (for
  example, a phone booking). Loading a booking checks availability, as it does
  for your public buyers.
- **Delete**: events, products, bookable items, seat maps, and your custom
  domain. A deletion is not undone from Claude, so Claude asks you to confirm
  before it deletes anything.
- **Publish**: publish, pause, resume or restart your site page, and restore an
  earlier version of it. Publishing changes what visitors see on your public
  site, so Claude confirms it with you in the chat first.
- **Send**: resend the ticket email for an order to its buyer.
- **Cancel and mark**: cancel a booking, check attendees in to an event, and
  mark an order as delivered. These affect buyers and attendees.

## What the connector cannot do

- Charge you, change your plan, or cancel your subscription.
- Connect, change or disconnect your Mercado Pago payment settings.
- Create a new site (you accept the terms in the dashboard) or delete your
  account.
- Buy tickets, download receipts, or upload photos.
- Manage team members, roles or permissions. Those are done in the TuTicketSite
  dashboard.
- Administer the TuTicketSite platform itself.

Payments are read-only through the connector: Claude can see your sales and
settlements, but cannot move money.

Claude only uses these tools when you ask for something that needs them, and it
shows you what it changed.

## Install

Add the connector in Claude or ChatGPT with the address from your TuTicketSite
account (Settings > Account > Claude and ChatGPT), then sign in when asked.

## Try it

- "How many tickets did I sell for the Saturday show?"
- "Which orders are still pending delivery?"
- "Resend the ticket email for order 1042."
- "Publish the new banner on my site."

## Links

- Terms: https://tuticketsite.com/terminos
- Privacy: https://tuticketsite.com/privacy
- Support: [SUPPORT.md](SUPPORT.md)
- Help: https://tuticketsite.com/helpcenter/conectar-claude-o-chatgpt
- Site: https://tuticketsite.com

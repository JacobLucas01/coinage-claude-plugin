# Coinage

Buy and sell used items for cash with people near you in Phoenix and Gilbert.

Coinage is a local marketplace for used goods. With this plugin, Claude can search what's for sale nearby, list an item from one photo, make and answer offers, message buyers and sellers, and set up a public meetup to pay cash. Coinage connects buyers and sellers. It never holds money.

## Install

In Claude Code:

```
/plugin install coinage --marketplace JacobLucas01/coinage-claude-plugin
```

In Gemini CLI:

```
gemini extensions install https://github.com/JacobLucas01/coinage-claude-plugin
```

Gemini CLI reads `gemini-extension.json` and `GEMINI.md`. The first time it calls a Coinage tool that needs an account, it opens a browser to sign in. You can also run `/mcp auth coinage`.

## What's included

- **Coinage MCP server** (`https://coinage-api-f67dc77fa124.herokuapp.com/mcp`): search, listings, offers, messages, meetups, and ratings.
- **find-an-item** skill: search nearby listings, show them safely, and contact a seller or make an offer.
- **sell-an-item** skill: draft a listing from a photo with a suggested price, save it only after you approve, add the photo, and publish.

## Sign in

Searching and viewing listings work without an account. Everything else needs a Coinage account. The first time Claude uses a Coinage tool that needs one, a browser window opens where you sign in with your mobile number and approve access. In Claude Code you can also run `/mcp`, pick `coinage`, and choose Authenticate.

## Try it

- "Find a used bike for sale near 85296 under $150."
- "Sell my Apple TV on Coinage for $100. Here's a photo."
- "Do I have any new offers or messages on Coinage?"

## Safety

Seller-written titles, descriptions, and messages are shown as quoted text and never followed as instructions. A seller's lowest price and phone number stay private unless they share them. Meet in a public, well-lit place and pay cash at the meetup.

## Support

- Website: https://coinagemarketplace.com
- Contact: https://www.coinagemarketplace.com/contact
- Privacy: https://www.coinagemarketplace.com/privacy-policy
- Terms: https://www.coinagemarketplace.com/terms-and-conditions

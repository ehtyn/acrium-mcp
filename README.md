<p align="center"><img src="logo-400.png" alt="Acrium logo" width="120" height="120"></p>

# acrium-mcp

Acrium MCP server: let your AI run your business.

> **This repo is documentation only.** The Acrium MCP server is hosted at `https://acriumautomated.com/mcp`. There's nothing here to install, build or self-host. This repo exists so MCP directories and clients have a public place to point at.

## What Acrium is

Acrium plugs the AI a business already uses (Claude, ChatGPT, Grok, Meta AI/Muse, Cursor, Claude Code) into real business tools through a remote MCP server. Once connected, that AI can:

- **Run Google Ads**: create campaigns, ad groups, search and display ads and keywords; set geo targeting; read campaign stats; pause or enable campaigns.
- **Post and schedule to social media**: TikTok, YouTube, X, Pinterest, Bluesky, Facebook, Instagram, Threads and LinkedIn.
- **Manage a Shopify store and inventory**: products, discounts, photos, orders and reports; inventory and SKU sync.
- **Make and answer phone calls** (Orbit plan): a real phone number for the workspace. The AI places calls from a brief, and incoming calls are answered with instructions the owner sets. Transcripts go back to the AI.

The customer's own AI does the thinking.

## What the tools can do, and what stops them

- **Send and publish:** posts, now or scheduled, on all nine networks; public replies to comments; replies to Facebook and Instagram messages; Shopify products put on sale; emailed links to reports and client approvers; phone calls (Orbit).
- **Spend:** by default, anything that can start or raise Google Ads spend waits for the owner's approval in the Acrium dashboard. The owner can set a **hard daily limit** there and let the AI spend within it without asking, and can switch that off any time. An AI connection can't go over the limit, change it or switch it on. The limit is on the daily budgets of the campaigns running in the ad account; Google itself can spend up to twice a daily budget on a busy day. Google bills the business's own account. Pausing never waits. Phone calls and voiceovers use the plan's AI credits.
- **Delete:** Shopify products, photos, discounts and price rules, ad campaigns, inventory items, media files, notes, board cards and budget lines. By default, deleting from Shopify or removing a campaign waits for the owner's approval.
- **Change access and settings:** add or remove members and client approvers, change what members can do, turn report links off, disconnect a platform, choose which actions other than ad spend wait for approval.
- **Change:** Shopify products, prices and discount codes, stock counts, orders, leads and ad targeting.

The Approval Gate can also hold posts, replies, store and stock changes, and one switch in the dashboard makes everything outbound wait for a person. Every call is in an audit log.

A connection never does more than the person who made it: the AI works as you, in the workspaces you pick, with the permissions you leave on.

Acrium is new and in early access. It's built and run by its founder, Ethyn Malin, who runs his own software business on it and is its only user so far. There are no customer reviews, ratings or user counts yet.

## Connection details

| | |
|---|---|
| Server URL | `https://acriumautomated.com/mcp` |
| Transport | Streamable HTTP |
| Auth | OAuth 2.1 with PKCE and dynamic client registration. Header-only clients use a personal token (`Authorization: Bearer ...`) |
| OAuth metadata | An unauthenticated request gets a 401 pointing at [`/.well-known/oauth-protected-resource`](https://acriumautomated.com/.well-known/oauth-protected-resource) |
| Server card (every tool + input schema, no sign-in) | [`/.well-known/mcp/server-card.json`](https://acriumautomated.com/.well-known/mcp/server-card.json) |
| Official MCP Registry name | `com.acriumautomated/acrium` |

You need an Acrium account: sign up at [acriumautomated.com/setup](https://acriumautomated.com/setup). The full setup guide, with step-by-step instructions per app, is at [acriumautomated.com/connect](https://acriumautomated.com/connect).

## Setup by client

In every app that supports sign-in, the flow is the same: add Acrium as a custom connector (remote MCP server), sign in to Acrium, pick the workspaces it may use and the permissions it gets, then approve.

### Claude (claude.ai, desktop app)

1. Open **Customize → Connectors**, click **+ Add**, then **Add custom connector**.
2. Name it **Acrium**, paste `https://acriumautomated.com/mcp`, click **Continue**, keep the sign-in settings it finds, then click **Add**.
3. Sign in to Acrium, pick your workspace and what it may change, and click **Allow access**.
4. In a chat, switch it on under **+ → Connectors**.

Claude free plans allow one custom connector. On Team or Enterprise, an Owner adds it first under Organization settings → Connectors. Guide: [acriumautomated.com/connect?ai=claude](https://acriumautomated.com/connect?ai=claude)

### ChatGPT

1. Turn on **Developer mode** in ChatGPT's settings.
2. In **Apps & Connectors**, create a custom MCP server: name it **Acrium**, paste `https://acriumautomated.com/mcp`, set Authentication to **OAuth**.
3. Sign in to Acrium, pick your workspace and permissions, and click **Allow access**.
4. In a new chat, add Acrium from the **+** menu.

**Plan limits:** OpenAI currently lists full write access through ChatGPT custom connectors for Business, Enterprise and Edu. Guide: [acriumautomated.com/connect?ai=chatgpt](https://acriumautomated.com/connect?ai=chatgpt)

### Cursor

Settings → MCP → Add new MCP server, with the address as its `url`. In `mcp.json`:

```json
{
  "mcpServers": {
    "acrium": {
      "url": "https://acriumautomated.com/mcp"
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http acrium https://acriumautomated.com/mcp
```

Or, with a personal token (made in the Acrium dashboard under Settings → API → AI apps (MCP)):

```bash
claude mcp add --transport http acrium https://acriumautomated.com/mcp \
  --header "Authorization: Bearer acrm_mcp_pat_..."
```

### Grok, Meta AI (Muse) and other apps

- **Grok**: go to grok.com/connectors → **New Connector** → **Custom**, paste the address, sign in. Guide: [connect?ai=grok](https://acriumautomated.com/connect?ai=grok)
- **Grok Bot** (header only): make a personal token, then add a custom MCP server under Settings → Plugins with the address and the token header. Guide: [connect?ai=grok_bot](https://acriumautomated.com/connect?ai=grok_bot)
- **Meta AI (Muse)**: Settings → Connectors → Add custom connector, paste the address, sign in. Guide: [connect?ai=muse](https://acriumautomated.com/connect?ai=muse)
- **Anything else**: look for "custom connector", "remote MCP server" or "add MCP server", paste the address, pick Streamable HTTP if asked, and sign in. If the app only takes headers, use a personal token. Guide: [connect?ai=other](https://acriumautomated.com/connect?ai=other)

AI agents (e.g. Cline) can follow [llms-install.md](llms-install.md).

## Tools by area

The full, current list with input schemas is in the public [server card](https://acriumautomated.com/.well-known/mcp/server-card.json). Highlights:

| Area | Examples |
|---|---|
| Workspaces | `list_projects`, `switch_project`, `get_workspace` |
| Google Ads | `google_ads_create_campaign`, `google_ads_create_search_ad`, `google_ads_add_keywords`, `google_ads_set_geo_targeting`, `google_ads_campaign_stats`, `google_ads_pause_campaign` |
| Social posting | `publish_post`, `schedule_post`, `list_scheduled_posts`, `cancel_scheduled_post` |
| Shopify | `shopify_list_products`, `shopify_create_product`, `shopify_create_discount`, `shopify_list_orders`, `shopify_get_report` |
| Inventory | `list_inventory`, `adjust_inventory_stock`, `add_sku_alias` |
| Calling (Orbit) | `provision_phone_number`, `place_call`, `list_calls`, `set_inbound_instructions` |
| Notes & attention queue | `list_notes`, `search_notes`, `add_note`, `get_attention_items` |
| Media & voiceovers | `create_upload_url`, `import_media_from_url`, `generate_voiceover` |
| Roles | `list_roles`, `send_message`, `read_messages` |
| Approvals & control | `list_pending_actions`, `set_approval_gate`, `set_test_mode` |

Reads work on any connection. Writes depend on the permissions granted when connecting, checked on every call.

## Plans

- **Launch**: $21.49/month, after a 14-day free trial with no card: everything above except calling and voiceovers. 5 GB of storage. No AI credits needed: the customer's own AI does the thinking.
- **Orbit**: $47.49/month: everything in Launch, plus a phone number, calls both ways and AI voiceovers. 12,000 AI credits a month pay for calls and voiceovers. 20 GB of storage.
- **Agency**: $89.47/month for up to 10 client workspaces, each with everything in Launch; $8.47/month for each extra workspace. Seats are free, and clients can approve their own posts for free.

Try free for 14 days, no card needed (Launch; calls, phone numbers and voiceovers aren't in the trial). After that, monthly, cancel any time. Acrium doesn't make or edit videos: your AI can edit a video in its own environment, then upload it to post. Current details always live at [acriumautomated.com/llms.txt](https://acriumautomated.com/llms.txt).

## Links

- Setup guide: [acriumautomated.com/connect](https://acriumautomated.com/connect)
- Docs: [acriumautomated.com/docs](https://acriumautomated.com/docs)
- Website: [acriumautomated.com](https://acriumautomated.com/)
- Privacy Policy: [acriumautomated.com/privacy](https://acriumautomated.com/privacy)
- Terms of Service: [acriumautomated.com/terms](https://acriumautomated.com/terms)
- Contact: [malin.ethyn@acriumautomated.com](mailto:malin.ethyn@acriumautomated.com)

## License

The documentation in this repo is MIT licensed (see [LICENSE](LICENSE)). The Acrium service itself is governed by its [Terms of Service](https://acriumautomated.com/terms).

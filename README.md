# boostsale.ai MCP server

[boostsale.ai](https://boostsale.ai) finds business buyers for a company, emails them from separate sending domains, follows up and sorts the replies. Its MCP server lets you use it from an AI assistant: ask how your outreach is going, read the replies that came in and answer them. The assistant already knows your workspace (your website, what you sell and to whom, your audiences, your sender name), so you never have to tell it again.

This repository holds the plugin files that point an assistant at the hosted server. There is no code to run: the server is hosted by boostsale.ai.

| Address | What it is | Sign-in |
|---|---|---|
| `https://mcp.boostsale.ai/mcp` | Your boostsale.ai account | OAuth: sign in with your boostsale.ai account and choose the workspace |
| `https://mcp.boostsale.ai/free` | Two free email checks | None |

Both speak Streamable HTTP. Sign-in is OAuth 2.1 with PKCE; clients can register themselves (dynamic client registration) or use a client ID metadata document.

## Connect it

Add `https://mcp.boostsale.ai/mcp` as a custom connector or remote MCP server in your assistant, sign in, pick the workspace, and decide whether the assistant may make changes or only look. Full guide: <https://boostsale.ai/mcp>.

## What it can do

| Tool | What it does | Changes anything? |
|---|---|---|
| `get_workspace` | Your workspace's website, what you sell and to whom, your audiences, your sender name, whether a plan is active and your sending hours | No |
| `get_overview` | Whether it's sending and why or why not, emails sent and booked today, replies waiting, this week against last week | No |
| `list_replies` | Conversations waiting for an answer, or already answered | No |
| `get_conversation` | One conversation in full, with the drafted answer | No |
| `list_campaigns` | Campaigns with their status and reply rate | No |
| `search_suppress_list` | Who will never be emailed, and why | No |
| `send_reply` | Sends your reply to someone who wrote back | Sends an email |
| `mark_conversation_handled` | Takes a conversation off the waiting list | Yes |
| `mark_deal_closed` | Records a won deal and stops emails to that person | Yes |
| `pause_campaign`, `resume_campaign` | Pauses or resumes a campaign (owners and admins) | Yes |
| `add_to_suppress_list` | Adds an address or a whole company to the suppress list | Yes |
| `check_email_health` | SPF, DKIM, DMARC, mail servers and blocklists for a domain | No (also at `/free`) |
| `check_cold_email` | Checks a cold email against the rules that get replies | No (also at `/free`) |
| `verify_email_address` | Whether one email address exists | No |
| `write_cold_email`, `rewrite_cold_email` | Writes or rewrites a first cold email; anything you leave out comes from your own business and sender | No |
| `find_buyers` | Who would buy from a business's website: yours unless you name another, with the audiences you already have | No |

## What it never does

It does not start a campaign, choose who gets emailed, or send a first email to anyone: it can only answer people who have already replied. It does not change your plan, billing or settings: it can only say whether a plan is active and where in the app to change it.

## Privacy and support

- Privacy policy: <https://boostsale.ai/privacy>
- Terms: <https://boostsale.ai/terms>
- Support: sales@boostsale.ai

You can disconnect an assistant at any time in boostsale.ai under Settings, Connected apps.

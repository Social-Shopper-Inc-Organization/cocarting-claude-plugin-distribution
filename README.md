# CoCarting for Claude

This package uses the Supabase-hosted CoCarting MCP service. This source repository is not a Claude directory listing and does not establish directory approval.

Plan with the separate CoCarting AI assistant, manage shared wishlists, prepare manual product links and save selected items.

This plugin connects Claude to a separately operated CoCarting service over HTTPS. It contains no backend code, runtime dependencies or account credentials. Sign in through the connection flow offered by the remote service; never paste passwords or access tokens into a conversation. An ordinary CoCarting account and a compatible Claude client are required.

Ask Claude to show your wishlists, prepare a product link, or add an item with your manual details to a named wishlist. Automatic extraction and unverified product images are paused for Amazon.com, Walmart.com, Target.com and BestBuy.com. Unknown prices remain unknown. Saved links can preserve original or existing affiliate/tracking parameters. Review the destination and details before saving. Confirm destructive actions and email invitations before they run. Ask Claude to open the CoCarting AI assistant for a separate planning conversation. Messages and optional selected collection context are processed by the existing service and its configured AI providers. Usage follows the existing server subscription; unavailable counts can be refreshed and this plugin offers no paid upgrade or checkout. Suggestions never automatically change collections/products or send invitations/member messages. Saving a suggested product requires selection, destination review, confirmation and readback; check the destination before retrying an uncertain save. Hosted AI and actual Claude-client acceptance remain release gates.

- Documentation: https://supabase.cocarting.com/functions/v1/cocarting/docs
- Privacy notice: https://supabase.cocarting.com/functions/v1/cocarting/docs/privacy
- Support: https://supabase.cocarting.com/functions/v1/cocarting/docs/support

The private source contains a distribution template with an empty MCP URL; do not install that template directly. This generated package provides its HTTPS connection settings and the owner-approved MIT LICENSE for the lightweight plugin files. The separate backend service source remains private. Local preparation and validation do not establish directory acceptance, live service availability, or Claude client acceptance.

## Updating to 0.1.1

The default MCP URL in `.mcp.json` now points to the Supabase service. The server name remains `cocarting`. Update or reinstall this package to pick up the new URL; previously installed packages and manually configured connections do not update automatically. Your Claude client may ask you to authorize the new connection once. Use the same CoCarting account to access your existing wishlists.

Existing connections to the previous service remain available during the transition. No account data or stored credentials are included in this package.

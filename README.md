# CoCarting for Claude

Pre-release: the staging HTTPS service is available for testing; provider setup and real-Claude acceptance are still in progress. This source repository is not a Claude directory listing and does not establish service availability.

Manage shared shopping wishlists, preview public product links, and save selected items with CoCarting.

This plugin connects Claude to a separately operated CoCarting service over HTTPS. It contains no backend code, runtime dependencies or account credentials. Sign in through the connection flow offered by the remote service; never paste passwords or access tokens into a conversation. An ordinary CoCarting account and a compatible Claude client are required.

Ask Claude to show your wishlists, preview a product link, or add a selected product to a named wishlist. Review the destination and details before saving. Confirm destructive actions and email invitations before they run. Shopping agent and paid AI features are outside this plugin's current scope.

- Documentation: https://claude-staging.cocarting.com/docs
- Privacy notice: https://claude-staging.cocarting.com/docs/privacy
- Support: https://cocarting.com/contact-us/

The private source contains a distribution template with an empty MCP URL; do not install that template directly. This generated package provides its HTTPS connection settings and the owner-approved MIT LICENSE for the lightweight plugin files. The separate backend service source remains private. Local preparation and validation do not establish directory acceptance, live service availability, or Claude client acceptance.

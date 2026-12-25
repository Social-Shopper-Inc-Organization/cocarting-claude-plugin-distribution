# CoCarting for Claude

CoCarting, operated by Social Shopper Inc, organizes shared shopping wishlists and offers an independent AI shopping and party-planning workspace. This plugin connects Claude to the separately hosted CoCarting MCP server over HTTPS. A CoCarting account and a compatible Claude client are required. Sign in through CoCarting; never paste passwords or access tokens into chat.

## What this connection can do in your name

**This is a read-and-write connection to your real CoCarting account.** The server can send email invitations, delete wishlists and items, and change who can view a wishlist. It is not limited to reading or drafting. Account permissions still apply.

| Server tools                                       | Effect on your account                                                                                                                                                                                                         |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `open_cocarting`, `list_wishlists`, `get_wishlist` | Read accessible wishlists, products, sharing settings and membership, and open the interactive wishlist interface.                                                                                                             |
| `create_wishlist`                                  | Create a wishlist with private or public visibility.                                                                                                                                                                           |
| `update_wishlist`                                  | Change a wishlist's name, description or private/public visibility. Setting public visibility publishes the list for other users to view under CoCarting's sharing rules.                                                      |
| `delete_wishlist`                                  | Delete an owned wishlist, removing that collection from use. This changes the shared list for its members.                                                                                                                     |
| `preview_product`                                  | Prepare editable manual product details from a supported link. This tool does not save an item or fetch the retailer's page.                                                                                                   |
| `add_product`, `update_product`                    | Save an item to a selected wishlist, change its quantity or mark it purchased/unpurchased. Marking purchased records a status; it does not buy the item.                                                                       |
| `remove_product`                                   | Delete a saved product entry from its wishlist.                                                                                                                                                                                |
| `invite_to_wishlist`                               | Create a wishlist invitation and send a real email to the chosen recipient through CoCarting's SendGrid service. Accepting the invitation gives the recipient access to that shared wishlist under its membership permissions. |
| `open_shopping_assistant`                          | Open the independent AI workspace. An optional prefilled message is an unsent draft.                                                                                                                                           |

Before a deletion, confirm the exact list or saved item. Before an invitation, confirm the recipient and list. Before publishing a private list, confirm the visibility change. Review a write's destination and details; check the destination before retrying an uncertain save. Permission prompts depend on your Claude client's settings; the connection itself supports these writes.

## Independent AI workspace and its account actions

Sending an AI message sends that message and optional selected collection context to CoCarting's shopping backend and its configured AI/research providers. The shared Agent can read account information needed for the request and, when authorized, **add wishlist products or party checklist entries, update item quantities/status, and save party-event details and planning state**. These are real account changes, not only suggestions. Saving with the workspace's product controls requires selection, destination review and confirmation. Planning conversations are stored for history; the workspace can delete a selected AI conversation. Stop requests cancellation and Resume continues the same interrupted response.

The app-only `assistant_connect` tool renews the planning view's short-lived connection ticket. It does not send an invitation, delete data or pay anyone. The ticket stays private to the app. AI messages use your existing CoCarting allowance; refreshing usage does not resend a message or change the subscription.

## Optional video shopping

Wishlist owners and editors can open **Video shopping**, select microphone/camera settings and explicitly **Join video shopping**. Opening the panel alone captures no devices. A second authorized member joins the same wishlist. Keep shopping, change quantities or minimize the call; shared list changes refresh about every eight seconds. Mute, camera controls and Hang up remain available. Existing video allowances apply; the session starter leaving ends the session under the shared service policy.

The app-only `video_call` tool performs active-session, join, heartbeat and leave operations using the existing Supabase video service. It enforces membership, usage and participant identity. Its short-lived LiveKit token stays in private app metadata, not model-visible tool content. Camera/microphone access requires explicit device consent. LiveKit transports enabled live media and connection information to other call participants; Supabase stores participant/session, heartbeat and usage records. The connector offers no call recording, transcription or AI analysis of call media and does not send media to the shopping AI. Hang up stops local capture; operational records follow their applicable retention processes.

**Client limits:** camera/microphone shopping passed in Claude Web in Chrome. On the tested macOS Claude Desktop, microphone, incoming video and shopping passed, but outgoing camera permission remains denied. Phone apps, two physical devices on different networks and a 30-minute cloud call have not passed acceptance. The cloud endurance attempt ended around 12 minutes at the existing account allowance; a separate local synthetic-media test passed 30 minutes. Android embedded MCP Apps currently expose no camera/microphone access. A supported browser is the recommended video client; actual mobile browser behavior still needs validation. Host/OS restrictions are not bypassed. Temporary interruptions can reconnect within the same live session; authoritative permission, ended-session or allowance failures stop it.

## Product links, data and payments

The manual product form supports full Amazon.com, Walmart.com, Target.com and BestBuy.com product links. Automatic extraction in that form and unverified product images are paused. Unknown prices remain unknown. Saved links can preserve existing affiliate/tracking parameters; the connector adds no affiliate codes, advertisements or sponsored ranking. AI product research uses the shared Agent's configured providers and is separate from the manual link form.

CoCarting handles account and wishlist operations using Supabase Auth, Postgres and Edge Functions. Requested tool results are returned to Claude. Invitation email content and the recipient address go to SendGrid. AI messages, selected collection context and requested account data can be processed by configured AI providers and stored in CoCarting planning history. Details are in the privacy notice below. **This connector does not place orders, pay or transfer money, collect card details, or offer a paid upgrade/checkout.**

Disconnect in Claude to stop using this connection. Signing out on the CoCarting connector website revokes that account's connector sessions/grants. Disconnecting does not delete the underlying CoCarting account or wishlists.

- Documentation: https://supabase.cocarting.com/functions/v1/cocarting/docs
- Privacy notice: https://supabase.cocarting.com/functions/v1/cocarting/docs/privacy
- Support: https://supabase.cocarting.com/functions/v1/cocarting/docs/support

## Version 0.1.3 and package contents

Version 0.1.3 documents optional video shopping, camera/microphone consent, LiveKit media processing and actual client/test limits. The existing send, delete, publish/share and AI account-write disclosures remain explicit. The server name and Supabase MCP address remain unchanged. Previous installed versions may retain older explanatory text until their package updates; cached MCP App descriptors may need a fresh chat or reconnection.

This lightweight package contains only the manifest, remote connection configuration, Skill, README and MIT LICENSE. It runs no local backend, hook or install script and contains no account credentials or model keys. The hosted backend remains private. The private source template has an empty MCP URL; install only the generated package with its concrete HTTPS connection settings. This repository/package is not evidence of Anthropic directory approval.

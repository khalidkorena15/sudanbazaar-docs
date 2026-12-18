# 08. Security

## Accounts and sign-in

- **Members only.** No guest entry into the market.
- **Google sign-in** or **e-mail with a one-time code**. Codes are sent through Brevo from no-reply@sudanbazaar.com.
- **Admin sign-in** needs an extra e-mailed code, and the admin panel lives on its own subdomain. The public site does not link to it.
- **Cloudflare Turnstile** runs an invisible human check on sign-up and sign-in.
- **Reserved names.** Nobody can register or appear in the market with a staff name such as the admin, security or moderator. A Google name like that is replaced with "زائر" (visitor).

## Network

- The app server accepts web traffic only from Cloudflare, so its own address cannot be used to go around Cloudflare's protection.
- Cloudflare WAF and bot protection stay on, including during the event.
- No SSH port open to the internet. Server access is through the AWS browser terminal only.
- Database, Redis and storage have no public ports.
- Deploys use a short-lived AWS token from GitHub (OIDC) and Systems Manager, with no stored keys and no SSH.

## In the market

- **The server decides.** Movement speed, positions, emotes, stage access, mutes and bans are checked on the server, so a modified browser cannot cheat.
- **Rate limits** shared across servers through Redis.
- **Voice permissions** come from a signed token that says what each role may send.
- **Stage.** Visitors are kept off the stage and its steps by the server.

## Roles and the security team

Guards get only the actions the admin grants them, one by one.

![A guard's permissions in the admin panel](../images/admin-security-guard.jpg)

| Action | Guard (if granted) | Moderator | Admin |
|---|---|---|---|
| Mute mic, block chat, freeze | yes | yes | yes |
| Move to entrance, warn, kick | yes | yes | yes |
| 24-hour ban | yes | yes | yes |
| Permanent ban, undo, roles | | | yes |
| Act on other staff | no | no | yes |

The admin cannot be muted or reported. Staff talk to each other on a private radio channel.

## Moderation log

Every action is logged with who did it, to whom, when and from where (market or dashboard). The admin can undo any action from the log.

![Moderation log with undo buttons (names blurred)](../images/admin-moderation-log.jpg)

## Data and privacy

- Vendor verification documents are stored privately and only the admin can open them.
- After a bazaar, the admin can delete all vendor data with one button. Accounts are kept. This is written in the privacy policy, the terms and the kiosk registration.
- No payments, so no card data on the platform.
- A security pass before launch hardened input checks, spread out heavy refreshes, and set safe headers on every response.

## Secrets

Secrets exist only in a `.env` file on each server, generated with fresh random values. They are never committed, never shared in chat, and checked only by length or prefix when needed.

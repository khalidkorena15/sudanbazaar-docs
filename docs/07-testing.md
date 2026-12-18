# 07. Testing

Testing ran at four levels: fast unit tests, full browser tests, load tests, and a live rehearsal with real vendors.

## 1. Unit tests

Run with **Vitest** in seconds, with no database. They cover the logic that is easy to get wrong and expensive to get wrong in front of vendors, for example:

- Reading product sizes and prices the way vendors actually type them (several sizes joined by a slash, a currency word after the price).
- Reserved staff names: blocks names like "مدير البازار", "الأمن" or "Admin", while still allowing real names that look similar.

## 2. End-to-end tests

Run with **Playwright** in a real Chromium browser, against a production build with a real database, Redis and a mail catcher (Mailpit). They walk through what a real person does:

- Sign up with the code sent by e-mail.
- Admin sign-in with its extra e-mailed code.
- The Cloudflare Turnstile check (with Cloudflare's test keys).
- The admin panel on its own address, and that the public site hides it.
- A vendor's store, products and recorded greeting.
- Entering the 3D market and the leave door.

If a test fails, the HTML report and screenshots are attached to the GitHub run.

## 3. Build checks

On every pull request:

- Database migrations run on an empty database, then run again and must change nothing.
- The production seed must create no demo accounts.
- The production build must succeed, and the market server must answer its health check.
- The Docker Compose files must be valid.

## 4. Load tests

| Test | How | Result |
|---|---|---|
| Market | Script that joins many light simulated visitors to one room, walking and chatting, in steps, while reading server stats | 150 of 150 joined on a laptop, 95% joined in under 40 ms. Room size later raised to 400, then 600 |
| Voice | Script that puts simulated speakers and listeners in a separate voice room, each listener taking up to 25 speakers | Used to size the voice server and set the voice room limit to 1,500 |

Load-test accounts are kept out of booth visit counts, so they never pollute vendor stats. Load tests were not run against the live site while vendors were using it.

## 5. The rehearsal (16 December)

A full run-through the day before opening, with vendors in their booths, the security team on duty and the opening show played live. It found real problems that tests could not:

| Found in rehearsal | Fixed before opening |
|---|---|
| The opening show could be started or stopped by mistake | Confirm dialog, and it can be restarted from the start |
| Music stopped when everyone left the market | The room stays alive while music plays |
| Radio talk button cut off on phones | Tap to keep it on, and touch interruptions no longer cut the mic |
| Picking a song scrolled the DJ panel away | Fixed the list |
| Anyone could mute or report the admin | Blocked in the interface, in voice and on the server |
| The back button was easy to hit by mistake | Replaced with a door that asks before leaving |
| Some vendors typed several sizes in one line | Sizes are now split and read correctly |

All of these went through pull requests with green checks before the opening.

## 6. Checks on opening day

- Every server healthy with all status checks passed.
- Room size setting confirmed inside the running container (600).
- Music files that failed to upload were re-encoded and uploaded again.
- A disk snapshot taken before opening.

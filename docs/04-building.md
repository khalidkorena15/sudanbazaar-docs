# 04. How it was built

## Approach

1. **A written brief first.** A detailed build prompt described the market, the roles, the voice rules, the admin tools and the look, before any code was written.
2. **Ten milestones.** Each one was built, run locally in Docker and tried by hand before the next started.
3. **Local first.** The whole stack ran on a Windows PC with Docker Desktop, then on a public test address, and only then on the main domain.
4. **Small changes, one at a time.** After the first release, every change went into its own branch and pull request, passed the automatic tests, and was merged into `main` before deploying.

## The ten milestones

| # | Milestone | Result |
|---|---|---|
| 1 | Foundation | Sign-up and sign-in, roles, bazaars with opening hours, Arabic and English, live room connection |
| 2 | The 3D market | Kiosks, plaza, walking by keys, tap or joystick, camera control, day and night |
| 3 | Avatars | Sudanese outfits, skin tones, staff uniforms, emotes and reactions |
| 4 | Voice and chat | Voice rules, groups, private messages, vendor camera |
| 5 | Products and contact | Product cards, WhatsApp and call buttons that log leads, saved items, shareable links, store pages |
| 6 | Vendor dashboard | Store, products, booth designer with 3D preview, bookings, leads with CSV export, team |
| 7 | Admin and live control | Approvals, users, security team, reports, moderation log with undo, music, broadcast, stage |
| 8 | Events | Live auction, prize draw, stage performances, treasure-hunt passport, follow the group leader |
| 9 | Analytics | Heatmap, booth ranking by visits and leads, sponsor spots with views and clicks |
| 10 | Polish | Lite 2D mode, first-visit tour, load test |

![Avatar line-up](../images/market-avatars.jpg)

## Development workflow

- **Code** lived in a private GitHub repository.
- **Each change** went to a new branch with a clear name, such as `feat/size-prices` or `fix/dj-list`.
- **Each pull request** ran the full test suite on GitHub Actions. Nothing merged while a check was red.
- **After merging**, the change was deployed from `main` only, never from a branch.
- **The opening week** followed a freeze: no deploys during a live bazaar, and no server restarts.

## Feature timeline after the first release

| Dates | What was added or fixed |
|---|---|
| 25 to 28 Nov | Light and dark mode, invite links, account menu, confirm dialogs, clearer sign-in e-mail errors |
| 30 Nov | Vendor greeting, camera switch, sky control, social links, CI/CD, tests, rollback and pre-deploy backups |
| 1 Dec | Shared rate limits in Redis, products go live at once, sharper market on phones, Sudanese flag canopies, voice server upgrade |
| 2 to 3 Dec | Young modern avatars, realistic 3D characters, realistic-look sample, film mode for promo videos |
| 5 to 7 Dec | Handshake, tea, emote keys, stage rules, admin mic lock, bigger plaza and dance floor, music volume on iPhone, market ambience, vendor data deletion |
| 6 to 7 Dec | Load tests for the market and for voice, room size raised to 400 |
| 9 Dec | Security pass, store types and shop finder, iPhone mic fix, asset caching, shader warm-up, voice room for 1,500 |
| 10 to 16 Dec | 10-product limit, booth shelf picker, move a booth, photo shrinking, currencies, admin fills a store for a vendor, prices per size |
| 16 Dec | Confirm before starting or stopping the opening show, radio tap-to-talk, DJ list fix, admin can't be muted or reported, leave door with warning |
| 17 Dec | Room size raised to 600, staff names reserved |

![Opening show stage](../images/market-opening-show.jpg)

## Building for phones

Most visitors came from phones, so mobile was tested on real devices at every step:

- Buttons resized so notices, minimap and side buttons never cover each other.
- The 3D view renders sharp on phones and steps down quality only when the phone cannot keep up.
- iPhone audio session handled so the mic works while music plays.
- Safari mic help screen with steps for iPhone and Mac.
- Add to Home Screen opens the market full screen.

![Phone layout before and after](../images/mobile-before-after.jpg)

## Making the look

- 3D characters, stage and props came from a Blender asset pack, exported for the web.
- Kiosks were made modern, with Sudanese flag canopies, lanterns, palms and a lawn plaza with seating.
- A realistic-look mode was tried with photo-scanned materials and real sky lighting.

![Realistic look sample](../images/market-realistic-look.jpg)

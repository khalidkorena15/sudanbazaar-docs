# Sudanese Virtual Bazaar: project documentation

**البازار السوداني الافتراضي** is a 3D multiplayer market that runs in the browser. Sudanese brands rent a kiosk, visitors walk around as avatars, talk to vendors by voice, browse products and contact the seller on WhatsApp. No app to install and no payments on the site.

This repository documents how the platform was planned, built, deployed, tested, secured and run, up to the live opening night on **17 December 2026**. It holds no source code. The platform code lives in a private repository.

![The market plaza on opening night](images/market-plaza.jpg)

## Opening night in numbers

| | |
|---|---|
| Opening | Thursday 17 Dec 2026, 6 to 11 PM (Cairo / Khartoum time) |
| Visits (24 h, Cloudflare) | 875 visits, 1,270 page views |
| Accounts signed in | At least 72 different people, 46 of them new on the night |
| Booth visits | 533 |
| Countries | More than 20, led by Egypt, the US, Saudi Arabia, Poland, the UAE, Sudan and the UK |
| Devices | 657 mobile, 560 desktop, 54 tablet |
| Server error rate (5xx) | 0.01% |
| Peak CPU, app server | about 11% |
| Peak CPU, voice server | about 4% |
| Downtime during the event | none |

Full details: [Launch night report](docs/10-launch-night.md).

## The platform at a glance

- A 3D market in the browser with Sudanese flag canopies, kiosks, a plaza, a stage with a dance floor and day/night lighting.
- Avatars in jalabiya, imma, taqiya, toub or abaya, and realistic 3D characters.
- Voice: vendors talk to visitors at their booth, friends talk in groups, staff talk on a radio channel, and the admin can broadcast to everyone.
- Vendor dashboard: store page, up to 10 products, size prices, currencies, booth colours and shelf.
- Admin panel on its own subdomain: approvals, live control, moderation with undo, security team with per-guard permissions, music, opening show, sponsors.
- Lite 2D mode for weak phones, with the same voice, chat and products.

![A vendor kiosk inside the market](images/market-booth.jpg)

## Documentation

| # | Page | What it covers |
|---|---|---|
| 01 | [Idea and scope](docs/01-idea-and-scope.md) | The problem, the goals and the product decisions |
| 02 | [Architecture](docs/02-architecture.md) | Services, how they talk, and the key design choices |
| 03 | [Tools and stack](docs/03-tools-and-stack.md) | Every tool and service used, and why |
| 04 | [How it was built](docs/04-building.md) | Milestones, the Git workflow and the feature timeline |
| 05 | [Infrastructure](docs/05-infrastructure.md) | AWS servers, firewalls, Cloudflare and DNS |
| 06 | [Deployment](docs/06-deployment.md) | Containers, CI/CD, releases, rollback and backups |
| 07 | [Testing](docs/07-testing.md) | Unit, end-to-end, load tests and the rehearsal |
| 08 | [Security](docs/08-security.md) | Sign-in, roles, bot protection and moderation |
| 09 | [Monitoring and operations](docs/09-monitoring-and-operations.md) | What was watched and how problems were handled |
| 10 | [Launch night](docs/10-launch-night.md) | What happened on 17 December, with the numbers |
| 11 | [Costs](docs/11-costs.md) | What it costs to run |
| 12 | [Lessons and next steps](docs/12-lessons-and-next-steps.md) | What worked, what to change, what comes next |

## Timeline

| Date | Milestone |
|---|---|
| Nov 2026 | Product brief, domain bought, AWS account created |
| 25 Nov | First version of the platform in the private repository |
| 30 Nov | CI/CD with automatic tests; first pull requests |
| 1 to 9 Dec | Voice fixes, mobile work, avatars, security pass, caching |
| 10 Dec | Vendor registration opens (30 kiosks) |
| 10 to 16 Dec | Vendor features, admin tools, guide videos |
| 16 Dec | Full rehearsal with vendors |
| 17 Dec | Opening night, 6 to 11 PM |

125 commits and 52 merged pull requests from first commit to opening night.

---

Built by **Khalid Korena**, Cloud Solutions Architect and DevOps Engineer. Portfolio: [khalidkorena15.github.io](https://khalidkorena15.github.io). Live site: [sudanbazaar.com](https://sudanbazaar.com).

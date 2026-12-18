# 10. Launch night: 17 December 2026

**The First Sudanese Virtual Bazaar** opened on Thursday 17 December 2026 at 6 PM and closed at 11 PM, Cairo and Khartoum time. It ran the full five hours with no downtime.

![A vendor kiosk on opening night](../images/market-booth.jpg)

## Before opening

| Time | What happened |
|---|---|
| Afternoon | Both servers checked: running, all status checks passed |
| Afternoon | Last change deployed: room size 600 and reserved staff names. Room size confirmed inside the running container |
| Afternoon | Voice server started again after being stopped; its fixed IP meant no DNS change was needed. Mic tested |
| 4:45 PM | Snapshot of the whole app disk ("before-opening") |
| Afternoon | Music library finished: tracks that were blocked on upload re-encoded and uploaded |
| Before 6 PM | Message to all vendors to be in their booths at 6 |
| 5:55 PM | App server at about 7% CPU, voice at about 3% as early visitors arrived |

![Both servers healthy before opening](../images/aws-ec2-instances.jpg)

## During the event

| Time | What happened |
|---|---|
| 6:00 PM | Market opens. Opening show and opening word played |
| 6:15 to 6:45 PM | Peak load: app server about 11% CPU |
| 6:37 PM | One visitor on an iPhone sees an error page. Server logs show no error, so the cause was on the device. Advised a fresh tab or another device |
| 7:00 PM | Load steady at 8 to 10% |
| 8:00 PM | Second wave, about 9%. Moderation actions taken and logged |
| 9:15 PM | More songs prepared and added for the DJ |
| 9:23 PM | Voice server checked: load near zero, 691 MB of 3.7 GB memory used, no errors. Visitors on Android, iPhone, iPad (from Instagram) and Windows connected over UDP in under a second |
| 11:00 PM | Market closes on schedule; the room closes by itself |

![CPU on both servers through the opening](../images/cw-cpu-opening-peak.jpg)

The tall spikes in the 24-hour view are deploys (building the containers), not visitors. The highest load from real visitors was about 11% on the app server.

![CPU over 24 hours](../images/cw-cpu-24h.jpg)

## Traffic (Cloudflare, last 24 hours)

| Metric | Value |
|---|---|
| Visits | 875 |
| Page views | 1,270 |
| Requests | about 193,000 |
| Data served | 9.5 GB |
| Server errors (5xx) | 0.01% |
| Devices | 657 mobile, 560 desktop, 54 tablet |
| Market page (/world) opened | 225 times |

![Requests, data and error rate](../images/cf-requests.jpg)

![Page views and visits over time](../images/cf-visitors.jpg)

## Inside the platform (database)

| Metric | Value |
|---|---|
| Accounts in total | 122 |
| New accounts since the rehearsal (16 Dec) | 76 |
| New accounts during the opening (6 to 11 PM) | 46 |
| Different accounts that signed in from opening day | at least 72 (visitors, vendors and staff) |
| Booth visits on opening day | 533 |
| Most people inside the market at the same moment | about 22 |

People came and went over the five hours, so the number inside at any one moment was much lower than the number who took part.

### From visit to market

Of 875 site visits, 225 reached the market page and 46 new accounts were made during the opening. Most people who opened the site did not sign up. Two reasons stand out: the market is members only, so every visitor has to register first, and some iPhone visitors hit an error page on the home page (see below). Both are on the list for the next bazaar.

### Where visitors came from (page views)

| Country | Page views |
|---|---|
| Egypt | 430 |
| United States | 200 |
| Saudi Arabia | 165 |
| Poland | 117 |
| United Arab Emirates | 108 |
| Sudan | 90 |
| United Kingdom | 55 |

Plus Ireland, Germany, France, Qatar, Singapore and others: more than 20 countries in all.

![Map of page views by country](../images/cf-countries.jpg)

![Top pages and devices](../images/cf-pages-devices.jpg)

## Issues and how they were handled

| Issue | Cause | Fix |
|---|---|---|
| Some songs would not upload | Cloudflare's firewall blocked the files for their content | Re-encoded each song and uploaded again |
| An upload page failed right after a deploy | The open page belonged to the previous version | Reload the page |
| Room size setting not applied | The value was not passed into the container | Passed it through the production Compose file, redeployed, confirmed inside the container |
| Error page on the home page for some iPhone visitors | The 3D scene behind the home page title needs WebGL. When the phone could not start it (low memory, Lockdown Mode, or an in-app browser), the whole page fell to the error screen. It happened on the phone, so no server error was logged | Fresh tab or another device on the night. Fix planned: keep the still picture when 3D fails, switch the market to lite mode instead of the error page, and log phone errors on the server |
| One failed Google sign-in | Sign-in code expired or used twice | Signing in again works |

## After closing

- Thank-you message to all vendors: they continue with the platform, with prizes, competitions and events coming, and a suggestions form later.
- A thank-you story for visitors.
- Cloudflare numbers and screenshots saved for this report.

# 12. Lessons and next steps

## What worked

- **Two servers, split by job.** Voice never affected the website, and the reverse.
- **Server-side rules.** No cheating, no stage invasions, and moderation that sticks.
- **Tests on every change.** Many small pull requests, each checked, meant no surprise breakages in the final week.
- **A real rehearsal.** It found seven problems that no automatic test would have caught, all fixed before opening.
- **A deploy freeze on the night.** Nothing changed while vendors were live.
- **Cloudflare in front.** Protection, caching and analytics with no extra cost, and the app server hidden behind it.
- **Plenty of headroom.** Peak CPU of about 11% on the app server.

## What to improve

| Area | Change |
|---|---|
| iPhones and in-app browsers | Keep the home page working when the 3D scene cannot start, fall back to lite mode in the market, and record phone errors on the server |
| Sign-up | Fewer steps from the first visit to the market, and a clearer Google button. Track where people stop |
| Caching | Raise the cache hit rate from about 13% to cut data served |
| Music uploads | Convert files on the server automatically, so the firewall never sees the original |
| Monitoring | CloudWatch alarms that send a message, instead of checking charts by hand |
| Backups | Scheduled daily database dumps copied off the server |
| Disk | Automatic cleanup of old build images after each deploy |
| Server updates | Apply pending Ubuntu updates and restart in a quiet window between bazaars |

## Next steps

- A suggestions form for vendors.
- Prizes, competitions and events in the next bazaars.
- Ramadan and Eid bazaars.
- Vendor subscriptions to cover running costs.
- Vendor live cameras, opened step by step as load allows.
- More countries when there is demand.

![A realistic character in the night market](../images/market-realistic-avatar.jpg)

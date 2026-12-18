# 11. Costs

The first bazaar was free for vendors, so the platform was built to run on very little.

| Item | Choice | Cost |
|---|---|---|
| App server | AWS m7i-flex.large | Running on the AWS Free plan |
| Voice server | AWS c7i-flex.large | Running on the AWS Free plan |
| Disk snapshots | EBS snapshots of 25 GB | Under 1 USD a month |
| Domain | Cloudflare Registrar | About 10 USD a year |
| DNS, proxy, WAF, Turnstile, analytics | Cloudflare free plan | Free |
| E-mail codes | Brevo free tier | Free |
| Voice | Self-hosted LiveKit on the voice server | No per-minute fees |
| Source control and CI/CD | GitHub | Free tier |
| Payments | None on the site | No payment fees |

## What keeps it cheap

- **Voice rules.** Each person only receives the few voices they should hear, so voice traffic grows with neighbours, not with the crowd.
- **Small images.** Photos are shrunk on the phone, then stored as WebP with thumbnails.
- **Caching.** 3D files, sounds and fonts are cached at Cloudflare and in the browser for a day.
- **Right-sized servers.** Peak CPU on opening night was about 11%, so the current servers have plenty of room.
- **Self-hosted services.** Database, cache, storage and voice run in containers on the two servers instead of paid managed services.

## Where cost will grow

1. More concurrent visitors per bazaar, which mostly adds voice traffic.
2. Cache hit rate was only about 13% on opening night, so most data came from the server. Raising it will cut data transfer.
3. Several bazaars at the same time, which would need more market processes behind the gateway.

The plan is to cover running costs with vendor subscriptions from the next bazaars.

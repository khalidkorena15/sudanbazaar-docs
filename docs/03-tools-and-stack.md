# 03. Tools and stack

## Application

| Area | Tool | Used for |
|---|---|---|
| Language | TypeScript | All application code, front to back |
| Web framework | Next.js 15 | Pages, server actions, API routes |
| 3D | Three.js with React Three Fiber | The market, avatars, kiosks, lighting |
| Live sync | Colyseus 0.16 | Multiplayer rooms and shared state |
| Voice | LiveKit (server v1.13) and livekit-client | Voice rooms, radio, broadcast, vendor camera |
| Database | PostgreSQL 16 with Drizzle ORM | Data and migrations |
| Cache and events | Redis 7 | Rate limits, caches, events channel |
| File storage | MinIO (self-hosted, in Docker on the app server) | Photos, music, greetings, documents |
| Image processing | sharp | WebP conversion and thumbnails |
| Styling | Tailwind CSS | Light and dark themes, Arabic right-to-left layout |
| Package manager | pnpm workspaces | One repository with web, realtime and shared packages |

## Infrastructure and delivery

| Area | Tool | Used for |
|---|---|---|
| Cloud | AWS EC2, eu-north-1 (Stockholm) | Two Ubuntu 24.04 servers |
| Containers | Docker and Docker Compose | Every service runs in a container |
| Web server | Caddy | HTTPS and routing on both servers |
| Server setup | AWS CloudShell scripts | Create servers, firewalls, deploy role, secrets file |
| Server access | EC2 Instance Connect | Browser terminal, no SSH port open to the internet |
| Source control | GitHub (private repository) | Branches, pull requests, history |
| CI/CD | GitHub Actions | Tests on every pull request, one-button deploy |
| Deploy auth | AWS IAM with GitHub OIDC, AWS Systems Manager | Deploy without SSH keys or open ports |
| Backups | EBS snapshots, database dumps before each deploy | Recovery points |
| Monitoring | Amazon CloudWatch | CPU, network and status checks |

## Edge, domain and e-mail

| Area | Tool | Used for |
|---|---|---|
| Domain | Cloudflare Registrar | sudanbazaar.com |
| DNS and proxy | Cloudflare | DNS, HTTPS proxy, caching, hiding the app server |
| Protection | Cloudflare WAF and bot protection | Blocking attacks and bad bots |
| Human check | Cloudflare Turnstile | Invisible check on sign-up and sign-in |
| Analytics | Cloudflare Web Analytics and traffic analytics | Visits, countries, devices, errors |
| E-mail | Brevo SMTP | Sign-in codes from no-reply@sudanbazaar.com |
| Sign-in | Google OAuth | One-tap sign-up |

## Testing

| Tool | Used for |
|---|---|
| Vitest | Unit tests |
| Playwright | End-to-end tests in a real browser |
| Mailpit | Catching sign-in e-mails during tests |
| Custom load test scripts | Hundreds of simulated visitors in the market, and simulated speakers and listeners in voice |

## Content and media

| Tool | Used for |
|---|---|
| Blender | 3D assets: characters, stage, props |
| OBS Studio | Recording the market for promo reels and the opening shot |
| ElevenLabs | Sudanese-Arabic voice-overs for guide videos and the opening word |
| FFmpeg | Video editing, audio conversion, captions |
| Built-in film mode | Scripted camera shots of the market for promo videos |

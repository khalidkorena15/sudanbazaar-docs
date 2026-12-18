# 06. Deployment

## Containers

Every part runs in Docker. One Compose file describes the services, and a second file adds the production settings for AWS (no exposed database ports, HTTPS, room size, real domains).

On the app server:

| Container | Role |
|---|---|
| gateway | Caddy, the only container reachable from the internet (ports 80 and 443) |
| web | Next.js site and API |
| realtime | Colyseus market rooms |
| migrate | Runs database migrations, then exits |
| postgres | Database |
| redis | Cache and events |
| minio | Object storage for photos and music |

On the voice server: **livekit** and **caddy**.

## The release path

```mermaid
flowchart LR
  A["New branch"] --> B["Pull request"]
  B --> C["Automatic checks<br/>(GitHub Actions)"]
  C -->|all green| D["Merge into main"]
  C -->|any red| A
  D --> E["Deploy from main"]
  E --> F["Database backup"]
  F --> G["Pull, rebuild, restart"]
  G --> H["Health check on the live site"]
```

### Automatic checks on every pull request

Three jobs run in parallel on GitHub Actions:

1. **check**: clean install, type checks, unit tests, Compose files valid.
2. **build**: migrations on an empty database (run twice, the second must change nothing), production seed creates no demo accounts, production build, the market server answers its health check.
3. **e2e**: the built site with a real database, Redis and a mail catcher, tested in a real browser. On failure, the report and screenshots are attached to the run.

### Deploying

Two ways, both from `main` only:

- **One-button deploy** in GitHub Actions. It must be started by hand and confirmed by typing `deploy`, so it never runs by itself during a live bazaar. It re-runs all tests, then signs in to AWS with a short-lived token (OIDC, no stored keys), and uses AWS Systems Manager to update the app server. No SSH and no open port.
- **Manual deploy** from the AWS browser terminal: fetch `main`, reset to it, rebuild and restart the containers, then clean old images. This was the path used most in the last week.

After every deploy the latest commit on the server is printed and the site is opened to confirm the change.

### Rollback

Run the deploy again with an older commit. Code goes back; the database keeps its data, because migrations only add and never remove.

## Backups

| What | When | Where |
|---|---|---|
| Database dump | Before every one-button deploy (last 10 kept). If the dump fails, nothing deploys | App server |
| EBS snapshot of the whole app disk | Before the opening, and after it | AWS snapshots |

![Creating the before-opening snapshot](../images/aws-snapshot-create.jpg)

![The snapshot in the list](../images/aws-snapshot-list.jpg)

## Deploy rules for event days

- No deploys during a live bazaar.
- No server restarts during a live bazaar, even when Ubuntu asks for one.
- Every fix waits for green checks, even on the day before opening.
- Disk space checked after each deploy, since each build adds images; old images are pruned.

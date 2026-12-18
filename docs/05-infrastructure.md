# 05. Infrastructure

## Where it runs

Two virtual servers on AWS EC2 in **eu-north-1 (Stockholm)**, both Ubuntu 24.04 with Docker.

| Server | Type | Size | Runs |
|---|---|---|---|
| bazaar-app | m7i-flex.large | 2 vCPU, 8 GB RAM, 25 GB disk | Gateway, web app, live market, PostgreSQL, Redis, MinIO file storage |
| bazaar-voice | c7i-flex.large | 2 vCPU, 4 GB RAM, 10 GB disk | LiveKit and its own Caddy |

Voice sits on its own server so heavy audio traffic can never slow down the website or the market, and the other way round. The two servers are in different availability zones.

![Both servers running with all status checks passed](../images/aws-ec2-instances.jpg)

## How the servers were created

The servers were not clicked together by hand. A script run in **AWS CloudShell**:

1. Checks the server types are offered in the region.
2. Finds the default network and the latest Ubuntu 24.04 image.
3. Creates one firewall (security group) per server with only the ports each one needs.
4. Launches both servers (25 GB disk for the app, 10 GB for voice).
5. Gives each server a fixed public IP (Elastic IP), so the address survives a stop and start.
6. Prints which address goes to which DNS name.

Docker and the project were then installed on each server from the AWS browser terminal.

The script is safe to run twice: anything that already exists is reused.

## Firewalls

**App server.** Web ports only. After the site worked through Cloudflare, a second script locked ports 80 and 443 to **Cloudflare's address ranges only**, so nobody can reach the server directly and go around Cloudflare's protection. That is why the app firewall has 45 rules.

![App server inbound rules](../images/aws-sg-app-inbound.jpg)

**Voice server.** HTTPS for signalling, plus TCP 7881 and UDP 7882 for audio. Voice cannot go through Cloudflare's proxy, so its DNS record is DNS-only.

![Voice server inbound rules](../images/aws-sg-voice-inbound.jpg)

**SSH.** Port 22 is open only to AWS's own browser terminal (EC2 Instance Connect), not to the internet. There are no SSH keys to lose.

**Database, Redis and MinIO** have no public ports at all. They are reachable only inside Docker on the app server.

## Cloudflare

| Feature | Setting |
|---|---|
| Registrar | sudanbazaar.com bought and renewed at Cloudflare |
| DNS | Main site and admin subdomain proxied (orange cloud); voice subdomain DNS-only |
| HTTPS | End to end: Cloudflare to the visitor, and Caddy certificates on the servers |
| WAF and bot protection | On. Managed rules stayed on during the event |
| Turnstile | Invisible human check on sign-up and sign-in |
| Caching | 3D models, textures, sounds and fonts cached for a day |
| Analytics | Web Analytics beacon allowed in the site's security policy |

## Addresses

| Address | Purpose |
|---|---|
| sudanbazaar.com | Public site and the market |
| admin.sudanbazaar.com | Admin panel, hidden from the public site |
| Voice subdomain | LiveKit signalling and media |

A test address was used before launch, then the site moved to the main domain and the test data was deleted.

## Storage

There is no AWS S3 bucket. Photos, music and documents are stored by MinIO, which runs in Docker on the app server and keeps its files on the same disk as the database. This keeps cost and setup low for the first bazaars. Two things follow from it:

- **Disk space** is shared by vendor photos and the database, so it is checked after each bazaar.
- **One disk holds everything**, which is why the whole app disk is snapshotted before and after each bazaar.

Moving files to S3 is an option for later, when the number of vendors grows.

## Secrets

Secrets (database password, signing keys, voice keys, storage keys, e-mail and Google keys) live only in a `.env` file on each server, made by a script that generates fresh random values. They are never in the repository and never pasted in chat.

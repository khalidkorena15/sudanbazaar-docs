# 02. Architecture

The platform is split into a few small services that each do one job. They run as containers on two servers: one for the website and the live market, one for voice.

## Overview

```mermaid
flowchart LR
  V["Visitor browser<br/>(3D market, lite map, dashboards)"]
  CF["Cloudflare<br/>DNS, proxy, WAF, bot check, cache"]

  subgraph APP["App server (AWS EC2)"]
    GW["Gateway<br/>(Caddy, HTTPS)"]
    WEB["Web app<br/>(Next.js)"]
    RT["Live market server<br/>(Colyseus)"]
    PG[("PostgreSQL")]
    RD[("Redis")]
    ST[("MinIO<br/>(files on the app server disk)")]
  end

  subgraph VOICE["Voice server (AWS EC2)"]
    LK["LiveKit<br/>(voice SFU)"]
    VC["Caddy<br/>(HTTPS for signalling)"]
  end

  V --> CF --> GW
  GW --> WEB
  GW --> RT
  WEB --> PG
  WEB --> ST
  WEB -- "events" --> RD
  RD -- "events" --> RT
  RT --> PG
  V -- "voice signalling" --> VC --> LK
  V -- "voice media (UDP)" --> LK
```

## The services

| Service | Job |
|---|---|
| **Web app** | All pages: landing, sign-up, store pages, vendor dashboard, admin panel. Also the API that hands out short-lived tokens for the market and for voice |
| **Live market server** | One room per bazaar. Keeps everyone's position, look, animation and status in sync about 10 times a second. Decides moves, bans, mutes and the music clock, so a modified browser cannot cheat |
| **Voice server** | Routes audio between people. Each browser only subscribes to the voices it should hear, so bandwidth grows with neighbours, not with the crowd |
| **PostgreSQL** | Users, stores, products, bazaars, bookings, leads, reports, moderation log |
| **Redis** | Shared rate limits, short caches, and an events channel so changes made on the website (a booth edit, a ban) reach the live market at once |
| **MinIO** | Product photos, logos, music, vendor greetings and verification documents. Runs in Docker on the app server and keeps files on its disk (not AWS S3) |
| **Gateway** | One HTTPS entry for the web app and the live market |

## What happens when a visitor enters

```mermaid
sequenceDiagram
  participant V as Visitor
  participant W as Web app
  participant R as Live market
  participant L as Voice
  V->>W: open the bazaar page
  W-->>V: booths, products, sponsors, look
  V->>W: ask for a market pass
  W-->>V: short-lived signed pass (who, role)
  V->>R: join the bazaar room with the pass
  R->>R: check pass, opening hours, bans, room size
  R-->>V: live state of everyone in the room
  V->>W: ask for a voice pass
  W-->>V: voice pass (what this role may send)
  V->>L: connect to voice
  loop a few times a second
    V->>V: pick which voices to hear and how loud
  end
```

## What happens when a visitor walks up to a kiosk

Product details appear only when a visitor gets close to a kiosk, and this puts almost no load on the server:

1. **On entering the market**, the phone asks the web app once for all the booths: names, products, prices and offers.
2. **The web app checks Redis first.** If the booths were loaded in the last minute, it answers from Redis. If not, it asks PostgreSQL once, keeps the result in Redis for a minute, and answers. A crowd entering at the same time costs the database one query, not hundreds.
3. **The phone keeps all booth data.** When the visitor walks up to a kiosk, its panel opens from data already on the phone. No request to the server and no database query.
4. **Product photos load only when they are shown**, through Cloudflare, then the web app, then MinIO. After that the browser keeps them, so the next look costs nothing.
5. **The people around** come from the live market server, and **the vendor's voice** from the voice server.

So standing at a kiosk never touches the database. The only server work is the first load of each photo, which Cloudflare caching takes off the server.

## Key design choices

| Topic | Choice | Why |
|---|---|---|
| Server authority | The market server decides movement, bans, mutes, stage access and bids | A modified browser cannot teleport, skip a ban or climb the stage |
| Voice routing | Rules decide who hears whom: booth, group, staff radio, admin broadcast, stage performer | Keeps voice useful and cheap, and avoids a noisy open-mic crowd |
| Synced music | The room stores which track started and when; each browser seeks to the same second | Everyone hears the same moment without streaming audio through the server |
| Website to market | Changes travel through a Redis events channel | No polling, and it keeps working with more than one market process |
| Images | Shrunk on the phone before upload, then converted to WebP with a thumbnail | Fast pages on mobile data, small storage |
| Lite mode | Same room, voice and panels, drawn as a 2D map | Old phones and devices without 3D support can still shop and talk |
| Room size | One room holds up to 600 people | Vendors and visitors stay in the same market instead of being split into copies |
| Caching | 3D models, textures, sounds and fonts cached for a day in the browser and at Cloudflare | Repeat visits load fast and the server sends less |

## Roles

| Role | Can do |
|---|---|
| Visitor | Walk, voice, group chat, save and share products, contact vendors |
| Vendor | Everything a visitor can, plus their store, products, booth look and shelf |
| Security guard | Mute, block chat, freeze, move to the entrance, warn, kick, 24 h ban, each one only if granted |
| Moderator | All moderation actions |
| Admin | Everything, including permanent bans, undo, roles, music, broadcast, stage and the opening show |

Guards cannot act on other staff, and the admin cannot be muted or reported.

# 09. Monitoring and operations

## What was watched

| Signal | Tool | How often on opening night |
|---|---|---|
| CPU, network, status checks for both servers | Amazon CloudWatch, EC2 console | Every 15 to 30 minutes |
| Visits, countries, errors, cache hits | Cloudflare analytics | Before, during and after |
| App errors | Container logs on the app server, filtered for errors | When something was reported |
| Voice health | LiveKit logs, memory, disk, container status on the voice server | Once during the event |
| Who is online, open reports, approvals, leads | Admin overview | Throughout |
| Moderation actions | Moderation log | Throughout |

![Admin overview: online now, reports, approvals, leads, stores and users](../images/admin-overview.jpg)

## Alert thresholds

- App server CPU above **40%** for more than a few minutes: investigate. The flex instance type runs at full speed most of the time, but sustained high load is the sign to act.
- Any 5xx error spike on Cloudflare.
- A server status check that is not 3/3.

None of these were reached during the event.

## Live control

The admin runs the event from **Live control**: enter a bazaar and open the control panel for people, reports, radio, music, stage and broadcast. Vendor cameras have one global switch that cuts every stream at once.

![Live control in the admin panel](../images/admin-live-control.jpg)

Emergency tools available during the event:

- Mute every visitor's mic at once and broadcast a message to everyone.
- Lock mics for everyone, or for everyone except vendors.
- Start, stop and restart the opening show, with a confirm step.
- Lock the sky to day or night for everyone.

## Runbook used on the night

| Situation | Action |
|---|---|
| A visitor sees an error page | Check app logs for errors. If none, the problem is on the visitor's device: close all tabs, open the site again (or in a private tab), or use another device |
| A song will not upload | Re-encode the file (AAC in M4A, or mono OGG) and upload again. The original file was being blocked by the firewall for its content |
| A page acts on an old version after a deploy | Reload. Old pages can call actions that no longer exist |
| A guard needs to be removed | Users page, change the role back to visitor. Their sessions end at once |
| A store needs to be hidden | Mark its kiosk fee as unpaid. Booths show only when approved and paid. Do not delete |
| Someone was banned by mistake | Undo from the moderation log |
| Ubuntu asks for a restart | Wait until after the event |
| Check the closing time | Read the bazaar's opening and closing times from the database. The market closes the room by itself at the closing time |

## Operations rules

- No deploys and no restarts during a live bazaar.
- Snapshot the app disk before and after each bazaar.
- Every terminal command is checked before it runs, and long logs are filtered to errors only.
- All changes, even urgent ones, go through a pull request with green checks.

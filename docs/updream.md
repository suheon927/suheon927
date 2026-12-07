# UP-Dream service

Our youth group used a spreadsheet for attendance, a calendar for room reservations and a chat for notices. I built and operate the member apps, the admin website, the on-site admin app, and the server they share. After release, organizers asked to see members by attendance frequency, so I added that view to the roster.

<a id="stack-and-responsibilities"></a>
<a id="engineering-decisions"></a>

## System structure

| Who is using it? | What happens? |
| --- | --- |
| A member on a phone | They read notices and book a room. |
| An organizer at a desk | They compare roster entries, approve registrations and link duplicate accounts. |
| An organizer at a gathering | They open the roster and record attendance. |

Changes from all three clients reach the same TypeScript API. The server checks who can make the change and saves it in PostgreSQL. ECS Fargate runs the server and its runtime as a container, so I do not need to administer a virtual machine.

<a id="from-screen-behavior-to-implementation"></a>
<a id="3-member-app-recover-sessions-and-refresh-screen-data-safely"></a>

## Member app

I was building for both mobile platforms on my own. React Native let me share the booking screens and request logic, and Expo kept both build configurations in one project. Android still uses that setup. The iOS member app moved to Swift and SwiftUI in version 2.0 in November 2026. Its roster uses SwiftUI’s text scaling so that names grow with the user’s iPhone text size setting.

## Admin web

A person could already have months of attendance before registering. React lets the organizer keep two searches and selections on screen independently. They can change one candidate while keeping the other in view to compare before linking. In the attendance editor a TypeScript type limits status to present, absent or unmarked, so an unsupported value can be caught during development.

### AI case: account merge

An early AI-assisted implementation matched two logins for the same member but failed to associate them with the intended attendance history. I changed the rule so both login methods point to one roster entry. The attendance stays with that entry.

<a id="from-screen-behavior-to-implementation-1"></a>
<a id="1-admin-app-keep-sessions-and-permitted-actions-consistent"></a>

## Administrator app

On a phone an organizer opens one person’s attendance history separately. A wide iPad can show it beside the roster. SwiftUI reports the available width, so the Swift editor can keep the same attendance logic and change how it presents the history. An unmarked entry remains distinct from an explicit absence.

### 2. Shared API: save attendance with conflict detection

Two organizers may open the same entry. On save, the server compares the version each organizer opened with the current version. If another edit has already been saved, the second organizer can review the latest entry before retrying. A PostgreSQL transaction saves each accepted change and its history together, so a failed write cannot leave the two out of step.

<a id="how-i-used-ai--member-app"></a>
<a id="how-i-used-ai--administrator-app"></a>

## How I used AI during development

- **A slow-loading journal.** I proposed fetching the journal during startup. Codex implemented the change so a screen opened mid-fetch could wait for the same request. A test delayed the response and checked that one fetch displayed the journal. Refreshing explicitly made a second request.
- **Sensitive fields.** I used Codex to write tests for the server’s encryption routine. With synthetic text we checked two outcomes. The original text could be recovered, and decryption failed when the ciphertext was modified.

## Bible text permissions and 66-book delivery

The license permits access for approved members. I obtained permission for the translation, stored the text in private S3 storage, and made the API check membership approval before returning it.

## Completed sign-ups

As of December 7, 2026, 46 of 63 attendees (73.0%) who attended at least 24 Sunday youth services had completed their account profile. Among everyone who attended at least once, 62 of 115 (53.9%) had completed it. The period begins on December 1, 2025 and includes 52 services through December 6, 2026. Each eligible person is counted once. Clergy and test accounts are excluded.

<a id="public-product-links"></a>

## Try the apps

[Member demo](https://yisuheon.dev/en/projects/updream/#demo) · [Admin demo](https://yisuheon.dev/en/projects/updream-admin/#demo) · [Screenshots and registration figures](https://yisuheon.dev/en/projects/updream/)

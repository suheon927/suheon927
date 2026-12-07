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

I chose React Native because I could share the booking screens and logic between iPhone and Android. Working on my own, I only had to implement the booking feature once for both platforms. Expo let me manage both build configurations in one project.

## Admin web

When one person had two accounts, I linked both sign-in methods to their existing roster entry, keeping the attendance they had accumulated before signing up. When someone used two sign-in methods, an organizer needed to compare the accounts before linking them. Keeping each selection in its own React state lets the organizer change one candidate while the other stays in view. In the attendance editor a TypeScript type limits status to present, absent or unmarked, so an unsupported value can be caught during development.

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

- **A slow-loading journal.** I proposed loading the gratitude journal at startup to reduce the wait when opening it. Codex implemented reuse of the request already in progress. In a test with a delayed response, opening the journal still made just one request. Manually refreshing it made a second.
- **Sensitive fields.** I used Codex to write tests for the code that encrypts selected personal data on the server. Using synthetic text, I checked that unmodified ciphertext decrypted to the original value and that altering part of it made decryption fail.

## Bible text permissions and 66-book delivery

The license permits access for approved members. I obtained permission for the translation, stored the text in private S3 storage, and made the API check membership approval before returning it.

## Completed sign-ups

As of December 7, 2026, 46 of 63 attendees (73.0%) who attended at least 24 Sunday youth services had completed their account profile. Among everyone who attended at least once, 62 of 115 (53.9%) had completed it. The period begins on December 1, 2025 and includes 52 services through December 6, 2026. Each eligible person is counted once. Clergy and test accounts are excluded.

<a id="public-product-links"></a>

## Try the apps

[Member demo](https://yisuheon.dev/en/projects/updream/#demo) · [Admin demo](https://yisuheon.dev/en/projects/updream-admin/#demo) · [Screenshots and registration figures](https://yisuheon.dev/en/projects/updream/)

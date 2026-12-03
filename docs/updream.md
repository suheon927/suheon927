# UP-Dream · Member app, admin web, admin app & shared backend

[Profile](../README.md) · Member app: [App Store](https://apps.apple.com/jp/app/id6797694035) · [Google Play](https://play.google.com/store/apps/details?id=kr.or.gimhaejeil.youth&hl=ja&gl=JP) · Administrator app: [App Store](https://apps.apple.com/jp/app/id6810673532) · [Service website](https://updream.church)

I independently planned, designed, developed, released, and operate UP-Dream for a church youth group. It replaced a split setup — room bookings on a shared Naver calendar and communication in a KakaoTalk open chat — with one service for membership approval, attendance, announcements, schedules, room reservations, prayer requests, and Bible reading.

The service has four surfaces: a **member app** on iOS and Android, an **admin web** console, a **native admin app** for iPhone and iPad, and a **shared TypeScript API** behind all three.

| Surface | Platform | Used for | Stack |
| --- | --- | --- | --- |
| Member app | iOS · Android | Everyday community activity, reflection, Bible reading | SwiftUI on iOS from v2.0 · React Native / Expo on Android |
| Admin web | Browser | Desk work: approvals, member records, account merges | TypeScript · React |
| Admin app | iPhone · iPad | On-site work such as Sunday attendance | Swift · SwiftUI |
| Shared API | AWS ECS Fargate | Sessions, permissions, business rules for every client | TypeScript · Supabase PostgreSQL · S3 |

### Completed sign-ups

Between 1 December 2025 and 3 November 2026 (48 Sunday youth services), **56 of the 114 people who attended at least once have a completed account (49.1%)**. Among regular attendees — 24 or more of the 48 services — **41 of 61 completed sign-up (67.2%)**. Sign-up requires roster verification and administrator approval.

<sub>Counts are unique people, excluding pastors and test accounts, checked against completed sign-ups (required details and terms accepted). Attendance comes from records saved in the app; unrecorded weeks are not counted as absences, so some recent attendance may be missing.</sub>

**Technical snapshot:** source, development records, and selected tests reviewed on 2026-09-17. These notes describe the implementation in the repository; individual App Store builds may contain an earlier subset of it.

[Member app](#member-app) · [Admin web](#admin-web) · [Administrator app](#administrator-app) · [AI case: account merge](#ai-case-account-merge) · [Bible permissions](#bible-text-permissions-and-66-book-delivery) · [Architecture](#system-structure) · [Engineering decisions](#engineering-decisions) · [Verification](#verification-in-the-repository)

## Try the apps

Install each app from the App Store (the member app is also on [Google Play](https://play.google.com/store/apps/details?id=kr.or.gimhaejeil.youth&hl=ja&gl=JP)). On the sign-in screen, choose **데모 계정으로 로그인** (Sign in with a demo account), then use the matching credentials below.

| App | Demo ID | Demo password | Start here |
| --- | --- | --- | --- |
| [UP-Dream](https://apps.apple.com/jp/app/id6797694035) | `updream.app.review` | `ZYQw0tEyqiWOTSZ80k1gwDsXyTVSLaux` | Explore the home screen, gratitude entries, and reflection history. [Demo guide](https://yisuheon.dev/en/projects/updream/#demo) |
| [UP-Dream Admin](https://apps.apple.com/jp/app/id6810673532) | `updream.admin.review` | `iSClZj1ZKzt5DKBDqmQsLN6lbIBFh3Vu` | Explore the operations overview, member directory, and attendance views. [Demo guide](https://yisuheon.dev/en/projects/updream-admin/#demo) |

The demo uses shared sample data. Other visitors may change it, and changes may remain. Please do not enter real names, contact details, private prayer requests, or other personal information.

[한국어 안내](https://yisuheon.dev/ko/projects/updream/#demo) · [日本語の案内](https://yisuheon.dev/ja/projects/updream/#demo) · [English instructions](https://yisuheon.dev/en/projects/updream/#demo)

## Member app

The member app connects everyday community activity with personal reflection and Bible reading.
I released the first member app for iOS and Android from one React Native / Expo codebase. In November 2026, I released version 2.0 of the [iOS member app](https://apps.apple.com/jp/app/id6797694035) in SwiftUI. The [Android member app](https://play.google.com/store/apps/details?id=kr.or.gimhaejeil.youth&hl=ja&gl=JP) continues to use React Native and Expo.
These screens show monthly personal records and navigation into the licensed Bible text.

<table>
<tr><th>Monthly reflection</th><th>Bible reading entry</th></tr>
<tr>
<td align="center" valign="top"><a href="../assets/screenshots/updream-growth.png"><img src="../assets/screenshots/updream-growth.png" width="260" alt="Monthly gratitude and QT reflection records using synthetic demo data"></a></td>
<td align="center" valign="top"><a href="../assets/screenshots/updream-bible.png"><img src="../assets/screenshots/updream-bible.png" width="260" alt="Bible entry screen with book and chapter navigation, bookmarks, and a Korean Bible Society copyright notice"></a></td>
</tr>
<tr>
<td>Review gratitude and Bible-reflection (QT) records by date, then open the relevant recording flow.</td>
<td>Choose a book and chapter, return to a bookmark, and open copyright information.</td>
</tr>
</table>

Development captures from August 22, 2026, using demo data. Click an image for the full-size view.
[Capture details](../assets/screenshots/README.md).

### From screen behavior to implementation

- **Reflection records:** monthly displays make past entries visible while the screen-data layer handles refreshes, request deduplication, and account-scope changes. The [session and refresh case](#3-member-app-recover-sessions-and-refresh-screen-data-safely) explains those boundaries.
- **Bible reading:** book metadata is bundled with the client; the selected text is fetched through an authenticated API. Bookmarks, highlights, and personal notes are kept separate from the shared Bible text.
- **Account changes:** a new account must not inherit the previous member's private records or downloaded text. Session invalidation and account-specific storage are part of the feature behavior.

### How I used AI — member app

I used **Claude Code and Codex** for scoped frontend work and integration, and **ImageGen**
for static illustrations. In the September 6 general-member interface update, Claude Code
prepared initial changes to the growth and mission screens. Codex handled the home screen,
shared theme, assets, calendar and reading-flow refinements, and integration checks.
The Bible viewer also began with a Claude-produced handoff that was integrated with the
application's routes and authenticated content delivery.

ImageGen produced the garden and mission-letter artwork. Labels, buttons, completion marks,
and member content in that September release used React Native components around the artwork. The
illustrations are bundled assets; the app does not generate them during a member's session.
The screenshots above predate that general-member visual update and show the youth-member workflow.

I set the product requirements and release scope. AI-assisted changes are checked against
the application's data and permission rules, with verification recorded separately from
implementation. Source records: `docs/guides/GENERAL_MEMBER_FAITH_GARDEN_2026_09_06.md`,
`mobile/assets/faith-garden/README.md`, and `deliverables/bible-viewer/HANDOFF.md`.

## Admin web

The admin web handles the heavier management work that is easier at a desk: membership approvals, member records, and linking accounts. It uses its own administrator session with two-step verification and calls the same permission-checked API as the mobile clients (`app/admin/`, `app/api/`).

### AI case: account merge

**Situation.** The same member had signed in with two different OAuth providers (for example Kakao and Apple), so they had two accounts. Their roster record already held attendance history, and the admin web needed to merge the accounts without losing it.

**What I delegated.** The account-merge feature in the admin web was implemented with an AI coding tool.

**What failed.** Finding likely duplicate accounts worked. Running the merge did not: the accounts stayed separate, and attendance remained attached to the wrong account.

**Cause.** The AI-generated merge treated the OAuth account as the unit and moved data from one account to another. Attendance, however, belongs to the roster record, not to the login account. Because the merge ignored where the data was actually attached, account fields moved while attendance stayed behind.

**Fix: change the axis.** I rebuilt the merge around the **roster record as the single identity** for a person. Each OAuth account is merged in as a login method attached to that record. Attendance was already attached to the roster record, so it never has to move or be rewritten.

**What changed in how I work.** Account and permission code is hard to undo when it goes wrong, so I no longer accept AI output there as-is; I edit and review it myself. AI handles clearly scoped screen work, and decisions about identity and permissions stay with me.

## Administrator app

The native administrator app brings daily operations to iPhone and iPad. Its screens expose
the work available to the signed-in administrator, while the shared API enforces permissions.

<table>
<tr><th>iPhone operations overview</th><th>iPad operations overview</th></tr>
<tr>
<td align="center" valign="top"><a href="../assets/screenshots/updream-admin-overview.png"><img src="../assets/screenshots/updream-admin-overview.png" width="220" alt="Native iPhone administrator overview with synthetic membership and attendance counts"></a></td>
<td align="center" valign="top"><a href="../assets/screenshots/updream-admin-ipad.png"><img src="../assets/screenshots/updream-admin-ipad.png" width="330" alt="Native iPad administrator overview using synthetic screen-rendering fixtures"></a></td>
</tr>
</table>

September 10, 2026 simulator captures. All displayed counts are synthetic test fixtures,
not usage or impact metrics. [Capture details](../assets/screenshots/README.md).

### From screen behavior to implementation

- **Operational overview:** outstanding approvals and attendance summaries provide entry points into administrator workflows.
- **Role-specific actions:** the interface uses server-provided capabilities to expose permitted actions. The server rechecks authorization when a request is made.
- **Session changes:** isolated Keychain storage and request-generation checks prevent an earlier session's response from restoring stale management state. See the [native session case](#1-admin-app-keep-sessions-and-permitted-actions-consistent).

### How I used AI — administrator app

I used AI assistance for the **SwiftUI frontend**, including screen implementation and
presentation. I defined the operational workflows and interface requirements. Sign-in and
every return to the app require Face ID or Touch ID; this is separate from the admin web's
two-step verification.

## Bible text permissions and 66-book delivery

I handled the copyright review and the work to secure permission for the **Korean 개역개정
translation** used in UP-Dream. The project checklist records that use permission was
confirmed; the supporting documents are retained privately. The translation's copyright
remains with the **Korean Bible Society**.

The reader supports **all 66 books** through the approved-member service. This was both a
release-preparation task and an implementation constraint: the permission scope had to be
reflected in who could read the text, how it was delivered, and where the
copyright notice appeared. The Society publishes [licensing guidance for Bible applications](https://www.bskorea.or.kr/bbs/content.php?co_id=subpage2_3_4_3).

<details>
<summary>Permission work, copyright notices, and delivery controls</summary>

| Area | Work completed or implemented |
| --- | --- |
| Permission process | Reviewed the translation's rights and handled the work to obtain use permission for the service. Kept permission evidence in restricted storage. |
| Copyright notices | Added the Korean Bible Society attribution and permission notice to the Bible entry screen and chapter endings, with fuller information in the app's copyright screen. |
| Distribution boundary | Kept the full text out of the app bundle and public repository. The current backend reads it from private AWS S3 storage. |
| Member access | The text API checks authentication and approved-member status before reading content. Unauthorized requests are rejected. |
| Corpus integrity | Validate the 66-book corpus against expected file sizes, hashes, and book/chapter/verse counts. The September 7 deployment record reports 66 of 66 books ready in both production and review environments. |
| Device cache | Use account-specific, backup-excluded temporary storage, with a four-hour lifetime and cleanup on logout, account changes, and cold starts. |

Permission records and the licensed text remain in restricted storage. The public portfolio
documents the process and the application's delivery controls.

Implementation anchors: `mobile/app/copyright.tsx`, `mobile/src/lib/bible/bibleText.ts`,
`mobile/src/lib/bible/bibleTextCache.ts`, `app/api/bible/text/[bookCode]/route.ts`, and
`app/api/bible/text/_manifest.ts`.
Release record: `docs/guides/RELEASE_1_2_1_LATEST_2026_09_07.md`.

</details>

## Stack and responsibilities

| Layer | Technologies | Responsibility |
| --- | --- | --- |
| Member app | iOS v2.0 onward: SwiftUI · Android and original iOS release: TypeScript, React Native, Expo, Expo Router | Member-facing navigation, workflows, sessions, and screen data |
| Original iOS member app integrations | Swift, Expo native modules | Kakao sign-in, home widgets, and other platform integrations |
| Administrator app | Swift, SwiftUI, URLSession, Keychain | Native iPhone/iPad operations, isolated administrator sessions, API requests |
| Web & API | TypeScript, React, Node.js, vinext/Vite | Web administration and Next.js App Router-compatible route handlers |
| Data | SQL, Supabase PostgreSQL | Domain records, constraints, migrations, and transactions |
| Deployment configuration | AWS ECS Fargate, ALB, ECR | Containerized server runtime and delivery |
| Bible content | AWS S3 | Reading Bible text through the server's storage adapter |
| Change notifications | Supabase Broadcast, HTTP revision polling | Notify clients of changes and trigger an authorized refetch |

## System structure

```mermaid
flowchart TD
    Member["Member app: SwiftUI on iOS, React Native / Expo on Android"]
    Admin["Admin app: Swift / SwiftUI"]
    Web["Admin web: TypeScript / React"]
    API["Shared HTTP API: sessions, permissions, business rules"]
    DB["Supabase PostgreSQL: domain data and transactions"]
    S3["AWS S3: Bible text"]
    Runtime["AWS ECS Fargate: Node.js runtime"]

    Member -->|"Member session"| API
    Admin -->|"Separate administrator session"| API
    Web -->|"Web administrator session"| API
    API -->|"Validated reads and writes"| DB
    API -->|"Read text content"| S3
    Runtime --- API
```

The diagram shows the domain request path. The member app also receives change signals through Supabase Broadcast, with HTTP revision polling as a fallback. Those signals trigger a new request to the permission-checked API; they do not carry the underlying domain records.

## Project layout

Selected paths from the September source review. The SwiftUI member app for iOS v2.0 lives in `apps/youth-ios/`.

```text
UP-Dream/
├── mobile/
│   ├── app/                  Expo Router entry points
│   ├── src/features/         Feature screens and domain behavior
│   ├── src/context/          Authentication and app-wide state
│   ├── src/lib/              HTTP, secure sessions, screen cache
│   ├── src/realtime/         Change signals and refetch coordination
│   └── modules/              Swift-based Expo native integrations
├── admin-ios/
│   ├── UPDreamAdmin/
│   │   ├── App/              App entry point and adaptive navigation
│   │   ├── Core/             API client, authentication, Keychain
│   │   └── Features/         Membership, attendance, and operations
│   └── UPDreamAdminTests/     XCTest regression tests
├── app/
│   ├── admin/                Web administration
│   └── api/                  Shared routes and server authorization
├── shared/                   TypeScript domain rules
├── db/                       Database interface and PostgreSQL adapter
├── supabase/migrations/      Schema, constraints, and access policies
├── runtime/aws/              Runtime and storage adapters
├── infra/aws/                Deployment configuration
└── tests/                    API, concurrency, and mobile regressions
```

## Engineering decisions

The product context comes from my Notion beta-feedback log and development records.
August 2026 feedback described loading screens, repeated sign-in after approval, and difficulty
finding attendance controls. September 2026 administrator-app requirements called for familiar
web workflows and role-appropriate actions on iPhone and iPad. The cases below show how the
current source handles related workflow and reliability concerns.


### 1. Admin app: keep sessions and permitted actions consistent

**Problem:** administrators need familiar operational workflows on mobile, but not every role may perform the same actions. The member app, administrator app, and web interface share records; a role change must also invalidate work already in flight.

**Implementation:** shared request-context code resolves session type, approval status, access tier, and capabilities on the server. The native app uses server-provided capabilities to select its available workflows. It keeps its session in Keychain and uses an ephemeral URLSession with cookie/cache reuse disabled. Requests capture a session generation so that a response belonging to an earlier session can be rejected.

**Why it matters:** authorization has a server-side decision point, and an old request cannot restore a previous session's screen state after its authority changes.

Source anchors: `app/api/_request-context.ts`, `admin-ios/UPDreamAdmin/App/AdminShell.swift`, `admin-ios/UPDreamAdmin/Core/APIClient.swift`, `admin-ios/UPDreamAdmin/Core/KeychainStore.swift`.

**Trade-off:** device-only Keychain storage, an ephemeral URLSession, and memory-only screen
state reduce retained session and management data. Relaunching the app requires fresh
authorized reads rather than reopening a persistent offline administration cache.

**Operational example — development work dated September 15:** attendance analysis keeps
unmarked records separate from absences and requires sufficient observation history before
classifying a change. Weekly summaries preserve that distinction. The selected native
checks below execute 7 attendance tests and 15 work-item policy/state tests, including
scope changes and conflicting edits.

Source/test anchors: `admin-ios/UPDreamAdminTests/AttendanceExpansionTests.swift`,
`admin-ios/UPDreamAdminTests/AdminWorkPolicyTests.swift`.


### 2. Shared API: save attendance with conflict detection

**Problem:** two leaders may edit the same attendance record, while membership or the editor's authority changes during a save. Partial writes would leave attendance, revisions, and audit history inconsistent.

**Implementation:** writes use an expected version to detect conflicting edits. After acquiring the relevant workflow lock, the server rechecks the actor and target. Attendance changes, revision updates, and audit history are committed in one transaction.

**Why it matters:** concurrent edits have an explicit conflict outcome, and a failure in the combined write can roll back the whole operation.

Source anchor: `app/api/attendance/_atomic-write.ts`.

[Runnable TypeScript example and tests](../examples/attendance-versioning/) for the expected-version check.

### 3. Member app: recover sessions and refresh screen data safely

**Problem:** a temporary connection failure during startup should not force a user to sign in again. During navigation, repeated requests add work, while retaining data indefinitely can preserve records from an old membership scope or role.

**Implementation:** session restoration distinguishes temporary failures from invalid credentials and provides a retry path. The member app retains the last successful screen result while revalidating, deduplicates in-flight requests, and tracks request sequence/generation. Scope changes discard cached values and invalidate delayed responses. Realtime messages carry change signals, and actual records are fetched again through the API.

**Why it matters:** users can retry a temporary startup failure, and ordinary refresh failures can preserve useful screen state. An authorization-boundary change follows a stricter discard path.

Source anchors: `mobile/src/lib/sessionBootstrap.ts`, `mobile/src/context/AuthContext.tsx`, `mobile/src/lib/screenDataCache.ts`, `mobile/src/realtime/contract.ts`, `mobile/src/realtime/hybridConnection.ts`.

**Trade-off:** change signals keep domain records out of broadcast messages and let each
refetch apply current API permissions. The cost is another request after a relevant change;
cache invalidations are coalesced and spread over a short jitter window to limit redundant work.

### 4. Member app: fix a crash during Android's first layout

**Reproduction:** the September 13 hotfix record describes a startup crash in which the
bookshelf's initial measured width was zero, producing zero-sized text. Setting the view's
opacity to zero did not prevent Android Fabric from measuring its text.

**Change:** wait for a usable measured width before mounting the labels and enforce a
minimum font size. Regression tests check unmeasured, invalid, and narrow layouts.
The bookshelf test file was rerun as part of the 49 passing Jest tests below.

Source/test anchors: `mobile/src/components/bible/BibleBookshelf.tsx`,
`mobile/tests/bible-bookshelf.test.tsx`.
Release record: `docs/guides/RELEASE_1_3_1_ANDROID_HOTFIX_2026_09_13.md`.
The hotfix was first submitted to a closed Alpha track. The member app is now publicly available on [Google Play](https://play.google.com/store/apps/details?id=kr.or.gimhaejeil.youth&hl=ja&gl=JP).

## Verification in the repository

| Behavior covered | Test or workflow |
| --- | --- |
| Concurrent attendance updates and transaction rollback | `tests/attendance-concurrency-api.test.mjs` |
| Authority changes during PostgreSQL lock contention | `tests/admin-native-write-authority-postgres.test.ts` |
| Request deduplication, failed refreshes, and stale responses after scope changes | `tests/mobile-screen-data-cache.test.ts` |
| Native session isolation, unauthorized responses, retry rules, and delayed response invalidation | `admin-ios/UPDreamAdminTests/APIClientTests.swift` |
| Web/mobile type checks, lint, tests, migration checks, dependency audit, and PostgreSQL integration checks | `.github/workflows/verify.yml` |

### Executed checks · 2026-09-17

Selected tests were run locally against the development working tree based on
`681cf196` **with uncommitted changes**, using Node.js 22.23.2 and the installed dependencies.
The runs cleared inherited environment variables and set explicit test settings; API, storage, and socket interactions
in the selected client tests were mocked.

| Run | Scope | Observed result |
| --- | --- | --- |
| Node.js tests · 4 files | Screen cache, realtime client, secure session restoration, administrator work-item validation | **59 passed; 0 failed; 0 skipped** |
| Jest · 2 files | Login recovery and Bible bookshelf component regressions | **49 passed; 0 failed; 0 skipped** |
| Native policy runners · 2 files | Compile and execute Swift/XCTest attendance and work-item policies | **7 attendance + 15 work-item tests passed; both runners passed** |

Login-recovery regressions exercise temporary failures, repeated retry actions,
invalid sessions, logout, and replacement-login races. Native policy checks cover
attendance editing and administrator work-item behavior without requiring a server.

These are separate runs, not a combined project-wide test count. They do not exercise
live services, a complete native app in a simulator, or physical-device behavior.
The PostgreSQL integration tests, native `APIClientTests`, and full CI workflow listed
above were reviewed as source, not rerun in this check.

<details>
<summary>Selected test commands</summary>

```sh
env -i PATH=/opt/homebrew/bin:/usr/bin:/bin TZ=Asia/Seoul NODE_ENV=test \
node --import tsx --test --test-reporter=tap \
  tests/mobile-screen-data-cache.test.ts \
  tests/realtime-v2-client.test.ts \
  tests/mobile-auth-secure-restore.test.ts \
  tests/admin-work-items.test.ts

env -i PATH=/opt/homebrew/bin:/usr/bin:/bin TZ=Asia/Seoul NODE_ENV=test \
  BABEL_ENV=test EXPO_NO_DOTENV=1 EXPO_NO_CLIENT_ENV_VARS=1 \
node node_modules/jest/bin/jest.js \
  --config mobile/jest.config.cjs --runInBand --watchman=false \
  --runTestsByPath mobile/tests/auth-session-recovery.test.tsx \
  mobile/tests/bible-bookshelf.test.tsx

env -i PATH=/opt/homebrew/bin:/usr/bin:/bin TZ=Asia/Seoul NODE_ENV=test \
node --test --test-reporter=tap \
  tests/admin-native-work-policy.test.mjs \
  tests/admin-native-attendance-expansion.test.mjs
```

</details>

## Public product links

- [UP-Dream member app · App Store](https://apps.apple.com/jp/app/id6797694035)
- [UP-Dream member app · Google Play](https://play.google.com/store/apps/details?id=kr.or.gimhaejeil.youth&hl=ja&gl=JP)
- [UP-Dream administrator app](https://apps.apple.com/jp/app/id6810673532)
- [Service website](https://updream.church)

[Back to profile](../README.md)

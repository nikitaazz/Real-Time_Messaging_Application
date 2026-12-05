# BeBe: Documentation (Phase 2)

**VPWA semester project: a progressive web application for IRC-style text chat.**

| | |
|---|---|
| Authors | Zakharii Okseniuk, Mykyta Nosenko |
| Repository | https://github.com/nikitaazz/Real-Time_Messaging_Application |
| Frontend | Quasar 2 (Vue 3, TypeScript, Pinia), built as a PWA |
| Backend | AdonisJS 7 (TypeScript), REST API + Socket.IO |
| Database | PostgreSQL 17, schema created by migrations |

Contents:

1. [Assignment](#1-assignment)
2. [Running the application](#2-running-the-application)
3. [Architecture](#3-architecture)
4. [Data model](#4-data-model)
5. [How the use cases are implemented](#5-how-the-use-cases-are-implemented)
6. [Design decisions](#6-design-decisions)
7. [Libraries](#7-libraries)
8. [Tests](#8-tests)
9. [Screenshots](#9-screenshots)
10. [Sources](#10-sources)

---

## 1. Assignment

The assignment as published at
[kurice/vpwa27 › semestralny-projekt](https://github.com/kurice/vpwa27/tree/main/semestralny-projekt):

> Vytvorte progresívnu webovú aplikáciu na textovú komunikáciu v štýle IRC (Slack), ktorá komplexne rieši nižšie definované prípady použitia.
>
> **Aplikácia musí realizovať tieto prípady použitia:**
>
> 1. registrácia, prihlásenie a odhlásenie používateľa
>    - používateľ má meno a priezvisko, nickName a email
> 2. používateľ vidí zoznam kanálov, v ktorých je členom
>    - pri opustení kanála, alebo trvalom vyhodení z kanála je daný kanál odobratý zo zoznamu
>    - pri pozvánke do kanála je daný kanál zvýraznený a topovaný
>    - v zozname môže cez používateľské rozhranie kanál vytvoriť, opustiť, a ak je správcom aj zrušiť
>    - dva typy kanálov - súkromný (private channel) a verejný kanál (public channel)
>    - správcom kanála je používateľ, ktorý kanál vytvoril
>    - ak nie je kanál aktívny (nie je pridaná nová správa) viac ako 30 dní, kanál prestáva existovať (následne je možné použiť channelName kanála pre "nový" kanál)
> 3. používateľ odosiela správy a príkazy cez "príkazový riadok", ktorý je "fixným" prvkom aplikácie. používateľ môže odoslať správu v kanáli, ktorého je členom
> 4. vytvorenie komunikačného kanála (channel) cez príkazový riadok
>    - kanál môže vytvoriť ľubovolný používateľ cez príkaz /join channelName [private]
>    - do súkromného kanála môže pridávať/odoberať používateľov iba správca kanála cez príkazy /invite nickName a /revoke nickName
>    - do verejného kanála sa môže pridať ľubovolný používateľ cez príkaz /join channelName (ak kanál neexistuje, automaticky sa vytvorí)
>    - do verejného kanála môže člen kanála pozvať iného používateľa príkazom /invite nickName
>    - vo verejnom kanáli môže člen "vyhodiť" iného člena príkazom /kick nickName. ak tak spravia aspoň 3 členovia, používateľ má "trvalý" ban pre daný kanál. správca môže používateľa vyhodiť "natrvalo" kedykoľvek príkazom /kick nickName, alebo naopak "obnovit" používateľovi prístup do kanála cez príkaz /invite
>    - nickName ako aj channelName sú unikátne
>    - správca môže kanál zatvoriť/zrušiť príkazom /quit
> 5. používateľ môže zrušiť svoje členstvo v kanáli príkazom /cancel, ak tak spraví správca kanála, kanál zaniká
> 6. správu v kanáli je možné adresovať konkrétnemu používateľovi cez príkaz @nickname
>    - správa je zvýraznená danému používateľovi v zozname správ
> 7. používateľ si môže pozrieť kompletnú históriu správ
>    - efektívny inifinite scroll
> 8. používateľ je informovaný o každej novej správe prostredníctvom notifikácie
>    - notifikácia sa vystavuje iba ak aplikácia nie je v stave "visible" (pozrite quasar docu App Visibility)
>    - notifikácia obsahuje časť zo správy a odosielateľa
>    - používateľ si môže nastaviť, aby mu chodili notifikácie iba pre správy, ktoré sú mu adresované
> 9. používateľ si môže nastaviť stav (online, DND, offline)
>    - stav sa zobrazuje používateľom
>    - ak je nastavený DND stav, neprichádzajú notifikácie
>    - ak je nastavený offline stav, neprichádzajú používateľovi správy, po prepnutí do online sú kanály automaticky aktualizované
> 10. používateľ si môže pozrieť zoznam členov kanála (ak je tiež členom kanála) príkazom /list
> 11. ak má používateľ aktívny niektorý z kanálov (nachádza sa v okne správ pre daný kanál) vidí v stavovej lište informáciu o tom, kto aktuálne píše správu (napr. Ed is typing)
>     - po kliknutí na nickName si môže pozrieť rozpísaný text v reálnom čase, predtým, ako ju odosielateľ odošle (každá zmena je viditeľná) :-)
>
> **Dátový model:** V druhej (finálnej) fáze musí byť dátový model vytvorený prostreníctvom migrácií.
>
> **Implementačné prostredie:** Tučný klient (SPA/PWA) - rámec Quasar; Služby biznis logiky (backend) - rámec AdonisJS; relačný databázový systém (napr. PostgreSQL, MySQL).

All 11 use cases are implemented. Section 5 shows where each one is handled.

---

## 2. Running the application

The quickest way runs everything in Docker. From the repository root:

```bash
docker compose up --build
```

Then open http://localhost:9000. The API runs on http://localhost:3333 and
creates the database tables (migrations) when it starts.

For development without Docker for the app, and for the PWA build
(`pnpm exec quasar build -m pwa`), see the [README](../README.md) and
[backend/README.md](../backend/README.md).

---

## 3. Architecture

### 3.1 Components

![Architecture diagram](architecture.svg)

The application has three parts:

- **Client** (`quasar-project/`): a Quasar single-page application that is
  also a PWA (manifest and service worker). Pages only display data and react
  to the user; the state and all server calls live in Pinia stores.
- **Server** (`backend/`): an AdonisJS application. One Node.js process serves
  both the REST API and the Socket.IO connections on the same port.
- **Database**: PostgreSQL. All tables are created by the AdonisJS migrations
  in `backend/database/migrations/`.

**Every change goes through the REST API.** The WebSocket connection is used
for what the server pushes to the clients (new messages, invitations, status
changes, deleted channels) and for one thing the client sends: the live draft
for the typing indicator, which is never stored.

Inside the server a request goes through:

1. the **router** (`start/routes.ts`, everything under `/api/v1`) and the
   **auth middleware**, which checks the access token;
2. a **controller**, which validates the input with a **VineJS validator**;
3. **services** that hold the rules shared by several controllers:
   `channel_access` (members-only checks), `channel_expiry` (the 30-day rule),
   `mentions` (finding `@nickname`s);
4. **Lucid models**, which read and write the database;
5. a **transformer**, which decides what the API returns;
6. after a change, the controller calls **`services/ws.ts`**, which sends a
   Socket.IO event to the affected users.

### 3.2 Real-time communication

![Message flow](message-flow.svg)

Socket.IO groups connections into **rooms**:

- `channel:{id}`: every open tab of every member of the channel, except users
  whose status is Offline;
- `user:{id}`: every open tab of one user (invitations, being removed from a
  channel, settings changed in another tab).

The server sends a channel event to the channel's room, so it never has to
look up who should receive it. This is also how the **Offline** status works:
an offline user's connections are taken out of all channel rooms, so they
receive nothing. When the user switches back to Online, their connections join
the rooms again and get a `ready` event, and the client reloads its channels
and the messages it missed.

### 3.3 API

All paths start with `/api/v1`. Every route except register and login requires
`Authorization: Bearer <token>`. Successful responses are `{ "data": ... }`;
errors are `{ "errors": [{ message, field?, rule?, code? }] }`.

| Method | Path | Use case | Purpose |
|---|---|---|---|
| POST | `/auth/register` | 1 | Create an account, returns the user and a token |
| POST | `/auth/login` | 1 | Log in, returns the user and a token |
| POST | `/auth/logout` | 1 | Delete the current token |
| GET | `/auth/me` | 1 | The logged-in user |
| PATCH | `/auth/me` | 8, 9 | Change status or the mention-only setting |
| GET | `/channels` | 2 | My channels and invitations |
| POST | `/channels/join` | 2, 4 | `/join`: join, create, or accept an invitation |
| DELETE | `/channels/:id/membership` | 5 | `/cancel`: leave (the admin leaving deletes the channel), or decline an invitation |
| DELETE | `/channels/:id` | 4 | `/quit`: the admin deletes the channel |
| GET | `/channels/:id/messages` | 7 | History, `?before=<message id>&limit=20` |
| POST | `/channels/:id/messages` | 3, 6 | Send a message |
| GET | `/channels/:id/members` | 10 | `/list` |
| POST | `/channels/:id/invite` | 4 | `/invite nickName` |
| POST | `/channels/:id/revoke` | 4 | `/revoke nickName` |
| POST | `/channels/:id/kick` | 4 | `/kick nickName` |

Socket.IO events:

| Direction | Event | Meaning |
|---|---|---|
| server → channel | `message:new` | A message was posted |
| server → channel | `channel:members` | Someone joined, left or was removed |
| server → channel | `channel:deleted` | The channel stopped existing (`/quit`, the admin's `/cancel`, or 30 days without a message) |
| server → channel | `user:status` | A member changed their status |
| server → channel | `typing` | A member's unsent text; an empty text means they stopped |
| server → user | `channel:invited` | The user was invited to a channel |
| server → user | `channel:removed` | The user was revoked or banned |
| server → user | `user:updated` | The user changed their settings in another tab |
| server → user | `ready` | The connection is set up; the client fetches what it missed |
| client → server | `channel:subscribe` | Join the room of a channel joined after connecting (membership is checked) |
| client → server | `typing` | The current text of the command line |

---

## 4. Data model

### 4.1 Physical data model

![Physical data model](data-model.png)

The tables are created by the migrations in
[`backend/database/migrations/`](../backend/database/migrations/).

| Table | Purpose |
|---|---|
| `users` | Accounts: first and last name, nickname and email (both unique, ignoring letter case), password hash, status (`online`, `dnd`, `offline`), `mention_only` notification setting |
| `auth_access_tokens` | Login tokens (one per logged-in device), managed by AdonisJS auth |
| `channels` | Name (unique), public or private, `owner_id` (the admin), `last_activity_at` for the 30-day rule |
| `channel_users` | A user's relation to a channel: `state` is `invited`, `joined` or `banned`; who invited them and when they joined |
| `kicks` | Kick votes: one row per (channel, target, member who kicked); the three columns are unique together |
| `messages` | Message text, author and channel; indexed on (`channel_id`, `id`) for history pages |
| `mentions` | Which users a message mentions |

### 4.2 Changes since the Phase 1 logical model

The Phase 1 model is in [`data-model-phase1.puml`](data-model-phase1.puml).
While implementing the backend we changed it as follows:

| Phase 1 | Phase 2 | Reason |
|---|---|---|
| UUID primary keys | Integer auto-increment keys | Simpler, and the message id also serves as the history cursor (it grows with time). Ids are not secret: every endpoint checks membership. |
| `Membership.role` (owner / member) | Removed; the admin is `channels.owner_id` | A channel has exactly one admin, the creator. A separate role could disagree with `owner_id`. |
| Separate `Invitation` entity | `channel_users.state = 'invited'` | An invitation is a membership that is not accepted yet. One row per user and channel cannot end up both invited and joined. |
| `KickRecord` with a `permanent` flag | `kicks` (votes) + `channel_users.state = 'banned'` | The votes and the result are different things: votes are counted until there are three, the ban is the user's state in the channel. The admin can lift a ban, which deletes the votes. |
| `Notification` entity | Not stored | Notifications are shown by the browser at the moment a message arrives; nothing needs to be read later. |
| `TypingState` entity | Not stored | Drafts change on every key press and only matter while both users are connected; they are relayed through Socket.IO only. |
| `User.notificationsEnabled` | Not stored | Permission to show notifications belongs to the browser on each device, not to the account. Only `mention_only` is stored. |
| `Channel.visibility` (enum) | `channels.is_private` (boolean) | There are only two types. |

---

## 5. How the use cases are implemented

| # | Use case | Server | Client |
|---|---|---|---|
| 1 | Register, log in, log out | `new_account_controller`, `access_tokens_controller`, `profile_controller`, `validators/user.ts` | `stores/auth.ts`, `pages/index/login.vue`, `registration.vue`, route guard in `router/index.ts` |
| 2 | Channel list | `channels_controller` (list, join, leave, delete), `services/channel_expiry.ts` | `stores/channels.ts`, channel list in `pages/index/main.vue` |
| 3 | Command line | `channel_messages_controller` | `utils/commands.ts` (parsing, `/help`), command line in `main.vue` |
| 4 | `/join`, `/invite`, `/revoke`, `/kick`, `/quit` | `channels_controller`, `channel_members_controller` | `stores/channels.ts` |
| 5 | `/cancel` | `channels_controller` | `stores/channels.ts` |
| 6 | `@nickname` mentions | `services/mentions.ts`, `mentions` table | `utils/mentions.ts` (highlighting) |
| 7 | History, infinite scroll | `channel_messages_controller` (cursor pagination) | `stores/messages.ts`, `loadHistory()` in `main.vue` |
| 8 | Notifications | sends `message:new` | `services/notifications.ts`, rules in `utils/notifications.ts` |
| 9 | Status | `profile_controller`, `ws.statusChanged()` | `stores/auth.ts`, status menu, `pages/index/settings.vue` |
| 10 | `/list` | `channel_members_controller` | member panel in `main.vue` |
| 11 | Typing indicator, live draft | relays `typing` in `services/ws.ts` | `stores/typing.ts`, status bar in `main.vue` |

Server paths are under `backend/app/`, client paths under `quasar-project/src/`.

---

## 6. Design decisions

### 6.1 How we read the parts of the assignment that leave room

- **`/kick` by a member is a vote.** The kicked user stays in the channel
  until three different members have kicked them; then they are banned
  permanently, the channel disappears from their list, and they cannot
  `/join` it again. A member can vote only once for the same user. The reply
  says how many votes there are (for example "2 of 3").
- **`/kick` by the admin bans immediately.** It does not count as a vote. The
  admin cannot be kicked.
- **`/kick` works only in public channels,** as the assignment describes it
  there. In a private channel the admin removes people with `/revoke`.
- **`/revoke` is not a ban.** The user can be invited again later.
- **The admin's `/invite` lifts a ban** and deletes the kick votes, so a later
  ban needs three new votes. Other members cannot invite a banned user.
- **Joining a private channel** with `/join` works only with an invitation.
  `/join` on a channel you are invited to accepts the invitation.
- **Channel order:** invitations first (highlighted), then the other channels
  by name.
- **Names:** channel names are stored in lower case, without a leading `#`,
  and may contain letters, digits, `-` and `_` (at most 50 characters).
  Nicknames contain letters, digits and `_` (2 to 30 characters). Both are
  unique regardless of letter case, so `Ed` and `ed` cannot both exist.
- **The 30-day rule** is checked whenever channels are read or joined: an
  expired channel is deleted at that moment, its members get
  `channel:deleted`, and its name can be used again. This needs no scheduled
  job, and a user can never see or use an expired channel.
- **Notifications** show the sender and the first 100 characters of the
  message. Clicking one opens the channel.

### 6.2 Technical decisions

- **REST for changes, WebSocket for pushes.** Every change is an HTTP request,
  so validation, authorization, status codes and tests work the same way
  everywhere. The server sends events only after the change is saved, so
  clients never show something that failed.
- **One server process for HTTP and Socket.IO.** Socket.IO is attached to the
  AdonisJS HTTP server, so there is one port and one place where the rules
  are checked. The WebSocket handshake uses the same access token as the REST
  API.
- **Rooms as the permission check.** A connection is in a channel's room only
  while its user is a joined member and not Offline. Sending to the room
  therefore reaches exactly the right users, and a client cannot send typing
  events to a channel it is not in.
- **Access tokens** (AdonisJS `DbAccessTokensProvider`) instead of cookies:
  the same token works for the REST API and the WebSocket, every device has
  its own token, and logging out deletes it. Passwords are hashed with scrypt.
- **Efficient infinite scroll.** History is loaded 20 messages at a time,
  newest first, using the id of the oldest loaded message as a cursor
  (`WHERE channel_id = ? AND id < ? ORDER BY id DESC LIMIT 20`). With the
  index on (`channel_id`, `id`) every page costs the same, however long the
  history is; `OFFSET` pagination gets slower with every page and can skip
  or repeat messages when new ones arrive. On the client, the scroll position
  is kept when older messages are added above.
- **One transaction per message:** the message, its mentions and the
  channel's `last_activity_at` are saved together or not at all.
- **Mentions are decided by the server.** Only channel members can be
  mentioned, so a message cannot notify an outsider.
- **Simultaneous kicks:** the vote count is read with a row lock
  (`SELECT ... FOR UPDATE`), so three kicks sent at the same moment still
  result in exactly one ban.
- **Testable rules on the client:** command parsing, mention highlighting and
  the notification rules are plain functions in `src/utils/`, covered by unit
  tests.
- **PWA:** Quasar's PWA mode with Workbox `GenerateSW` precaches the
  application files, so the app starts quickly and can be installed. Messages
  and channels always come from the server, because a chat needs current
  data.

---

## 7. Libraries

**Added by us** (beyond the Quasar and AdonisJS project templates):

| Library | Where | Why |
|---|---|---|
| `socket.io` | backend | Real-time delivery (UC3, UC8, UC9, UC11). Rooms match our needs (one room per channel and per user), and it reconnects automatically after a lost connection. |
| `socket.io-client` | frontend, and backend tests | The client side of Socket.IO. The backend tests use it to check the real-time events. |
| `pg` | backend | The PostgreSQL driver that Lucid ORM needs. |

HTTP calls use the browser's built-in `fetch`, so no HTTP library was added.
**No library was modified.**

**Frameworks and template libraries:**

| Library | Purpose |
|---|---|
| `quasar`, `@quasar/app-vite`, `@quasar/extras` | UI components, build tool (Vite), Roboto font and Material icons |
| `vue`, `vue-router` | Components and routing (file-based routes) |
| `pinia` | Application state (stores) |
| `@adonisjs/core`, `@adonisjs/auth`, `@adonisjs/lucid`, `@adonisjs/cors` | HTTP server, access tokens, ORM and migrations, CORS |
| `@adonisjs/session`, `@adonisjs/shield`, `@tuyau/core`, `reflect-metadata` | Part of the AdonisJS starter kit |
| `@vinejs/vine` | Input validation |
| `luxon` | Dates (used by Lucid) |
| `@japa/*` | Backend tests |
| `typescript`, `vue-tsc`, `eslint`, `prettier`, `oxlint`, `oxfmt` | Type checking, linting and formatting |

---

## 8. Tests

| Part | Command | Result |
|---|---|---|
| Backend (Japa, functional and unit) | `node ace test` in `backend/` | 69 passed |
| Frontend (`node:test`) | `node --test tests/*.test.mjs` in `quasar-project/` | 21 passed |

The backend tests run against a separate database (`bebe_test`) and a real
HTTP and Socket.IO server. They cover registration and login, all channel
commands including three simultaneous kicks, history paging, members-only
access, live messages, statuses (including Offline) and typing.

---

## 9. Screenshots

**Login**

![Login](screenshots/01-login.png)

**Registration**

![Registration](screenshots/02-registration.png)

**Chat:** channel list, message history, the command line with the list of
commands, and the channel's members.

![Chat](screenshots/03-chat.png)

**Invitation:** a channel the user was invited to is highlighted at the top of
the list.

![Invitation](screenshots/04-invitation.png)

**Typing indicator:** "zebe is typing…" above the command line. Clicking the
name opens zebe's draft, updated with every key press.

![Typing indicator and live draft](screenshots/05-typing.png)

**Channel members:** the output of `/list` and the member panel, each member
with their status.

![Members](screenshots/06-members.png)

**Notification:** a Windows notification with the sender, the channel and the
message, shown while BeBe was in the background.

![Notification](screenshots/07-notification.png)

**Settings:** status and mention-only notifications.

![Settings](screenshots/08-settings.png)

**Phone layout:** messages that mention the user (`@jinn`) are highlighted.

![Phone layout](screenshots/09-mobile.png)

---

## 10. Sources

Documentation used while building the project. Where code follows a specific
page, the page is also linked in a comment in that file.

- AdonisJS: https://docs.adonisjs.com (routing, access tokens, Lucid ORM, migrations, VineJS validation, CORS)
- Quasar: https://quasar.dev (components, AppVisibility plugin, PWA mode)
- Socket.IO: https://socket.io/docs/v4/ (server initialization with an HTTP server, rooms)
- PostgreSQL row locking: https://www.postgresql.org/docs/current/explicit-locking.html#LOCKING-ROWS
- Notifications API: https://developer.mozilla.org/en-US/docs/Web/API/Notifications_API
- Workbox: https://developer.chrome.com/docs/workbox

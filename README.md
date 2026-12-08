<p align="center">
  <img src="frontend/public/images/logo4.png" alt="BidWars" width="200" />
</p>

# BidWars

**A real-time multiplayer auction game with timed bidding, persistent inventories, and an AI auctioneer.**

Choose a venue, compete for generated items, and decide how much of your limited
round-to-round balance to spend. BidWars combines a custom black-and-gold React
interface with a TypeScript backend that owns the auction lifecycle, broadcasts
room events, and prepares narrated items while players bid.

**TypeScript · React · Node.js · Express · Socket.IO · Redis · MongoDB · Grok · Lemonfox TTS**

Next-item preparation during bidding reduced the mean
server-side gap between rounds from **24.61 s to 0.96 s (~96%)**, across two
transitions per version. [Results and scope](#measured-round-transition-improvement).

[Interface & demo](#interface--demo) · [Architecture](#architecture) ·
[Engineering decisions](#engineering-decisions) · [Run locally](#running-locally) ·
[Verification](#verification) · [Operations](#operations-reference)

## Interface & demo

![BidWars auction selection: a garage venue, item-category carousel, and black-and-gold styling](docs/images/auction-selection.png)

*Auction selection screenshot from the original interface: themed venues, value
ranges, and a scrolling strip of item categories.*

The hosted demo is currently offline because external services, including speech
generation, incur ongoing usage costs. To try the game locally, follow the setup
below, create two accounts in separate browser profiles, and enter the same venue.
Rooms currently fill at **two players** and run **three rounds**, each with a
**20-second bidding window**. Provider preparation can add waiting time before
or between rounds.

Players receive venue-specific bid increments and an in-game balance. At each
round boundary, the backend settles the winning item and updates the winner's
balance. Items and account balance changes are persisted in MongoDB; the inventory
screen supports selling owned items.

## Architecture

```mermaid
flowchart LR
    Client[React + Vite client] -->|HTTP: accounts, catalogue, inventory| API[Express routes]
    Client <-->|Socket.IO: room and auction events| Game[Socket authentication + game loop]
    API --> Mongo[(MongoDB: accounts + inventory)]
    Game --> Services[Room, auction + reward services]
    Services --> Redis[(Redis: room state + players + queues)]
    Services --> Mongo
    Services --> Prep[Item + audio preparation]
    Prep -->|Structured item draft| Grok[Grok API]
    Prep -->|Narration| TTS[Lemonfox TTS]
    Prep --> Audio[Audio store: local, mounted or GCS]
    Client -->|Audio playback via backend| AudioHTTP[Express audio serving]
    AudioHTTP --> Audio
```

Redis stores frequently changing room and player records; MongoDB stores accounts
and owned items. The backend process owns game timers, Socket.IO connections, and
pending preparation promises. Redis storage alone does not make that runtime
distributed or restart-safe.

### A round, from bid to settlement

1. **Join:** socket middleware verifies the account cookie or a room-scoped token.
   Connection handling checks participation and binds the player and room to the
   socket on the server.
2. **Open bidding:** the game loop broadcasts the item and a 20-second countdown.
   The client submits an absolute bid total; the backend uses the socket's bound
   identity, checks room membership, active status, and available in-game balance,
   then saves and broadcasts accepted bids within that room.
3. **Prepare ahead:** while bidding is open, the next item's draft and MP3 are
   prepared without changing the active item. There is at most one future item
   per game, and no unused fourth preparation after the third round.
4. **Close and settle:** the server stops accepting new bids and awaits accepted
   in-flight bid work before settlement. Reward handling updates MongoDB inventory
   and account balance, then updates the in-game balance in Redis.
5. **Advance:** the next prepared item is checked against its room, game, round,
   and transition IDs before activation using fresh room state. If it is not ready,
   the UI displays **Preparing next item…** with bidding disabled. The final round
   settles before the game disconnects its players.


## Code tour

| Start here | Responsibility |
| --- | --- |
| [GameLogic.ts](backend/socket/GameLogic.ts) | Round lifecycle, bid listeners, preparation overlap, settlement, cancellation |
| [auctionService.ts](backend/services/auctionService.ts) | Bid checks and prepared-item activation |
| [itemPreparation.ts](backend/services/itemPreparation.ts) | Stage-specific retries, backoff, and cancellation |
| [roomRepository.ts](backend/repositories/roomRepository.ts) | Redis serialization, room/player records, matchmaking queues |
| [rewardService.ts](backend/services/rewardService.ts) | Persistent inventory and balance updates, in-game settlement |
| [AUTHENTICATION.md](backend/AUTHENTICATION.md) | Account/room token contracts and bid authorization |
| [BattleRoom.tsx](frontend/src/pages/BattleRoom.tsx) | Socket events, bidding UI, countdown, and narrated items |
| [audioStore.ts](backend/storage/audioStore.ts) | Shared audio storage contract and local-file implementation |
| [server.ts](backend/server.ts) | Dependency readiness, listener startup, and shutdown |

## Running locally

### Prerequisites

- Node.js and npm; the backend container uses Node 24.
- Reachable MongoDB and Redis instances, local or hosted.
- Grok and Lemonfox API keys for playable auctions. Gameplay makes paid provider
  requests; there is no offline item-generation mode.

Clone and install from the repository root (there is no root npm package):

```bash
git clone https://github.com/EsheanA/BidWars.git
cd BidWars
npm ci --prefix backend
npm ci --prefix frontend
```

Create `backend/.env` with your own values. Keep environment files untracked and
preserve any existing local configuration:

```dotenv
NODE_ENV=development
PORT=3000
MONGODB_URI=mongodb://127.0.0.1:27017/bidwars
REDIS_URL=redis://127.0.0.1:6379
ACCESS_TOKEN_SECRET=replace-with-a-long-random-secret
GROK_KEY=your-grok-api-key
LEMON_FOX_KEY=your-lemonfox-api-key
CORS_ALLOWED_ORIGINS=http://localhost:5173
AUDIO_STORAGE=local
```

These example database URLs assume MongoDB and Redis are already running on the
listed ports. `AUDIO_STORAGE=local` creates `backend/audioFiles/` automatically.

Create or update `frontend/.env`:

```dotenv
VITE_SERVER_BASE_URL=http://localhost:3000
```

Start each server in its own terminal, from the repository root:

```bash
# Terminal 1
cd backend
npm run dev
```

```bash
# Terminal 2
cd frontend
npm run dev
```

Open `http://localhost:5173/registration`, sign up, then use a second browser
profile for the other player. Use the same hostname consistently: login cookies
are `HttpOnly`, `Secure`, and `SameSite=None`, including in development. Local
HTTP authentication depends on the browser's localhost handling of Secure
cookies; check cookie acceptance if login does not persist. Deployed frontend and
backend origins must use HTTPS. See the
[browser and cookie deployment notes](backend/DOCKER.md#frontend-stays-on-vercel).

`VITE_SERVER_BASE_URL` is required and must be a backend HTTP(S) origin without an
API path. API calls, sockets, images, and audio use it; rebuild the frontend after
changing it for deployment.


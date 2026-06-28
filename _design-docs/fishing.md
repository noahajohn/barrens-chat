We are building a real-time, multi-window "Active Fishing Mini-Game" for our WoW-themed chat app.

### Tech Stack Context

- Frontend: React 19, Vite 7, Tailwind v4 (CSS-first, OKLCH colors), TypeScript.
- Backend: Fastify 5, Socket.IO 4, Prisma 7, TypeScript, ESM ("type": "module").
- Database: PostgreSQL 17 (Prisma ORM).
- Shared Types: Located in the `shared/` workspace package.

### Objective

Implement a multi-window fishing mini-game. The user clicks a "Go Fishing" button in the main chat interface, which uses `window.open('/fishing', '_blank')` to launch a dedicated fishing tab. Both tabs must stay synchronized in real time via Socket.IO, sharing a unified user state and inventory pool.

### Step-by-Step Implementation Instructions

1. Shared Types Workspace (`shared/`):
   - Add a `FishingState` union type: `'IDLE' | 'CASTING' | 'BITE' | 'REELING'`.
   - Define Socket.IO event payloads for:
     - `client:fishing:cast` (no payload)
     - `server:fishing:bite` (payload: `{ biteWindowMs: number }`)
     - `client:fishing:reel` (payload: `{ timestamp: number }`)
     - `server:fishing:success` (payload: `{ itemId: string, itemType: string, xpEarned: number }`)
     - `server:fishing:fail` (payload: `{ reason: 'TOO_EARLY' | 'TOO_LATE' | 'MISSED' }`)

2. Database Setup (`server/prisma/schema.prisma`):
   - Ensure the `User` model has fields: `gold Int`, `xp Int`, `level Int`, and `lastFishedAt DateTime?`.
   - Ensure an `InventoryItem` model exists linked via `userId`.
   - Provide a lightweight, in-memory array or JSON dictionary of catchable fish/trash items (e.g., `[ { id: "1", name: "Raw Slitherskin Mackerel", rarity: "COMMON" }, { id: "2", name: "15 Pound Mudfish", rarity: "RARE" } ]`).

3. Fastify & Socket.IO Backend Logic:
   - Create a dedicated fishing socket handler file.
   - When a user connects, join them to a room specific to their ID: `socket.join(`user:${userId}`)`. This ensures state syncs across _both_ browser tabs (Chat and Fishing) if they are open simultaneously.
   - On `client:fishing:cast`: Validate that the user is not currently in a ghost state or on a cooldown. Store a server-side timer (randomly between 3 to 7 seconds). When the timer expires, emit `server:fishing:bite` to the user's room.
   - On `client:fishing:reel`: Verify the timing. The client must reply within the `biteWindowMs` (e.g., 1500ms).
   - Anti-Exploit Security: Use a Prisma transaction to lock the user row, confirm the catch, update `lastFishedAt`, append the item to `InventoryItem`, and increment XP/Gold. Emit `server:fishing:success` to the user's room so _both_ tabs reflect the updated state.

4. Frontend React Route (`/fishing`):
   - Create a clean Vite route at `/fishing`.
   - Establish a layout using Tailwind v4 OKLCH styling to evoke a calming, dark, classic WoW night-sky shoreline.
   - Implement a fluid visual state machine utilizing the shared `FishingState`.
   - Visual Effects:
     - IDLE: Show a "Cast Pole" button.
     - CASTING: Show a water background with a simple CSS-animated bobber floating up and down gently.
     - BITE: Trigger a highly visible splashing animation around the bobber using Tailwind v4 fluid keyframes, accompanied by an aggressive visual shake effect.
   - Provide a "Reel In!" button during the BITE state that fires the `client:fishing:reel` socket event instantly upon click.
   - When `server:fishing:success` is caught, trigger a floating shadcn/ui Toast or stylized dialog displaying the looted item name wrapped in its respective classic WoW rarity color (e.g., Common = `#ffffff`, Rare = `#0070dd`).

Please review the existing workspace configuration, generate the required code incrementally, and ensure all imports utilize clean ESM formats.

# DESIGN-PLAN.md — Family Christmas Chess Tournament

> Blueprint for the `chess` web app. **No code will be written until this plan is approved.**

---

## 1. Goal
Build a cozy, mobile-friendly web app for an annual **Family Christmas Chess Tournament** so family members across different time zones can play together online—either **asynchronously** (making moves whenever they have a minute) or **live with a chess clock** when both players are online at the same time.

### Core User Experience
- **Join & Sign In (Low Friction):** Family members visit the site, enter the shared **family invite code**, pick a **display name**, and set a **4-digit PIN** (no email or password required).
- **Double-Elimination Tournament (~6–20 players):**
  - You (as the **Admin / Commissioner**) create a new tournament each year, manage the player roster, and generate/seed the **double-elimination bracket** (players are eliminated after **2 losses**).
  - Admin has manual override controls to resolve draws, forfeits, or Grand Finals edge cases without the app getting stuck.
  - Past tournaments and winners are saved to a **Trophy Wall** so the app is reusable every Christmas.
- **Playing Games (Async + Optional Live Clock):**
  - Every match starts ready for **async play** (no strict clock; make a move whenever you're free).
  - Full legal chess rules enforced (check, checkmate, castling, en passant, pawn promotion, draw offers, resign).
  - When both players are on the board together, either player can propose **"Start Live Clock"** (e.g., 5 min, 10 min, or 15 min) to play or finish the game live.
  - **Takeback requests:** Ask your opponent to undo an accidental misclick (super helpful on phone screens).
  - **Move history & replay:** Step backward and forward through moves during or after a game.
- **Staying in Sync & Having Fun:**
  - **In-app "Your Turn" badges** showing which games need your move.
  - **One-tap "Nudge / Share Link" button** that copies a direct link to the match or opens the phone's share sheet (WhatsApp / iMessage) with a pre-filled `"Your move in Family Chess!"` message.
  - **Spectator mode:** Any family member can open an active game and watch moves appear in real time.
  - **Match chat / trash-talk box:** Short messages and emojis right beside (or below) the board.
  - **Festive Christmas / family theme:** Warm holiday styling and a Trophy Wall of past champions.
- **Explicitly Out of Scope for v1:**
  - Built-in voice/video chat (family will use WhatsApp/FaceTime).
  - Email/SMS/push notifications.
  - Built-in calendar/time-zone scheduler for live games.

---

## 2. Tech Stack, Tools & Costs

| Layer | Choice | Plain-Language Role | Cost |
| :--- | :--- | :--- | :--- |
| **Web App Framework** | **React + Vite + TypeScript** | Fast, modern single-page web app that builds into static files for Firebase Hosting. | $0 (free, open-source) |
| **Styling** | **Tailwind CSS** | Makes mobile-first layouts and a cozy festive theme quick and clean to build. | $0 |
| **Chess Rules Engine** | **`chess.js`** | Battle-tested library that validates every legal chess move, check, checkmate, stalemate, and move history (PGN/FEN). | $0 |
| **Chessboard UI** | **`react-chessboard`** (or custom touch-friendly board built on `chess.js`) | Interactive drag-and-drop AND tap-to-move board (tap-to-move is much better on phones). | $0 |
| **Database & Real-Time Sync** | **Firebase Cloud Firestore** (Spark free tier) | Cloud database that automatically pushes moves, clocks, chat, and bracket updates to all connected phones/laptops in real time. | $0/month (no credit card required) |
| **Session Auth** | **Firebase Anonymous Auth** + Display Name / 4-digit PIN / Family Invite Code | Gives each browser a Firebase session behind the scenes while keeping sign-in super simple for family. | $0 |
| **Web Hosting** | **Firebase Hosting** (Spark free tier) | Publishes the website to a free `https://<project>.web.app` URL (custom domain optional later). | $0/month |

**Total Estimated Cost:** **$0/month** (100% Firebase Spark free tier; no credit card required).

---

## 3. High-Level Architecture (Data Model in Firestore)

- `config/family` — Stores the hashed/checked family invite code and admin PIN (so only you can access the Admin Panel).
- `players/{playerId}` — Display name, 4-digit PIN (hashed client-side), avatar/emoji, timestamps.
- `tournaments/{tournamentId}` — Name/year (e.g., `"Christmas 2026"`), status (`signup`, `active`, `completed`), winner info (for the Trophy Wall), bracket structure.
- `tournaments/{tournamentId}/matches/{matchId}` — Bracket slot (Winners / Losers / Grand Finals), White & Black player IDs, current board state (**FEN** — a short text string representing the whole chess board), full move history (**PGN**), turn, status (`waiting`, `active`, `finished`), winner/result, pending takeback/draw/clock proposals, live clock state (`enabled`, `timeControl`, `whiteMs`, `blackMs`, `lastMoveAt`).
- `tournaments/{tournamentId}/matches/{matchId}/messages/{msgId}` — Match chat / trash-talk messages & emoji reactions.

---

## 4. Build Steps (Phased)

1. **Step 1 — Project & Firebase Setup**
   - Scaffold the React + Vite + TypeScript + Tailwind app in the repository root.
   - Connect to your Firebase project (you'll create/select a Firebase project in the Firebase Console and enable Firestore, Anonymous Auth, and Hosting).
   - Verify local dev server runs cleanly.
2. **Step 2 — Family Access & Profiles**
   - Build the Join / Sign-In screen (Family Invite Code + Display Name + 4-digit PIN).
   - Persist sign-in in the browser so family members don't have to log in every time they open the link on their phone.
3. **Step 3 — Chess Board & Real-Time Gameplay**
   - Build the mobile-first chessboard with **tap-to-move** (and drag-and-drop), legal move highlights, pawn promotion picker, check/checkmate detection, and move history replay.
   - Hook up real-time Firestore syncing so moves appear immediately for both players and spectators.
   - Add **Takeback requests**, **Draw offers**, **Resign**, **Start Live Clock** (5 / 10 / 15 min), **Match Chat**, and the **"Nudge / Share Link"** button.
4. **Step 4 — Double-Elimination Bracket & Admin Panel**
   - Build the double-elimination bracket generator (supports ~4–20 players, handles byes when player count isn't a power of 2, tracks Winners Bracket and Losers Bracket, advances winners and drops first-time losers to Losers Bracket, eliminates after 2 losses).
   - Build the **Admin / Commissioner Panel**: create new tournament, add/remove players, start bracket, manually resolve draws/forfeits/edge cases, and crown the champion.
5. **Step 5 — Festive Polish & Trophy Wall**
   - Apply the cozy Christmas/family theme (readable board contrast, mobile ergonomics).
   - Build the **Home Dashboard** ("Your Turn" badges, active games to spectate, bracket view) and **Trophy Wall** of past winners.
6. **Step 6 — Testing & Deploy to Firebase Hosting**
   - Run automated unit tests for bracket logic and chess state helpers.
   - Run full manual end-to-end tests across two browser sessions (simulating two players + a spectator on mobile screen sizes).
   - Deploy to Firebase Hosting (only after your explicit go-ahead!).

---

## 5. Risks & Trade-offs (Honest Assessment)

1. **Honor-System Security on Spark Plan:**
   - Because we're staying 100% on the free Firebase Spark plan (no server-side Cloud Functions) with a 4-digit PIN, security is **friendly/honor-system** (strong enough to keep casual strangers out with an invite code, not meant to defend against a determined hacker). Totally appropriate for a low-stakes family chess tournament.
2. **Live Clock Sync Across Devices:**
   - Without a backend server clock, live chess clocks rely on Firestore server timestamps + local countdown timers. Clocks may drift by ~0.5–1 second across devices—completely fine for casual family games, and we'll include a pause/manual-override option if anything looks weird.
3. **Double-Elimination Byes & Edge Cases:**
   - Odd player counts (e.g., 7, 11, or 13 players) require **byes** (automatic round-1 advances) in a double-elimination bracket. We will write automated unit tests for bracket generation with 4, 5, 6, 7, 8, 12, and 16 players—and your Admin manual-override controls act as a safety net for anything unexpected.
4. **Mobile Touch Ergonomics:**
   - Dragging tiny chess pieces on a phone screen can cause accidental moves. We will prioritize **tap-to-select, tap-to-move** (plus takeback requests) so playing on a phone feels effortless.

---

## 6. Definition of Done (Acceptance Criteria — Written Before Building)

The v1 build is **done** only when all of the following pass:

### Automated Checks (Unit Tests & Build)
- [ ] `npm.cmd run build` succeeds with zero TypeScript or bundler errors.
- [ ] Double-elimination bracket generator unit tests pass for 4, 5, 6, 7, 8, and 12 players (verifying: everyone gets eliminated only after 2 losses, byes advance properly, winners & losers route to the right slots).
- [ ] Chess helper unit tests pass (legal moves, checkmate, stalemate, castling, promotion, takeback, move replay).

### Manual End-to-End Tests (Two Players + Spectator, Desktop & Mobile Viewport)
- [ ] **Access:** A stranger without the family invite code cannot join; a family member with the invite code can create a profile (name + 4-digit PIN) and sign back in on reload.
- [ ] **Tournament Setup:** Admin can create a tournament, enroll players, generate the double-elimination bracket, and see all round-1 matchups.
- [ ] **Async Play:** Player A makes a move -> Player B's dashboard shows a "Your Turn" badge -> Player B taps "Nudge / Share" and gets a valid direct match link -> Player B makes a reply move -> board updates in real time.
- [ ] **Live Clock:** Both players open the match, agree to "Start Live Clock" (e.g., 5 min), clocks count down on the active player's turn and switch on each move.
- [ ] **In-Game Extras:** Takeback request + accept rolls back 1 move cleanly; match chat messages appear in real time; a 3rd user in Spectator Mode sees live moves & chat without being able to move pieces; move history replay steps through all moves.
- [ ] **Elimination & Admin Override:** Completing a match advances the winner and moves a 1-loss player to the Losers Bracket; a 2nd loss eliminates them; Admin can manually resolve a drawn or stalled match; finishing the tournament records the champion on the Trophy Wall.
- [ ] **Mobile Usability:** Tested at phone screen width (~390px) — board fits without horizontal scrolling, tap-to-move works cleanly, and chat/controls are reachable.

---

## 7. Decisions Log
- **2026-12-25:** Completed `/grill-me` design interview and drafted v1 blueprint:
  - **Format:** Double-elimination bracket (eliminated after 2 losses), ~6–20 players, reusable each year with Trophy Wall, Admin manually resolves draws/edge cases.
  - **Accounts:** Display name + 4-digit PIN + shared family invite code (no email required).
  - **Game Modes:** Async by default, plus an optional "Start Live Clock" button when both players are on the board together (no built-in calendar scheduler).
  - **Notifications:** In-app "Your Turn" badges + one-tap "Nudge / Share Link" button for WhatsApp/Messages.
  - **Voice:** Skipped (family uses WhatsApp/FaceTime).
  - **Extras:** Spectator mode, match chat/trash-talk, takeback requests, move history/replay, festive Christmas/family theme & Trophy Wall.
  - **Hosting & DB:** Firebase Hosting + Cloud Firestore on 100% free Spark plan (no credit card required).

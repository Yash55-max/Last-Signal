# Last Signal

<p align="center">
  <img src="logo.jpg" alt="Last Signal banner" width="220" />
</p>

<p align="center">
  <strong>A realtime, time-boxed chat product where connection is only possible during rare signal windows.</strong>
</p>

<p align="center">
  <img alt="Status" src="https://img.shields.io/badge/Status-MVP-0f766e?style=for-the-badge" />
  <img alt="Frontend" src="https://img.shields.io/badge/Frontend-React%2019-1d4ed8?style=for-the-badge&logo=react&logoColor=white" />
  <img alt="Build Tool" src="https://img.shields.io/badge/Build-Vite-7c3aed?style=for-the-badge&logo=vite&logoColor=white" />
  <img alt="Backend" src="https://img.shields.io/badge/Backend-Firebase-f59e0b?style=for-the-badge&logo=firebase&logoColor=111827" />
  <img alt="PWA" src="https://img.shields.io/badge/PWA-Enabled-166534?style=for-the-badge" />
  <img alt="Tests" src="https://img.shields.io/badge/Tests-Vitest-0f766e?style=for-the-badge&logo=vitest&logoColor=white" />
</p>

## Project Overview

Last Signal explores a product concept built around urgency and emotional context: users can only enter chat when a signal condition is active.

At its heart, the project is meant to support youngsters who stay awake late at night and may be carrying stress, loneliness, or emotional overload. The product direction aims to offer a calm, human moment of connection during those night-owl hours, helping reduce stress through brief, meaningful conversation.

Signal windows:
- Battery mode: battery is 10% or below
- Midnight mode: local time between 12:00 AM and 4:00 AM
- Developer bypass: controlled override for test flows

The app is implemented as a React + Vite Progressive Web App with Firebase Auth, Firestore realtime sync, mode-aware matchmaking, and timed chat sessions.

Important: Last Signal is a peer-connection product and not a replacement for professional mental health care.



## Project Snapshot

This project demonstrates:
- Product thinking: a clear behavioral concept translated into interaction design
- Frontend execution: polished multi-screen React experience with strong motion and state transitions
- Real-time systems work: transactional matchmaking and live Firestore listeners
- Reliability mindset: session expiry, room cleanup, queue cancellation, and reconnection handling
- Engineering discipline: modular architecture, unit tests, linting, and analytics instrumentation

## Key Features

- Real-time 1:1 chat with Firestore subcollections
- Signal-aware matchmaking (battery users with battery users, midnight users with midnight users)
- Timed sessions by mode
  - Battery mode: 3 minutes
  - Midnight mode: 5 minutes
- Presence metadata per participant (connection, visibility, typing state, heartbeat)
- Login and account support (email/password + Google)
- Username claim flow with uniqueness checks
- PWA install support via vite-plugin-pwa
- Firebase Analytics event tracking with a local debug buffer fallback

## Technical Highlights

- Matchmaker transaction model
  - A single Firestore document stores mode-specific queues.
  - Firestore transactions atomically enqueue users or create a room when a partner exists.

- Session lifecycle and cleanup
  - Rooms are created with explicit expiry and lifecycle status metadata.
  - Ended rooms are marked and cleaned up (messages + room document).
  - App can restore active sessions after refresh/auth restore.

- Presence and connection resilience
  - Participant state tracks connection, visibility, typing, and last-seen timestamps.
  - Listeners gracefully handle permission and closed-room edge cases.

- State architecture
  - A reducer-based app flow centralizes screen transitions and session state.
  - Signal mode logic is normalized in reusable utilities for deterministic behavior.

## Why This Project Matters

- It shows end-to-end ownership from concept and UX framing to data model and deployment-ready setup.
- It balances product feel and engineering rigor instead of optimizing one at the cost of the other.
- It is constrained by real-world browser and realtime-system limitations, with practical fallbacks.
- It is intentionally designed to support stressed late-night users with low-pressure social connection.

## Screenshots

### Landing

![Landing](pages/landing.png)

### Connecting

<img width="1919" height="955" alt="image" src="https://github.com/user-attachments/assets/adb76824-cabb-48c6-8328-c9f79ac8b0fd" />

### Chat

![Chat](pages/chat.png)

### Session Timer

![Session Timer](pages/timer.png)

### Disconnect

![Disconnect](pages/connection%20disconneect.png)

### Low Battery 
<img width="1919" height="965" alt="image" src="https://github.com/user-attachments/assets/a6524e13-528b-4de6-8e1d-5f43dafae289" />
<img width="1918" height="966" alt="image" src="https://github.com/user-attachments/assets/72e5e5e6-58ad-4a11-817b-0a34ec56ce15" />
<img width="1919" height="956" alt="image" src="https://github.com/user-attachments/assets/53fee14e-4492-4693-aab6-f971a26c14ce" />

## Quick Demo GIF

![Quick Demo](pages/demo.gif)

### Shared Chat
<img width="512" height="679" alt="image" src="https://github.com/user-attachments/assets/1f6b3f0c-e90a-4f1e-843c-d9305261a008" />


## Tech Stack

- Frontend: React 19, Vite, Tailwind CSS, Framer Motion
- Backend: Firebase Authentication, Firestore, Firebase Analytics
- PWA: vite-plugin-pwa, service worker, install prompt support
- Tooling: ESLint, Vitest

## Architecture (High Level)

Client (React PWA)
-> Firebase Authentication
-> Firestore (users, chatRooms, messages, matchmaker)
-> Realtime listeners + transactional matchmaking

## Workspace Structure

- `last-signal/`: main app codebase
- `pages/`: recruiter-ready visual assets and UI screenshots
- `PRODUCT REQUIREMENTS DOCUMENT (PRD).txt`: product goals and scope
- `TECHNICAL REQUIREMENTS DOCUMENT (TRD).txt`: technical architecture direction

## Run Locally

```bash
cd last-signal
npm install
npm run dev
```

Create a .env file in last-signal/ with:

```bash
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
VITE_FIREBASE_MEASUREMENT_ID=
```

## Validation

```bash
cd last-signal
npm run lint
npm run test
npm run build
```

## Firebase Setup Notes

1. Deploy last-signal/firestore.rules to your Firebase project.
2. Configure Firestore TTL on chatRooms.expiresAt for automatic expiration cleanup.
3. Enable Firebase Authentication providers you plan to use:
  - Email/Password
  - Google

## Testing Coverage

Unit tests currently cover:
- App flow reducer behavior
- Matchmaker queue logic
- Signal mode utilities
- Moderation and session history helpers
- Username generator behavior

## Roadmap

- Sentiment-aware matching service
- Push notification improvements
- Expanded moderation workflow
- Session recap exports and richer analytics dashboards


# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A full-stack payment processing demo/course project integrating **Yandex Kassa (YooCheckout)**. Monorepo with separate `frontend/` and `backend/` directories.

## Commands

### Frontend (`frontend/`)
```bash
npm run dev       # Start Vite dev server
npm run build     # TypeScript compile + Vite build
npm run lint      # ESLint
npm run preview   # Preview production build
```

### Backend (`backend/`)
```bash
npm run dev       # Start with nodemon (auto-restart, uses ts-node)
npm run build     # TypeScript compilation only
```

## Architecture

### Frontend
- **React 19 + TypeScript + Vite** single-page app
- `src/App.tsx` — sole component; renders a payment button that POSTs to `/api/payment` and opens the returned `confirmation.confirmation_url` in a new window
- Backend URL is hardcoded as `http://5.35.28.88:4001` in `App.tsx`

### Backend
- **Express 5 + TypeScript** server, entry point `src/index.ts`, compiled output `src/index.js`
- Runs on `0.0.0.0:4001`; CORS origin is hardcoded to `http://5.35.28.88:5173`
- Uses `ts-node` in dev (via nodemon watching `src/`)

**API endpoints:**
- `POST /api/payment` — creates a YooCheckout payment; accepts `{ value, orderId, userId }`, returns the full payment object including `confirmation.confirmation_url`
- `POST /api/payment/notifications` — webhook handler for Yandex Kassa status updates

**Storage:** in-memory plain object (no persistence; resets on restart).

### Network / Deployment
- Frontend deployed at `secondly-worthy-shrimp.cloudpub.ru` (configured in `vite.config.ts` `allowedHosts` and as the payment return URL)
- Credentials (shopId, secretKey) are hardcoded in `backend/src/index.ts` — test keys only, guarded by a "don't do this in prod" comment

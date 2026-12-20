# Pitch Booking - Mobile Frontend

Mobile app (Expo / React Native, TypeScript) for browsing and booking sports pitches. It talks to a NestJS REST API (see `api-schema.json` for the OpenAPI spec).

## What it is

An Expo / React Native app for booking sports pitches: sign in, browse pitches, open a pitch with its time slots, book one, and on the owner side create and edit pitches. It talks to a separate NestJS REST API.

![Pitch list running as a web build](docs/pitches-list.png)

*The app running as the Expo web export with a stubbed API, so the list renders without a backend. The two photos come from the stub as placeholders; the app itself only displays whatever URL the API returns.*

## Stack

Expo Router, React Native, TypeScript, AsyncStorage for the session token, a typed API client in `services/api.ts` with the shapes in `types/api.ts` (the OpenAPI contract is `api-schema.json`).

## Run it locally

```bash
npm install
EXPO_PUBLIC_API_URL=https://your-api.example.com npm run dev
npm run typecheck    # tsc --noEmit
```

`EXPO_PUBLIC_API_URL` must be an https URL: iOS and Android 9+ block cleartext http outside debug builds.

## Architecture in five lines

- `app/` is the route tree: `(tabs)` for the main tabs, `auth/` for login and register, `pitch/` for detail, create and edit.
- `contexts/AuthContext.tsx` owns the session: the token lives in AsyncStorage, is restored on boot and handed to the API client.
- `services/api.ts` is the only place that calls `fetch`; it adds the bearer token and turns non-2xx responses into thrown errors.
- `types/api.ts` mirrors the API contract so screens never guess a shape.
- `hooks/useFrameworkReady.ts` handles the Expo boot sequence.

## Demo data

The app ships no data of its own; everything comes from the API it points at.

---

## Features

- Register / login with token auth (`contexts/AuthContext.tsx`)
- Browse pitches and view pitch details
- Create and edit pitches (owner side)
- Bookings list and "my pitches" tabs
- Profile screen

## Stack

Expo, Expo Router (file-based routing), React Native, TypeScript, React Navigation bottom tabs, Reanimated.

## Structure

```
app/          screens and routes (tabs, auth, pitch)
contexts/     auth state
services/     API client
types/        API types
```

## Run

```bash
npm install
npm run dev          # start Expo
npm run typecheck    # tsc --noEmit
npm run build:web    # web export
```

Set the API base URL in `services/api.ts` for your backend.

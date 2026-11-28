# Pitch Booking - Mobile Frontend

Mobile app (Expo / React Native, TypeScript) for browsing and booking sports pitches. It talks to a NestJS REST API (see `api-schema.json` for the OpenAPI spec).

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

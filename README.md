# WorkFromCafe

WorkFromCafe helps you find a cafe that works for you. Explore nearby places on a map, check recent community updates, and share what conditions are like when you visit.

## What you can do

- Browse cafes and places around you on a map.
- View reported crowd levels, Wi-Fi speed, power outlet availability, and noise levels.
- Create an account and share a check-in with the community.
- Run an in-app Wi-Fi speed test when submitting an update.

Cafe information and community updates are powered by Supabase, with Google Maps and Places used for map and place search features.

## Run the app

This is an Expo / React Native project. You will need Node.js and npm, plus the Expo Go app or an emulator/simulator for your target platform.

```bash
npm install
npx expo start
```

Then use the Expo CLI to open the app on a device or emulator. The available platform shortcuts are:

```bash
npm run android
npm run ios
npm run web
```

## Configuration

The app needs a Supabase project and Google Maps / Places credentials to use its backend and map features. Configure the required Supabase values under `expo.extra` in `app.json`, and configure your own Maps and Places API keys in the corresponding Expo platform configuration. Keep credentials private and restrict API keys to the platforms and APIs they need; do not commit private credentials to the repository.

## Tech stack

- Expo, React Native, and React Navigation
- Supabase authentication, database, and realtime services
- React Native Maps and Google Places

## Project layout

- `screens/` — onboarding, map, cafe details, community, and check-in screens
- `services/` — cafe, place, profile, and check-in data access
- `auth/` — authentication state and provider
- `components/` — shared UI and feature components
- `supabase_migrations/` — database migration files

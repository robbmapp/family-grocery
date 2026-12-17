# Float (working name): the family grocery list

A shared weekly grocery list for one household, on iPhone. Everyone adds items from their phone; staples come back on their own; recipes from NYT Cooking, TikTok, Instagram or any site turn into ingredients, go through a pantry check, and only what the kitchen needs lands on the list. The list can be shopped in the store (sorted by aisle), sent to Instacart, or sent to Amazon Fresh / Whole Foods.

Design and clickable prototype: https://claude.ai/artifact/Nk8ZixXcciD23y4DxoWV9d

See `docs/DESIGN.md` for the product and technical design, and `docs/DECISIONS.md` for what has been decided and what is still open.

## Status

Pre-build. Next steps, in order:

0. Spike the three risky integrations (NYT import on paywalled recipes, TikTok/Instagram caption reading, Instacart dev key).
1. Shared list, family sign-in, aisles, staples, in-store mode.
2. Recipe ideas inbox, pantry check and kitchen inventory, meal plan.
3. Hand-off to Instacart, Amazon Fresh and Whole Foods.
4. Home Screen and Lock Screen widgets.

## Working on the app

```bash
npm install
node scripts/sync-tokens.mjs ../content-mapp-design-system   # refresh src/theme/tokens.ts after design-system changes
npx expo start           # dev server (expo-env.d.ts is generated on first start; tsc needs it)
npx tsc --noEmit         # type check
npx expo lint            # lint
npx eas-cli build --profile preview --platform ios   # cloud build for TestFlight (needs an Expo account and Apple credentials)
```

Routes live in `src/app/` (Expo Router). Theme tokens in `src/theme/tokens.ts` are generated from the design system; don't edit them by hand. Apple Team ID is in `eas.json`; bundle id `com.robbmapp.float` (placeholder name, can change until the first TestFlight build).

## Stack (planned)

- App: Expo (React Native) with native Swift for the Share Extension and WidgetKit widgets. Built in the cloud with EAS; distributed to the family through TestFlight.
- Backend: Supabase (Postgres, Auth with Sign in with Apple, Realtime, Edge Functions).
- Ingredient parsing: Claude via an Edge Function; the app never holds the API key.
- Visual design: the Content Mapp "Two Bar" design system (rootbeer, foam, orange; Source Serif 4 + Archivo; square corners). Tokens are mirrored into `src/theme/` from that repo's `design-system/dist/json/tokens.light.json`.

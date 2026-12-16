# Decisions

Short records of what was decided and why. Add one when something changes.

## 0001 · iPhone app, not a web app

Everyone in the household is on iPhone, and a Home Screen widget is wanted. Widgets need a native app, so the app is built with Expo (React Native) plus Swift for the Share Extension and WidgetKit. Apple Developer Program membership is required ($99/year; Robb will enroll).

## 0002 · Each person has their own login

Sign in with Apple, one household per family, invite by code. Roles: owner, pantry checker, member.

## 0003 · Recipe ingredients go through a pantry check before the list

Imported ingredients (NYT, TikTok, Instagram, web, photo) are never added straight to the list. A checker marks Have / Need; answers become the kitchen inventory and prefill later checks.

## 0004 · AI-parsed content is always labelled and confirmed

Any list produced by the model shows the *AI-assisted* callout (orange, per the design system's signal rule) and the original line it came from, and a person confirms it.

## 0005 · No video download or transcription for TikTok / Instagram

Both platforms' terms forbid it. We read captions through their official embed APIs and accept screenshots for on-screen ingredients.

## 0006 · Instacart is the primary delivery hand-off; Amazon is best-effort

Instacart has a documented API that takes plain item names. Amazon Fresh / Whole Foods have no public cart API; the app matches items to products once per household and uses add-to-cart links, with a text fallback.

## 0008 · Recipes persist in a cookbook with a loved shelf and a to-try backlog

Imported recipes are kept, not consumed. New ones start on the to-try shelf; after a recipe is cooked the app asks whether the family loved it and files it accordingly. Loved recipes keep their parsed ingredients so re-planning skips the import step.

## 0007 · Visual design comes from the Content Mapp "Two Bar" system

Tokens, type and the orange-as-signal rule are reused as-is. Nothing in that repository is changed by this project.

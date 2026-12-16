# Float: product and technical design

Prototype: https://claude.ai/artifact/Nk8ZixXcciD23y4DxoWV9d (press Play on any screen).

## 1. People and jobs

- **Household:** one shared list, one kitchen inventory, one usual store. Everyone has their own sign-in (Sign in with Apple) and joins with an invite code.
- **Roles:** *Owner* (Robb) and *Pantry checkers* (Robb and his wife) confirm what the kitchen has before recipe ingredients reach the list. *Members* (the daughters) add items and send recipe ideas.
- **Weekly rhythm:** a new list starts each Sunday. Due staples land on it automatically. Dinners for the week are planned on the Meals tab. The list is shopped once (in store or by delivery) and then archived; bought items update the kitchen inventory.

## 2. Screens (as prototyped)

1. **This week's list.** Items grouped by aisle in the usual store's order. Each item: name, quantity, note (which recipe or "Staple"), who added it, checked state. Quick add. One orange button: *Shop this list*.
2. **Staples.** Recurring items with a cadence (every week, every 2 weeks, monthly). Due ones are on by default; one tap skips this week.
3. **Meal plan.** Seven dinner slots. *Add a recipe* takes any shared link. A link to the *Recipe ideas* inbox shows what family members have sent.
4. **Recipe import (NYT Cooking).** Parsed ingredients with the original line quoted, sorted into aisles, merged with items already on the list ("Merged: 3"). Pantry basics start unticked. Marked *AI-assisted*.
   - **4b. Recipe from TikTok or Instagram.** Same, from the post caption. Amounts the caption lacks are estimated for 4 servings and labelled *Amount guessed*. A screenshot of the on-screen ingredient list can be added and read.
   - **4c. Pantry check.** Have / Need for each ingredient, prefilled from the kitchen inventory with the reason ("Bought Dec 7", "Used up Dec 12"). Only *Need* items go to the list.
5. **Shop this list.** In the store, Instacart, Amazon Fresh, Whole Foods, or share as text. Each shows readiness (for Amazon: how many items are matched to products).
6. **In-store mode.** Large tap targets, progress bar, who else is shopping right now.
7. **Widgets.** Medium (tick items off), small (count), Lock Screen (count + next two items).
8. **Family and settings.** Household members and roles, invite code, usual store, recipe sources, store connections.
9. **Cookbook.** Three shelves: *Loved* (recipes the family rated well, with cook count and notes), *To try* (the backlog: ideas anyone has sent, newest first), *All*. A heart on each row moves it between shelves. *Plan one this week* opens the meal plan with it.

## 3. Architecture

```
iPhone app (Expo / React Native)
  ├─ Share Extension (Swift): receives URLs, text and images from any app
  ├─ Widgets (Swift, WidgetKit): read a shared App Group cache; taps call an App Intent
  └─ Supabase client: Auth, Postgres (via PostgREST), Realtime subscriptions

Supabase project
  ├─ Postgres with Row Level Security: every row belongs to a household
  ├─ Auth: Sign in with Apple
  ├─ Realtime: list and check-off changes broadcast to the household
  └─ Edge Functions (Deno):
       ├─ import-recipe: fetch URL / caption / image → Claude → ingredients
       ├─ instacart-link: build the Instacart shopping-list page
       ├─ weekly-rollover: Sunday cron; archive last week, add due staples
       └─ amazon-match: search + remember product matches for Fresh / WFM
```

Why Expo: one codebase, cloud iOS builds (EAS) with no Mac required, TestFlight distribution for the family, and native Swift modules where iOS needs them (share extension, widgets).

Why Supabase: free tier is enough for one household; Auth, Realtime and RLS are built in; Edge Functions keep API keys off the phone.

## 4. Data model (Postgres)

```
households(id, name, usual_store_id, created_at)
members(user_id, household_id, display_name, role: owner|checker|member, color)
invites(code, household_id, expires_at, created_by)

stores(id, household_id, name)
aisles(id, store_id, name, position)                  -- order for in-store mode
categories(id, name)                                   -- produce, dairy, …
aisle_categories(aisle_id, category_id)

lists(id, household_id, week_start, status: open|shopping|done, shopped_via)
list_items(id, list_id, name, qty, unit, note, category_id, source: manual|staple|recipe,
           recipe_id, added_by, checked_by, checked_at, amazon_match_id)

staples(id, household_id, name, qty, unit, category_id, cadence_days, last_added_on)
staple_skips(staple_id, list_id)

recipes(id, household_id, title, source_url, source_kind: nyt|tiktok|instagram|web|photo,
        sent_by, shelf: to_try|loved|archived, servings, prep_minutes, notes,
        times_cooked, last_cooked_on, created_at)
recipe_reviews(id, recipe_id, cooked_on, by, verdict: loved|fine|no, note)
recipe_ingredients(id, recipe_id, name, qty, unit, original_line, category_id,
                   amount_guessed bool, pantry_basic bool, decision: have|need|null)
meal_plan(id, household_id, date, recipe_id, label)   -- label for "Leftovers night"

inventory(id, household_id, name, category_id, status: have|out, reason,
          updated_by, updated_at)                      -- the kitchen memory

product_matches(id, household_id, item_name, provider: fresh|wfm, asin, title, confirmed_by)
```

RLS: every table carries `household_id` (directly or through its parent); policies allow access only where `auth.uid()` is a member of that household.

## 5. Recipe import

One Edge Function, `import-recipe`, takes `{ url | text | image }` and returns ingredients.

| Source | How we get the text | Notes |
|---|---|---|
| NYT Cooking | Share Extension receives the URL (and, when shared from Safari, the page HTML). Read the `schema.org/Recipe` JSON-LD (`recipeIngredient`). Fallback: the user pastes the ingredient list or shares a screenshot. | Uses the family's own subscription; we store ingredients and a link back, never the full recipe text. **Spike:** confirm JSON-LD is present on paywalled pages when shared from a signed-in Safari. |
| Any recipe site | Same JSON-LD path; fallback to readable text. | Most sites have it. |
| TikTok | Official oEmbed (`https://www.tiktok.com/oembed?url=…`) returns `title` = caption. | TikTok says this embed API is being phased out; isolate it behind one function so it can be swapped. No video download or transcription (against TikTok's terms). |
| Instagram | Meta oEmbed (`instagram_oembed`), tokenless for public posts since mid-2026; caption is in the returned embed HTML. | Private accounts and posts with embeds disabled won't work: ask for a screenshot. |
| Screenshot / photo | Image sent to Claude with the prompt. | For on-screen ingredient lists and handwritten recipes. |

Claude prompt returns JSON: `[{ name, qty, unit, original_line, category, amount_guessed, pantry_basic }]`. Rules: normalise names ("2 medium yellow onions, sliced" → "Yellow onions", 2); mark salt, pepper, oil, common dried spices as `pantry_basic`; when amounts are missing, estimate for the given servings and set `amount_guessed`.

Every imported ingredient list is labelled *AI-assisted* in the UI and must be confirmed by a person before it reaches the list (the pantry check does this).

## 6. Pantry check and kitchen inventory

- Inventory is a memory, not a stock count: `name → have | out`, with a reason and a date.
- Prefill rule for a pantry check, in order: an inventory row updated in the last 60 days → its status; a list item bought in the last 30 days → *have*; otherwise blank.
- Writes: each Have/Need answer updates inventory; finishing a shopping trip marks bought items *have*; a recipe cooked (meal plan date passes) marks its non-pantry ingredients *out* unless they were bought in larger quantity. Keep this last rule simple and visible ("used up Dec 12"); let people correct it.
- Only *checker* members can submit a pantry check; everyone can see it.

## 6b. Cookbook: loved recipes and the to-try backlog

- Every recipe that enters the app (shared link, photo, or typed) is a `recipes` row on the *to try* shelf. Nothing is lost just because it wasn't planned that week.
- The evening after a planned recipe's date, the app asks whoever planned it: "Did we love it?" (loved / fine / no, plus an optional note like "double the potatoes"). *Loved* moves it to the loved shelf; *no* archives it; *fine* keeps it on to try. Anyone can also tap the heart by hand.
- Loved recipes keep their parsed ingredients, so planning one again skips the import step and goes straight to the pantry check.
- The to-try shelf is sorted newest first; the loved shelf by times cooked. Notes and who sent it are shown on the row so the backlog reads like a family conversation rather than a database.
- Later, cheap and useful: "haven't had this in a while" suggestions on empty meal-plan slots, drawn from the loved shelf.

## 7. Shopping hand-offs

| Target | Mechanism | Risk |
|---|---|---|
| In store | Local: sort by `aisles.position` for the usual store; Realtime check-offs; "X is shopping too" presence. | None. |
| Instacart | Edge Function calls `POST /idp/v1/products/products_link` with `line_items` (name, quantity, unit) and gets back a shopping-list page URL; the app opens it. | Dev key is self-serve; production key needs a demo and review (about 5 business days). Program is business-oriented; a private app may be refused. Fallback: copy list as text. |
| Share as text | Grouped by aisle, via the iOS share sheet. | None. |
| Amazon Fresh / Whole Foods | No public cart API. Per household, match each item name to a product once (`product_matches`), then open Amazon's add-to-cart URL with ASIN + quantity for the matched items. Unmatched items are listed to add by hand. | **Spike:** confirm add-to-cart URLs put Fresh / WFM items in the right cart. If not, fall back to opening Amazon search per item, or to text. |

## 8. Widgets

- Medium: six open items with check boxes; a tap runs an App Intent that marks the item checked (writes to Supabase, updates the App Group cache, reloads timelines).
- Small: open-item count and tonight's dinner.
- Lock Screen (accessory rectangular): count and the next two items.
- Data path: app writes a JSON snapshot of the open list to the App Group container after every sync; widgets read it; Background App Refresh keeps it fresh when the app is closed.

## 9. Design system use

From the Content Mapp "Two Bar" system (`robbmapp/content-mapp-design-system`):

- Colours: rootbeer `#3E1F0F`, foam `#F4E7D4`, orange `#EE7A2B` (signal only), burnt `#A8440F` for orange-as-text, draft `#6B3A1E`, brown.600 `#6E5444` muted text, leaf `#3F6B4E` success, amber `#8A5A12` warnings.
- Orange means one thing per screen: the one action to take, or where AI did work (the *AI-assisted* callout). Never white text on orange.
- Type: Source Serif 4 for headlines that make a claim ("Four dinners planned, three nights open"); Archivo for everything else. Sentence case. Minimum 13px.
- Square corners, no shadows, the 5:1:5 stripe (rootbeer, gap, orange) at the top of top-level screens.
- Touch targets 44px; checkboxes 24px inside a 44px button; in-store mode uses 30px boxes and 19px text.

## 10. Build plan

| Phase | What | Done when |
|---|---|---|
| 0 | Spikes: NYT JSON-LD on paywalled pages via Share Extension; TikTok + Instagram oEmbed captions; Instacart dev key and `products_link`; Amazon add-to-cart for Fresh/WFM. | Each has a yes/no and a fallback chosen. |
| 1 | Supabase schema + RLS; Expo app with Sign in with Apple, household invite, list, quick add, aisles, staples, weekly rollover, in-store mode with Realtime. TestFlight to the family. | The family runs one real week on it. |
| 2 | Share Extension; `import-recipe`; cookbook (to-try backlog, loved shelf, "did we love it?"); pantry check + inventory; meal plan. | A TikTok from a daughter becomes needed items on the list with no retyping, and the recipe stays in the cookbook afterwards. |
| 3 | Instacart hand-off (dev key, then production review); Amazon matching and hand-off; share as text. | One delivery order placed from the app. |
| 4 | Widgets (medium, small, Lock Screen) with App Intent check-off. | Ticking an item on the widget updates everyone's list. |

## 11. Open questions

- Real names and colours for the household members.
- Usual store and whether its aisle order should be entered by hand or learned from check-off order.
- Whether daughters may also run pantry checks.
- App name (Float is a placeholder).

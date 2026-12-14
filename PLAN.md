# Qahwa & Majlis Merge — Grandma Noura’s first visit

The first release candidate follows one guest from a pair of Sukkari dates to a personalized seating area in Diriyah. The goal is for players to feel each merge, see Noura respond, and recognize their own choice when they return. **iPhone is the primary platform.**

**Snapshot · 14 December 2026.** This plan covers the local changes on `codex/noura-visit` against [the original revision](https://github.com/rouissimonir/saudi-game/tree/5ce3ae28c9eb6edcb9bb98c9b246fee107c26ce2). The playable sequence is implemented locally. Physical iPhone review, release signing and wider rollout remain open. No changes were published to GitHub, TestFlight or the App Store.

[Approved brief](https://chatgpt.com/space/page_c750bb06721081918200610f3571374d) · [Six-phase roadmap](https://chatgpt.com/space/page_99778d5babfc8191893f47f54372116a) · [Simulator reveal video](docs/noura/ios-reveal.mp4) · [Capture notes](docs/noura/README.md)

## How to use this plan

- [Scope and design decisions](#scope-and-design-decisions) records the agreed direction and what carries over to other parts of the game.
- [Six delivery phases](#six-delivery-phases) explains the player experience, mechanics, implementation and dependencies.
- [Verification and release](#verification-and-release) separates recorded results from pending checks.
- [File inventory](#file-inventory) identifies every changed or added project file in the snapshot.
- [Exact text changes](#exact-text-changes) preserves the source changes in expandable sections. Binary assets are linked and fingerprinted in the inventory.

## Scope and design decisions

**Start with one complete visit.** Review the result in play before expanding to other guests, furniture, chapters or regions. This pass leaves the core merge rules, progression, monetization, currencies, gift schedule, story choices and save format intact.

**Keep Saudi hospitality central.** Preserve the Arabic default and right-to-left layout, English support, Noura’s character, regional architecture, Sadu textiles, dates, coffee, family dialogue and Hijaz-inspired audio. The coffee-pour study in the brief sets the art direction. The separate pouring game was outside this visit.

**Use hybrid 3D.** Give the board tactile, pre-rendered pieces. Keep painted environments and portraits. Reserve live 3D for the seating preview and reveal. Only the two date icons were re-rendered in this pass. Their shared loader updates every appearance, including recipes and discovery cards.

**Let players keep moving.** Give ordinary moves immediate feedback. Reserve directed, skippable presentation for milestones. The guest response has priority over optional prompts. Shared board styling, order timing, reward flights and message rules also affect other guests.

**Give choices a lasting consequence.** Use the chosen fabric in the seating card, Chapter 2, the reveal, the room, its three moods, subsequent visits and saved history. The live model shows weave and sheen. The painted views carry the color through fitted masks. Exact pattern parity across every painting is still a review item.

| Quality reference | What to judge during this visit |
|---|---|
| Royal Match | The impact, sound and touch feedback feel coordinated. A reward is easy to follow. |
| Travel Town | The two matching dates and the resulting stuffed dates remain distinct at phone size. |
| Gossip Harbor | The player sees Noura’s expression and hears her reply before another prompt competes. |
| Merge Mansion | The upgraded seating is visible immediately in a room that still has work to do. |
| Homescapes | The selected fabric survives changes of view, lighting, progress and a later visit. |

## Six delivery phases

Phase 1 establishes the reference. Phases 2 and 3 form the board sequence. Phase 4 can proceed alongside them. Phase 5 joins the two paths. Phase 6 decides whether to expand.

### 1. Establish a reference and prove the visual approach

Record the original visit and compare it with a polished merge and emerald seating on the same device. Validate silhouettes, text size, first touch response and material readability before extending the artwork. The historical comparison below is from Chromium at 390 × 844. The native captures come from an iPhone 17 simulator with temporary scenes.

| Original board | Revised board | Noura and the optional gift |
|---|---|---|
| ![Original board](docs/noura/before.png) | ![Revised board](docs/noura/after.png) | ![Noura’s response after serving](docs/noura/served.png) |

The project uses Vite, React-compatible Preact and Capacitor. The rendering work adds Three.js behind a dynamic import. The existing rules and save layer continue to own all purchases, unlocks and rewards. Visual effects never authorize a transaction.

### 2. Polish the first merge

1. On the original 7 × 7 board, tap or drag the Sukkari dates together. The fresh-session scripts use cell indices 17 and 18. The resulting stuffed dates complete Noura’s order alongside the cardamom roast.
2. The date loader maps `sweets_1` to `noura_dates_1.webp` and `sweets_2` to `noura_dates_2.webp`. Keep both old assets, normal catalog IDs, idle preload, the existing SVG fallback and the 44 CSS pixel board icon limit.
3. The Blender source creates three ridged golden dates on green leaves, then three darker split dates with cream and almonds. It uses an orthographic camera, three area lights, transparent Cycles rendering, 24 samples and 256 × 256 RGBA WebP output at quality 96.
4. The board uses a walnut frame with brass inlay, a recessed well, alternating ivory and sand tiles, warmer highlights, raised edges, green and gold coaching, and inset recipe trays. Guest identity, ingredient counts, locked cells and order cues stay visible.
5. Preserve tap selection, drag, keyboard behavior and the existing merge rewards. A held piece lifts 5 pixels, tilts 5 degrees and scales to 110%. The landing lasts 480 ms. Keep the existing ring, particles, points, Hijaz-inspired merge sound and haptics.
6. The regular points badge now finishes at 1,150 ms before the burst disappears at 1,250 ms. High-level badges keep the longer animation. The ready card waits 120 ms before its bounce. The ready chime waits 135 ms, with cleanup on a state change. Only a newly ready order should signal.

**Review checkpoint.** Make another move before the animation ends. Verify the new item, matching order and next touch remain clear. Check silent play, fast consecutive moves, high-level effects and reduced motion separately.

### 3. Serve Noura and keep the gift optional

| Trigger | Expected result |
|---|---|
| Tap Serve | Grant the order through the normal game rules. Replace the order immediately. Use Noura’s existing happy portrait, localized receipt and served voice. Other guests retain their normal portraits. |
| Award coins and stars | Split the rewards into separate flights from the guest card to the coin counter and Majlis star badge. Each lasts 1.05 seconds with cleanup at 1.2 seconds. If a target is absent, use a short upward path. |
| Play audio | Lower the recorded completion sound from 0.85 to 0.32 for recognized voice characters. Preserve the normal synthesized fallback, user settings and heavy completion haptic. |
| Welcome is visible | Prioritize the 4.2-second guest receipt. Hold level and discovery messages while it is active. Keep rating, reminder, discovery and guest prompts off the majlis view. |
| First eligible daily gift | After serving or skipping coaching, show a board button for 20 energy. Beside the restoration prompt it becomes a compact gift icon with a localized accessible label. The entrance motion plays twice when motion is allowed. |
| Continue to the majlis | Allow immediate restoration. The fresh save starts with two stars, the first order adds two, and the seating costs two. The gift supplies energy only. |
| Return or reload | Derive availability from saved claim history. Persist the unclaimed position, even if the player leaves the board. Recheck the local date on claim. |
| Claim once | Add 20 energy once and advance the seven-gift track. Later daily gifts retain their existing window. Missed days preserve the next position without accumulating extra gifts. Later claims may delay claim-based achievements. The separate shop gift stays independent. |

The first gift uses the existing daily reward handler. Keep its save protection and duplicate-claim checks. The restoration prompt now sits beside the gift and before the tasting prompt. Its dismiss action remains available.

### 4. Inspect the furniture before spending stars

Open the restoration guide and select the Sadu Majlis and Brass Hearth. The first selection is free. The active preview shows the proposed seating while the main room stays unrestored. A style change gives a light haptic. The actual restoration retains the completion sound and heavier feedback.

| Index and material | Existing save swatch | Live base color | Roughness / sheen | Framing target |
|---|---|---|---|---|
| 0 · Crimson Desert Sadu · سدو عنابي تقليدي | `#9E2A2B` | `#A22C26` | 0.85 / 0.15 | −0.28 radians |
| 1 · Emerald Oasis Silk · حرير أخضر زمردي | `#2A9D8F` | `#167461` | 0.32 / 0.55 | +0.29 radians |
| 2 · Midnight Gold Velvet · مخمل كحلي مذهّب | `#1D3557` | `#203968` | 0.65 / 0.85 | −0.16 radians |

| Crimson with reduced motion | Emerald with live 3D | Midnight with WebGL disabled |
|---|---|---|
| ![Crimson inspection](docs/noura/fabric-0.png) | ![Emerald inspection](docs/noura/fabric-1.png) | ![Midnight still fallback](docs/noura/fabric-2.png) |

**Rendering.** Build a rounded wooden base with brass trim, a seat, a patterned front strip, three back cushions, two arms and two pillows. Generate three 1,024 × 512 woven textures with contrasting borders, thread lines, diamond motifs and a gold rosette for midnight. Use sRGB, anisotropy 4, antialiasing, transparent output, warm key and rim lights and hemisphere fill.

**Framing.** Use a 31-degree perspective camera with aspect-aware distance. The camera stays fixed while the model rotates along the shortest arc. The preview begins at 0.48 radians and eases for 620 ms. The reveal begins at 1.1 radians and eases for 1,400 ms.

**Touch and accessibility.** Capture the active pointer. A horizontal drag cancels automatic movement immediately and turns the model by 0.014 radians per pixel. Release keeps the chosen angle. Vertical scrolling remains available. The two labeled 44-pixel rotation buttons step by ±0.35 radians. Reduced motion suppresses automatic rotation while preserving manual controls.

**Loading and failure.** Start the import within 180 pixels of the viewport or immediately for the reveal. Display the selected illustration while waiting. Use the latest selection if it changes during loading. An import or WebGL failure falls back to the illustration. Losing the context cancels motion and disposes resources. Reopening the view can create a fresh viewer.

**Phone resources.** Limit renderer pixel ratio to 1.75. Redraw on motion, resize or selection changes. Stop the animation once settled. Dispose geometry, textures, materials and renderer on unmount. Preview and reveal share model code and may create separate renderer instances.

### 5. Restore the seating and preserve the choice

1. **Commit the upgrade.** The rules charge two stars once for the first Sadu tier and five for the second. The initial free selection changes only the style. Once restored, selecting a different style costs 50 coins in Diriyah under the existing formula of 50 × (area index + 1). Selecting the current style does nothing.
2. **Keep progression intact.** The normal upgrade awards experience and prestige, increases the wing counter, grants a pour token and records the restoration flags. The first purchase takes the room from 1/8 to 2/8. Avoid showing the fully restored room early.
3. **Show the chapter.** Pass the fabric to both active and replayed scenes. The Sadu interior uses a second clipped copy of its artwork synchronized to the backdrop camera. Preserve the Chapter 2 menu choice for Lama, its later consequences and the existing chapter skip behavior. Skipping the chapter can choose the first unanswered option. Skipping the subsequent visual reveal is independent.
4. **Reveal the choice.** While a story is open, use a still on the card and hold the reveal. When the story ends, show a gold-framed, skippable close-up and the localized fabric name. The 1.4-second camera movement ends with the panel still visible. Both See and Skip open the family response for this seating. Other wings keep a separate Close action.
5. **Hand control back.** Clear the pending reveal flags, center and focus the detail, then show the family comment with the chosen style. The player returns to the board through the bottom navigation. There is no automatic jump after the reveal.
6. **Remember the room.** Use the unlocked original Diriyah Sadu zone and its selected style for the current room. On travel, use the saved room’s second detail and its case-insensitive swatch for history and Chapter 2 replay. If that data is missing or unknown, keep the original painting. Other regions and later generated wings retain their own artwork.

| Surface | How the choice is drawn | What to inspect |
|---|---|---|
| Seating card | The existing restored wing painting sits behind the live model. A second clipped image colors only the textiles in the still. | The columns and floor keep their original colors. |
| Chapter 2 | A 9:16 textile mask follows the existing camera effect. | The mask must track the fabric through portrait and landscape crops. |
| Diriyah panorama | Stage 1 borrows the restored alcove from stage 2 after unlock. Stages 2 and 3 use their corresponding artwork. | Only the seating changes at 2/8. The wide scene still advances at 4/8 and 8/8. |
| Ambiance | Use the matching afternoon, Ramadan night or courtyard rain artwork. Preserve the existing crossfades, lanterns and rain. | A change of mood or style at the same room level must retain the selected material. |
| Saved place | Use the final painting and archived swatch. Preserve the existing style label, icon and family comment. | A revisit must grant no coins, gems or other duplicate rewards. |

Crimson uses the underlying painting. Emerald applies a 142-degree hue shift, saturation 0.72 and brightness 1.06. Midnight applies 214 degrees, saturation 0.73 and brightness 0.91. These filters do not reproduce the live weave or physically relight the model. The real-time lighting setup stays constant across moods.

### 6. Review the full visit on iOS

Use the [iOS board capture](docs/noura/ios-board.png), [restoration capture](docs/noura/ios-seating.png) and [silent reveal clip](docs/noura/ios-reveal.mp4) as references. They came from a temporary simulator setup that opened specific scenes. The regular preview starts at the title screen.

**Expansion decision.** Watch a player find the date pair, identify Noura’s order, continue without opening the gift, inspect the seating and recognize it later. Compare this visit with the original at normal speed. Resolve material interaction, accessibility, performance and progress issues before using this pattern elsewhere. A wider redesign is a separate decision.

## Verification and release

### Evidence already available

| Environment | Recorded result | Limit |
|---|---|---|
| Xcode and Capacitor | Simulator build succeeded. The asset check matched 541 files and found no remote server URL. The preview used an iPhone 17 simulator on iOS 27.2. | These are simulator results. Physical iPhone performance, touch feel, sound and haptics remain unverified. |
| Chromium at 390 × 844 | A single original/revised sample reached the playable board in 543/481 ms. Automated click to ready took 46/50 ms. Both samples had 105 frame intervals with none over 35 ms. | Timing includes automation and prologue skip. It cannot establish a sustained performance gain. |
| Build size | The main script grew from about 315.52 to 317.66 kB minified. The separate 3D module was about 538.08 kB minified or 133.36 kB compressed. | Vite reported a large chunk. Confirm the cost of first use on actual hardware. |
| First visit walkthrough | All three fabric cases completed. Each checked the chosen material, two-star cost, family response, three room moods, return to board and first claim. | Each run skipped Chapter 2. The checks cover identifiers and image loading, with selected screenshots. Full visual parity still needs review. |
| Earlier checks | An earlier development run passed 225 unit tests. Browser checks covered board layout, order ready, discovery, guest comments, restore, saved places, smoke flow, transfer and pour. The final focused runs also covered the revised gift and reminders. | The user prioritized iOS and paused further unit work. No fresh game tests were run to write this document. |

**Exact walkthrough combinations.** Emerald ran in Arabic with normal motion and live rendering. Crimson ran in Arabic with reduced motion and live rendering. Midnight ran in English with WebGL disabled. The live cases simulate a 53-pixel mouse drag, check that the canvas stays still after 700 ms, then check a rotation button. The fallback case checks the selected still and absence of live controls. Emerald uses See. Crimson and midnight use Skip.

**Issues found during development.** The discovery notification used to obscure furniture controls. It is now restricted to the board and yields to the guest. Saved place checks were updated for multiple image layers. Gift checks wait for persistence. The reminders walkthrough now serves a real first order in an isolated browser session instead of relying on a synthetic reload. It simulates the native bridge and does not grant system notification permission.

### Remaining checks in priority order

These are proposed release checks. An unchecked item means that complete evidence is still missing.

- [ ] On a physical iPhone, record model, iOS version, build, language and power mode. Compare cold launch, first board, rapid taps and drags, frame pacing, first 3D draw, repeated opens and memory after dismissal on the same device.
- [ ] Inspect both small and large iPhones, portrait and landscape, including the status area, home indicator, notification stack and 44-point touch targets. Recheck Arabic direction, English wrapping, VoiceOver names, keyboard focus and manual rotation.
- [ ] Confirm speaker balance, interruption and resume, muted sound and disabled haptics. Check that the ready chime, level-up and welcome voice never compete during rapid play.
- [ ] Under Reduce Motion, check the coin and star labels. Both start at the same coordinates and may overlap without animated separation. The receipt lists both amounts. If reproduced, offset or combine them.
- [ ] Try all three live materials and all still variants in both languages. Compare actual folds, trim, masks and color under each mood. Look closely at the column edges, cropped Chapter 2 views and later room stages.
- [ ] Watch the entire chapter, make each story choice on a separate save, skip only the reveal and replay after travel. Confirm dialogue, family reaction, history and rewards. Verify older saves without a recognized swatch.
- [ ] Upgrade another wing first, change a paid style at the same stage and test insufficient funds. Verify no false restoration, repeat charge or change to another area.
- [ ] Check airplane mode, slow imports, offline return, WebGL context loss and app suspension. During stage 1, the extra stage 2 alcove has no dedicated image failure handler. Check what appears if only that asset is unavailable.
- [ ] Leave the gift pending across midnight, double-tap, skip coaching, dismiss restoration and revisit. Confirm one credit, normal later gifts and unchanged shop, achievement and reminder behavior.
- [ ] Capture the complete visit on hardware and compare it with the original. Decide whether to refine this visit or extend it to further content. No fixed frame-rate, memory or rollout date has been agreed.

### Rebuild and review

Use the project root. These commands describe the previous workflow and future reproduction. They do not publish a release.

```sh
npm ci
npm run build
npx cap copy ios
npm run check:ios-assets
open ios/App/App.xcodeproj
```

The project configuration uses `sa.qahwamajlis.merge`. The local preview was built separately with `sa.qahwamajlis.merge.nourapreview`. The temporary scene fixture used `sa.qahwamajlis.merge.nouracheck` and was removed. The local archive at `.local-preview/Noura-iOS-Simulator.zip` is ignored by Git and runs on the simulator. A physical device requires Apple signing.

```sh
xcodebuild -project ios/App/App.xcodeproj -scheme App -configuration Debug \
  -destination 'generic/platform=iOS Simulator' -derivedDataPath /tmp/NouraBuild \
  CODE_SIGNING_ALLOWED=NO PRODUCT_BUNDLE_IDENTIFIER=sa.qahwamajlis.merge.nourapreview build
xcrun simctl install booted /tmp/NouraBuild/Build/Products/Debug-iphonesimulator/App.app
xcrun simctl launch booted sa.qahwamajlis.merge.nourapreview
```

For art regeneration, the source command is `blender -b -P tools/blender/noura_dates.py`. Blender 5.3.0 produced the current pair. Regeneration replaces the two output images. For optional browser reproduction, serve the production build with `npm run preview` and run `npm run test:phone:noura` in a second terminal. The default URL is `http://localhost:4173/`. Set `NOURA_CAPTURES` for screenshots and `PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH` when using a local Chromium executable.

The [deployment workflow](.github/workflows/deploy-pages.yml) can publish a push to main. Keep local review, an eventual GitHub push, signed device distribution and public release separate.

## Open questions

The first visit’s scope is settled. The outstanding release decision is whether the physical iPhone experience meets the quality bar. If it does, choose the next guest or region after reviewing the evidence. No wider rollout is assumed.

## File inventory

13 modified files and 18 new files are recorded below. This Markdown export is separate from that count. The existing [codex-plan.md](codex-plan.md) remains unchanged.

| Project file | Change | Purpose |
|---|---|---|
| [docs/noura/README.md](docs/noura/README.md) | New | Review notes, capture provenance, limits and rebuild instructions. |
| [docs/noura/after.png](docs/noura/after.png) | New | Updated board at 390 × 844. |
| [docs/noura/before.png](docs/noura/before.png) | New | Original board at 390 × 844. |
| [docs/noura/fabric-0.png](docs/noura/fabric-0.png) | New | Crimson, Arabic and reduced motion. |
| [docs/noura/fabric-1.png](docs/noura/fabric-1.png) | New | Emerald, Arabic and manual rotation. |
| [docs/noura/fabric-2.png](docs/noura/fabric-2.png) | New | Midnight, English and the still fallback. |
| [docs/noura/ios-board.png](docs/noura/ios-board.png) | New | iPhone 17 simulator board fixture. |
| [docs/noura/ios-reveal.mp4](docs/noura/ios-reveal.mp4) | New | Short iOS simulator recording of the emerald rotation. |
| [docs/noura/ios-seating.png](docs/noura/ios-seating.png) | New | iPhone 17 simulator seating reveal fixture. |
| [docs/noura/served.png](docs/noura/served.png) | New | Guest response and the compact gift control. |
| [package-lock.json](package-lock.json) | Modified | Locks Three.js and its type dependencies. npm also removed 26 development-only flags from existing platform package entries. |
| [package.json](package.json) | Modified | Adds three and @types/three at ^0.187.0 and the test:phone:noura walkthrough. |
| [public/assets/art/items/noura_dates_1.webp](public/assets/art/items/noura_dates_1.webp) | New | Transparent golden dates with leaf backing. |
| [public/assets/art/items/noura_dates_2.webp](public/assets/art/items/noura_dates_2.webp) | New | Transparent stuffed dates with cream and almonds. |
| [src/App.tsx](src/App.tsx) | Modified | Owns order timing, reward destinations, gift availability, prompt priority, preview haptics and live or replayed story fabric. |
| [src/components/GameChrome.tsx](src/components/GameChrome.tsx) | Modified | Marks coin and star destinations for the two reward flights. |
| [src/components/ItemArtwork.tsx](src/components/ItemArtwork.tsx) | Modified | Uses one date image resolver for preloading and display. |
| [src/components/MajlisRenovationView.tsx](src/components/MajlisRenovationView.tsx) | Modified | Connects the original Diriyah room, wing, restored history, preview, reveal controls and family focus. |
| [src/components/MergeParticleOverlay.tsx](src/components/MergeParticleOverlay.tsx) | Modified | Marks ordinary bursts so only their points badges get the shorter fade. |
| [src/components/SaduArt.tsx](src/components/SaduArt.tsx) | New | Maps saved colors and draws the still seating and panorama layers. |
| [src/components/SaduPreview.tsx](src/components/SaduPreview.tsx) | New | Handles loading, pointer capture, keyboard buttons, camera assistance, reduced motion, fallback and disposal. |
| [src/components/seating.ts](src/components/seating.ts) | New | Creates the furniture geometry, weave, lights, materials and on-demand WebGL renderer. |
| [src/components/story/ScenePlayer.tsx](src/components/story/ScenePlayer.tsx) | Modified | Adds an optional material index and synchronized mask to Sadu shots only. |
| [src/noura.css](src/noura.css) | New | Styles the board, portraits, guest cards, controls, room masks, gift, flights, reveal, and motion preferences. |
| [src/utils/soundAndHaptics.ts](src/utils/soundAndHaptics.ts) | Modified | Adds a lower recorded completion volume for spoken responses. |
| [tools/blender/noura_dates.py](tools/blender/noura_dates.py) | New | Reproducible Blender source for both date assets. |
| [tools/e2e/gathering-first-session.cjs](tools/e2e/gathering-first-session.cjs) | Modified | Checks welcome before claiming, no blocking gift window, the saved claim and 20 energy. |
| [tools/e2e/noura.cjs](tools/e2e/noura.cjs) | New | Exercises all three choices, assisted rotation, fallback, presentation, payment, reactions and room moods. |
| [tools/e2e/reminders-ask.cjs](tools/e2e/reminders-ask.cjs) | Modified | Uses a real first order and waits for the welcome to finish before checking the simulated native prompt. |
| [tools/e2e/restoration-first-session.cjs](tools/e2e/restoration-first-session.cjs) | Modified | Leaves the gift pending through restoration and reload, then checks a double activation pays once. |
| [tools/e2e/restored-places.cjs](tools/e2e/restored-places.cjs) | Modified | Checks the saved emerald layer separately from the base painting and keeps the revisit reward check. |

### Dependencies and binary identity

The lockfile adds three 0.187.0, @types/three 0.187.0, @dimforge/rapier3d-compat 0.12.0, @tweenjs/tween.js 23.1.3, @types/stats.js 0.17.4, @types/webxr 0.5.24 and meshoptimizer 1.1.1. Only three is a new direct runtime dependency.

Use the SHA-256 values to check copies of the linked assets. The final row identifies the separate local simulator archive.

| Asset | Bytes | SHA-256 |
|---|---:|---|
| `after.png` | 280,599 | `7225df419760ce78a7f08d0cc4641a36d779f806bfbda27493c50cf37f6a78e8` |
| `before.png` | 209,872 | `d6e1ea3fabae15c32420a6404ca68bc2198b55a161428d494000ad198b442ac1` |
| `fabric-0.png` | 174,961 | `fb4e1d13031990e55046c147b47a1d9817df59f166121383bcd4332d4aba1fe6` |
| `fabric-1.png` | 171,469 | `321117bbc83584f23ab7158835ab828957f95f16777b617244aa28cce34205d6` |
| `fabric-2.png` | 201,841 | `1100d10f872b42a65c381b8398de327cd50a9e84ba8bad2c62080facea91b676` |
| `ios-board.png` | 2,478,678 | `d2736f2442551d09b243e3c9217a40d1335fa6ec404878cce915a9213f7988e5` |
| `ios-reveal.mp4` | 480,185 | `93b42948fe5b99ca6e7ebf052bd366b679810bc01a8c47adf14fd536fe9e3ee2` |
| `ios-seating.png` | 2,457,339 | `d7caa25717f0f5ee1d1d9900bf97658d114d167d989258c85d689dea5d57a07d` |
| `served.png` | 287,471 | `91b4267d3e92fff2b19c9b5ddfe1fd31d8328f1c8aaa1a9c1c392fc778f4b1b5` |
| `noura_dates_1.webp` | 12,634 | `57b920d47acc5e0f02eddcb3b752025174021523cd89e24eeb45f46fb818f979` |
| `noura_dates_2.webp` | 11,018 | `e66c8ac6602260ee1a626b21da32dc62dcbb45fbfc1c3d61b035b0afd0e05c22` |
| `Noura-iOS-Simulator.zip` | 49,733,176 | `5b3210093b92146a2ad8e03eb651083e18990482d7a92d12af71ffd3b2232f9c` |

## Exact text changes

Each section below captures one file at the snapshot date. Modified files show the exact removed and added lines against the original revision with one line of context. New files show their complete contents. The code is an archival reference. Use the linked working files for future edits.

<details>
<summary>docs/noura/README.md</summary>

````markdown
# Grandma Noura’s first visit

The first playable sequence covers merging Sukkari dates, serving Noura, collecting or deferring the first daily gift, choosing Sadu seating, viewing Chapter 2 and returning to the restored room. Open the board again using the bottom navigation.

## iOS preview

The preview app uses the separate simulator identifier `sa.qahwamajlis.merge.nourapreview`. The project keeps the production identifier. The preview archive is a simulator build. A device build still needs normal Apple signing.

[Board in the simulator](ios-board.png) · [Emerald seating](ios-seating.png) · [Short simulator recording](ios-reveal.mp4)

The iPhone 17 simulator captures used temporary scene setups to open each screen directly. The regular preview starts at the title. The seating model loads near the preview and draws on changes instead of running a permanent animation loop.

## Visual comparisons

[Original board](before.png) · [Updated board](after.png) · [Guest and gift](served.png)

[Crimson](fabric-0.png) · [Emerald](fabric-1.png) · [Midnight with 3D disabled](fabric-2.png)

These captures use Chromium at 390 × 844. The third fabric demonstrates the still illustration shown if 3D is unavailable. The story and wide room use masked painted layers. Only the inspection view and reveal need the live model.

## Checks and remaining work

- The Xcode simulator build succeeded. The Capacitor asset check matched 541 files.
- The browser walkthrough covered three material selections, three lighting moods, a drag interrupting the camera, reduced motion, an unavailable 3D context, the family reaction, a single restoration charge and delayed gift collection. The travel and restore flows also checked saves after reload.
- A single local Chromium comparison measured 543 ms before and 481 ms after from navigation through scripted prologue skip to the board. Both samples had zero frame gaps over 35 ms during the short merge capture. These timings include automation and do not establish physical iPhone performance.
- The separate 3D script is about 538 kB minified and 133 kB compressed. Vite flags it as a large chunk. Check sustained frame pacing, cold loading, memory after repeated previews, offline return, speaker balance and haptics on physical iPhones before release.

## Rebuild

Run `npm ci`, `npm run build`, `npx cap copy ios` and `npm run check:ios-assets`. Open `ios/App/App.xcodeproj` in Xcode. The new date renders can be regenerated from the repository root with `blender -b -P tools/blender/noura_dates.py`.
````

</details>

<details>
<summary>package-lock.json</summary>

````diff
diff --git a/package-lock.json b/package-lock.json
index b255a07..75a7d20 100644
--- a/package-lock.json
+++ b/package-lock.json
@@ -25,2 +25,3 @@
         "react-dom": "^19.0.1",
+        "three": "^0.187.0",
         "vite": "^8.3.0"
@@ -32,2 +33,3 @@
         "@types/react-dom": "^19.3.0",
+        "@types/three": "^0.187.0",
         "autoprefixer": "^10.4.21",
@@ -153,2 +155,9 @@
     },
+    "node_modules/@dimforge/rapier3d-compat": {
+      "version": "0.12.0",
+      "resolved": "https://registry.npmjs.org/@dimforge/rapier3d-compat/-/rapier3d-compat-0.12.0.tgz",
+      "integrity": "sha512-uekIGetywIgopfD97oDL5PfeezkFpNhwlzlaEYNOA0N6ghdsOvh/HYjSMek5Q2O1PYvRSDFcqFVJl4r4ZBwOow==",
+      "dev": true,
+      "license": "Apache-2.0"
+    },
     "node_modules/@esbuild/aix-ppc64": {
@@ -160,3 +169,2 @@
       ],
-      "dev": true,
       "license": "MIT",
@@ -177,3 +185,2 @@
       ],
-      "dev": true,
       "license": "MIT",
@@ -194,3 +201,2 @@
       ],
-      "dev": true,
       "license": "MIT",
@@ -211,3 +217,2 @@
       ],
-      "dev": true,
       "license": "MIT",
@@ -228,3 +233,2 @@
       ],
-      "dev": true,
       "license": "MIT",
@@ -245,3 +249,2 @@
       ],
-      "dev": true,
       "license": "MIT",
@@ -262,3 +265,2 @@
       ],
-      "dev": true,
       "license": "MIT",
@@ -279,3 +281,2 @@
       ],
-      "dev": true,
       "license": "MIT",
@@ -296,3 +297,2 @@
       ],
-      "dev": true,
       "license": "MIT",
@@ -313,3 +313,2 @@
       ],
-      "dev": true,
       "license": "MIT",
@@ -330,3 +329,2 @@
       ],
-      "dev": true,
       "license": "MIT",
@@ -347,3 +345,2 @@
       ],
-      "dev": true,
       "license": "MIT",
@@ -364,3 +361,2 @@
       ],
-      "dev": true,
       "license": "MIT",
@@ -381,3 +377,2 @@
       ],
-      "dev": true,
       "license": "MIT",
@@ -398,3 +393,2 @@
       ],
-      "dev": true,
       "license": "MIT",
@@ -415,3 +409,2 @@
       ],
-      "dev": true,
       "license": "MIT",
@@ -432,3 +425,2 @@
       ],
-      "dev": true,
       "license": "MIT",
@@ -449,3 +441,2 @@
       ],
-      "dev": true,
       "license": "MIT",
@@ -466,3 +457,2 @@
       ],
-      "dev": true,
       "license": "MIT",
@@ -483,3 +473,2 @@
       ],
-      "dev": true,
       "license": "MIT",
@@ -500,3 +489,2 @@
       ],
-      "dev": true,
       "license": "MIT",
@@ -517,3 +505,2 @@
       ],
-      "dev": true,
       "license": "MIT",
@@ -534,3 +521,2 @@
       ],
-      "dev": true,
       "license": "MIT",
@@ -551,3 +537,2 @@
       ],
-      "dev": true,
       "license": "MIT",
@@ -568,3 +553,2 @@
       ],
-      "dev": true,
       "license": "MIT",
@@ -585,3 +569,2 @@
       ],
-      "dev": true,
       "license": "MIT",
@@ -1623,2 +1606,9 @@
     },
+    "node_modules/@tweenjs/tween.js": {
+      "version": "23.1.3",
+      "resolved": "https://registry.npmjs.org/@tweenjs/tween.js/-/tween.js-23.1.3.tgz",
+      "integrity": "sha512-vJmvvwFxYuGnF2axRtPYocag6Clbb5YS7kLL+SO/TeVFzHqDIWrNKYtcsPMibjDx9O+bu+psAy9NKfWklassUA==",
+      "dev": true,
+      "license": "MIT"
+    },
     "node_modules/@types/fs-extra": {
@@ -1670,2 +1660,31 @@
     },
+    "node_modules/@types/stats.js": {
+      "version": "0.17.4",
+      "resolved": "https://registry.npmjs.org/@types/stats.js/-/stats.js-0.17.4.tgz",
+      "integrity": "sha512-jIBvWWShCvlBqBNIZt0KAshWpvSjhkwkEu4ZUcASoAvhmrgAUI2t1dXrjSL4xXVLB4FznPrIsX3nKXFl/Dt4vA==",
+      "dev": true,
+      "license": "MIT"
+    },
+    "node_modules/@types/three": {
+      "version": "0.187.0",
+      "resolved": "https://registry.npmjs.org/@types/three/-/three-0.187.0.tgz",
+      "integrity": "sha512-v+vKNarUtk4n2QRZ4+CN5ygMM0ARUjXjIQl0R/unMUfmStFeVqGbgqarbrpoGTXRZoulSH16ePrVJVxPJEbMUA==",
+      "dev": true,
+      "license": "MIT",
+      "dependencies": {
+        "@dimforge/rapier3d-compat": "~0.12.0",
+        "@tweenjs/tween.js": "~23.1.3",
+        "@types/stats.js": "*",
+        "@types/webxr": ">=0.5.17",
+        "fflate": "~0.8.3",
+        "meshoptimizer": "~1.1.1"
+      }
+    },
+    "node_modules/@types/webxr": {
+      "version": "0.5.24",
+      "resolved": "https://registry.npmjs.org/@types/webxr/-/webxr-0.5.24.tgz",
+      "integrity": "sha512-h8fgEd/DpoS9CBrjEQXR+dIDraopAEfu4wYVNY2tEPwk60stPWhvZMf4Foo5FakuQ7HFZoa8WceaWFervK2Ovg==",
+      "dev": true,
+      "license": "MIT"
+    },
     "node_modules/@typescript/typescript-aix-ppc64": {
@@ -2951,2 +2970,9 @@
     },
+    "node_modules/meshoptimizer": {
+      "version": "1.1.1",
+      "resolved": "https://registry.npmjs.org/meshoptimizer/-/meshoptimizer-1.1.1.tgz",
+      "integrity": "sha512-oRFNWJRDA/WTrVj7NWvqa5HqE1t9MYDj2VaWirQCzCCrAd2GHrqR/sQezCxiWATPNlKTcRaPRHPJwIRoPBAp5g==",
+      "dev": true,
+      "license": "MIT"
+    },
     "node_modules/minimatch": {
@@ -3604,2 +3630,8 @@
     },
+    "node_modules/three": {
+      "version": "0.187.0",
+      "resolved": "https://registry.npmjs.org/three/-/three-0.187.0.tgz",
+      "integrity": "sha512-Qiu7R+Cmh8CstZsY1uJOSWnVlfo7ZtNLV7mF8Jltk3LB3AtDu9cRZlcnRKkAk8Y4z6KKw35z7Y7Urd7jWY8etA==",
+      "license": "MIT"
+    },
     "node_modules/through2": {
````

</details>

<details>
<summary>package.json</summary>

````diff
diff --git a/package.json b/package.json
index f139f5b..0b4880e 100644
--- a/package.json
+++ b/package.json
@@ -23,2 +23,3 @@
     "test:phone:pour": "node tools/e2e/pour-interruption.cjs",
+    "test:phone:noura": "node tools/e2e/noura.cjs",
     "test:phone:gathering": "node tools/e2e/gathering-first-session.cjs",
@@ -57,2 +58,3 @@
     "react-dom": "^19.0.1",
+    "three": "^0.187.0",
     "vite": "^8.3.0"
@@ -64,2 +66,3 @@
     "@types/react-dom": "^19.3.0",
+    "@types/three": "^0.187.0",
     "autoprefixer": "^10.4.21",
````

</details>

<details>
<summary>src/App.tsx</summary>

````diff
diff --git a/src/App.tsx b/src/App.tsx
index 5b86f36..f12ca7b 100644
--- a/src/App.tsx
+++ b/src/App.tsx
@@ -79,2 +79,4 @@ import { bannerKey } from './game/majlisStages';
 import { BottomNav, GameHud, NavTab } from './components/GameChrome';
+import { storedFabric } from './components/SaduArt';
+import './noura.css';
 import { DailyLoginModal } from './components/DailyLoginModal';
@@ -181,2 +183,3 @@ import {
   areaInfo,
+  restoredPlaceDetails,
   buyEnergyWithCoins,
@@ -277,3 +280,3 @@ export default function App() {
   /** Coin and star chips that rise from a card when its order is served. Purely visual, gone after about a second. */
-  const [rewardFloats, setRewardFloats] = useState<{ id: number; x: number; y: number; coins: number; stars: number }[]>([]);
+  const [rewardFloats, setRewardFloats] = useState<{ id: number; x: number; y: number; coins: number; stars: number; destination: string }[]>([]);
   const [welcomeReceipt, setWelcomeReceipt] = useState<{ guestId: string; message: string } | null>(null);
@@ -429,6 +432,6 @@ export default function App() {
   useEffect(() => {
-    if (!levelUpToast || shellState !== 'playing' || activeScene || gameState.activeStoryId || rememberedGuest || dailyLoginDay !== null) return;
+    if (!levelUpToast || welcomeReceipt || shellState !== 'playing' || activeScene || gameState.activeStoryId || rememberedGuest || dailyLoginDay !== null) return;
     const timer = window.setTimeout(() => setLevelUpToast(null), 3200);
     return () => window.clearTimeout(timer);
-  }, [levelUpToast, shellState, activeScene, gameState.activeStoryId, rememberedGuest, dailyLoginDay]);
+  }, [levelUpToast, welcomeReceipt, shellState, activeScene, gameState.activeStoryId, rememberedGuest, dailyLoginDay]);
 
@@ -467,2 +470,7 @@ export default function App() {
   // Fetch the Majlis banner for the current area, progress and mood while the board is idle, so opening that tab is instant.
+  const firstGift = !gameState.lastLoginDay && dailyLoginAfterTutorial(gameState, localDay) === 1;
+  const sadu = gameState.renovationZones.find(z => z.id === 'zone_sadu');
+  const storyFabric = gameState.areaIndex === 0
+    ? sadu?.unlockedLevel ? sadu.selectedStyle : undefined
+    : storedFabric(restoredPlaceDetails(gameState.storyFlags, 0)?.[1]?.swatch);
   const majlisBanner = bannerKey(areaInfo(gameState.areaIndex).id, gameState.renovationZones, gameState.ambiance);
@@ -491,3 +499,3 @@ export default function App() {
         transferOpen || eventOpen || energyOpen || questsOpen || workshopOpen || pourOpen || dragGhost) return;
-    setDailyLoginDay(dailyLoginAfterTutorial(gameState, localDay));
+    setDailyLoginDay(firstGift ? null : dailyLoginAfterTutorial(gameState, localDay));
   }, [shellState, saveBlocked, pageVisible, activeScene, gameState.activeStoryId, gameState.seenScenes, gameState.tutorialDismissed, gameState.totalMerges, gameState.ordersCompleted, gameState.lastLoginDay, gameState.loginStreak, localDay, replayChapterId, endingOpen, storyLogOpen, achievementsOpen, howToPlayOpen, rememberedGuest, tastingOpen, taifWelcomeOpen, guideOrderId, shopModalOpen, chainModalOpen, leaderboardOpen, transferOpen, eventOpen, energyOpen, questsOpen, workshopOpen, pourOpen, dragGhost]);
@@ -820,6 +828,7 @@ export default function App() {
     if (fresh.length === 0) return;
-    soundFX.playOrderReady();
+    // Leave the impact of the merge distinct from the order cue.
+    const cue = window.setTimeout(() => soundFX.playOrderReady(), 135);
     setJustReady(fresh);
     const timer = window.setTimeout(() => setJustReady([]), 900);
-    return () => window.clearTimeout(timer);
+    return () => { window.clearTimeout(cue); window.clearTimeout(timer); };
   }, [gameState.board, gameState.activeOrders, shellState]);
@@ -1118,3 +1127,3 @@ export default function App() {
     if (res.fulfilled) {
-      soundFX.playOrderComplete();
+      soundFX.playOrderComplete(Boolean(servedOrder && isVoiceCharacter(servedOrder.customerId)));
       if (!res.rememberedGuest && servedOrder && isVoiceCharacter(servedOrder.customerId)) {
@@ -1129,3 +1138,10 @@ export default function App() {
         const id = Date.now() + Math.random();
-        setRewardFloats((list) => [...list, { id, x: cardRect.left + cardRect.width / 2, y: cardRect.top + cardRect.height / 2, coins, stars }]);
+        const x=cardRect.left+cardRect.width/2, y=cardRect.top+cardRect.height/2;
+        const flights = (['coins','stars'] as const).flatMap(kind => {
+          const target=document.querySelector('[data-reward="'+kind+'"]')?.getBoundingClientRect();
+          if (!(kind==='coins'?coins:stars)) return [];
+          const dx=target?target.left+target.width/2-x:0, dy=target?target.top+target.height/2-y:-60;
+          return [{id,x,y,coins:kind==='coins'?coins:0,stars:kind==='stars'?stars:0,destination:'translate('+dx+'px,'+dy+'px)'}];
+        });
+        setRewardFloats(list=>[...list,...flights]);
         window.setTimeout(() => setRewardFloats((list) => list.filter((f) => f.id !== id)), 1200);
@@ -1179,3 +1195,4 @@ export default function App() {
     if (res.upgraded) {
-      soundFX.playOrderComplete();
+      if (styleIndex !== undefined && zoneId === 'zone_sadu') soundFX.triggerHaptic('light');
+      else soundFX.playOrderComplete();
       setGameState(res.state);
@@ -1338,6 +1355,6 @@ export default function App() {
   useEffect(() => {
-    if (!discoveryCard) return;
+    if (!discoveryCard || welcomeReceipt) return;
     const timer = window.setTimeout(() => setDiscoveryCard(null), 7000);
     return () => window.clearTimeout(timer);
-  }, [discoveryCard]);
+  }, [discoveryCard, welcomeReceipt]);
   const levelFloor = xpToReachLevel(gameState.level);
@@ -1634,3 +1651,3 @@ export default function App() {
             {(saveFailed || showRecovered) && <div role="status" data-testid="save-notice" className="pointer-events-auto max-w-[440px] w-full rounded-2xl bg-[#7F1D1D] border-2 border-[#FCA5A5] px-3 py-2 text-xs font-bold text-white shadow-lg flex flex-wrap gap-2 items-center"><span className="flex-1 min-w-[160px]">{saveFailed ? (isAr ? 'تعذّر حفظ التقدم. أعد المحاولة أو انسخ رمز النقل قبل مغادرة اللعبة.' : 'Progress could not be saved. Retry or copy your transfer code before leaving.') : (isAr ? 'استعدنا النسخة الاحتياطية. قد تكون آخر خطوة غير محفوظة.' : 'A backup was restored. Your most recent action may be missing.')}</span>{saveFailed ? <><button type="button" data-testid="retry-save" onClick={() => setSaveFailed(!saveGameState(gameState))} className="min-h-11 underline shrink-0">{isAr ? 'إعادة الحفظ' : 'Retry save'}</button><button type="button" onClick={() => setTransferOpen(true)} className="min-h-11 underline shrink-0">{isAr ? 'نقل التقدم' : 'Transfer'}</button></> : <button type="button" onClick={() => setShowRecovered(false)} className="min-h-11 underline shrink-0">{isAr ? 'حسناً' : 'OK'}</button>}</div>}
-            {levelUpToast && (
+            {levelUpToast && !welcomeReceipt && (
               <div role="status" data-testid="level-up-toast" className="level-up-toast px-4 py-2 rounded-2xl bg-[#10B981] text-white text-sm font-extrabold shadow-lg">
@@ -1660,3 +1677,3 @@ export default function App() {
           {rewardFloats.map((f) => (
-            <div key={f.id} dir="ltr" className="reward-float absolute flex flex-col items-center gap-0.5 text-sm font-black tabular-nums" style={{ left: f.x, top: f.y }}>
+            <div key={f.id+(f.coins?"coins":"stars")} dir="ltr" className="reward-float absolute flex flex-col items-center gap-0.5 text-sm font-black tabular-nums" style={{ left: f.x, top: f.y, '--destination':f.destination } as React.CSSProperties}>
               {f.coins > 0 && <span className="rounded-full bg-[#78350F] px-2 py-0.5 text-[#FDE68A] shadow">+{f.coins} 🪙</span>}
@@ -1670,3 +1687,3 @@ export default function App() {
           {/* Longer messages sit above the bottom bar so they never cover the guest orders */}
-          {rateAsk && !welcomeBack && dailyLoginDay === null && !activeScene && !guideOrderId && (
+          {workspace === 'merge' && rateAsk && !welcomeReceipt && !welcomeBack && dailyLoginDay === null && !activeScene && !guideOrderId && (
             <div role="dialog" aria-label={isAr ? 'تقييم اللعبة' : 'Rate the game'} data-testid="rate-ask" className="pointer-events-auto max-w-[440px] w-full rounded-2xl bg-[#241812] border-2 border-[#D99B26] shadow-xl px-3 py-2 text-[#FFF8E8]">
@@ -1680,3 +1697,3 @@ export default function App() {
           )}
-          {canRemind && reminderPref === null && gameState.ordersCompleted >= 1 && !welcomeBack && dailyLoginDay === null && !activeScene && !guideOrderId && (
+          {workspace === 'merge' && canRemind && !welcomeReceipt && reminderPref === null && gameState.ordersCompleted >= 1 && !welcomeBack && dailyLoginDay === null && !activeScene && !guideOrderId && (
             <div role="dialog" aria-label={isAr ? 'تذكيرات' : 'Reminders'} data-testid="reminder-ask" className="pointer-events-auto max-w-[440px] w-full rounded-2xl bg-[#241812] border-2 border-[#D99B26] shadow-xl px-3 py-2 text-[#FFF8E8]">
@@ -1690,3 +1707,3 @@ export default function App() {
           )}
-          {discoveryCard && newDiscoveries.includes(discoveryCard) && ITEM_CATALOG[discoveryCard] && (() => {
+          {workspace === 'merge' && !welcomeReceipt && discoveryCard && newDiscoveries.includes(discoveryCard) && ITEM_CATALOG[discoveryCard] && (() => {
             const def = ITEM_CATALOG[discoveryCard];
@@ -1719,5 +1736,8 @@ export default function App() {
           )}
-        {welcomeReceipt && !activeScene && !gameState.activeStoryId && !rememberedGuest && dailyLoginDay === null && !guideOrderId && (
+        {workspace === 'merge' && welcomeReceipt && !activeScene && !gameState.activeStoryId && !rememberedGuest && dailyLoginDay === null && !guideOrderId && (
           <div role="status" data-testid="guest-welcome-feedback" className="max-w-[440px] flex items-center gap-2 rounded-2xl bg-[#3E2723]/95 border border-[#FBBF24] px-3 py-2 text-xs leading-snug font-bold text-[#FEF3C7] shadow">
-            <CustomerPortrait avatarKey={welcomeReceipt.guestId} size="sm" /><span>{welcomeReceipt.message}</span>
+            {welcomeReceipt.guestId === 'noura' ?
+              <img className="noura-smile" alt="" src={assetUrl('assets/art/story/noura_happy.webp')}/> :
+              <CustomerPortrait avatarKey={welcomeReceipt.guestId} size="sm" />}
+            <span>{welcomeReceipt.message}</span>
           </div>
@@ -1840,2 +1860,8 @@ export default function App() {
             </div>}
+            <div className="visit-actions">
+            {!tutorialStep && showFirstRestoration && !hideFirstRestorationPrompt && <div className="w-full flex items-center rounded-xl border border-[#D99B26] bg-[#FFF3D4] text-[#78350F]"><button type="button" data-testid="first-restoration-prompt" onClick={() => setWorkspace('majlis')} className="flex-1 min-h-11 px-3 py-1.5 text-start text-xs font-bold">⭐ {isAr ? 'نجوم الضيافة تكفي لترميم جناح في المجلس · افتح المجلس' : 'Your hospitality stars can restore a Majlis wing · Open the Majlis'}</button><button type="button" onClick={() => setHideFirstRestorationPrompt(true)} aria-label={isAr ? 'إخفاء تلميح الترميم' : 'Hide restoration hint'} className="min-h-11 min-w-11 font-bold">✕</button></div>}
+            {firstGift && !saveBlocked && <button type="button" data-testid="daily-login-claim" className="noura-gift" aria-label={isAr ? "هدية اليوم، استلم ٢٠ طاقة" : "Daily gift, collect 20 energy"} onClick={handleClaimDailyLogin}>
+              <span aria-hidden="true">🎁</span>{isAr ? 'هدية اليوم · استلم ٢٠ طاقة' : 'Daily gift · Collect 20 energy'}
+            </button>}
+            </div>
             {!tutorialStep && <div className={`w-full flex items-center gap-1 rounded-xl border ${tastingReady ? 'border-[#059669] bg-[#D1FAE5] text-[#064E3B]' : 'border-[#C68B59] bg-[#3E2723] text-[#FEF3C7]'}`}><button type="button" onClick={() => tastingFocus?.kind === 'taif' ? setTaifWelcomeOpen(true) : setTastingOpen(true)} data-testid="open-tasting" data-ready={tastingReady} className="flex-1 min-w-0 min-h-11 px-3 py-1.5 text-start text-xs font-bold">
@@ -1843,3 +1869,3 @@ export default function App() {
             </button>{tastingFocus && <button type="button" onClick={() => setTastingFocus(null)} aria-label={isAr ? 'إلغاء التركيز على الصينية' : 'Stop focusing on this tray'} className="min-h-11 min-w-11 px-3 py-1.5 text-xs font-bold">✕</button>}</div>}
-            {!tutorialStep && showFirstRestoration && !hideFirstRestorationPrompt && <div className="w-full flex items-center rounded-xl border border-[#D99B26] bg-[#FFF3D4] text-[#78350F]"><button type="button" data-testid="first-restoration-prompt" onClick={() => setWorkspace('majlis')} className="flex-1 min-h-11 px-3 py-1.5 text-start text-xs font-bold">⭐ {isAr ? 'نجوم الضيافة تكفي لترميم جناح في المجلس · افتح المجلس' : 'Your hospitality stars can restore a Majlis wing · Open the Majlis'}</button><button type="button" onClick={() => setHideFirstRestorationPrompt(true)} aria-label={isAr ? 'إخفاء تلميح الترميم' : 'Hide restoration hint'} className="min-h-11 min-w-11 font-bold">✕</button></div>}
+
             {!tutorialStep && pendingRestoredWing && <button type="button" data-testid="pending-restoration-prompt" onClick={() => setWorkspace('majlis')} className="w-full min-h-11 rounded-xl border border-[#D99B26] bg-[#FFF3D4] px-3 py-1.5 text-start text-xs font-bold text-[#78350F]">✨ {isAr ? `ترميم «${pendingRestoredWing.nameAr}» ينتظرك في المجلس` : `Your restored ${pendingRestoredWing.nameEn} is ready to see in the Majlis`}</button>}
@@ -2350,3 +2376,3 @@ export default function App() {
             sceneId={replaySceneData.id}
-            scene={replaySceneData}
+            scene={replaySceneData} fabric={storyFabric}
             lang={lang}
@@ -2365,3 +2391,3 @@ export default function App() {
             sceneId={chapterSceneData.id}
-            scene={chapterSceneData}
+            scene={chapterSceneData} fabric={storyFabric}
             lang={lang}
````

</details>

<details>
<summary>src/components/GameChrome.tsx</summary>

````diff
diff --git a/src/components/GameChrome.tsx b/src/components/GameChrome.tsx
index 1e07ff9..106136d 100644
--- a/src/components/GameChrome.tsx
+++ b/src/components/GameChrome.tsx
@@ -128,3 +128,3 @@ export const GameHud: React.FC<{
 
-        <button type="button" onClick={p.onCoins} className="hud-pill rounded-full flex-1 min-w-0 h-10 pl-1 pr-2 flex items-center gap-1">
+        <button type="button" data-reward="coins" onClick={p.onCoins} className="hud-pill rounded-full flex-1 min-w-0 h-10 pl-1 pr-2 flex items-center gap-1">
           <span className="w-6 h-6 min-[360px]:w-7 min-[360px]:h-7 rounded-full bg-gradient-to-b from-[#FBBF24] to-[#D97706] border border-[#92400E] flex items-center justify-center shrink-0">
@@ -223,3 +223,3 @@ export const BottomNav: React.FC<{
       badge: (
-        <span className={`absolute -top-1 -end-2 min-w-[22px] h-[18px] px-1 rounded-full text-[10px] font-black flex items-center justify-center gap-0.5 border border-white ${canRenovate ? 'bg-[#10B981] text-white animate-pulse' : 'bg-[#FB923C] text-white'}`}>
+        <span data-reward="stars" className={`absolute -top-1 -end-2 min-w-[22px] h-[18px] px-1 rounded-full text-[10px] font-black flex items-center justify-center gap-0.5 border border-white ${canRenovate ? 'bg-[#10B981] text-white animate-pulse' : 'bg-[#FB923C] text-white'}`}>
           <Star className="w-2.5 h-2.5 fill-white" />
````

</details>

<details>
<summary>src/components/ItemArtwork.tsx</summary>

````diff
diff --git a/src/components/ItemArtwork.tsx b/src/components/ItemArtwork.tsx
index 3584104..8772a80 100644
--- a/src/components/ItemArtwork.tsx
+++ b/src/components/ItemArtwork.tsx
@@ -4,2 +4,4 @@ import { assetUrl } from '../utils/assetUrl';
 
+const iconPath = (id: string) => assetUrl('assets/art/items/' + (id === 'sweets_1' || id === 'sweets_2' ? id.replace('sweets_', 'noura_dates_') : id) + '.webp');
+
 /**
@@ -14,3 +16,3 @@ export function preloadItemArt(): void {
       img.decoding = 'async';
-      img.src = assetUrl(`assets/art/items/${id}.webp`);
+      img.src = iconPath(id);
     });
@@ -29,3 +31,3 @@ export const ItemArtwork: React.FC<ItemArtworkProps> = ({ itemId, size = 'md' })
   const def = ITEM_CATALOG[itemId];
-  // Blender-rendered icon in public/assets/art/items/<itemId>.webp; falls back to the built-in SVG if missing
+  // Painted or pre-rendered item; falls back to the built-in SVG if missing
   const [failedId, setFailedId] = useState<string | null>(null);
@@ -41,3 +43,3 @@ export const ItemArtwork: React.FC<ItemArtworkProps> = ({ itemId, size = 'md' })
         <img
-          src={assetUrl(`assets/art/items/${itemId}.webp`)}
+          src={iconPath(itemId)}
           alt=""
````

</details>

<details>
<summary>src/components/MajlisRenovationView.tsx</summary>

````diff
diff --git a/src/components/MajlisRenovationView.tsx b/src/components/MajlisRenovationView.tsx
index aacc40b..1509aec 100644
--- a/src/components/MajlisRenovationView.tsx
+++ b/src/components/MajlisRenovationView.tsx
@@ -1 +1,3 @@
+import { SaduPreview } from './SaduPreview';
+import { SaduRoom, SeatingStill, storedFabric } from './SaduArt';
 import React from 'react';
@@ -78,3 +80,3 @@ const EpisodeTeaser: React.FC<{ chapter: StoryChapter; isAr: boolean; locked: bo
  */
-const MajlisStageBanner: React.FC<{ areaId: string; stage: number; stages: number; isAr: boolean; hold: boolean; ambiance: MajlisAmbiance }> = ({ areaId, stage, stages, isAr, hold, ambiance }) => {
+const MajlisStageBanner: React.FC<{ areaId: string; fabric?: number; stage: number; stages: number; isAr: boolean; hold: boolean; ambiance: MajlisAmbiance }> = ({ areaId, fabric, stage, stages, isAr, hold, ambiance }) => {
   const mood = moodSuffix(ambiance);
@@ -124,2 +126,3 @@ const MajlisStageBanner: React.FC<{ areaId: string; stage: number; stages: numbe
       />
+      <SaduRoom fabric={fabric} mood={failed === shown.current ? '' : mood} stage={shownStage} />
       <div data-testid="majlis-ambiance" data-ambiance={ambiance} aria-hidden="true" className={`majlis-ambiance majlis-ambiance-${ambiance} absolute inset-0 pointer-events-none`}>
@@ -227,2 +230,12 @@ export const MajlisRenovationView: React.FC<MajlisRenovationViewProps> = ({
 
+  const revealSadu=areaIndex===0 && restoredWing==='zone_sadu' && !storyOpen;
+  const showReaction=()=>{
+    if(!restoredWing)return;
+    setSelectedDetail(restoredWing);
+    onDismissRestorationReveal();
+    requestAnimationFrame(()=>{
+      detailsRef.current?.scrollIntoView({block:'center',behavior:'instant'});
+      detailsRef.current?.focus({preventScroll:true});
+    });
+  };
   const area = areaInfo(areaIndex);
@@ -338,3 +351,3 @@ export const MajlisRenovationView: React.FC<MajlisRenovationViewProps> = ({
         <div className="mt-2 flex gap-2 overflow-x-auto pb-1">{savedPlaces.map(index => <button key={index} type="button" onClick={() => { setSavedPlace(current => current === index ? null : index); setSavedWing(null); }} aria-expanded={savedPlace === index} className="min-h-11 shrink-0 rounded-xl border border-[#D99B26]/60 bg-[#4A3020] px-3 text-xs font-bold">{isAr ? areaInfo(index).nameAr : areaInfo(index).nameEn} · {index + 1}</button>)}</div>
-        {savedDetails && savedPlace !== null && <div data-testid="restored-place-details" className="mt-2 rounded-xl bg-[#241812] p-3">{PAINTED_STAGES[areaInfo(savedPlace).id] && <img alt="" loading="lazy" className="mb-2 h-28 w-full rounded-lg object-cover" src={assetUrl(`assets/art/majlis/${areaInfo(savedPlace).id}_${PAINTED_STAGES[areaInfo(savedPlace).id]}.webp`)} />}<p className="font-bold">{isAr ? areaInfo(savedPlace).nameAr : areaInfo(savedPlace).nameEn}</p><p className="mt-1 text-xs text-[#EBD8BA]">{isAr ? 'اضغط على جناح لقراءة رأي العائلة.' : 'Tap a wing to read what the family thinks.'}</p><ul className="mt-2 space-y-2">{savedDetails.map((detail, i) => <li key={i}><button type="button" disabled={!restoredDetailReaction(detail, i)} onClick={() => setSavedWing(current => current === i ? null : i)} aria-expanded={savedWing === i} className="min-h-11 w-full flex items-center gap-2 rounded-lg border border-[#8B5E3C] px-2 text-start text-xs"><span aria-hidden="true" className="h-5 w-5 shrink-0 rounded-full border border-white/40" style={{ backgroundColor: detail.swatch }} /><span>{isAr ? detail.nameAr : detail.nameEn} · {isAr ? detail.styleAr : detail.styleEn}</span></button>{savedWing === i && restoredDetailReaction(detail, i) && <p data-testid="restored-place-reaction" className="mt-1 rounded-lg bg-[#39271B] p-2 text-xs leading-relaxed text-[#FDECCB]">{isAr ? restoredDetailReaction(detail, i)!.ar : restoredDetailReaction(detail, i)!.en}</p>}</li>)}</ul></div>}
+        {savedDetails && savedPlace !== null && <div data-testid="restored-place-details" className="mt-2 rounded-xl bg-[#241812] p-3">{PAINTED_STAGES[areaInfo(savedPlace).id] && <div className="relative mb-2 aspect-video overflow-hidden rounded-lg"><img alt="" loading="lazy" className="h-full w-full rounded-lg object-cover" src={assetUrl(`assets/art/majlis/${areaInfo(savedPlace).id}_${PAINTED_STAGES[areaInfo(savedPlace).id]}.webp`)} />{savedPlace===0 && <SaduRoom fabric={storedFabric(savedDetails[1]?.swatch)}/>}</div>}<p className="font-bold">{isAr ? areaInfo(savedPlace).nameAr : areaInfo(savedPlace).nameEn}</p><p className="mt-1 text-xs text-[#EBD8BA]">{isAr ? 'اضغط على جناح لقراءة رأي العائلة.' : 'Tap a wing to read what the family thinks.'}</p><ul className="mt-2 space-y-2">{savedDetails.map((detail, i) => <li key={i}><button type="button" disabled={!restoredDetailReaction(detail, i)} onClick={() => setSavedWing(current => current === i ? null : i)} aria-expanded={savedWing === i} className="min-h-11 w-full flex items-center gap-2 rounded-lg border border-[#8B5E3C] px-2 text-start text-xs"><span aria-hidden="true" className="h-5 w-5 shrink-0 rounded-full border border-white/40" style={{ backgroundColor: detail.swatch }} /><span>{isAr ? detail.nameAr : detail.nameEn} · {isAr ? detail.styleAr : detail.styleEn}</span></button>{savedWing === i && restoredDetailReaction(detail, i) && <p data-testid="restored-place-reaction" className="mt-1 rounded-lg bg-[#39271B] p-2 text-xs leading-relaxed text-[#FDECCB]">{isAr ? restoredDetailReaction(detail, i)!.ar : restoredDetailReaction(detail, i)!.en}</p>}</li>)}</ul></div>}
       </section>}
@@ -362,3 +375,3 @@ export const MajlisRenovationView: React.FC<MajlisRenovationViewProps> = ({
         {paintedStages ? (
-          <><MajlisStageBanner key={areaIndex} areaId={area.id} stage={stage} stages={paintedStages} isAr={isAr} hold={storyOpen} ambiance={ambiance} /><div ref={detailsRef} tabIndex={-1}><MajlisDetails key={areaIndex} zones={zones} isAr={isAr} selectedId={selectedDetail} onSelect={setSelectedDetail} /></div></>
+          <><MajlisStageBanner fabric={areaIndex===0 && saduZone.unlockedLevel>0 ? saduZone.selectedStyle : undefined} key={areaIndex} areaId={area.id} stage={stage} stages={paintedStages} isAr={isAr} hold={storyOpen} ambiance={ambiance} /><div ref={detailsRef} tabIndex={-1}><MajlisDetails key={areaIndex} zones={zones} isAr={isAr} selectedId={selectedDetail} onSelect={setSelectedDetail} /></div></>
         ) : (
@@ -572,3 +585,14 @@ export const MajlisRenovationView: React.FC<MajlisRenovationViewProps> = ({
       {/* 4 Architectural Renovation Cards */}
-      {restoredWing && zones.some(zone => zone.id === restoredWing && zone.unlockedLevel > 0) && !storyOpen && paintedStages > 0 && <div data-testid="restoration-reveal" role="status" className="fixed bottom-[calc(5rem+env(safe-area-inset-bottom))] inset-x-3 z-30 mx-auto flex max-w-md items-center gap-2 rounded-2xl border-2 border-[#D99B26] bg-[#302116] p-2 text-[#FFF4DA] shadow-xl"><button type="button" onClick={() => { setSelectedDetail(restoredWing); onDismissRestorationReveal(); detailsRef.current?.scrollIntoView({ block: 'center' }); detailsRef.current?.focus({ preventScroll: true }); }} className="min-h-11 flex-1 rounded-xl bg-[#D99B26] px-3 py-2 text-start text-xs font-black text-[#241812]">{isAr ? 'شاهد لمستك في المجلس' : 'See your restored detail in the Majlis'}</button><button type="button" onClick={onDismissRestorationReveal} aria-label={isAr ? 'إغلاق' : 'Close'} className="min-h-11 min-w-11 rounded-lg bg-white/10 font-bold">✕</button></div>}
+      {restoredWing && zones.some(zone => zone.id === restoredWing && zone.unlockedLevel > 0) && !storyOpen && paintedStages > 0 && (
+        <div data-testid="restoration-reveal" role="status" className="noura-reveal">
+          {revealSadu && <>
+            <SaduPreview styleId={saduZone.selectedStyle} ar={isAr} reveal/>
+            <strong>{isAr ? saduZone.styles[saduZone.selectedStyle].nameAr : saduZone.styles[saduZone.selectedStyle].nameEn}</strong>
+          </>}
+          <div className="flex gap-2">
+            <button type="button" onClick={showReaction} className="min-h-11 flex-1 rounded-xl bg-[#D99B26] px-3 py-2 text-xs font-black text-[#241812]">{isAr ? 'شاهد لمستك في المجلس' : 'See your restored detail in the Majlis'}</button>
+            <button type="button" onClick={revealSadu ? showReaction : onDismissRestorationReveal} className="min-h-11 min-w-11 rounded-lg bg-white/10 px-2 text-xs font-bold">{revealSadu ? isAr ? 'تخطّ' : 'Skip' : isAr ? 'إغلاق' : 'Close'}</button>
+          </div>
+        </div>
+      )}
       <div className="grid grid-cols-1 md:grid-cols-2 gap-3.5">
@@ -589,3 +613,7 @@ export const MajlisRenovationView: React.FC<MajlisRenovationViewProps> = ({
               <div>
-                {paintedStages > 0 && (
+                {areaIndex===0 && zone.id==='zone_sadu' ? (
+                  <div data-testid="wing-pic-1" className="mb-3">
+                    {revealSadu || storyOpen ? <SeatingStill styleId={zone.selectedStyle}/> : <SaduPreview styleId={zone.selectedStyle} ar={isAr}/>}
+                  </div>
+                ) : paintedStages > 0 && (
                   <img
````

</details>

<details>
<summary>src/components/MergeParticleOverlay.tsx</summary>

````diff
diff --git a/src/components/MergeParticleOverlay.tsx b/src/components/MergeParticleOverlay.tsx
index 6d453ef..c953c3f 100644
--- a/src/components/MergeParticleOverlay.tsx
+++ b/src/components/MergeParticleOverlay.tsx
@@ -263,3 +263,3 @@ export const MergeParticleOverlay: React.FC<MergeParticleOverlayProps> = ({
                 }}
-                className="merge-callout-badge z-50"
+                className="merge-callout-badge z-50" data-small={!burst.isHighLevel || undefined}
               >
````

</details>

<details>
<summary>src/components/SaduArt.tsx</summary>

````tsx
import { assetUrl } from '../utils/assetUrl';

export function storedFabric(swatch?: string) {
  const id = ['#9e2a2b', '#2a9d8f', '#1d3557'].indexOf(swatch?.toLowerCase() ?? '');
  return id < 0 ? undefined : id;
}

// The central veranda is visible between three columns in all Diriyah paintings.
// Keep the original pillars and foreground in front of the restored alcoves.
export function SaduRoom({
  fabric,
  mood = '',
  stage = 3,
}: {
  fabric?: number;
  mood?: string;
  stage?: number;
}) {
  if (fabric === undefined) return null;
  const src = assetUrl('assets/art/majlis/diriyah_' + Math.max(2, stage) + mood + '.webp');
  return (
    <div className="sadu-room" data-testid="sadu-room" data-material={fabric} aria-hidden="true">
      {stage === 1 && <img src={src} alt="" />}
      <img src={src} alt="" className={'alcove-textiles sadu-fabric-' + fabric} />
    </div>
  );
}

export function SeatingStill({ styleId }: { styleId: number }) {
  const src = assetUrl('assets/art/majlis/wings/diriyah_1_done.webp');
  return (
    <div className="seating-still" data-material={styleId}>
      <img alt="" src={src} />
      <img alt="" src={src} className={'seating-textiles sadu-fabric-' + styleId} />
    </div>
  );
}
````

</details>

<details>
<summary>src/components/SaduPreview.tsx</summary>

````tsx
import { useEffect, useRef, useState } from 'react';
import { SeatingStill } from './SaduArt';

export function SaduPreview({
  styleId,
  ar,
  reveal = false,
}: {
  styleId: number;
  ar: boolean;
  reveal?: boolean;
}) {
  const ref = useRef<HTMLCanvasElement>(null);
  const [ready, setReady] = useState(false);
  // Avoid creating a WebGL context when browsing the top of the Majlis.
  const [visible, setVisible] = useState(reveal);
  useEffect(() => {
    if (visible) return;
    const observer = new IntersectionObserver(
      ([entry]) => {
        if (entry.isIntersecting) setVisible(true);
      },
      { rootMargin: '180px' },
    );
    observer.observe(ref.current!);
    return () => observer.disconnect();
  }, [visible]);
  const rotate = useRef<(delta: number) => void>(() => {});
  const frame = useRef<(style: number) => void>(() => {});
  const active = useRef(styleId);
  useEffect(() => {
    active.current = styleId;
    frame.current(styleId);
  }, [styleId]);
  useEffect(() => {
    if (!visible) return;
    const canvas = ref.current!;
    let dead = false,
      raf = 0,
      seat: ReturnType<typeof import('./seating').makeSeat> | undefined;
    let angle = 0;
    const draw = () => seat?.draw(active.current, angle);
    const observer = new ResizeObserver(draw);
    const lose = () => {
      cancelAnimationFrame(raf);
      if (dead) return;
      setReady(false);
      rotate.current = () => {};
      frame.current = () => {};
      observer.disconnect();
      seat?.dispose();
      seat = undefined;
    };
    canvas.addEventListener('webglcontextlost', lose);
    import('./seating')
      .then(({ makeSeat }) => {
        if (dead) return;
        seat = makeSeat(canvas);
        observer.observe(canvas);
        rotate.current = (delta) => {
          cancelAnimationFrame(raf);
          angle += delta;
          draw();
        };
        frame.current = (index) => {
          cancelAnimationFrame(raf);
          if (matchMedia('(prefers-reduced-motion: reduce)').matches) {
            draw();
            return;
          }
          const start = performance.now(),
            from = angle,
            target = [-0.28, 0.29, -0.16][index];
          const distance = Math.atan2(Math.sin(target - from), Math.cos(target - from));
          const animate = (now: number) => {
            const t = Math.min(1, (now - start) / (reveal ? 1400 : 620));
            angle = from + distance * (1 - (1 - t) ** 3);
            draw();
            if (t < 1) raf = requestAnimationFrame(animate);
          };
          animate(start);
        };
        angle = matchMedia('(prefers-reduced-motion: reduce)').matches ? 0 : reveal ? 1.1 : 0.48;
        frame.current(active.current);
        setReady(true);
      })
      .catch(lose);
    return () => {
      dead = true;
      cancelAnimationFrame(raf);
      observer.disconnect();
      canvas.removeEventListener('webglcontextlost', lose);
      seat?.dispose();
    };
  }, [visible, reveal]);
  const drag = useRef<{ id: number; x: number } | null>(null);
  return (
    <div
      className={'noura-seat' + (reveal ? ' is-reveal' : '')}
      data-testid="sadu-preview"
      data-material={styleId}
    >
      <div className={ready ? 'soft-room' : ''}>
        <SeatingStill styleId={styleId} />
      </div>
      <canvas
        ref={ref}
        aria-hidden="true"
        style={{ opacity: ready ? 1 : 0 }}
        onPointerDown={(e) => {
          drag.current = { id: e.pointerId, x: e.clientX };
          e.currentTarget.setPointerCapture(e.pointerId);
          rotate.current(0);
        }}
        onPointerMove={(e) => {
          const d = drag.current;
          if (d?.id === e.pointerId) {
            rotate.current((e.clientX - d.x) * 0.014);
            d.x = e.clientX;
          }
        }}
        onLostPointerCapture={() => (drag.current = null)}
      />
      {ready && !reveal && (
        <div dir="ltr" className="seat-controls">
          <button
            type="button"
            aria-label={ar ? 'تدوير لليسار' : 'Rotate left'}
            onClick={() => rotate.current(-0.35)}
          >
            ↶
          </button>
          <span>{ar ? 'اسحب لتدوير الجلسة' : 'Drag to rotate'}</span>
          <button
            type="button"
            aria-label={ar ? 'تدوير لليمين' : 'Rotate right'}
            onClick={() => rotate.current(0.35)}
          >
            ↷
          </button>
        </div>
      )}
    </div>
  );
}
````

</details>

<details>
<summary>src/components/seating.ts</summary>

````typescript
import * as T from 'three';
import { RoundedBoxGeometry } from 'three/examples/jsm/geometries/RoundedBoxGeometry.js';

export const fabrics = ['#a22c26', '#167461', '#203968'];
function weave(index: number) {
  const c = document.createElement('canvas');
  c.width = 1024;
  c.height = 512;
  const g = c.getContext('2d')!;
  g.fillStyle = fabrics[index];
  g.fillRect(0, 0, 1024, 512);
  const trim = ['#ffdea1', '#ffeba9', '#f8c665'][index];
  const dark = ['#411722', '#073635', '#101d39'][index];
  function diamond(x: number, y: number, w: number, h: number, color: string) {
    g.fillStyle = color;
    g.beginPath();
    g.moveTo(x - w, y);
    g.lineTo(x, y - h);
    g.lineTo(x + w, y);
    g.lineTo(x, y + h);
    g.fill();
  }
  for (const y of [55, 457]) {
    g.fillStyle = dark;
    g.fillRect(0, y - 32, 1024, 64);
    g.fillStyle = trim;
    g.fillRect(0, y - 39, 1024, 6);
    g.fillRect(0, y + 33, 1024, 6);
    for (let x = 0; x < 1024; x += 64) diamond(x + 32, y, 26, 18, trim);
  }
  for (let x = 128; x < 1024; x += 256) {
    if (index === 2) {
      for (let k = 0; k < 8; k++) {
        g.save();
        g.translate(x, 256);
        g.rotate((k * Math.PI) / 4);
        diamond(0, 74, 31, 54, trim);
        diamond(0, 74, 21, 38, dark);
        g.restore();
      }
      diamond(x, 256, 24, 24, trim);
      continue;
    }
    diamond(x, 256, 142, 145, trim);
    diamond(x, 256, 123, 131, dark);
    diamond(x, 256, 86, 97, fabrics[index]);
    diamond(x, 256, 44, 56, trim);
    diamond(x, 256, 20, 26, dark);
    for (let i = -3; i <= 3; i++) diamond(x + i * 22, 256, 6, 6, trim);
  }
  g.fillStyle = '#15080836';
  for (let i = 0; i < 512; i += 4) g.fillRect(0, i, 1024, 1);
  g.fillStyle = '#fff6cf22';
  for (let i = 0; i < 1024; i += 5) g.fillRect(i, 0, 1, 512);
  const tex = new T.CanvasTexture(c);
  tex.colorSpace = T.SRGBColorSpace;
  tex.anisotropy = 4;
  return tex;
}

export function makeSeat(canvas: HTMLCanvasElement) {
  const renderer = new T.WebGLRenderer({ canvas, alpha: true, antialias: true });
  renderer.setPixelRatio(Math.min(devicePixelRatio, 1.75));
  const scene = new T.Scene(),
    camera = new T.PerspectiveCamera(31, 2, 0.1, 40);
  const group = new T.Group();
  scene.add(group);
  const textures = fabrics.map((_, i) => weave(i));
  const cloth = new T.MeshPhysicalMaterial({ map: textures[0], sheen: 0.6, sheenColor: 0xffd299 });
  const plain = new T.MeshStandardMaterial();
  const brass = new T.MeshStandardMaterial({ color: 0xe6ac53, metalness: 0.45, roughness: 0.35 });
  const wood = new T.MeshStandardMaterial({ color: 0x4b2316 });
  const shapes: T.BufferGeometry[] = [];
  function box(w: number, h: number, d: number, x: number, y: number, z: number, m: T.Material, r = 0.1) {
    const shape = new RoundedBoxGeometry(w, h, d, 4, r);
    shapes.push(shape);
    const obj = new T.Mesh(shape, m);
    obj.position.set(x, y, z);
    group.add(obj);
    return obj;
  }
  box(3.65, 0.18, 1.26, 0, -0.45, 0, wood, 0.05);
  box(3.61, 0.04, 1.26, 0, -0.37, 0, brass, 0.018);
  box(3.56, 0.37, 1.24, 0, -0.18, 0, plain, 0.14);
  box(3.48, 0.15, 0.055, 0, -0.18, 0.61, cloth, 0.025);
  for (const x of [-1.12, 0, 1.12]) {
    box(1.13, 0.85, 0.42, x, 0.36, -0.39, cloth, 0.15).rotation.x = -0.15;
  }
  for (const side of [-1, 1]) {
    box(0.32, 0.45, 1.01, side * 1.62, 0.16, 0.04, plain, 0.14);
    const pillow = box(0.61, 0.61, 0.27, side * 1.2, 0.27, 0.06, cloth, 0.13);
    pillow.rotation.set(-0.27, -side * 0.24, -side * 0.28);
  }
  const sun = new T.DirectionalLight(0xffecd0, 2.5);
  sun.position.set(3, 5, 4);
  const rim = new T.DirectionalLight(0xffc171, 3);
  rim.position.set(-3, 3, -2);
  scene.add(sun, rim, new T.HemisphereLight(0xfff5e3, 0x997786, 1.7));
  let current = -1,
    width = 0,
    height = 0;
  return {
    draw(index: number, angle: number) {
      if (index !== current) {
        current = index;
        cloth.map = textures[index];
        cloth.roughness = [0.85, 0.32, 0.65][index];
        cloth.sheen = [0.15, 0.55, 0.85][index];
        plain.color.set(fabrics[index]);
        plain.roughness = cloth.roughness;
      }
      const w = canvas.clientWidth,
        h = canvas.clientHeight;
      if (!w || !h) return;
      camera.aspect = w / h;
      camera.updateProjectionMatrix();
      const distance = Math.max(3.8, 7.6 / camera.aspect);
      camera.position.set(0, distance * 0.31, distance);
      camera.lookAt(0, 0.09, 0);
      if (width !== w || height !== h) {
        width = w;
        height = h;
        renderer.setSize(w, h, false);
      }
      group.rotation.y = angle;
      renderer.render(scene, camera);
    },
    dispose() {
      for (const item of [...shapes, ...textures, cloth, plain, wood, brass]) item.dispose();
      renderer.dispose();
    },
  };
}
````

</details>

<details>
<summary>src/components/story/ScenePlayer.tsx</summary>

````diff
diff --git a/src/components/story/ScenePlayer.tsx b/src/components/story/ScenePlayer.tsx
index 3e4b866..298aeab 100644
--- a/src/components/story/ScenePlayer.tsx
+++ b/src/components/story/ScenePlayer.tsx
@@ -71,2 +71,3 @@ export interface SceneSound {
 interface ScenePlayerProps {
+  fabric?: number;
   sceneId: string;
@@ -86,3 +87,3 @@ interface ScenePlayerProps {
  */
-export const ScenePlayer: React.FC<ScenePlayerProps> = ({ sceneId, scene: given, lang, sound, muted, onToggleMute, onFinish }) => {
+export const ScenePlayer: React.FC<ScenePlayerProps> = ({ fabric, sceneId, scene: given, lang, sound, muted, onToggleMute, onFinish }) => {
   const scene: Scene = given ?? SCENES[sceneId];
@@ -218,2 +219,5 @@ export const ScenePlayer: React.FC<ScenePlayerProps> = ({ sceneId, scene: given,
           <img src={bgSrc(shown.bg)} alt="" decoding="async" className={`absolute inset-0 w-full h-full object-cover scene-cam cam-${camera}`} />
+          {shown.bg==='sadu' && fabric !== undefined && <div className={`scene-cam cam-${camera} absolute inset-0 overflow-hidden story-fabric-mask`}>
+            <div className="story-fabric-frame"><img alt="" data-material={fabric} src={bgSrc(shown.bg)} className={'story-textiles sadu-fabric-'+fabric}/></div>
+          </div>}
           {FG_LAYERS.has(shown.bg) && (
````

</details>

<details>
<summary>src/noura.css</summary>

````css
/* Diriyah · glazed tiles, carved walnut and brass inlay */
.merge-stage .board-wood-frame {
  background:
    linear-gradient(106deg, #ffdfa522, transparent 46%),
    repeating-linear-gradient(173deg, #40150608 0 2px, transparent 3px 7px),
    linear-gradient(#82441e, #502815 52%, #733c20);
  border: 2px solid #50220e;
  box-shadow:
    inset 0 0 0 2px #d39a50,
    inset 0 0 0 4px #542209,
    inset 0 6px 7px #f4ba79,
    0 4px #431f13,
    0 9px 15px #57241138;
}
.merge-stage .board-inner-well {
  background: linear-gradient(140deg, #b88958, #e2bd8f 55%, #bb8956);
  box-shadow:
    inset 0 3px 7px #421701ab,
    0 1px #ffd697;
}
.board-inner-well :is(.tile-ivory, .tile-sand) {
  border-color: #efcf99;
  background: radial-gradient(ellipse at 50% 10%, #fffdf0, transparent 96%), #f6e0b9;
  box-shadow:
    inset 0 2px 2px #fff,
    inset 0 -2px 3px #d8a66540,
    0 2px #a96939;
}
.board-inner-well .tile-sand {
  background: linear-gradient(150deg, #fff0d8, #e8c899);
}
.board-inner-well .tile-ready-3d {
  background: radial-gradient(#fff4c5, #ffc66e);
  box-shadow:
    inset 0 2px #fff6c8,
    0 2px #a65c24;
}
[data-board-highlight='merge'] {
  background: linear-gradient(135deg, #ffdc710a, #ffdd7422);
  box-shadow:
    0 0 0 1px #fffad8,
    0 0 13px #fceaae;
}
[data-testid='tutorial-coach'] {
  background: linear-gradient(130deg, #104437, #116953);
  color: #fff6dc;
  border-color: #e5ab52;
  box-shadow:
    inset 0 1px #ffffff50,
    0 2px 4px #40150033;
}
[data-testid='tutorial-coach'] button {
  color: #ffdd92;
}
.merge-callout-badge[data-small] {
  animation-duration: 1150ms;
}
.noura-gift {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.55rem;
  min-height: 44px;
  font-size: 0.8rem;
  font-weight: 900;
  color: #713511;
  border: 1px solid #c18431;
  background: linear-gradient(#fff8db, #f5d389);
  border-radius: 14px;
  box-shadow:
    inset 0 2px #fff9e9,
    0 2px #ad7032;
}
.noura-gift span {
  font-size: 1.4rem;
}
[data-testid='guest-welcome-feedback'] {
  background: linear-gradient(110deg, #142e2a, #17644d);
  box-shadow: 0 6px 18px #391c0b44;
  border-color: #ffd88d;
}
.noura-seat,
.seating-still {
  position: relative;
  overflow: hidden;
  border-radius: 14px;
  background: #362016;
  aspect-ratio: 16/7;
  width: 100%;
}
.noura-seat {
  aspect-ratio: 1.8;
  border: 1px solid #dda951;
  box-shadow: 0 5px 16px #10070066;
}
.seating-still img,
.noura-seat > div:first-child,
.noura-seat .seating-still,
.noura-seat canvas,
.sadu-room,
.sadu-room img {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
}
.noura-seat canvas {
  touch-action: pan-y;
  cursor: grab;
  filter: drop-shadow(0 9px 5px #180b04ac);
  height: 85%;
}
.noura-seat.is-reveal canvas {
  height: 100%;
}
.noura-seat canvas:active {
  cursor: grabbing;
}
.soft-room {
  filter: blur(4px) brightness(0.7);
  transform: scale(1.09);
}
.seat-controls {
  position: absolute;
  bottom: 0;
  inset-inline: 0;
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: linear-gradient(transparent, #180b04d9);
  color: #fff4d5;
  font-size: 12px;
  font-weight: bold;
  pointer-events: none;
}
.seat-controls button {
  min-width: 44px;
  min-height: 44px;
  font-size: 23px;
  pointer-events: auto;
}
.noura-reveal {
  position: fixed;
  bottom: calc(5rem + env(safe-area-inset-bottom));
  inset-inline: 12px;
  z-index: 35;
  margin: auto;
  max-width: 410px;
  max-height: 66dvh;
  overflow: auto;
  padding: 10px;
  background: linear-gradient(#55311b, #21140f);
  color: #fff2c6;
  border: 2px solid #d89b46;
  border-radius: 22px;
  box-shadow: 0 20px 55px #16070099;
}
.noura-reveal strong {
  display: block;
  text-align: center;
  margin: 8px;
}
.sadu-fabric-1 {
  filter: hue-rotate(142deg) saturate(0.72) brightness(1.06);
}
.sadu-fabric-2 {
  filter: hue-rotate(214deg) saturate(0.73) brightness(0.91);
}
.seating-textiles {
  clip-path: polygon(
    36% 46%,
    57.3% 45%,
    57.3% 64%,
    69.3% 64%,
    69.3% 48%,
    96.8% 44%,
    96.8% 67%,
    69.3% 65%,
    69.3% 64%,
    56% 64%,
    35% 62%
  );
}
.sadu-room {
  clip-path: polygon(
    32% 47%,
    40% 47%,
    40% 68%,
    44.4% 68%,
    44.4% 46%,
    54.7% 46%,
    54.7% 68%,
    60% 68%,
    60% 69%,
    32% 68%
  );
  pointer-events: none;
}
.story-fabric-frame {
  position: absolute;
  left: 50%;
  top: 50%;
  width: max(100cqw, 56.25cqh);
  aspect-ratio: 9/16;
  transform: translate(-50%, -50%);
}
.story-textiles {
  width: 100%;
  height: 100%;
  object-fit: cover;
  clip-path: polygon(
    23% 43%,
    42% 44%,
    42% 54%,
    86% 54%,
    86% 57%,
    100% 57%,
    100% 64%,
    84% 64%,
    84% 54%,
    42% 54%,
    42% 51%,
    20% 51%
  );
}
@media (prefers-reduced-motion: no-preference) {
  .merge-stage [data-cell-index] img {
    transition:
      transform 0.16s ease,
      filter 0.16s ease;
  }
  .merge-stage [data-cell-index]:is(:active, :has([data-board-highlight='selected'])) img {
    transform: translateY(-5px) scale(1.1) rotate(-5deg);
    filter: drop-shadow(1px 6px 3px #4a210976);
  }
  .merge-tile-celebrate img {
    animation: noura-land 0.48s both;
  }
  .noura-gift span {
    animation: unwrap 0.85s ease 2;
  }
  [data-testid='guest-welcome-feedback'],
  .noura-reveal {
    animation: welcome-in 0.42s cubic-bezier(0.22, 0.8, 0.3, 1.15) both;
  }
  .reward-float {
    animation: to-counter 1.05s both;
  }
  .order-ready-bump {
    animation-delay: 0.12s;
  }
}
@keyframes noura-land {
  0% {
    transform: scale(0.5);
  }
  45% {
    transform: translateY(-6%) scale(1.18);
  }
  75% {
    transform: scale(0.94);
  }
}
@keyframes unwrap {
  25% {
    transform: rotate(-12deg);
  }
  50% {
    transform: translateY(-3px) rotate(8deg);
  }
}
@keyframes welcome-in {
  from {
    opacity: 0;
    transform: translateY(12px) scale(0.96);
  }
}
@keyframes to-counter {
  0% {
    opacity: 0;
    transform: translate(-50%, -50%) scale(0.55);
  }
  22% {
    opacity: 1;
    transform: translate(-50%, -80%) scale(1.05);
  }
  90% {
    opacity: 1;
  }
  100% {
    opacity: 0;
    transform: var(--destination) translate(-50%, -50%) scale(0.48);
  }
}
.story-fabric-mask {
  container-type: size;
  pointer-events: none;
}
.alcove-textiles {
  clip-path: polygon(31% 61%, 40% 61%, 40% 68%, 44% 68%, 44% 61%, 55% 61%, 55% 69%, 31% 69%);
}
.noura-smile {
  height: 58px;
  width: 52px;
  object-fit: cover;
  object-position: top;
  margin-top: -18px;
  margin-bottom: -8px;
  filter: drop-shadow(0 3px 4px #0003);
}
.visit-actions {
  display: flex;
  align-items: stretch;
  gap: 6px;
  width: 100%;
}
.visit-actions:empty {
  display: none;
}
.visit-actions .noura-gift {
  flex: auto;
  width: 100%;
  padding: 3px 9px;
  line-height: 1.35;
}
.visit-actions:has([data-testid='first-restoration-prompt']) .noura-gift {
  font-size: 0;
  gap: 0;
  flex: 0 0 52px;
}
.visit-actions:has([data-testid='first-restoration-prompt']) .noura-gift span {
  font-size: 24px;
}
.guest-order-dock > [data-testid^='guest-card-'] {
  box-shadow:
    inset 0 2px 1px #fff9,
    inset 0 -3px #a3642417,
    0 2px #55251027;
}
.guest-order-dock > [data-testid^='guest-card-'] > div:nth-child(2) {
  background: #c1904f19;
  border-radius: 10px;
  padding: 3px 0;
  box-shadow: inset 0 1px 3px #6f451515;
}
.noura-reveal {
  background: radial-gradient(ellipse at top, #996335, #361d16 68%);
  box-shadow:
    inset 0 0 0 4px #361b1366,
    0 24px 55px #16070099;
}
.noura-reveal .noura-seat {
  max-height: 36dvh;
}
.noura-reveal .soft-room {
  filter: blur(3px) brightness(0.8);
}
````

</details>

<details>
<summary>src/utils/soundAndHaptics.ts</summary>

````diff
diff --git a/src/utils/soundAndHaptics.ts b/src/utils/soundAndHaptics.ts
index 3ad67aa..3c14603 100644
--- a/src/utils/soundAndHaptics.ts
+++ b/src/utils/soundAndHaptics.ts
@@ -727,5 +727,5 @@ export class SoundAndHapticsManager {
    */
-  public playOrderComplete() {
+  public playOrderComplete(underVoice = false) {
     this.triggerHaptic('heavy');
-    this.playFile(ORDER_COMPLETE_URL, 0.85, () => this.playOrderCompleteSynth());
+    this.playFile(ORDER_COMPLETE_URL, underVoice ? 0.32 : 0.85, () => this.playOrderCompleteSynth());
   }
````

</details>

<details>
<summary>tools/blender/noura_dates.py</summary>

````python
"""Run with blender -b -P tools/blender/noura_dates.py from the repository root."""
import bpy, math, os
from mathutils import Vector
from math import cos, sin
bpy.ops.wm.read_factory_settings(use_empty=True)
scene = bpy.context.scene
scene.render.engine='CYCLES'
scene.cycles.samples=24
scene.render.film_transparent=True
scene.render.resolution_x=scene.render.resolution_y=256
scene.render.resolution_percentage=100
scene.render.image_settings.file_format='WEBP'
scene.render.image_settings.color_mode='RGBA'
scene.render.image_settings.quality=96
scene.view_settings.view_transform='Standard'
def look(obj,point=(0,0,.24)):
    obj.rotation_euler=(Vector(point)-obj.location).to_track_quat('-Z','Y').to_euler()
bpy.ops.object.camera_add(location=(0,-6,8))
scene.camera=bpy.context.object
look(scene.camera)
scene.camera.data.type='ORTHO'
scene.camera.data.ortho_scale=3.65
for loc,power,size in [((-3,-4,6),550,3),((2,3,4),650,2),((4,-1,3),180,4)]:
    bpy.ops.object.light_add(type='AREA',location=loc)
    light=bpy.context.object
    light.data.energy=power; light.data.shape='DISK';light.data.size=size
    look(light)
def mat(color,rough):
    m=bpy.data.materials.new('skin')
    m.use_nodes=True
    shader=m.node_tree.nodes.get('Principled BSDF')
    shader.inputs['Base Color'].default_value=(*color,1)
    shader.inputs['Roughness'].default_value=rough
    return m
leaf=mat((.09,.31,.02),.45)
honey=mat((.66,.197,.012),.31)
date=mat((.24,.043,.008),.29)
cream=mat((.95,.57,.16),.55)
nut=mat((.53,.162,.023),.45)
def oval(pos,scale,a,m,wrinkle=False):
    bpy.ops.mesh.primitive_uv_sphere_add(segments=96,ring_count=48,location=pos)
    obj=bpy.context.object
    obj.scale=scale;obj.rotation_euler.z=a
    for v in obj.data.vertices:
        x,y,z=v.co
        if wrinkle:
            k=1+.031*sin(math.atan2(x,z)*14+2*sin(4*y))+.013*cos(x*28+y*10)
            v.co.x*=k;v.co.z*=k;v.co.y+=.055*sin(5*y)
        if m==leaf:
            v.co.x*=1-y*y*.8
            v.co.z+=1.3*y*y
    obj.data.materials.append(m)
    bpy.ops.object.shade_smooth()
for level in [1,2]:
    for obj in list(scene.objects):
        if obj.type=='MESH':bpy.data.objects.remove(obj,do_unlink=True)
    if level==1:
        for x,y,a in [(-.45,.1,1.1),(.43,.1,-1.1),(0,-.18,.77)]:
            oval((x,y,-.15),(.52,1.42,.09),a,leaf)
    for x,y,a in [(-.78,-.23,-.64),(.0,.61,-.75),(.72,-.52,-.81)]:
        oval((x,y,.32),(.484,.81,.44),a,date if level==2 else honey,True)
        if level==2:
            oval((x,y,.66),(.218,.625,.145),a,cream)
            oval((x,y,.78),(.144,.36,.1),a-.18,nut,True)
        else:
            oval((x-.69*sin(a),y+.69*cos(a),.49),(.17,.1,.12),a,cream)
    scene.render.filepath=os.path.abspath(f'public/assets/art/items/noura_dates_{level}.webp')
    bpy.ops.render.render(write_still=True)
````

</details>

<details>
<summary>tools/e2e/gathering-first-session.cjs</summary>

````diff
diff --git a/tools/e2e/gathering-first-session.cjs b/tools/e2e/gathering-first-session.cjs
index 1e9c39a..b19d52f 100644
--- a/tools/e2e/gathering-first-session.cjs
+++ b/tools/e2e/gathering-first-session.cjs
@@ -25,4 +25,8 @@ const { chromium } = require('playwright');
     await page.getByTestId('daily-login-claim').waitFor();
-    await page.waitForTimeout(3000); // The welcome must not expire behind the daily gift.
+    if (await page.getByTestId('daily-login-modal').count()) throw new Error('Gift intercepted the first order');
+    await page.getByTestId('guest-welcome-feedback').waitFor();
+    const energy = (await save()).energy;
     await page.getByTestId('daily-login-claim').click();
+    await page.waitForFunction(() => JSON.parse(localStorage.getItem("qahwa_majlis_merge_save_v3")).loginStreak === 1);
+    if ((await save()).energy !== energy + 20) throw new Error('Wrong first gift');
     const welcome = page.getByTestId('guest-welcome-feedback');
````

</details>

<details>
<summary>tools/e2e/noura.cjs</summary>

````javascript
// Real first orders in separate browser contexts. No production player saves.
const { chromium } = require('playwright');
const assert = require('node:assert/strict');
const fs = require('node:fs');
const output = process.env.NOURA_CAPTURES;
(async () => {
  const browser = await chromium.launch({
    executablePath: process.env.PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH,
    args: ['--enable-unsafe-swiftshader'],
  });
  try {
    if (output) fs.mkdirSync(output, { recursive: true });
    for (const index of [1, 0, 2]) {
      const ar = index !== 2;
      const context = await browser.newContext({
        viewport: { width: 390, height: 844 },
        isMobile: true,
        hasTouch: true,
        reducedMotion: index === 0 ? 'reduce' : 'no-preference',
      });
      const page = await context.newPage();
      const errors = [];
      page.on('pageerror', (e) => errors.push(e.message));
      if (!ar) await page.addInitScript(() => localStorage.setItem('qahwa_lang', 'en'));
      if (index === 2)
        await page.addInitScript(() => {
          const get = HTMLCanvasElement.prototype.getContext;
          HTMLCanvasElement.prototype.getContext = function (name, ...args) {
            return name.startsWith('webgl') ? null : get.call(this, name, ...args);
          };
        });
      const shot = async (name) => {
        if (!output) return;
        await page.waitForTimeout(850);
        await page.screenshot({ path: output + '/' + name + '-' + index + '.png' });
      };
      const id = (name) => page.getByTestId(name);
      const save = () => page.evaluate(() => JSON.parse(localStorage.getItem('qahwa_majlis_merge_save_v3')));
      page.setDefaultTimeout(9000);
      await page.goto(new URL('?autostart=1', process.argv[2] || 'http://localhost:4173/').href);
      await id('scene-skip').click();
      await shot('board');
      for (const i of [17, 18]) await page.locator('[data-cell-index="' + i + '"]').click();
      await shot('merge');
      await page.locator('[data-testid^=order-action-]').first().click();
      await id('guest-welcome-feedback').waitFor();
      await shot('served');
      await id('first-restoration-prompt').click();
      await id('first-restoration-guide').getByRole('button').click();
      const wing = id('restoration-wing-zone_sadu');
      await wing.evaluate((e) => e.scrollIntoView({ block: 'center' }));
      const before = await save();
      const preview = wing.getByTestId('sadu-preview');
      const fabrics = wing.locator('button[aria-pressed]');
      if (index !== 2) await preview.locator('.seat-controls').waitFor();
      for (const choice of [2, 0, index]) {
        await fabrics.nth(choice).click();
        await page.waitForFunction(
          (i) => document.querySelector('[data-testid=sadu-preview]')?.dataset.material === String(i),
          choice,
        );
      }
      if (index === 2) {
        assert.equal(await preview.locator('.seat-controls').count(), 0);
        assert.equal(await preview.locator('.seating-still').getAttribute('data-material'), '2');
      } else {
        const canvas = preview.locator('canvas');
        const rect = await canvas.boundingBox();
        const x = rect.x + rect.width / 2,
          y = rect.y + rect.height / 2;
        await page.mouse.move(x, y);
        await page.mouse.down();
        await page.mouse.move(x + 53, y, { steps: 5 });
        await page.mouse.up();
        const first = await canvas.screenshot();
        await page.waitForTimeout(700);
        assert(first.equals(await canvas.screenshot()), 'Camera took over after drag');
        await preview.locator('button').first().click();
        assert(!first.equals(await canvas.screenshot()), 'Rotation control did not move camera');
      }
      await shot('fabric');
      assert.equal((await save()).stars, before.stars);
      await wing
        .getByRole('button', { name: ar ? 'ترميم الجناح الآن' : /restore/i })
        .last()
        .click();
      await page.locator('.story-textiles[data-material="' + index + '"]').waitFor();
      await shot('chapter');
      await id('scene-skip').click();
      const reveal = id('restoration-reveal');
      await reveal.waitFor();
      assert.equal(await reveal.getByTestId('sadu-preview').getAttribute('data-material'), String(index));
      await shot('reveal');
      await reveal
        .getByRole('button')
        .nth(index === 1 ? 0 : 1)
        .click();
      await id('majlis-detail-reaction').waitFor();
      const after = await save();
      assert.equal(after.stars, before.stars - 2);
      for (let mood = 0; mood < 3; mood++) {
        await page
          .getByRole('group', { name: ar ? 'أجواء الحوش' : 'Ambiance' })
          .getByRole('button')
          .nth(mood)
          .click();
        const art = id('majlis-stage').getByTestId('sadu-room');
        assert.equal(await art.getAttribute('data-material'), String(index));
        await art.scrollIntoViewIfNeeded();
        await page.waitForFunction(() =>
          [...document.querySelectorAll('[data-testid=sadu-room] img')].every(
            (i) => i.complete && i.naturalWidth,
          ),
        );
        await shot('room' + mood);
      }
      await id('nav-merge').click();
      await id('daily-login-claim').click();
      await page.waitForFunction(
        () => JSON.parse(localStorage.getItem('qahwa_majlis_merge_save_v3')).loginStreak === 1,
      );
      assert.equal((await save()).loginStreak, 1);
      assert.deepEqual(errors, []);
      await context.close();
      console.log('Fabric', index, 'verified');
    }
  } finally {
    await browser.close();
  }
})().catch((e) => {
  console.error(e);
  process.exitCode = 1;
});
````

</details>

<details>
<summary>tools/e2e/reminders-ask.cjs</summary>

````diff
diff --git a/tools/e2e/reminders-ask.cjs b/tools/e2e/reminders-ask.cjs
index 6c1bb73..3c6decd 100644
--- a/tools/e2e/reminders-ask.cjs
+++ b/tools/e2e/reminders-ask.cjs
@@ -16,7 +16,7 @@ const { chromium } = require('playwright');
       await page.waitForFunction(k => !!localStorage.getItem(k), key);
-      await page.evaluate(k => { const s = JSON.parse(localStorage.getItem(k)); s.tutorialDismissed = true; s.ordersCompleted = 1; s.lastLoginDay = ''; localStorage.setItem(k, JSON.stringify(s)); }, key);
-      await page.reload();
-      const claim = page.getByTestId('daily-login-claim');
-      if (await claim.isVisible().catch(() => false)) await claim.click();
-      await page.waitForTimeout(800);
+      for (const i of [17, 18]) await page.locator(`[data-cell-index="${i}"]`).click();
+      await page.locator('[data-testid^=order-action-]').first().click();
+      await page.getByTestId('guest-welcome-feedback').waitFor();
+      if (await page.getByTestId('reminder-ask').count()) throw new Error('Reminder covered the guest');
+      await page.getByTestId('guest-welcome-feedback').waitFor({state:'hidden'});
       return page;
````

</details>

<details>
<summary>tools/e2e/restoration-first-session.cjs</summary>

````diff
diff --git a/tools/e2e/restoration-first-session.cjs b/tools/e2e/restoration-first-session.cjs
index 962f660..73ed8b7 100644
--- a/tools/e2e/restoration-first-session.cjs
+++ b/tools/e2e/restoration-first-session.cjs
@@ -16,3 +16,3 @@ const { chromium } = require('playwright');
     await page.getByRole('button', { name: /^تقديم طلب / }).first().click();
-    await page.getByTestId('daily-login-claim').click();
+    await page.getByTestId('daily-login-claim').waitFor(); // Deliberately continue without claiming.
     await page.getByTestId('first-restoration-prompt').click();
@@ -50,2 +50,7 @@ const { chromium } = require('playwright');
     const reloaded = await save();
+    const gift = page.getByTestId('daily-login-claim');
+    await gift.waitFor();
+    await gift.evaluate(el=>{el.click();el.click()});
+    await page.waitForFunction(() => JSON.parse(localStorage.getItem('qahwa_majlis_merge_save_v3')).loginStreak===1);
+    if ((await save()).energy!==reloaded.energy+20 || await gift.count()) throw new Error('Delayed gift must pay once');
     if (reloaded.stars !== restored.stars || reloaded.wingUpgrades !== restored.wingUpgrades || reloaded.renovationZones.find(z => z.id === id).selectedStyle !== 1) throw new Error('Restoration did not survive reload');
````

</details>

<details>
<summary>tools/e2e/restored-places.cjs</summary>

````diff
diff --git a/tools/e2e/restored-places.cjs b/tools/e2e/restored-places.cjs
index 57cfcce..d89d3de 100644
--- a/tools/e2e/restored-places.cjs
+++ b/tools/e2e/restored-places.cjs
@@ -45,3 +45,5 @@ const { chromium } = require('playwright');
     if (!(await page.getByTestId('restored-place-reaction').innerText()).includes(choice)) throw new Error('Family reaction did not survive reload');
-    const artwork = page.getByTestId('restored-place-details').locator('img');
+    const details = page.getByTestId('restored-place-details');
+    const artwork = details.locator('img').first();
+    if (await details.getByTestId('sadu-room').getAttribute('data-material') !== '1') throw new Error('Saved emerald painting was lost');
     await artwork.scrollIntoViewIfNeeded();
````

</details>

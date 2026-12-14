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

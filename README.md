# Pocket Plinko

A mobile-first, colorful flat-design arcade score challenge. Aim along the center launch rail and drop a ball through a physical board. The starting board contains only ordinary pegs; powered colors unlock through fitted parts. Staggered rows reach the side walls to prevent straight edge bypasses. Unique peg hits earn points, special pegs charge or boost the ball, and the landing slot multiplies its score. Clear round targets and select one of 15 permanent parts. Missing a target lets you retry with your parts intact. No real money, wagers, paid items, ads, external assets, or dependencies.

## Play
Enable GitHub Pages in repository Settings → Pages → Deploy from a branch → main → /(root). Open the published site on Safari and optionally use Share → Add to Home Screen. Alternatively run index.html directly in a desktop browser. Offline support uses a service worker and requires a successful first load over HTTPS; local saves depend on browser storage.

## Controls
Drag on the board to aim; tap Drop ball. Desktop: arrows and Space. Tap fitted parts for descriptions. The round score is the sum of each ball's raw points × charge × landing slot multiplier.

## Board update
600 additional simulated starting drops across 100 seeds settled successfully; all 100 opening rounds cleared in this sample. Existing saves preserve fitted parts and regenerate the board for the new layout. Use Help > Start new run to reset intentionally.

## Visual and physics redesign
Larger discs, smaller pegs, restitution-based momentum transfer, 240 Hz physics substeps, minimal release-position jitter and angled side deflectors replace artificial random collision kicks. The final revision completed 1,440 test drops (1,523 discs with Echo), all 160 initial rounds cleared; mean completion 4.38 seconds, maximum 5.95 seconds, with no stall rescues or timeout settlements. These are simulation tests, not visual iPhone tests. Inspired by the supplied physical Plinko footage and the flat mobile style of Stickman Hook; no copied assets.

## Testing and limitations
156 simulated drops across 24 seeds were checked for completion and finite positive scores, including upgraded runs, save/restore equivalence, round completion, upgrade selection and retry transitions. Maximum observed duration was 8.85 seconds of simulation. Actual rendering, touch ergonomics, service worker behavior, iPhone Safari performance and long-run balance are not yet tested. All graphics are drawn with Canvas and CSS. Mid-drop reloads restore the previous settled checkpoint.
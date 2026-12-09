# Pocket Plinko

A mobile-first, colorful arcade score challenge. Aim along the center launch rail and drop discs through a physical board. Unique peg hits earn points; powered pegs and fitted parts modify the score. The landing slot multiplies the result. No real money, wagering, paid items, external assets or dependencies.

## Play
GitHub Pages: https://grandtotaljakey.github.io/POCKET-PLINKO/
Open in Safari and optionally add to the home screen. Offline support requires a successful first load over HTTPS. Saves and preferences use local browser storage.

## Progression
Every cleared round credits its earned score to a separate upgrade-point wallet. Choose one free upgrade, then buy additional upgrades or levels from the shop. Wallet points carry over; purchases never reduce the score used to clear a round. Failed rounds can be retried without earning shop points. Prices increase with upgrade levels.

- Amber: Echo splits discs OR Brasswork adds points, mutually exclusive for the run.
- Green: Battery adds charge.
- Blue: Rebound kicks discs upward.
- Mutation increases the density of already unlocked powered colors.
- Echo can trigger repeatedly on successively lower peg rows, including on descendant discs. Children spawn moving downward in checked gaps between rows, not inside pegs. Rebound also requires a lower row for each subsequent bounce. The safety cap grows with Echo level and is limited to 128 generated discs per drop.
- Global combo, scoring and slot upgrades stack with the selected peg build.

Older saves preserve compatible parts; conflicting amber upgrades are converted into upgrade points. Theme and sound settings persist separately. Reset progress is available from the main screen and between-round menus, requires confirmation, and preserves those preferences. The sound engine synthesizes short collision plucks and special tones using Web Audio; iOS requires an initial touch to enable playback.

## Testing
V5: 440 simulated drops, including high-level Echo and Rebound builds, checked 2,462 child spawn positions and downward row gates. Largest chain: 118 discs. Longest drop: 6.60 seconds. No stall rescues or timeout settlements in this sample.

Latest update: 436 simulated drops including 50 opening-round clear/shop transitions, purchase accounting, save/restore and high-level Echo stress tests. Maximum observed 124 discs per drop; longest tested drop 5.76 seconds; no timeout settlements. Prior physics redesign completed 1,440 simulated drops. Browser rendering, actual sound quality, iPhone performance with many discs and long-run economy balance still require device testing. Audio limits concurrent voices to avoid distortion and excessive mobile CPU use.
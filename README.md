# Pocket Plinko

A mobile-first, colorful arcade score challenge. Aim along the center launch rail and drop discs through a physical board. Unique peg hits earn points; powered pegs and fitted parts modify the score. The landing slot multiplies the result. No real money, wagering, paid items, external assets or dependencies.

## Play
GitHub Pages: https://grandtotaljakey.github.io/POCKET-PLINKO/
Open in Safari and optionally add to the home screen. Offline support requires a successful first load over HTTPS. Saves and preferences use local browser storage.

## Progression
Every cleared round credits 36% of its target plus 10% of excess score, capped at a total of 46% of the target (rounded to nearest ten), to a separate upgrade-point wallet. Choose one free upgrade, then buy additional upgrades or levels from the shop. Wallet points carry over; purchases never reduce the score used to clear a round. Failed rounds end the run permanently; the only continuation is a fresh run. Prices increase with upgrade levels.

- Amber: Echo splits discs OR Brasswork adds points, mutually exclusive for the run.
- Green: Battery adds charge.
- Blue: Rebound kicks discs upward.
- Mutation increases the density of already unlocked powered colors.
- Echo can trigger repeatedly on successively lower peg rows, including on descendant discs. Children spawn moving downward in checked gaps between rows, not inside pegs. Rebound also requires a lower row for each subsequent bounce. The safety cap grows with Echo level and is limited to 32 generated discs per drop.
- Global combo, scoring and slot upgrades stack with the selected peg build.

V6 migration retains the current round but restarts its score and drops, reduces part ranks and wallet to a round-appropriate budget, and backs up the previous checkpoint locally. Copies inherit 65% of the parent score weight. Charge has logarithmic diminishing returns. Theme and sound settings persist separately. Reset progress is available from the main screen and between-round menus, requires confirmation, and preserves those preferences. The sound engine synthesizes short collision plucks and special tones using Web Audio; iOS requires an initial touch to enable playback.

## V7: Pocket workshop
The main screen uses the dynamic viewport height, with a flexible board and paginated build details. Workshop stock consists of up to three randomly selected eligible parts, at most two purchases, and one optional reroll before buying. Stock, purchases and reroll usage persist across reloads. The photo-ball button opens a local image picker on first use and offers the saved crop or a new photo when re-enabled, including on Echo copies. The cropped image stays in browser storage and is not uploaded to GitHub. The ? menu lets players change the photo. V6 save format and scoring are preserved.

35 automated shop scenarios checked stock restrictions, reroll restrictions, duplicate purchases, purchase limits, save/restore and advancing rounds. Browser layout and photo picker still require iPhone verification.

## V8: Cursed parts and photo editor
47 total parts (32 new). Each powered color has exclusive alternative abilities: amber Echo/Brasswork/Prism; blue Rebound/Slingshot/Cushion; green Battery/Mint/Overgrowth/Emerald/Antidote. Seven cursed parts add persistent Tax, Drain or Fracture pegs in exchange for bonuses; at most 12 curse pegs, and purchases exceeding that limit are blocked. Purifier, Revenge and Antidote interact with curses. Shop and draft offer some fitted parts to support specialization; shop retains three offers, two purchases and one reroll. Savings and Devil’s Deal increase the base reward by up to 30% combined. Re-enabling a photo ball offers keep current or choose new. The crop editor supports drag, zoom and recenter; only the chosen crop is stored locally.

Testing: 64 individual-upgrade test drops, 283 final progression-test drops, 50 direct mechanics and save assertions. Echo and charge strategies cleared 10 rounds; mint and emerald strategies stalled after rounds 5 and 7 within the three-attempt test policy. The expanded pool needs further difficulty testing; no claim of equivalent build strength. Crop editor and viewport layout require actual iPhone testing.

## Testing
V6 final revision: 351 simulated drops across four purchase strategies (Echo, charge, bonus, mixed); all four completed round 12, with three retries total. Round-10 scores were 1.28–2.04 times target. Tested round rewards, save restoration, and migration of an overpowered round-10 checkpoint. No claim of full late-game balance or iPhone performance verification.

V5: 440 simulated drops, including high-level Echo and Rebound builds, checked 2,462 child spawn positions and downward row gates. Largest chain: 118 discs. Longest drop: 6.60 seconds. No stall rescues or timeout settlements in this sample.

Latest update: 436 simulated drops including 50 opening-round clear/shop transitions, purchase accounting, save/restore and high-level Echo stress tests. Maximum observed 124 discs per drop; longest tested drop 5.76 seconds; no timeout settlements. Prior physics redesign completed 1,440 simulated drops. Browser rendering, actual sound quality, iPhone performance with many discs and long-run economy balance still require device testing. Audio limits concurrent voices to avoid distortion and excessive mobile CPU use.

## V8.1: Rotation and balance pass
Both normal and photo discs have collision-driven visual rotation, with spin damping and independent spin for Echo copies. Photo mode offers the previous crop or a new photo, with drag, pinch and slider controls in a circular preview. The 47-part catalog includes mutually exclusive amber, blue and green modes and three harmful peg types. Early target growth is 23% per round (formerly 27%); stock favors existing and affordable parts without exceeding three offers/two purchases. In 36 simulated drops across six forced build configurations, all drops rotated and settled. In a separate 240-drop progression test, three of four seeded purchasing strategies cleared round 9; one stalled after round 3. Further progression tuning and real-device crop and rendering tests remain necessary.


## V9: Synergy workshop
67 upgrades. Blue modes: Ricochet (three-hit combo), Edge Magnet, Vault, Copycat, Converter, Slot Forge, Phase Shift. Existing blue upgrade IDs retain their levels. New synergy parts require relevant colors, charge, Echo or hazards where appropriate. Shop remains limited to three offers and two purchases; new stock favors relevant synergies. Hold the middle of the board for 500 ms to run the same 240 Hz simulation at 4x speed, release to resume. Auto is on by default, starts after manual launch, continues after each settled drop, stops at round menus, and can be toggled off. Backgrounding cancels auto and hold. 42 paired seeded drops (84 total) across all seven blue modes produced identical landing results and save states at normal versus 4x step batching. All settled; longest simulated drop 5.075 seconds. Forced synergy builds reached up to 2.59x round target in this sample; this is not comprehensive progression balancing. iPhone touch, rendering and real-world frame rates remain unverified.


## V9.1: Synergy expansion and speed controls
79 upgrades, including nine mutually exclusive blue modes. Adds Capacitor and Switchboard, stronger Ricochet and Phase Shift, Copycat fallback, and ten additional synergy/landing upgrades. Hold the board for 500 ms to accelerate to 4x, release to return to normal. Only the launch area changes aim. Holding never launches balls by itself; Auto (default on) launches the next ball after all discs from the previous drop settle, until the round ends. No changes to target growth, basic shop limits or save version. New round-dependent state is saved with backward-compatible defaults.

Verified 216 paired drops (432 simulations) across nine forced blue builds and four seeds each, running 4 versus 16 fixed 1/240 s steps per batch. Every pair matched exact landing records, total scores, tick counts and save snapshots. All settled; longest simulated drop 5.67 seconds. Average score/target across the forced builds ranged from 1.23 to 1.41, maximum individual build 2.06. This tests seeded configurations, not the full progression economy. Actual phone touch behavior, frame rates and deployment remain unverified.


## V10: Hold-to-play and permanent losses
Drag anywhere on the board to set the next launch position. Hold still for 500 ms (4 px movement tolerance) to start or accelerate a drop at 4x. Further drops launch automatically only while the stationary hold continues. Moving or releasing stops fast-forward and automatic launches; an already launched disc finishes normally. Manual Drop launches one group only. Failure is terminal, persists across reloads, and the old retry state migrates to the terminal state. Start new run clears the round, score, wallet and parts but preserves appearance, photo and audio preferences. No change to upgrade balance, fixed physics timestep, or shop limits.

Verified 72 pairs of normal versus accelerated seeded drops with exact snapshot equality; terminal failure, blocked actions and legacy retry migration; and a mocked pointer/frame harness covering drag, stationary timing, re-hold, release, manual drop, full-round hold, and background cancellation. Real iPhone gesture behavior and deployment still require verification.

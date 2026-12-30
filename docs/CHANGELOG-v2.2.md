# Changelog

## V2.2 — WebGL release

- Added Update Existing Racer to Racer Creator for Creator-registered racers, with model backups and profile preservation.
- Improved Marmot's seated conversation gestures and head movement in the courtyard.
- Fixed fountain-side visitor routes to avoid flower planters.
- Refreshed external character and audio bundles for the WebGL release.


## V1.11 — December 16, 2026

- Added PLERNCHIT CUP, a daytime asphalt circuit around CentralWorld with surrounding Bangkok buildings and the elevated BTS railway. All runners use the slower Plernchit race pace.
- Upgraded the environments in YOUMYIM CUP, FORESTSPIRE CUP and YAKIDMARK CUP. Added more medieval town detail, farms and windmills, improved forest scenery and refined polar scenery.
- Repaired gaps and stray lines beside YoumYim Cup and extended the visible grass track beyond Forestspire's start and finish.
- Improved sprint animation and YOUMYIM character rig deformation. Corrected Cat and Shielder ground placement and Marmot and Capybara running head posture.
- Added victory poses for the medal scene and updated skill effects by skill type.
- Added subtle grey footstep dust in Plernchit Cup.
- WebGL release uses refreshed external character, BGM and SFX bundles. Announcer audio remains embedded.

## V1.10 — November 28, 2026

- Added lifetime Champion's Meeting race stats for each veteran. Completed races save to the account server and add to first, second, third, unranked and total races. The stats also show win, top-two and top-three rates. Career races and replays are excluded. Database totals begin with races submitted by the updated game.
- Added RACE STAT to Veteran Racers, squad selection, race preparation and the result runner profile. Recently viewed stats load from a short cache that refreshes for racers after a completed race.
- Added a scrollable Top 100 on the Champion's Meeting cup screen. It ranks racers by win rate and uses first-place finishes to break ties. Each row opens a profile with attributes and learned skills.
- Added the 6,000 m YAKIDMARK Cup, a polar circuit with climbs, descents, a mountain tunnel, ice villages, an off-course castle and a clear ice section over water. The track has its own white fog and a full-width finish line.
- Added ground dust on grass and frost puffs and footprints on ice. Auto Camera is hidden while development is paused.
- Windows and WebGL use external character, BGM and SFX bundles. Announcer audio stays embedded.

## V1.9 — October 19, 2026

### V1.9 follow-up fixes

- Champion's Meeting refreshes the live opponent pool before every match. Removed the one-hour availability delay and public snapshot caching, including for previously waiting racers.
- Only approved, completed 36-race careers enter matchmaking; rival teams still require three different characters. Failed refreshes stop the search instead of matching stale data.
- Automated Veteran Racer uses the current racer catalog, including Vol.3 and future custom racers. Recreation raises NORMAL mood to GREAT before training, with optional stat bonuses, mood-scaled gains and saved mood.
- Corrected the banner02 system title to Vol.2, preserving its exchange-point slot.

### Racers and Scout

- Added YoumYim Assassin, Cleric, Joker, Swordmaster and Lightning Mage, with stable randomized base stats, the requested strategy grades and capitalized Pro/Con labels, textured rigs, portraits, procedural motion modes and English Linda name callouts.
- Added YoumYim Racer Vol.3: Assassin, Cleric, Joker, Swordmaster, Lightning Mage, Shielder and Heroine. Costs 300 Capy Coins per draw or 3,000 per ten. Featured rate remains 5% total; exchange remains 200 points.
- Applied banner03 artwork. Preserved original image ratios, enlarged the active card and added faded neighboring cards inside one shared scroll view.
- Fixed drag/snap ownership, first/last wrap-around, interrupted snaps and rapid-swipe navigation. Kept the swipe hint centered above the centered navigation row without obscuring the SSR rate box.
- Moved banner configuration into a shared catalog and deployed backward-compatible variable-length account exchange balances for future banners.

### Race presentation and sound

- Added Thai commentary by YoumYim Announcer using the Linda voice, English racer-name audio, varied event wording and winner praise, and blue-speaker/white-text captions on a dim background.
- Added independent saved BGM, SFX and Announcer toggles through SOUND SETTING. Announcements do not duck BGM; English name clips use faster pitch-preserving playback and narrator gain remains 2x.
- Added gate-start SFX with its silent lead trimmed. Finals intense music now starts from 0:30 when the phase changes.
- Added player-racer camera cycling in Champion's Meeting, horizontal Finals rewards with the earned prize highlighted, and lobby music retained after Finals.

### Creator and release packaging

- Racer Creator generates English name callouts automatically and validates them before rebuilding the Windows game and character content. Local synthesis tools/model weights are not shipped to players.
- Built Windows and WebGL with external character, BGM and SFX bundles enabled. Each new racer uses an individual bundle below 100 MiB.
- Bundle caches now use the game build version, avoiding reuse of an older release's downloaded audio/characters.
- Announcer audio/captions remain embedded, as previously agreed. Windows builds are not archived automatically.
- In-game changelog retains V1.8 and older history below this release.

External files must be committed/uploaded before players use these external-enabled builds. Builds do not publish or push the external repository automatically.

# Draft: the Steam Deck issue for the original repository

To post on j-jmnz/middle-earth-player once phase 0 of `docs/plans/steam-deck.md` has run on a Deck. Fill in the test results first.

Title: Steam Deck support for the Linux desktop build

Template: Feature request (field "What you would like")

---

I'd like to help make the app play well on the Steam Deck, and I'd like to agree the approach with you before I write any code, as CONTRIBUTING.md asks.

**Why it looks like a small step.** The Deck runs SteamOS, an x86_64 Linux, so the Linux AppImage should already start there. The web and desktop builds also have full keyboard play for the dock and the hand. Most of the work is fitting the window and the controls to the Deck, not new features.

**What the Deck needs that the desktop build lacks**

- In Game Mode, Steam runs the app full screen at 1280 x 800 under gamescope. The menu bar and the saved window bounds have no use there.
- There is no keyboard or mouse. The input is a gamepad, two trackpads and a touchscreen.
- The keys reach the dock and the hand, but not the cards on the table. A pick of an enemy or an ally needs touch, a pointer or Table as a list.
- The `.deb` cannot install, because the SteamOS root file system is read-only. The AppImage is the build to use.

**What I propose, in order**

1. Test the current AppImage on a Deck in Desktop Mode and Game Mode, and report the results here. No code.
2. Small changes in `desktop/` only. When the app runs in Game Mode, start full screen, hide the menu bar, skip the saved bounds, and add any launch switches step 1 shows are needed. The decision goes in a pure, tested module like `desktop/bounds.ts`.
3. A Steam Deck section in `guide/install.md`. It covers how to add the AppImage to Steam, and a Steam Input layout that maps the Deck's buttons to the keys the app already reads (A to Enter, B to Escape, X to Space, the D-pad to the hand's arrows, L1 to Z, the right trackpad as the mouse). No app code.
4. Only if you want it, and only after you agree on a design, native gamepad support in web-only files. Button labels on the dock, D-pad focus on menus, and the bumpers to step through the cards the open moment can pick.

Nothing would touch the phone's files or bundle. The app id, the profile folder and the update check stay as they are, so a Deck player gets the same build as every Linux player.

**Risks I can only settle on a real Deck.** Electron under gamescope (a black window or no GPU acceleration), the Chromium sandbox inside the AppImage on SteamOS, whether Steam sends the touchscreen as touch or as a mouse, and the table's frame rate on the Deck's chip.

**Test results on a Deck** (to fill in after step 1)

- SteamOS version:
- Starts in Desktop Mode:
- Starts in Game Mode, full screen and sharp:
- Table frame rate while the hand scrubs:
- Touch (tap, long press, drag from the hand):
- Right trackpad as the mouse, with the hand rising under it:
- On-screen keyboard (Steam + X) in the deck name and card search fields:
- Save found after Exit Game and a new start:

The full plan is here: https://github.com/mirkwoodrunner/middle-earth-player-steamdeck/blob/repo/steam-deck-plan/docs/plans/steam-deck.md

Are steps 2 and 3 something you would take as pull requests? And do you want step 4 at all?

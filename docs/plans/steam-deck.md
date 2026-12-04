# Plan: Steam Deck

The Steam Deck runs SteamOS, an x86_64 Linux. The app already ships a Linux desktop build (an AppImage and a `.deb`, `docs/architecture.md`, Desktop), and the web and desktop builds already have keyboard play for the dock and the hand (`docs/design-system-table.md`, Pointer and keys). So this plan is a fit of input, window and packaging to the Deck. It is not a rewrite.

The steps match the issue on j-jmnz/middle-earth-player, and the maintainer's answer there sets their scope. Steps 2 and 3 are separate pull requests, opened after the step 1 results are in. Step 4 starts only after steps 1 to 3 have merged and its design is agreed in the issue.

## What the Deck needs that the desktop build lacks

- **Game Mode.** Steam runs a non-Steam game inside gamescope (a compositor that forces one full-screen window at 1280 x 800). The menu bar, the window frame and the remembered window bounds (`desktop/bounds.ts`, `desktop/window-state.ts`) have no use there.
- **No keyboard or mouse.** The input is a gamepad, two trackpads and a touchscreen. Text needs the Steam on-screen keyboard (Steam + X).
- **Table targets.** The canvas takes no keyboard focus. Enter acts only while the arrows hold the hand open, or as the confirm after a Play sheet (`src/ui/web/table-shortcuts.ts`). A pick of an enemy, an ally or a location needs touch, the trackpad or Table as a list.
- **Screens outside the table.** They are reached with Tab and Shift+Tab, which the browser handles and the key map does not list.
- **Hover.** The hand rises on a mouse hover (`hand-gestures.canvaskit.ts`). A trackpad-as-mouse gives that. A touch does not.
- **Read-only system.** SteamOS's root file system is read-only, so the `.deb` cannot install. The AppImage is the build to use.

## Constraints

- The phone's files and bundle stay byte for byte as on `main` (`docs/architecture.md`, Screens; `scripts/checks/phone-files.test.ts`). Deck work goes in `desktop/`, in `.canvaskit` variants, or in web-only files. Web-only files also ship in the browser build, so a change there reaches browser players too.
- The app id, name and profile folder never change after a release (`desktop/identity.ts`).
- No `--no-sandbox`, ever. If the Chromium sandbox fails on SteamOS, it is reported in the issue as a blocker.
- A switch or behaviour only the Deck needs applies in Game Mode alone, never to every Linux user.

## Risks and unknowns

Each one is settled only on a real Deck. A cloud session has none.

- **Electron under gamescope.** Chromium apps in Game Mode have reports of a black window, a wrong scale or no GPU acceleration. A fix, if one is needed, is a launch switch (for example `--ozone-platform=x11`).
- **Chromium sandbox in the AppImage.** It needs unprivileged user namespaces or a setuid helper. If SteamOS refuses both, the app does not start.
- **Lost WebGL context after sleep.** Nothing in `src/` listens for `webglcontextlost`. If the Deck's sleep drops the context, the table may stay blank after wake.
- **System dialogs under gamescope.** The backup save (a save dialog) and the deck or backup import (a file picker) can open behind the game or not show.
- **External links.** The update offer and the GitHub links in Settings call `shell.openExternal`. Game Mode may have no browser to open.
- **A leftover process.** The single-instance lock in `desktop/main.ts` makes a second process quit with no message. If an Electron helper outlives Exit Game, the next start shows only a black screen, or Steam still shows the game as running.
- **Touch under gamescope.** Steam can send the touchscreen as touch or as a mouse. The app treats the two differently (hover, right click, drag).
- **Speed and storage.** The table draws with CanvasKit at 1280 x 800, and the AppImage holds about 1 GB of pictures. The 64 GB Deck has slow storage, so the first start may be long.
- **Sharing a Steam Input layout.** How a layout is shared for a non-Steam shortcut is not confirmed. The written table in the guide is the fallback.

## Step 1: test the current build on a Deck

No code. Results go in the issue as a comment, in the form of the results list below. They do not go in this file.

### What the test needs

- A Steam Deck (LCD or OLED) with SteamOS updated.
- Wi-Fi to download the app. The game plays offline after that.
- Several gigabytes of free space.
- A USB-C hub with a keyboard and a mouse. Optional, but Desktop Mode is easier with them.

### Install in Desktop Mode

1. Press the Steam button, then Power, then Switch to Desktop.
2. In Firefox, download https://github.com/j-jmnz/middle-earth-player/releases/latest/download/middle-earth-player-linux-x64.AppImage
3. In the file manager, right-click the file, then Properties, then Permissions, and tick "Is executable".
4. Open Konsole in the download folder and run `./middle-earth-player-linux-x64.AppImage`. Time the first start, from Enter to the first screen. Copy all error text if the app fails to start.
5. Play a few moves to make a save, then close the app.

### Add to Game Mode

1. Open Steam in Desktop Mode. Choose Games, then Add a Non-Steam Game to My Library, then Browse. Set the file type to all files and pick the AppImage.
2. In the game's Properties, set the launch options to `env > ~/me-env.txt; %command% > ~/me-log.txt 2>&1`. This writes the variables Game Mode sets to `me-env.txt` (step 2 matches Game Mode by them) and the app's error output to `me-log.txt`, both in the home folder. Never add `--user-data-dir`: it moves the profile, so the saves seem lost.
3. Use the Return to Gaming Mode icon on the desktop, and start the game from the library.

### What to check in Game Mode

- The window shows, fills the screen and is sharp. Note the text size: at a scale of 1 it is about half its normal size on the Deck's 215 ppi.
- The table draws, and the frame rate is smooth while the hand scrubs (Quick Access, the battery icon, Performance Overlay level 1).
- Touch: a tap on a card picks it, a long press opens the preview, a drag from the hand plays a card. Note the touchscreen setting in the game's Steam Input settings.
- The right trackpad moves a pointer, and the hand rises under it.
- The screens outside the table: deck builder, campaign log, Settings, scenario list, sheets and menus. Can each be reached and used with touch only? With the trackpad only?
- Steam + X opens the keyboard over the deck name and the card search fields.
- Music plays.
- Sleep, then wake. The table still draws.
- The backup save in Settings opens a save dialog that shows and works. The deck or backup import opens a file picker that shows and works.
- The update offer and a GitHub link in Settings: what happens.
- Exit Game, then start again. The save comes back at the last move. The app starts, and Steam does not still show it as running.

### Errors to copy word for word

- A message with "FUSE" in it: the AppImage could not mount itself.
- A message with "SUID sandbox" in it: the Chromium sandbox risk above.
- A black or blank screen in Game Mode: read `~/me-log.txt` after.

### Results list for the issue comment

- Versions: SteamOS, Steam client, Steam Input layout (the template's name, or "default gamepad"), app version:
- Deck model and storage (LCD or OLED, 64, 256 or 512 GB):
- First start time:
- Starts in Desktop Mode:
- Starts in Game Mode, full screen and sharp:
- Game Mode variables (`me-env.txt`):
- Text and tap target size at scale 1:
- Table frame rate while the hand scrubs:
- Touch on the table (tap, long press, drag from the hand):
- Right trackpad as the mouse, with the hand rising under it:
- Screens outside the table, touch only:
- Screens outside the table, trackpad only:
- On-screen keyboard in the deck name and card search fields:
- Music:
- Sleep and wake, table still draws:
- Backup save dialog:
- Deck or backup import file picker:
- Update offer and GitHub links:
- Exit Game, then start again (save back, app starts, Steam not stuck on running):
- Errors from `me-log.txt`:

## Step 2: the shell in Game Mode

Only `desktop/`, plus the smoke script and the Settings licence line below. One pull request.

- **Find Game Mode, not the Deck.** Match gamescope (`XDG_CURRENT_DESKTOP=gamescope`, `GAMESCOPE_WAYLAND_DISPLAY`) or `SteamGamepadUI`, not `SteamDeck` or `SteamOS`, which Desktop Mode also sets and other SteamOS-like systems may not. Confirm the names with the step 1 `me-env.txt`.
- **A manual override.** A `--fullscreen` launch option forces the Game Mode shell when the check misses. A `--windowed` option turns it off when the check is wrong.
- **The decision in a pure module** beside `desktop/bounds.ts`, with its test, so `main.ts` only reads it.
- **Bounds.** In Game Mode, skip both the read and the write of `window-state.json`. A Game Mode session must not save 1280 x 800 full-screen bounds for the next Desktop Mode start.
- **Scale.** Set a zoom factor in Game Mode. The CSS width is 1280 divided by the factor, and the table needs at least 844 (`MIN_WIDTH`, `desktop/identity.ts`), so the factor is at most 1.5. Test 1.25, 1.4 and 1.5 for readability on the Deck and pick the largest that reads well.
- **No menu.** Remove the menu in Game Mode (`removeMenu`), do not auto-hide it, since Alt shows an auto-hidden bar.
- **Licences.** The Electron and Chromium licence line (`LICENCE_LINE`, `desktop/undo.ts`) is only in the menu's About box today. Settings, About shows only the credits. Add the line to Settings, About on the desktop build, so it stays reachable with the menu gone.
- **Launch switches** that step 1 shows are needed, in Game Mode only.
- **Smoke at 1280 x 800.** `pnpm desktop smoke` has no size option. Add one, and run the smoke at 1280 x 800 with the Game Mode zoom.

## Step 3: the guide and the Steam Input layout

No app code apart from one test. One pull request.

- Add a Steam Deck section to `guide/install.md`, beside Windows, macOS and Linux, marked experimental as the desktop build is: the steps to add the AppImage to Steam, and the table below as the layout to set.
- In the README's download list, name the Deck beside the Linux AppImage as "community tested on SteamOS x.y" (the version from step 1), never "supported".
- The guide says the layout needs Keyboard shortcuts on (Settings, Playing). It is on by default. With it off, only B and Ctrl+Z act.
- The guide warns: never put `--user-data-dir` in Steam's launch options, and the game is not on the Steam store.
- A test checks the guide's key table against `SHORTCUTS` (`src/ui/web/table-shortcuts.ts`), so the guide cannot drift from the code.

| Control | Sends | Does |
| --- | --- | --- |
| A | Enter | While the arrows hold the hand up, opens the raised card's Play sheet. Pressed again, confirms it. On other screens, presses the focused button. Does not pick a table card. |
| B | Escape | Back. Lowers the hand. |
| X | Space | The dock's primary (Pass, Continue). |
| Y | Shift+/ | The list of keys (`?`). |
| D-pad left and right | Left, Right | Raises the hand and moves along it. |
| D-pad up and down | Up, Down | Shows the raised card large. Lowers the hand. |
| R1 | Tab | Next control on any screen. |
| L1 | Shift+Tab | Previous control on any screen. |
| L4 | Z | Undo. |
| R4, L5, R5, or a radial menu on the left trackpad | 1 to 9 | The dock's other answers. |
| Right trackpad | Mouse | The pointer, with hover. |
| R2, L2 | Left click, right click | Pick a table card. Open its preview. |
| Touchscreen | As is | Taps, long presses and drags. |

Table cards are picked with touch, the trackpad and R2, or Table as a list.

## Step 4: native gamepad support

Web-only files. Not started. The design is agreed in the issue first, after steps 1 to 3 have merged.

- **One input at a time.** The Gamepad API and a Steam Input layout that sends keys must not both act on one button. The design names the Steam Input template to pair with native support (a plain gamepad, which is Steam's default for a non-Steam game), or turns one of the two off.
- **Buttons to keys.** A web-only module reads the Gamepad API and sends each button as the `TableKey` it maps to, through the route the keys use (`src/play/canvas/table-keys.ts`). No second path for an action.
- **Button labels.** The dock's key labels show the pad's buttons while the pad is the last input.
- **Menus and lists.** The D-pad moves focus between controls on every screen that is not the table. The focus ring is already drawn for keyboard focus.
- **Table targets, the one new design.** Propose it in the issue before any code. Look at the smaller paths first: D-pad focus on the choice sheet that already lists the targets (`src/play/choice/sheets.ts`), or Table as a list. A focus mark on the canvas only if neither is good enough.
- **Browser players.** The change reaches the browser build, so it is reviewed and tested in a browser with a gamepad as well as on the Deck.
- **Tests.** CI has no gamepad. Pure tests cover the button map and the target order. The maintainer checks the rest on a Deck before each release that touches it.

## Release

- The Linux AppImage that `.github/workflows/release.yml` builds is the Deck's build. No new target unless step 1 shows the AppImage fails.
- The app id, the name, the profile folder and the update check stay as they are (`desktop/identity.ts`, `desktop/policy.ts`). A Deck player gets the same build, saves and update offers as every Linux player.

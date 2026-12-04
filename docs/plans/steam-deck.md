# Plan: Steam Deck

The Steam Deck runs SteamOS, an x86_64 Linux. The app already ships a Linux desktop build (an AppImage and a `.deb`, `docs/architecture.md`, Desktop), and the web and desktop builds already have full keyboard play for the dock and the hand (`docs/design-system-table.md`, Pointer and keys). So this plan is a fit of input, window and packaging to the Deck. It is not a rewrite.

## What the Deck needs that the desktop build lacks

- **Game Mode.** Steam runs a non-Steam game inside gamescope (a compositor that forces one full-screen window at 1280 x 800). The Electron menu bar, the window frame and the remembered window bounds (`desktop/bounds.ts`) have no use there.
- **No keyboard or mouse.** The input is a gamepad, two trackpads and a touchscreen. Text needs the Steam on-screen keyboard (Steam + X).
- **Table targets.** The canvas takes no keyboard focus. The keys reach the dock and the hand, but a pick of an enemy, an ally or a location needs a pointer, a touch, or Table as a list.
- **Hover.** The hand rises on a mouse hover (`hand-gestures.canvaskit.ts`). A trackpad-as-mouse gives that. A touch does not.
- **Read-only system.** SteamOS's root file system is read-only, so the `.deb` cannot install. The AppImage is the build to use.

## Constraints

- The phone's files and bundle stay byte for byte as on `main` (`docs/architecture.md`, Screens; `scripts/checks/phone-files.test.ts`). All Deck work goes in `desktop/`, in `.canvaskit` variants, or in web-only files.
- The app id, name and profile folder never change after a release (`desktop/identity.ts`).

## Risks and unknowns

Each one is settled only on a real Deck. A cloud session has none.

- **Electron under gamescope.** Chromium apps in Game Mode have reports of a black window, a wrong scale or no GPU acceleration. A fix, if one is needed, is a launch switch (for example `--ozone-platform=x11`). Not known until tested.
- **Chromium sandbox in the AppImage.** It needs unprivileged user namespaces or a setuid helper. If SteamOS refuses both, the app does not start.
- **Touch under gamescope.** Steam can send the touchscreen as touch or as a mouse. The app treats the two differently (hover, right click, drag). Not known which the app receives.
- **Speed.** The table draws with CanvasKit (Skia as WebAssembly) at 1280 x 800, with about a gigabyte of card pictures. Not measured on the Deck's APU.
- **Exit.** Steam's Exit Game ends the process. The save is written on every accepted intent, so loss should be nil, but the OPFS write under a hard kill is not tested.
- **Steam Input layouts for a non-Steam game.** How a layout is shared for a non-Steam shortcut is not confirmed. A written mapping table is the fallback.

## Phase 0: test the current build on a Deck

No code. This decides the size of phases 1 to 3.

### What the test needs

- A Steam Deck (LCD or OLED) with SteamOS updated.
- Wi-Fi to download the app. The game plays offline after that.
- Several gigabytes of free space. The download holds about a gigabyte of card pictures.
- A USB-C hub with a keyboard and a mouse. Optional, but Desktop Mode is easier with them.

### Install in Desktop Mode

1. Press the Steam button, then Power, then Switch to Desktop.
2. In Firefox, download https://github.com/j-jmnz/middle-earth-player/releases/latest/download/middle-earth-player-linux-x64.AppImage
3. In the file manager, right-click the file, then Properties, then Permissions, and tick "Is executable".
4. Open Konsole in the download folder and run `./middle-earth-player-linux-x64.AppImage`. Konsole shows any error text. Copy all of it if the app fails to start.
5. Play a few moves to make a save, then close the app.

### Add to Game Mode

1. Open Steam in Desktop Mode. Choose Games, then Add a Non-Steam Game to My Library, then Browse. Set the file type to all files and pick the AppImage.
2. In the game's Properties, set the launch options to `%command% > ~/me-log.txt 2>&1`. This should write the app's error output to `me-log.txt` in the home folder, which matters most if the screen stays black.
3. Use the Return to Gaming Mode icon on the desktop, and start the game from the library.

### What to check

- The window shows, fills the screen and is sharp.
- The table draws, and the frame rate is smooth while the hand scrubs. To see the frame rate, open Quick Access (the "..." button), then the battery icon, and set the Performance Overlay to level 1.
- A touch on a card picks it. A long press opens the preview. A drag from the hand plays a card. Note the touchscreen setting in the game's Steam Input controller settings, since touch depends on it.
- The right trackpad moves a pointer, and the hand rises under it.
- Steam + X opens the keyboard over the deck name and the card search fields.
- Music plays. The Deck's sleep and wake keep the game.
- Exit Game, then a new start, finds the save at the last move.

### Errors to copy word for word

- A message with "FUSE" in it: the AppImage could not mount itself.
- A message with "SUID sandbox" in it: the Chromium sandbox risk above.
- A black or blank screen in Game Mode: read `~/me-log.txt` after.

### Results

Post the results as a comment on the Steam Deck issue in the original repository, in the form of the "Test results on a Deck" list in `docs/plans/steam-deck-issue.md`. Write them in this file too, under each phase they change.

## Phase 1: the shell in Game Mode

Only `desktop/`. Size: small.

- Find Game Mode at start (the environment Steam sets, `SteamDeck` or `SteamOS`, and gamescope's; confirm the names in phase 0).
- In Game Mode, open full screen, hide the menu bar, skip the saved window bounds, and add the launch switches phase 0 found necessary.
- Put the decision in a pure, tested module beside `desktop/bounds.ts`, so the rest of `main.ts` stays as it is.
- Run `pnpm desktop smoke` at 1280 x 800.

## Phase 2: play with the Deck's controls through Steam Input

No app code. Size: small. Steam turns the Deck's controls into the keys and the pointer the app already reads.

| Control | Sends | Does at the table |
| --- | --- | --- |
| A | Enter | Plays or picks the raised card. Confirms its sheet. |
| B | Escape | Back. Lowers the hand. |
| X | Space | The dock's primary (Pass, Continue). |
| Y | ? | The list of keys. |
| D-pad left and right | Left, Right | Raises the hand and moves along it. |
| D-pad up and down | Up, Down | Shows the raised card large. Lowers the hand. |
| L1 | Z | Undo. |
| Back buttons, or a radial menu | 1 to 9 | The dock's other answers. |
| Right trackpad | Mouse | The pointer, with hover. |
| R2, L2 | Left click, right click | Pick a table card. Open its preview. |
| Touchscreen | As is | Taps, long presses and drags. |

- Add a Steam Deck section to `guide/install.md`, beside Windows, macOS and Linux: the steps to add the AppImage to Steam, and this table as the layout to set.
- If phase 0 shows that touch and the trackpad reach every target, this phase and phase 1 are a full port.

## Phase 3: native gamepad support

Web-only files. Size: large. Do it only if phase 2 is not good enough in use.

- **Buttons to keys.** A web-only module reads the Gamepad API and sends each button as the `TableKey` it maps to (`src/ui/web/table-shortcuts.ts`), through the same route the keys use (`table-keys.ts`). No second path for an action.
- **Button labels.** The dock's key labels (`dock/web/dock-keys.tsx`) show the pad's buttons (A, X) in place of Space and Enter while the pad is the last input.
- **Menus and lists.** The D-pad moves the focus between controls on every screen that is not the table. The focus ring is already drawn for keyboard focus.
- **Table targets.** The bumpers step through the cards the open moment can pick (the sheet in `src/play/choice/sheets.ts` already lists them), with a mark drawn on the canvas, and A picks. This is the one new design. It goes through the `designer` and `ux` agents and the design docs first.
- **Tests.** Pure tests for the button map and the target order. `pnpm browser shot` at 1280 x 800 for each changed screen.

## Phase 4: release for the Deck

- Use the Linux AppImage that `.github/workflows/release.yml` already builds. No new target is needed unless phase 0 shows the AppImage fails.
- Keep the app id, the name, the profile folder and the update check as they are (`desktop/identity.ts`, `desktop/policy.ts`). A Deck player gets the same build, saves and update offers as every Linux player.
- Name the Steam Deck in the README's download list, beside the Linux AppImage, with a link to the Steam Deck section of `guide/install.md`.

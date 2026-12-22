# TripleD Kiosk downloads

Ready-to-install builds of the TripleD Kiosk browser extensions for [Autodarts](https://play.autodarts.com) boards.
The source code is kept in a private repository; this repository only holds the downloads.

| Download | What it is | Install |
| --- | --- | --- |
| [**TripleD-Kiosk-portable.zip**](https://github.com/johnschutte/TripleD-Kiosk-Downloads/raw/main/downloads/TripleD-Kiosk-portable.zip) | The TripleD observer board for Chrome or Chromium on a computer that runs the Autodarts board software (macOS, Windows, Linux): Autodarts' observer page for the board, number-pad controls, REMOVE DARTS banner, TripleD background and screensaver, OcheCam camera share from the browser. | Unzip to a permanent folder; Chrome › `chrome://extensions` › Developer mode › **Load unpacked** |
| [**OcheCam-for-AutoDarts.zip**](https://github.com/johnschutte/TripleD-Kiosk-Downloads/raw/main/downloads/OcheCam-for-AutoDarts.zip) | OcheCam on its own, for a personal board that doesn't run the TripleD kiosk: see the opponent's oche camera in online Autodarts matches and share yours from a webcam. Pairs by itself with other OcheCam players and TripleD boards. | Unzip to a permanent folder; Chrome › `chrome://extensions` › Developer mode › **Load unpacked** |
| [**TripleD-Kiosk-for-iPad.zip**](https://github.com/johnschutte/TripleD-Kiosk-Downloads/raw/main/downloads/TripleD-Kiosk-for-iPad.zip) | play.autodarts.com on the bar iPad with the account and settings areas locked; an admin code opens the whole site. | Orion browser › Extensions › **+** › **Install from file** |

Current versions: TripleD Kiosk (portable) **2.4.0** (2026-12-22), TripleD Kiosk for iPad **1.1.1** (2026-12-14), OcheCam for AutoDarts **1.3.0** (2026-12-22, testing). Earlier and current versions by number: [`downloads/versions/`](downloads/versions); checksums: [`downloads/SHA256SUMS`](downloads/SHA256SUMS).

## TripleD Kiosk (portable): first steps

1. The Autodarts board software must run on the computer (its board manager at http://127.0.0.1:3180).
2. Load the unzipped folder in Chrome (above), open play.autodarts.com and sign in with the board's account.
3. Admin mode: 9 on the number pad, then the admin code. **The default code is `769231`; change it at once** in
   TripleD settings › Change the admin code.
4. OcheCam: TripleD settings › OCHECAM › **OcheCam camera**, press until the camera to share shows; allow camera
   access in Chrome (and on macOS in System Settings › Privacy & Security › Camera). The same section sets what
   OcheCam shows (current player or only opponents), flips the picture (normal, mirrored, upside down) and shows or
   hides the share QR code.
5. Full screen on macOS: `open -a "Google Chrome" --args --kiosk https://play.autodarts.com`.

Not in the portable build (they need TripleD Darts OS): updates, the screen turning off at night, your own screensaver
pictures and videos, and the operating-system lock on Chrome's settings pages.

## TripleD Kiosk for iPad: first steps

1. Install from file in Orion, open play.autodarts.com and sign in with the board's account.
2. Tap the small lock (bottom left), enter the admin code (default `769231`), then **Set admin code** at once.

## OcheCam for AutoDarts: first steps

1. Load the unzipped folder in Chrome (above). Use it on its own: next to TripleD Kiosk in the same Chrome it stays
   quiet, because the kiosk has OcheCam built in.
2. Open play.autodarts.com and sign in. On a match or follow page a panel docks on the right with the camera, your
   share QR code and the controls; "Fold" turns it into a small camera button.
3. Allow camera access when Chrome asks (on macOS also System Settings › Privacy & Security › Camera › Google Chrome).
4. Settings are in the toolbar button. **Camera**: with play.autodarts.com open in the tab, press **Find cameras**
   (allow the camera if Chrome asks), then pick the oche camera in the drop-down; until you pick one, Chrome's
   default camera is used. **Show**: the current player, or only opponents (never your own camera during a match).
5. Also there: sharing on or off, picture normal / mirrored / upside down, show or hide your share QR code,
   landscape or portrait camera.
6. Opponents without OcheCam: scan your share QR code with a phone, or paste its link in the Autodarts chat.


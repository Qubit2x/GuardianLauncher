# Guardian Launcher: install guide

Guardian Launcher is an unofficial, fan-made launcher that runs the Phantasy Star Universe Clementine game on your Android phone. It is not made, endorsed or supported by SEGA or the Clementine team. **You need your own copy of the Clementine game; the app contains no game files.**

## What you need
- An Android phone with a **64-bit ARM processor** and **Android 10 or newer**.
- **Graphics: Vulkan 1.3** with the features the game's graphics layer needs. Most recent Snapdragon (Adreno) phones qualify; the app checks this for you.
- **Memory:** 8 GB recommended (the check says "PASS" from about 7 GB reported by Android; 5 to 7 GB "should work" but the game may be closed by Android when other apps need memory).
- **Free storage:** about 10 GB (the game is about 7.2 GB and is copied into the app; 8 GB gives a warning).
- A **fast processor** (fastest core 2.4 GHz or more) for a smooth game.
- Your own Clementine game folder or zip (from the Clementine website's "Getting Started" page), on the phone or on your PC.
- A free Clementine account (the app helps you open the sign-up page).
The app's "System requirements check" tells you PASS (green), Should work (amber) or Not supported (red). Red never blocks you: you can continue anyway, but it probably will not run well.

## 1. Install the app
1. On your phone, open the download page (the Releases page of the project's GitHub page) and download the file ending in **.apk**.
2. Open the downloaded file. Android will ask to allow installs from this source ("Install unknown apps"): allow it for your browser or file manager, then go back and tap Install. You can switch that permission off again afterwards. If Android shows a warning that the app is not from the Play Store, that is normal for apps installed from a file.
3. Open **Guardian Launcher**.

## 2. First start: three steps in the app
- **Step 1: Check system requirements.** Takes a few seconds. It checks: 64-bit Android 10+, graphics (Vulkan 1.3 + required features), memory, free storage, processor speed.
- **Step 2: Create a Clementine account.** Opens the Clementine website in your browser. Pick the name and password you will type in the game; the app never sees them. Tap "I already have one" if you have an account.
- **Step 3: Import your game.** Put your Clementine folder (the one containing PSUC.exe, PSUEx.dll and a DATA folder) or its zip on the phone, for example in a new folder inside Downloads. Then tap **Import game folder** or **Import from a zip file** and choose it. It is copied into the app, which takes a few minutes; keep the app open. You do not need a PC afterwards.
Then tap **Play**.

## 3. Playing
- Log in inside the game with your Clementine account. The first time, the game downloads an update and closes by itself; the app applies it and restarts the game. This is normal.
- Touch controls are on screen; a Bluetooth or USB gamepad works too. The chat button opens the phone keyboard. With a controller connected the touch controls hide by themselves.
- The game runs at its own speed; do not expect more than 60 frames per second.

## Add-ons
Options > Add-ons > Manage add-ons. Community skins, voice packs and room packs (data only) can be added from a zip file or a folder, switched on or off, or removed. Packs that contain programs (.dll, .exe and similar) are refused. Add-ons are made by the community; if the game misbehaves, switch them off.

## Troubleshooting
- **"Not supported" in the check:** your phone is probably too old or weak. "Continue anyway" is possible at your own risk.
- **Not enough space while importing:** free up the amount the message says (delete apps, photos, downloads) and try again.
- **The game closes by itself right after starting:** run Options > "Check again"; make sure at least 2 GB are free and close other apps.
- **Stuck on a patch / the game keeps updating:** close the game from the launcher, tap Play again. If it repeats, send a problem report (below).
- **Settings look wrong:** Options > Game > Reset game settings (keeps your saved login).
- **Start over:** Options > Game > Delete the imported game, then import again.

## Sending a problem report
Only do this when someone helping you asks. Options > Help > **Send problem report** builds a small zip of logs and settings (no game files, no passwords) and opens the Android share sheet, so you choose where it goes. Nothing is sent automatically.

## Updating and uninstalling
- Game updates from Clementine are applied by the app automatically.
- **Updating the app:** Options > About > **Check for updates** (when your copy has it switched on) tells you if a newer version exists and opens the download page. Nothing is downloaded or installed by itself. Download the new .apk, open it and tap Install: it installs over the old one and keeps your game and settings.
- **Uninstalling the app deletes the imported game copy** (about 7 GB). Your account and characters are safe on the server; you would import the game again after reinstalling.
- Updating keeps your game as long as the new file is signed with the same key as the one installed (every official release is). If Android says the app conflicts with an existing package, the installed copy came from a different source (for example a test build): you have to uninstall first, which deletes the game copy, and import the game again.

# Join Valhalla RP — beginner setup guide

**Server:** Valhalla RP · **Direct Connect:** `128.254.184.73:30140` · **Configured slots:** 32

This guide takes you from the required local files to joining the city. It contains no game downloads, server keys or scripts. Valhalla is in active development; availability depends on the server being online.

## 1. Have the required files ready

Use a Windows PC with compatible game files you are authorized to use. The official launcher instructions require compatible game files; the launcher is not a substitute for those files. Confirm supported game versions and access requirements with the platform's official support before downloading anything.

If your authorized files are an archive, extract them fully using the instructions supplied by their authorized provider. Do not point the launcher at a ZIP/RAR archive, a shortcut, or the Downloads folder generally. Keep the extracted game folder somewhere you can find it. Do not move it after setup without updating the launcher's selection.

This guide does not provide third-party repack links or game-file distribution. Staff can help with launcher setup; they do not need your account password or server licence key.

## 2. Install WebView2 if needed

The official client instructions list Microsoft Edge WebView2 as a requirement. If the launcher reports it missing, use [Microsoft's WebView2 Runtime page](https://developer.microsoft.com/en-us/microsoft-edge/webview2/) and follow Microsoft's installation instructions. Having the Edge browser installed is not the same as confirming the required runtime is available.

## 3. Install the official launcher

1. Open the [official LeonidaMP/SixM download page](https://sixm.run/en/download).
2. Download the Windows x64 setup and run it.
3. Follow the installation prompts and let the launcher complete required updates.
4. If asked for a game folder, choose the actual compatible game installation folder from step 1. Do not choose the Valhalla server, this help package or the launcher installer folder.
5. If the folder is rejected, copy the exact error and ask for help. The expected folder structure depends on the supported game build; do not rename random files to make validation pass.

Download controls and version numbers can change. Follow the current official page rather than an old screenshot or a fixed version number in a Discord message.

## 4. Sign in if prompted

If the launcher requests Discord sign-in, use its official sign-in flow and complete device authorization in your browser. Return to the launcher when complete and leave it open while playing. Never send staff your password or authorization code. Whether sign-in is required depends on the platform and server configuration.

## 5. Start the game

Select **Play** in the launcher. Wait until the game is ready before trying to join. The official instructions use **F8** for the city browser.

On some keyboards, you may need to hold **Fn** while pressing an F-key. Keep the launcher open during the session.

## 6. Find Valhalla

1. Press **F8**.
2. Open **All Servers** and search **Valhalla RP**.
3. Select Valhalla and choose Join/Connect.
4. If you use Direct Connect instead, enter `128.254.184.73:30140`.
5. Follow the platform's normal connection and identity prompts. Never enter the private server licence key; players do not need it.

If the listing is missing, check whether staff have announced a restart. Search visibility and availability are separate from installing the launcher correctly.

## 7. Wait for the character screen

Let the connection and character loading finish. Avoid repeatedly clicking or joining a different server while it loads.

Choose an existing character or create a new one. Enter the requested identity information and complete appearance/clothing customization when offered. The newest character-editor changes may require the current server update to be installed. If customization is skipped, tell staff instead of repeatedly deleting and recreating characters.

For the first session, choose a highlighted safe arrival location such as **Airport arrivals** if offered. Select Enter/Start when the character and spawn menus are ready.

## 8. Learn the basics

| Key | Purpose |
|---|---|
| F1 | Quick actions and city services |
| F2 / controller D-pad Up | RP weapon and item wheel |
| F4 | Valhalla city hub, help, settings guidance and exit options |
| F8 | Platform city/server browser |
| F9 | Platform console |
| F10 | Platform key bindings |

Personal bindings can differ. Check F10 if an action does not respond. The game continues running while menus are open, so park somewhere safe.

## Disconnect versus closing the game

**Leave Valhalla only:** open **F4 → Exit & character → Disconnect from Valhalla**, then confirm. The game remains open. This clearer menu wording is part of the latest update; on an older menu, look under Session or use the existing Disconnect/Leave Server action.

**Close the game completely:** close menus, press **F9**, type `quit`, then press Enter. This is a local game-console command. Do not paste it into Windows PowerShell or the server Admin console. Controller players can use a keyboard for this step.

## When something goes wrong

- **Launcher cannot find the game:** confirm you selected the fully installed/extracted compatible game folder, not an archive, shortcut or launcher folder. Include the exact validation message when requesting help.
- **Blank launcher or missing WebView2 message:** follow the WebView2 requirement above, then reopen the launcher.
- **Valhalla is not listed or connection fails:** check staff announcements, confirm `128.254.184.73:30140`, and include the time and exact error. Staff must investigate server availability separately.
- **Character screen does not respond:** allow loading to finish, close competing overlays and report what is on screen. Do not download replacement files from an unrelated server.
- **Crash or driver timeout:** note whether it happened before joining, at character selection, or at a particular location. Include GPU model and exact error. The lumber-mill area has an unresolved crash report; avoid returning there while staff investigate.
- **Elegy garage pickup:** the first-pickup spawn issue is still open. Avoid standing in the pickup bay and use another vehicle until staff confirm the fix.
- **Music asks for approval:** optional internet-radio hosts use the platform's approval flow. Earbuds are not required to join or play.

## What to include in a help request

Copy this and fill it in:

```text
Step I reached:
Launcher version:
Exact message or screenshot:
Did Play launch the game? Yes / No
Did F8 show Valhalla? Yes / No
Did I reach character selection? Yes / No
GPU model (for crashes):
Time the problem happened:
```

Do not include passwords, authorization codes, private server keys, personal files or unredacted account information.

## Official references and credits

- [Official client setup instructions](https://github.com/sixm-qbcore/sixm-qbcore/blob/main/sixm/README.md)
- [Platform overview and authorization/browser instructions](https://github.com/sixm-qbcore/sixm-qbcore)
- [Launcher download](https://sixm.run/en/download)
- [Official walkthrough](https://sixm.run/en/tutorials)
- [Microsoft WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)

**Based on LeonidaMP by SixM — https://sixm.run.** Valhalla is an independent community server; this guide is not an official platform release.

# Wormhole ID

Press a hotkey at a wormhole in EVE Online. Wormhole ID takes a picture of the game window, looks at the sky inside the hole, and suggests where it leads, with a certainty figure.

It only reads the screen. It does not touch the game client or send it any input. Using any third-party tool with EVE is at your own risk.

**[Download the latest release](../../releases/latest)**

## Install

1. You need Windows 10 or 11 (64-bit) and the .NET 11 Desktop Runtime. To install the runtime:
   `winget install Microsoft.DotNet.DesktopRuntime.11`
2. Unzip `WormholeId-portable.zip` anywhere, for example `C:\Tools\WormholeId`.
3. Run `WormholeId.exe`. It sits in the system tray. Windows may show a SmartScreen warning because the program is not signed.
4. Run EVE in Window or Fixed Window mode, not exclusive full screen.

To upgrade, close the program and unzip the new version over the old folder. Your settings and data are kept.

## Use

1. Keep the **Probe Scanner** window visible, sorted by distance, so the wormhole you are at is the top row. Opening the hole's **Show Info** window helps too.
2. *Look At* the wormhole and zoom in until the inner sphere is large.
3. The first time, press **Ctrl+Alt+Shift+W** and drag a circle from the center of the inner sphere to its edge. The circle is remembered.
4. After that, press **Ctrl+Alt+W**. The popup shows the best match, its certainty, the runners-up, and the signature. If the signature is missing or wrong, type its first three letters.

If a sun or a game window covers part of the sphere, turn the camera and try again.

### Teach it

Copy your wormhole bookmarks in EVE, then choose **Paste bookmarks / check accuracy** from the tray menu. Holes you have confirmed become new examples for your copy, and you see how often it was right. A label starts with the three signature letters, then the kind of space, then the system: `BBX NS AC2E-3`.

### Nexum (optional)

If you map with eve-nexum.com, **Nexum map updates...** in the tray menu can fill in the matching signature on your map. It sends only what it read from the game, never the guess from the picture, with one exception: a match to the Dronelands or to Vale/Venal is sent as "NS" when the game gives no destination.

## How far to trust it

On the author's own captures, each tested with its own hole held out of the library:

| Destination | Right first time | In the top three |
|---|---|---|
| Wormhole class | 32 of 32 | |
| Empire space (which faction) | 64 of 66 | |
| Nullsec region | 80 of 119 | 95 of 119 |

The first two rows are helped by text on screen, such as the wormhole type and Show Info. Nullsec regions that share a nebula can look the same. All of these come from one player's screen, so yours may differ. Treat the answer as a good guess, and check before you jump.

## Your data

Everything is stored in the `userdata` folder next to the program. Nothing is sent anywhere unless you set up Nexum or send a training export to someone yourself.

**Save full screenshots is on by default.** Those pictures show your whole EVE window, chat included, and they take up disk space. Turn it off in the tray menu to keep only pictures of the wormhole. If full screenshots are saved, a training export can include them, so look before you share one.

## Thanks

- **Ashy in Space**, for the wormhole reference pictures from *A Modern Guide to Wormhole Identification* (2020), included with permission. Please ask Ashy in Space before using them elsewhere.
- System, region and wormhole type data come from the EVE Online Static Data Export.

If the tool helps you, ISK or PLEX to **Erutor** in game is welcome and never expected. The tool is the same either way.

## Notice

Fan-made. EVE Online® and Fenris Creations™ and all related logos and other elements are trademarks of Fenris Creations. Not affiliated with or endorsed by Fenris Creations. The program is provided as is, without warranty.

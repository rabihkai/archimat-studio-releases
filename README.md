# Archimat Studio

Archimat Studio is an app for Windows and Mac, made for Archimat, that turns a short description of a room
(and, if you like, a few reference photos and catalog products) into photorealistic images
of kitchens, bathrooms, bedrooms and hotel rooms. Every image is kept with its history and
can be changed later.

This page only holds the installers. There is no source code here.

## Install on Windows

1. Open the [latest release](https://github.com/rabihkai/archimat-studio-releases/releases/latest)
   and download `ArchimatStudio-Setup-x.y.z.exe` (under **Assets**).
2. Run it. Windows may show "Windows protected your PC" because the installer is not signed yet:
   click **More info**, then **Run anyway**.
3. Archimat Studio opens in your web browser. The first time, it opens **Settings**, where you
   paste the two API keys you were given.

The app installs for your Windows account only (no administrator rights needed). It needs
Windows 10 or 11, 64-bit, and an internet connection to make images.

## Install on a Mac

For a Mac with an Apple chip (M1 or newer) and macOS 11 or newer. Intel Macs are not supported.

1. Open the [latest release](https://github.com/rabihkai/archimat-studio-releases/releases/latest)
   and download `ArchimatStudio-x.y.z-mac-apple-silicon.dmg` (under **Assets**). Open it and drag
   **Archimat Studio** onto **Applications**.
2. Open it from Applications. macOS says it cannot check the app, because it is not signed with an
   Apple Developer ID: click **Done**.
3. Open **System Settings > Privacy & Security**, scroll down to **Security** and click
   **Open Anyway** next to Archimat Studio. Confirm with your password and click **Open**.
   (macOS 14 or older: right-click the app, **Open**, **Open**.) This is needed once.
4. Archimat Studio opens in your web browser. Paste the two API keys you were given in **Settings**.

To quit, use **Close app** on the page or right-click the Dock icon > **Quit**. The Mac app does not
update itself: download the new `.dmg` and replace the app in Applications. Your projects
(`Documents/Archimat Studio Library`), settings and keys are kept.

## Updates on Windows

Archimat Studio checks each time it starts and once a day whether a newer version is published here. When there is one,
a notice at the top of its page shows what is new and a **Download and install** button: Studio
closes, installs the update and opens again. You can also download the newest installer from the
[latest release](https://github.com/rabihkai/archimat-studio-releases/releases/latest) and run it
over the installed app. The daily check can be turned off in Settings.

Your projects, settings and API keys are not in the program folder, so updating or uninstalling
never removes them:

- projects and images: `Documents\Archimat Studio Library`
- settings and logs: `%LOCALAPPDATA%\Archimat Studio`

## Check a download (optional)

Each download also has a `.sha256` file. On a Mac, in Terminal:

```sh
shasum -a 256 ~/Downloads/ArchimatStudio-x.y.z-mac-apple-silicon.dmg
```

On Windows, in PowerShell:

```powershell
Get-FileHash .\ArchimatStudio-Setup-x.y.z.exe -Algorithm SHA256
```

The hash shown must be the one in the `.sha256` file and in the release notes.

## Uninstall

Mac: quit, then move Archimat Studio from Applications to the Trash.

Windows Settings > Apps > Installed apps > Archimat Studio > Uninstall. Your projects and
settings stay where they are.

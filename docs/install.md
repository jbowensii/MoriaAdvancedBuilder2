# Installing Moria Advanced Builder 2

This guide is for players and server owners. Back to the [front page](../README.md).

## What you need

- *The Lord of the Rings: Return to Moria* on Windows, from the Epic Games Store or Steam.
- The installer for the build you want, from the [Releases](../../../releases) page. For the current beta the file is `AdvBuildMod2_Setup_v1.1.6_BETA.exe`.

## Before you run it: check the publisher

> [!WARNING]
> The installer is code-signed. Your browser or Windows SmartScreen may still say the file "is not commonly downloaded", or show "Windows protected your PC". That happens because the file is new and few people have downloaded it yet.
>
> The publisher must be exactly **John B Owens II**.

How to check:

- **In the SmartScreen box:** choose **More info**. The publisher is shown there.
- **In File Explorer:** right-click the installer, choose **Properties**, then open the **Digital Signatures** tab.

If the publisher is missing, or it is a different name, do not run the file. Delete it and download it again, only from this repository's [Releases](../../../releases) page.

## Install

1. Close the game. Setup will not install while the game is running.
2. Run the installer. Windows asks for permission to make changes: choose Yes.
3. Accept the license.
4. On the **Game Location** page, pick where your game is:
   - **Steam** or **Epic Games Store**, if Setup found the game there.
   - **Custom location**, then **Browse**, if Setup did not find it. Choose the game folder (the folder that holds the `Moria` folder).
   - **Put the files on my Desktop (manual install)**, if you want to copy the files yourself. Setup then changes nothing in your game, and puts a folder with a README on your Desktop.
5. Answer the questions Setup asks:
   - **Other mods found.** Other mods are very likely to interfere with Advanced Builder 2. Setup offers to move them to a folder on your Desktop. Nothing is deleted.
   - **Save a copy first?** If Setup is about to replace files, it offers to save a copy of them to a folder on your Desktop.
   - **Server files?** Answer No unless you run a dedicated server.
6. Start the game.

One installer covers Epic and Steam.

## Good to know

- **Test first.** Create a world named "test" and try the mod there before you open a world you care about.
- **Check it worked.** The start screen shows the Advanced Builder 2 version under the game's own version. The Settings screen has three new tabs: Tweaks, Buffs and Cheats.
- **Ready-made buildings.** Installing replaces everything in the game's `ab2\molds` folder, which holds the buildings that ship with the mod. Your own saved buildings are kept in a separate folder and are not touched.
- **Other mods.** Advanced Builder 2 is not tested together with other mods. Tobi's content is already built in, so do not install his mods as well.
- **Game version.** Setup checks that your game is a version the mod supports, and stops if it is not.

## Update

Run the newer installer over the old one. You do not need to uninstall first.

From 1.1.5 on, the mod checks GitHub for a newer version each time the game starts, and tells you on the main menu. It downloads the installer only when you click **Download**, and you run it yourself. To switch this off, use **Check for Updates at Start** (Tweaks > General).

## Uninstall

1. Close the game.
2. Open Windows Settings, Apps, and uninstall **Advanced Builder 2**.
3. Setup asks if you want to keep your settings files. Answer Yes to keep them, or No to remove everything.

Your worlds and your own saved buildings are not removed. A world made with one of the mod's new world types (Bundushathûr or Legacy\*) needs the mod to load.

\* *You must own all the DLC packs for the game to create or join a Legacy world.*

## Playing on a server

- Your game and the server must run the same build of the mod. If they differ, the mod's features are switched off on that server.
- The server owner's settings apply to every player. Joined players can see them but cannot change them.

### For server owners

1. Run the installer on your own PC and answer **Yes** to the server files question at the end.
2. Setup puts a folder named `AdvBuildMod2 Server Files` on your Desktop. Its README says where each file goes.
3. Stop your server, copy the files to it and start it again.
4. The server's settings live in `Moria\Binaries\Win64\ab2\ab2_server_settings.txt`. The server creates that file on its first start. Edit it and restart the server.

## Problems

Open an issue on the [Issues](../../../issues) page. For a crash, include the game's log folder: `%LOCALAPPDATA%\Moria\Saved\Logs`. Look through the logs before you post them, because they can hold personal details such as an email address.

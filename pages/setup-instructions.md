---
layout: page
title: Setup Instructions
excerpt: Step-by-step setup instructions for mods and patches.
permalink: /setup-instructions/
hide: true
---

These instructions are general and apply to every download from this website.
These steps apply to any game.

1. TOC
{:toc}

# Locating your game directory

## Steam

1. Locate the game entry in your Steam Library.
2. Right-click on the game entry, select <kbd><samp>Manage</samp></kbd> &rarr; <kbd><samp>Browse local files</samp></kbd>.
   {% include figures/image.html thumbnail="/assets/img/setup/steam.jpg" %}
3. An Explorer window will open with the game's directory. Put your mod files there.

## GOG Galaxy

1. Locate the game entry in the GOG Galaxy client in the <kbd><samp>Installed</samp></kbd> tab.
2. Click on the <i class='icomoon icon-gog-settings'></i> icon, select <kbd><samp>Manage installation</samp></kbd> &rarr; <kbd><samp>Show folder</samp></kbd>.
   {% include figures/image.html thumbnail="/assets/img/setup/gog-galaxy.jpg" %}
3. An Explorer window will open, revealing your game directory. You'll want to put your mod files here.

## Rockstar Games Launcher

1. In the RGL client, click <kbd><samp>SETTINGS</samp></kbd>.
2. Click on the game entry in the <kbd><samp>My installed games</samp></kbd> list.
3. Click <kbd><samp>OPEN</samp></kbd> next to the <kbd><samp>View installation folder</samp></kbd> entry.
   {% include figures/image.html thumbnail="/assets/img/setup/rgl.jpg" %}
4. An Explorer window will open, revealing your game directory. You'll want to put your mod files here.

## Ubisoft Connect

1. Locate the game entry in the Ubisoft Connect client in the <kbd><samp>Games</samp></kbd> &rarr; <kbd><samp>Installed</samp></kbd> tab.
2. Right-click on the game entry, select <kbd><samp>View game details</samp></kbd>.
3. Click on <kbd><samp>Properties</samp></kbd>, then on <kbd><samp>Open folder</samp></kbd> in the <kbd><samp>Local files</samp></kbd> section.
   {% include figures/image.html thumbnail="/assets/img/setup/uplay.jpg" %}
4. An Explorer window will open, revealing your game directory. You'll want to put your mod files here.

## EA App

1. Locate the game entry in the EA App client in the <kbd><samp>Installed games</samp></kbd> tab.
2. Click on <kbd><samp>Manage</samp></kbd> &rarr; <kbd><samp>View properties</samp></kbd>.
3. Click on <kbd><samp>BROWSE</samp></kbd> in the <kbd><samp>Install location</samp></kbd> section.
   {% include figures/image.html thumbnail="/assets/img/setup/ea-app.jpg" %}
4. An Explorer window will open, revealing your game directory. You'll want to put your mod files here.

## Retail (disc)

If you've installed the game with a traditional installer from the disc, you probably know where the game is installed.
If not, it's easiest to locate it by following either its Desktop shortcut or the Start Menu shortcut:

1. Locate the game shortcut on Desktop or the Start Menu. Usually, it's easiest to locate the shortcut in the Start Menu by typing the game name.
2. Right-click the located shortcut and select <kbd><samp>Open file location</samp></kbd>.
    * On Windows 10, selecting this option on the Start Menu shortcut might take you to the location of the shortcut, not the game's executable
      (easily identifiable by `Start Menu` in the path). If that happens, right-click the shortcut and select <kbd><samp>Open file location</samp></kbd> from the context menu.
3. An Explorer window will open, revealing your game directory. You'll want to put your mod files here.

# Extracting the mod files
_This section assumes that you don't use WinZIP, WinRAR or 7-Zip and instead refers to the tools included in Windows._
_If you use any of these third-party file archivers, I assume you know how to extract the archives._

1. Right-click on the mod's archive (`.zip` file), select <kbd><samp>Extract All...</samp></kbd>.
2. Set the Destination folder to the game's directory you have previously located and click <kbd><samp>Extract</samp></kbd>.
   {% include figures/image.html thumbnail="/assets/img/setup/extract-all.jpg" %}
    If a prompt saying '<samp>The destination has X files with the same names</samp>' shows up, select <kbd>Replace the files in the destination</kbd>.
3. Files will be extracted and the extracted files will appear in the game directory.
   {% include figures/image.html thumbnail="/assets/img/setup/mod-files.jpg" %}

# Configuration
_This section is applicable only to select downloads._

1. Locate the game directory and the mod's configuration file -- if the mod has a configuration file,
   it has the same name as the mod's `.asi` file and has a `.ini` extension. If you have file extensions hidden,
   it might appear without one.
2. Double-click the file to open it in a text editor of choice -- typically Notepad.
3. Make the necessary changes as instructed by individual mod's configuration files, and save the file.

# Proton/Wine {#proton-wine}
_This section is applicable only when installing mods on a Linux system._

**If you are using [Proton version ≥ 10.0-1](https://github.com/ValveSoftware/Proton/wiki/Changelog#:~:text=Added%20support%20for%20game%20mods%20that%20load%20via%20custom%20dinput8.dll.), the following steps are not needed.**

In order to enable patch loaders, you might need to perform a DLL override in your Wine prefix.  
For example, when the patch has a file named `dinput8.dll`, you need to tell Wine explicitly that it has to be used; otherwise, the default Wine built-in replacement will be loaded, ignoring the custom mod DLL (a list of built-in Wine DLLs can be consulted [here](https://github.com/wine-mirror/wine/tree/master/dlls); anything not on that list does not need a DLL override).  
There is more than one way to achieve it.  

1. The `WINEDLLOVERRIDES` environment variable lets you temporarily specify DLL overrides. It can be used from the command-line as well as in Steam's game launch options.
   For the command-line, simply prepend the usual start command with `WINEDLLOVERRIDES="dinput8=n,b"`. For Steam, head to game's properties
   and set `LAUNCH OPTIONS` to `WINEDLLOVERRIDES="dinput8=n,b" %command%`.
   {% include figures/image.html thumbnail="/assets/img/setup/steam-wine-dll-override.png" %}
2. The `winecfg` tool allows the user to make a permanent override for a specific Wine prefix. To do that, you need to locate Wine prefix you wish to modify.
   Then, run:
   ```
   WINEPREFIX="$HOME/path/to/your/prefix" winecfg
   ```
   Select <kbd><samp>Libraries</samp></kbd> tab and fill the combo box with the name of the library you wish to override and hit <kbd><samp>Add</samp></kbd>.
   You can verify that it has been added to the list below with `(native, builtin)` suffix. Then close the window with the <kbd><samp>OK</samp></kbd> button.
   {% include figures/image.html thumbnail="/assets/img/setup/winecfg-dll-override.png" %}  
   For Proton, including games downloaded via Steam, install [Protontricks](https://github.com/Matoking/protontricks), select the game you wish to modify, then click <kbd><samp>OK</samp></kbd> on `Select the default wineprefix` and select `Run winecfg`. Afterwards, repeat the steps explained above.

More documentation about Wine DLL overrides can be found at the [Wine User's Guide](https://gitlab.winehq.org/wine/wine/-/wikis/Wine-User's-Guide#dll-overrides).

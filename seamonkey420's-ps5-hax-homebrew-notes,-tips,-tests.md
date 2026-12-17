Welcome to the seamonkey420-ps5-tips wiki!

This is just a page of my notes and tips and guides on doing things w/the ps5 and jb.

## Basic Overview and YT Guide (modded warfare):
https://www.youtube.com/watch?app=desktop&v=HqF1rmvA2iE&t=400s&pp=0gcJCUEMAYcqIYzv&ra=m

## PS5 JB Step By Step (general):
1. Go to PS5 Settings, disable all Software Update feature while in Standby and auto downloading.
    1. Clear Cookies and Website Data
    2. Be sure other auto upload of save data or downloads is disabled too!
2. Setup Network connection (Wifi or Wired)
    1. Be sure to change DNS Servers to Manual, and use both of these addresses:
    * 45.56.67.85  and 62.210.38.117
3. Open the PS5 User guide in Settings to open JB menu
4. Click on Jailbreak.  It will load some ELF files and hopefully bring you back to the main Jailbreak / Payload page.
    1. If PS5 freezes or nothing happens after a few minutes, restart PS5 and try again.
5. Click on the Payload option now. 
6. Install these payloads:
    1. PS5 Payload Manager
7. This will now load the Payload Manager
    1. Go to Manage Payloads, download these ones:
        * Webkit Autoloader Installer
        * elfdr (needed for ps5upload, put above it in order of autoload)
        * ps5upload
        * kstuff lite / kstuff-ng (using this w/11.20)
        * ShadowMountPlus (needed for emulators to have usb0/1 access)
        * nanodns (blocks psn updates, sony servers, etc; set local dns to 127.0.0.1 for network)
        * (prev used, old)
        * elf arsenal (only needed for remoteplay/psn id registering, use ps5upload method instead)
        * a53_ppr_install_fast.elf (hard to find, needed or else games will not load; go blank screen and freeze ps5; not needed this after i reset my ps5!!! prior to did not need this, must have had a legacy digital license or something?? 11/7/26, as of 12/17 not using at all, other payload must handle?)
    2. Go to Autoload section
        1. Enable Autoload for:
            1. elfdr
            2. kstuff-ngS
            3. ShadowMountPlus
            4. nanodns
            5. ps5upload helper
            6. prospero patcher
    3. Go back to Dashboard 
        1. Install Webkit Autoloader Installer
        2. This will add homescreen item in Media to load jailbreak! App name: Webkit Autoloader
8. PS5 is now jailbroken w/webkit autoloader locally installed!
9. Use Prospero store / Recomp store for apps/emulators/utilities
10. Use the Webkit Autoloader app to re-enable JB after reboot.  Do not need to rerun after suspending PS5.

## Installing/Loading Games (best way):
* Download ps5upload pc/mac app
* Upload apps or games via PS5upload app
* Ideally convert to pkg to save space and to maintain load speeds!
    * use PS5 Dump Forge: https://github.com/quer3q/ps5-dump-forge/releases 
    * use the stream and install option to avoid saving the pkg file to the ps5 in PS5Upload

## Payloads / Apps Installed on PS5:
* ps5upload - best way to manage ps5 via mac/pc/web app, use helper app from: https://github.com/phantomptr/ps5upload
* kstuff lite - tools to load backups, homebrew (required)
* ShadowMountPlus - needed to mount backups/bypass license (required)
* elfdr - used with ps5upload, put above ps5upload in autoloader options
* prospero store - preinstalled w/JB, app / homebrew store (required)
* elf arsenal - psn id / remoteplay fixer (only needed one time??)

## Remote Play Setup/Activating PSN ID:
* Restore account id and info in PS5Upload
* To get remoteplay working, need to use PXPlay client and setup efl-arsenal on ps5
* Install the elf-arsenal payload: https://github.com/aloksaurabh/elf-arsenal	
* Offline Activation: add hex id of real psn one and hit Activate. 
* Reboot PS5
* Load up and then in PS5Upload, go to accounts and activate and sign-in account
* Reboot PS5
* Re-pair using the account id for pxplay.


## [My Emulator Notes (Dec 2026)](https://github.com/seamonkey420/seamonkey420-ps5-tips/wiki/My-Emulator-Notes)

## [No Man's Sky Save File Transferring](https://github.com/seamonkey420/seamonkey420-ps5-tips/wiki/No-Man's-Sky-Save-Data-Transferring-from-Steam-to-PS5-JB)

## TEST: Trying to get updates for games 
## (macos, nov 2026, not working on ps5 yet):
-- https://theghostonline.dev/theghostonline/PS5-Game-Updater
1. Install Homebrew and also Curl
2. get fetchpkg and extract file for a folder
3. we will use this website to get the json files (CRC links): https://www.prosperopatches.com/
4. find game on website, then the patch. click on patch title.
5. right click on CRC and copy link. remove the .crc extension and use .json
6. in terminal where fetchpkg is installed, use a command like such: ./fetchpkg http://url-to-the-json.json/
7. it will download then merge the patch into a pkg we can then install via ps5upload
8. NOTE: so far the updates i've made have locked the game. looking into possible backport requirements (i'm on 11.20 firmware)

## Game File Formats Explained:
## per reddit post 

1. Best option overall
If your firmware is 11.60 or lower, use FPKG (.pkg).
You get native performance, but games need to be installed on the internal SSD (or internal M2).

2. If you're on newer firmware or don't have enough internal storage
Packs:
* zstd (in Folder) - The newest pack format. Performance and game size are close to FPKG. 
* lz4 (in Folder) - Another pack format with decent performance, but significantly larger file sizes. 
Images:
* exfat - The king of compatibility. Runs almost any game. 
* ffpfsc - Can compress games well, but performance is poor. You're better off using zstd, which offers even better compression without sacrificing performance. 
* ffpkg / ffpfs - Can be used similarly to exfat, but aren't really necessary in practice (nice to have, though). 

The rule of thumb:
* Firmware 11.60 or lower → FPKG 
* Anything newer → zstd or lz4 packed in Folder 
* exfat is also a solid option, especially for older games (and you can pack zstd or lz4 into it) 

Most other formats are just a rabbit hole that'll have you spending hours troubleshooting why game X isn't working or is broken.
Tool recommendation:
Here's a tool that can help you work with zstd (a relatively new format): https://github.com/quer3q/ampr-emu-ng


## TEST: Having extended storage partition and exfat partition (homebrew/roms) on one harddrive

Currently am testing partitioning 2tb external drive into two partitions. first partition used in ps5 as extended storage for ps4 games, 2nd partiton used for homebrew, roms, recomps, etc.

Results: 
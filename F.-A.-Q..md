## How do I run this?
Download the latest build from https://drewol.me/Downloads/Game.zip or the last stable release from https://github.com/Drewol/unnamed-sdvx-clone/releases

Unzip the files and run `usc-game.exe` inside the zip.

## How do I get songs?
Check out https://www.reddit.com/r/kshootmania/wiki/gettingsongs

## How do I update to the newest version
Run `updater.exe` in the game folder

## How do I install and use skins?
Download the skin you want to use and drop it into the skins directory. Then in-game open the settings screen, open the game dropdown, and change the selected skin dropdown.

## My lasers for the skin I'm using are very wide
Old skins may be using outdated shaders. Try copying `shaders/laser.fs` and `shaders/laser.vs` from the default skin into the broken skin.

## I get an error "cannot open collectiondialog.lua: No such file or directory"
Old skins may be missing a script file. Try copying `scripts/collectiondialog.lua` from the default skin into the broken skin.

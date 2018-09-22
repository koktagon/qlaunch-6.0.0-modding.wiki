OI MATE, SO YOU WANNA THEME 6.0.0 QLAUNCH?
WELL DON'T LET ME STOP YE!

what you need:
hactool
prod.keys (needs the newer 05 keys as well, not gonna provide you lol)
sarc_tool
HxD
NintendoSDK Firmware for NX 6.0.0-5.0 (specifically the 33dd03103f1ac6a50e13d27ce5e00b2f.nca)

1. extract the NCA with hactool (`hactool -k prod.keys --exefsdir=qlaunch/exefs --romfsdir=qlaunch/romfs 33dd03103f1ac6a50e13d27ce5e00b2f.nca` (make sure a qlaunch folder is already present and replace / with \ if you are on Windows))
2. go into romfs/lyt and you will see a bunch of szs files such as ResidentMenu, Flaunch, etc. Here what each szs means (information incomplete):
Flaunch.szs = all titles
Notification.szs = news
Interrupt.szs = error messages
Set.szs = settings
Entrance.szs = lock screen
ResidentMenu.szs = home screen
2.1. extract the szs files you wish to theme using sarc_tool (`sarc_tool main <file name>.szs`)
3. navigate into your extracted szs, then into bflyt, open the bgNml.bflyt in HxD
4. scroll down to 00000250 and you should see a line of FFs that wrap to 260
5. change these values with whatever HTML color codes you wish, order is like this: top left color (3 FF blocks), top left alpha (one FF block), top right color (3 FF blocks), top right alpha (one FF block), bottom left color (3 FF blocks), bottom left alpha (1 FF block), bottom right color (3 FF blocks), bottom right alpha (1 FF block). (DO NOT MODIFY ANYTHING ELSE, YOU MIGHT END UP WITH A BROKEN FILE)
6. save, move the .bflyt.bak file somewhere safe, repack the szs (`sarc_tool main -little -compress 9 -o <file name>.szs <folder name>`)
7. insert your Switch microSD in your computer and copy your szs files into one of these directories, depending on your CFW: sd:/ReiNX/titles/0100000000001000/romfs/lyt/ or sd:/atmosphere/titles/0100000000001000/romfs/lyt/
8. create an empty file in the 0100000000001000 folder named fsmitm.flag (for Windows, make sure show file extensions is turned on and create a new text document, name it fsmitm.flag, for macOS and Linux, simply cd into your 0100000000001000 folder from terminal and enter `touch fsmitm.flag`)
8.1. make sure fs_mitm.kip and pm.kip are present in your modules folder (for Atmosphère, that's sd:/modules/newfirm/ if using TomGER sdfiles which I highly recommend, for ReiNX that's sd:/ReiNX/sysmodules/)
9. insert microSD back into Switch and boot your favorite CFW
10. ???
11. profit

you done know.
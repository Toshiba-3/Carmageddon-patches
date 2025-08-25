# **A few Carmageddon '95 patches**

Those are just a few patches (delivered as *IPS* patches) for Carmageddon 1 and Splat Pack by either me, QTZ or hifi. They are archived here to avoid getting lost or in case they might be of use to someone.

These patches can only be applied on the old Windows executables "CARM95.EXE" that shipped with some releases of the game.
Specifically:
* CARM95.EXE - Found in all ***UK*** Splat Pack releases (internal date is november '97) 1,281KB, MD5 B83B819EFF5AC164610B2407EDEA8166
* CARM95.EXE - Found only in the ***UK*** Max-Pack, on the Carma 1 disc (date is december '97) 1,281KB too, MD5 03F637A5E9719FE609924B65C053E001

Use programs such as LunarIPS to apply an IPS patch file to the executable. I know these are usually meant for ROMs, but well it does the job here too and that's what I had handy.

These were made for the Meld Pack project which aimed at merging properly Carmageddon 1 into the Splat Pack to form one big game. I eventually stopped generating these patches as the hacks became way more involving and there were so many of them. (Full changelogs for the Meld Pack project can be found [in its release topic](https://www.cwaboard.co.uk/viewtopic.php?t=19789) at the CWA board)

Those little hacks were first started by hifi a long time ago, then he and Errol thaught me how to do it myself. Thanks, guys :)


## **Details per patch**

* *95PATCHES-C1MP folder*: the patches meant for the UK C1 executable (from the Max-Pack).
* *95PATCHES-SP folder*: the patches meant for the UK SP executable.
* *95EXECS-REFS.7z*: a collection of C1 and SP CARM95.EXE, for science.

* *actionreplay_disabled*: disables AR. That can make the game more stable and use less memory.
* *always_hires(hifi)*: only runs in 640x480
* *always_humans*: skips the password thing
* *always_zombies*: same but sticks to zombies
* *hires-lores_swapped(qtz)*: hires (640x480) as default instead of 320x200
* *noCD*: prevents the CD check
* *15tracks*: makes the game seek for 15 music tracks instead of 7. SOUND.TXT must be modified and more tracks must indeed be present.
* *1280X720X8*: runs the game in HD resolution
* *1920X1080X8*:  runs the game in FullHD resolution
* *BrMemFree-skip-gModel_geometry_space*: fixes a bug making the game moan about bad crush datas (the Mini or some addon cars)
* *censored_mode*: not sure, probably like always_zombies but for the Splat Pack?
* *gNumber_of_Racers-48*: this fixes a bug where saving the game with too many addon cars installed corrupts the savefile and resets the difficulty level.
* *ignorePartsShopRecommended*: skips the very annoying dialog before a race telling you to upgrade the APO
* *MP-1280X720(hifi)*: same as above but older hack
* *MP-1920X1080(hifi)*: idem
* *noDoPSPowerupHeadups(APO)*: hides the APO bits from the HUD
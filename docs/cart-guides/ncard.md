---
title: N-Card & Clones
---

![N-Card](../images/ncard.png){ align=right width="115"}
# N-Card & Clones
## dsgba.com

!!! info "Cart Info"

    The N-Card stores games and saves on the cart itself. You don't need a microSD card. These instructions also cover the DS Linker, DS Fire Link, Ultra FlashPass EX, NeoFlash MK5 and Ultra N-Card.

    If your cart always starts the same game, see the [bootleg cart conversion guide](../tutorials/ncard-conversion.md).

### Setup Guide:

=== "DSi / 3DS (nrioTool)"

    Use this method on a modded DSi, DSi XL, 3DS or 2DS. nrioTool includes XuluMenu.

    1. Download and extract [nrioTool.zip](https://github.com/ApacheThunder/nrioTool/releases/latest/download/nrioTool.zip).
    1. Copy the `nrioFiles` folder and your `.nds` games to the root of your console's SD card. Keep any existing backups in `nrioFiles`.
    1. Copy the launcher for your console to the SD card root.

        - **DSi / DSi XL** — `nrioTool.nds`
        - **3DS / 2DS** — `nrioTool.cia`

    1. With the console off, insert both cards. On DSi, launch `nrioTool.nds` from your homebrew menu. On 3DS, install `nrioTool.cia` with FBI and open it from the HOME Menu.
    1. Select **Check Cart** and press **A** for [Guided Setup](https://github.com/ApacheThunder/nrioTool/blob/main/docs/update-and-format.md#guided-setup). Back up your files and saves before updating. **Formatting erases the cart.**
    1. Choose **Install XuluMenu** when prompted. nrioTool backs up the stock menu to `DSYSTEM/XMENU.BAK` automatically. If you already have a working uDisk 1.45 setup, you can keep your firmware.
    1. Open **File Browser**. On **SD Card**, highlight a game, press **X** and select **Copy**.
    1. Press **L** or **R** to switch to **N-Card**. Press **X**, select **Paste here** and confirm with **A**.

=== "DS / DS Lite (USB Writer)"

    You'll need a Slot-2 USB writer and a working N-Card.

    1. With the DS off, insert the N-Card and the writer. Connect the writer to your computer.
    1. Start the N-Card and select **USB uDisk** if prompted. Open the new drive on your computer.
    1. **Optional – Install XuluMenu on uDisk 1.45.** Skip this step to keep your current menu.

        - Save a copy of the original stock `xmenu.dat` on your computer.
        - On the N-Card, copy the stock file into `DSYSTEM` and rename the copy to `XMENU.BAK`. Verify that `DSYSTEM/XMENU.BAK` matches the original. **Keep any existing backup.** If XuluMenu is already installed, don't use it as the stock backup.
        - Extract `xmenu.dat` from [XuluMenu.zip](https://github.com/ApacheThunder/XuluMenu/releases/latest/download/xulumenu.zip) to the root of the N-Card, replacing the root file.
    1. Copy your `.nds` files to the root of the N-Card or a folder of your choice.
    1. Eject the drive, turn off the DS and remove the writer. Start the N-Card and select a game.

=== "GodMode9i"

    To copy games to a working cart without changing its menu, use [GodMode9i](https://github.com/DS-Homebrew/GodMode9i/releases/latest) on a modded DSi or 3DS.

    1. Copy your `.nds` files to the console's SD card.
    1. With the console off, insert the SD card and N-Card. Turn it on and launch GodMode9i.
    1. Open `[sd:]`, mark your games with **L** and press **Y** to copy them.
    1. Press **B** to return to the drive list. Open `[fat:]` (the N-Card) and choose a folder.
    1. Press **Y** and select **Copy Files**.

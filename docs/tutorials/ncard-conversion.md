---
title: Converting Bootleg Games into an N-Card Flashcart
---

![Back of an N-Card bootleg](../images/ncardbootlegback.jpg){ align=right width="115"}
# Converting Bootleg Games into an N-Card Flashcart

!!! info "Cart Info"

    This guide is for N-Card clones that start a single game. Look for **ASIC** or **ASNAND** near the pins on the back. The label alone can't identify the hardware.

    If your cart already opens a file browser, follow the [N-Card setup guide](../cart-guides/ncard.md) instead.

!!! warning "Back up the original game and save first"

    Conversion can overwrite the game. Formatting erases the cart's files and saves. Keep your DSi plugged in and leave the cart inserted during writes.

### Before You Start

1. Download and extract [nrioTool 2.3](https://github.com/ApacheThunder/nrioTool/releases/download/2.3/nrioTool.zip). Copy `nrioTool.nds` and the `nrioFiles` folder to the root of your DSi SD card.
1. With the DSi off, insert both cards. Launch nrioTool from the SD card and select **Check Cart**. Continue with conversion only if you see `Direct boot DS ROM found.`

    !!! tip "Already have stock safe mode?"

        If **Boot tables** shows **Stock safe mode** as the primary entry, skip conversion. For DSi compatibility, nrioTool can prepare the patch from the cart itself. **No separate ROM is required.**

        [Back up block 0](https://github.com/ApacheThunder/nrioTool/blob/2.3/docs/diagnose-and-back-up.md) first. Then choose **Utility Menu → Recovery → Advanced NAND tools → Patch safe mode for DSi**. Follow the prompts and wait for verification.

        If you need to replace a damaged safe-mode ROM, see the [recovery downloads by ARM9 CRC and ARM7 code](https://github.com/nextcode4u/DLDI-REA-Decomp/tree/main/n-card/recovery/safe-mode). For single-game conversion, use the downloads below.

1. Under **Dump Cart Data**, choose **Dump bootleg SRL** if available to back up the original game.

    - **Optional:** For a complete copy of the cart's flash memory, choose **Full NAND dump to DSi SD**. You can skip this step and still convert the cart.

1. Open **Utility Menu → Recovery → Back up SRAM (read only)** and press **A** to capture the active 256 KiB of save memory. This skips NAND save banks. Check your backups before continuing.

### Conversion Guide

=== "nrioTool 2.3"

    nrioTool includes uDisk 1.45. For a direct-boot cart, you also need one DSi-patched safe-mode file.

    1. In **Check Cart**, press **Right** to reach **Boot spare check** (page 5/7). Scroll down with the D-pad and check **ARM7 p1**, **ARM7 p4** and **ARM7 p5**.
    1. Download **only the file matching all three entries**. Both files have the same name.

        - `1918027E match` — [Download safe-replacement.nds for 1918027E](../assets/ncard/1918027E/safe-replacement.nds){ download="safe-replacement.nds" }
        - `1118027E match` — [Download safe-replacement.nds for 1118027E](../assets/ncard/1118027E/safe-replacement.nds){ download="safe-replacement.nds" }

        If the entries differ, are unreadable or show another value, stop. Don't choose by cart name or capacity. A match alone doesn't guarantee compatibility.

    1. Power off the DSi. On your computer, put the downloaded file in the SD card's `nrioFiles` folder. The full path should be `sd:/nrioFiles/safe-replacement.nds`.
    1. Reinsert the SD card, launch nrioTool and open **Utility Menu → Recovery → Advanced NAND tools → Preview cart conversion**.
    1. Look for `All checks passed. No writes.` If the preview fails, stop and check `nrioFiles/CONVERSION-PREVIEW.TXT`.
    1. Press **B** to return to **Advanced NAND tools** and choose **Convert direct-boot cart**. Review the backup location and changes. Hold **L + R** and press **A** to confirm. Wait for `All rewritten blocks verified.`
    1. Press **A** for setup. Keep existing files if offered. If no FAT map was found, choose **Review Quick Format 64 KiB** only after verifying your backups. **Formatting erases all files and saves.**
    1. After formatting, choose **XuluMenu and restore files**. If you kept an existing filesystem, choose **Install XuluMenu** from the main menu. Wait for verification before restarting the cart.

    !!! tip "Keep your conversion backup"

        Keep the `nrioFiles/region-NNN` folder on your SD card. **Restore saved conversion** can undo the boot changes. It can't recover files erased by formatting.

=== "Unlaunch (Original Method)"

    This method requires a DSi or DSi XL with [Unlaunch](https://dsi.cfw.guide/installing-unlaunch.html). It installs stock XMenu and **erases the cart**. You can't use this method on a 3DS.

    1. Copy [GodMode9i.nds](https://github.com/DS-Homebrew/GodMode9i/releases/download/v3.7.0/GodMode9i.nds) and the extracted [N-Card Conversion](../assets/N-Card-Conversion.zip) folder to the root of your DSi SD card.
    1. Hold **A + B** while powering on the DSi. In Unlaunch, highlight `N-Card Conversion/uDisk.nds` and hold **Start + Select** while launching it.
    1. Choose **FULL FORMAT**. Wait for `please copy xmenu.dat to card!` before powering off.
    1. Open GodMode9i. In `[sd:]/N-Card Conversion`, highlight `autorun1.nds` and press **Y**. Press **B** to return to the drive list, open `[fat:]`, press **Y** and choose **Copy files**.
    1. Restart into Unlaunch. Launch `uDisk.nds` without holding any buttons and press **A** to update.

        !!! warning "Only for the original conversion package"

            The bundled updater stops at **88%**. Wait several seconds at that point before powering off. Never use this percentage as a stopping point in nrioTool.

    1. In GodMode9i, mark `DSYSTEM` and `xmenu.dat` in the conversion folder with **L**. Copy both to the root of `[fat:]` as before.
    1. On `[fat:]`, select `autorun1.nds`, press **X** and confirm deletion with **A**. Restart the cart and check that XMenu opens.

### Testing the SRAM Battery

The battery keeps your latest save in memory while the console is off. You can test it without writing to the cart.

1. In nrioTool, open **Utility Menu → Saves → SRAM battery check**. Press **A** to save a reference copy to the SD card. If the data is blank or unstable, the test can't start.
1. Power off, remove the cart and note the time. Try an hour first, then overnight.
1. Reinsert the same cart and launch nrioTool directly from SD without starting a game or cart menu. Return to **SRAM battery check** and press **X** to compare. A match confirms the save survived that interval.

[Copy games to your N-Card :octicons-arrow-right-16:](../cart-guides/ncard.md){ .md-button }

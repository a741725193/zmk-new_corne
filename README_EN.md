## Firmware update and flashing instructions

To reduce Bluetooth latency, the keyboard requests a 7.5 ms connection interval first, then 11.25 ms and 15 ms if needed. The host determines the actual interval. Both press and release debounce default to **3 ms**. Hold MO1 on the left half for 3 seconds to see the negotiated interval and peripheral latency (P) on the left display. Release MO1 to return to the normal screen.

**Back up your custom keymap and settings first.** Resetting clears saved settings and Bluetooth pairings. To apply the new defaults, use one firmware package for your model and branch and follow these steps in order.

1. Flash the same `settings_reset` firmware to each half. Wait for both resets to finish.
2. Flash the file containing `left` to the left half and the file containing `right` to the right half.
3. Restart both halves, forget the old pairing on your computer or phone, and pair again. Keep debounce at 3 ms when restoring custom settings.

You can now remap keys over Bluetooth in **DYA Studio**. Bluetooth transfers are slower, so loading and saving settings can take longer. Wait for each operation to finish before disconnecting. **For faster editing, connect the left half via a USB data cable.**

---

## DYA Studio over Bluetooth

1. Pair the keyboard, select Bluetooth output and choose Bluetooth in [DYA Studio](https://studio.dya.cormoran.works/). Neither USB nor BLE requires an unlock key.
2. The left central advertises for 60 seconds when BLE becomes the active output. To advertise again, hold left L1 and tap **C**. This replaces the transparent C binding on L1. An existing session can continue after the window ends.
3. Firmware rejects Studio profile changes over BLE. The page may show a failed switch. Select USB output and connect Studio over USB to switch profiles from the page. Hardware profile keys still work. Save before switching.

Use trusted hosts only. The timer controls discovery and does not lock the editor.

---

# Debounce Adjustment

**Last updated: 2026/12/22**

The default debounce value is **3 ms** and can be adjusted from **1 to 20 ms**. **A smaller value lowers key response latency, but places higher demands on the mechanical performance of the switches**: noisy or slow switches may chatter, double-type or miss presses at very low values, in which case the debounce time should be increased; with good switches you can try 1–3 ms. The value is persisted across reboots and synced to both halves.

### With keys (layer 1)

- Hold layer 1 with `&mo 1`.
- On layer 1, the default-layer **Ctrl** position (leftmost key of the bottom alpha row) is `Debounce -` (1 ms down per press).
- The default-layer **Win** position (first left thumb key) is `Debounce +` (1 ms up per press).
- Values clamp at 1 ms and 20 ms. `Debounce -` and `Debounce +` also appear under the Misc category in DYA Studio's keymap editor.

### With DYA Studio

1. Flash the firmware with this feature and connect the keyboard over USB or Bluetooth.
2. Open DYA Studio and go to the **Settings** tab.
3. Expand **Advanced Settings** below Power Management.
4. Expand the `debounce` section and edit `ms` (1–20). The value is written to RAM first.
5. Click **Save** in the `debounce` section to persist it to flash; **Discard** reverts unsaved edits and **Reset** restores the default 3 ms.
6. If the list is empty, click **Reload** in Advanced Settings. If `debounce` is still missing, make sure the latest firmware with the registered `debounce` custom subsystem is flashed.

> The `debounce` section has Central / Peripheral sources. Editing Central or using the keys syncs to the other half automatically; editing only Peripheral changes the peripheral half alone.

---

- [Chinese](README.md)
- [English](README_EN.md)

# 睫毛外设 (Eyelash Peripherals) Corne ZMK Repository

**This keyboard is not the same as [foostan's Corne](https://github.com/foostan/crkbd). It will not work with standard `corne` firmware.**

![Photo of Eyelash Peripherals Corne](https://ae01.alicdn.com/kf/Sa797fee25edd44248fbfdb0e13d44e00B.jpg)

If you need a 3D model of this keyboard, email `380465425@qq.com`.
2025.8.22 update the soft off.When you press the keys Q, S and Z simultaneously and hold them for 2 seconds, the keyboard will enter a deep sleep state and cannot be awakened by pressing the keys. This function can be used when carrying it outside. The activation method is to press the reset switch once.This month, I also updated the ultra-thin versions of the corne and sofle cases. The frame and base plate have been thickened, and the opening of the reset switch has been adjusted, so that the reset switch can be easily pressed. At present, we are still conceptualizing how to design the shell with an inclined bracket.If you have carefully examined a PCB, you will notice that there are reserved interfaces for expansion IO. I wonder if anyone has been able to utilize them,I will try it！

2025/8/22
update the soft off.When you press the keys Q, S and Z simultaneously and hold them for 2 seconds, the keyboard will enter a deep sleep state and cannot be awakened by pressing the keys. This function can be used when carrying it outside. The activation method is to press the reset switch once.
This month, I also updated the ultra-thin versions of the corne and sofle cases. The frame and base plate have been thickened, and the opening of the reset switch has been adjusted, so that the reset switch can be easily pressed. At present, we are still conceptualizing how to design the shell with an inclined bracket.If you have carefully examined a PCB, you will notice that there are reserved interfaces for expansion IO. I wonder if anyone has been able to utilize them,I will try it！
The GIF animations on the right-hand keyboard screen have been removed, which will significantly reduce the power consumption of the right-hand keyboard.

-2026/6/22
The keyboard now supports key remapping via DYA STUDIO. Chinese users should contact the seller to obtain the Chinese version of the DYA STUDIO installer. This PC software offers better key remapping functionality than ZMK Studio. Website: https://studio.dya.cormoran.works/ https://studio.dya.cormoran.works/

## Instructions

1. [Fork this repository](https://docs.github.com/en/get-started/quickstart/fork-a-repo#forking-a-repository).
2. [Click the **Actions** tab and make sure the workflow is enabled](https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-workflow-runs/disabling-and-enabling-a-workflow#enabling-a-workflow).
3. Make sure the `eyelash_corne` project in [`config/west.yml`](config/west.yml) still works. The `boards/arm/eyelash_corne` folder will be downloaded from this URL.
4. If there is still a `boards/arm/eyelash_corne` folder in your fork, delete it.

**If you already have a ZMK config repository, [you can add this one as a module instead of forking](https://zmk.dev/docs/features/modules#building-with-modules).**

## Keymap Diagram

![Diagram of config/eyelash_corne.keymap](keymap-drawer/eyelash_corne.svg "generated by @caksoylar's Keymap Drawer")

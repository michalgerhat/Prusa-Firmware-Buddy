# About this fork

This is an unofficial fork of [Prusa-Firmware-Buddy](https://github.com/prusa3d/Prusa-Firmware-Buddy), the firmware of the Original Prusa 32-bit printers.
It is not made, endorsed or supported by Prusa Research.
For problems with this firmware, open an issue here, not with Prusa support.

It is meant for Original Prusa MINI/MINI+ owners who modified their printer: a different bowden tube, a direct-drive conversion, or a different extruder motor.
The stock firmware fixes these values at build time, so such printers needed a custom build or G-codes resent after every boot.

The firmware is provided as is, without any warranty (see [LICENSE.md](LICENSE.md)).
Wrong values can grind filament, jam the extruder or overheat the motor.

## What it adds

All settings are in the **Experimental settings** menu.
To open it, go to **Settings** and hold the knob pressed.
Leave the menu with **Save and return**, confirm, and the printer reboots with the new values.

These menu items have no translations yet: they show in English in every language.

### Bowden length (MINI)

The length the filament travels from the extruder gears to the nozzle during a load.
The stock firmware uses 320 mm.

- Range: 0 to 900 mm.
- Set **0 mm** for a direct-drive extruder: loading then pulls the filament into the gears and purges, without the bowden fast load.
- Unloading pulls back the bowden length plus 80 mm, as the stock firmware does (400 mm for the stock 320 mm).
- It applies to filament load, unload, change (M600) and autoload.
- **Reset bowden length** returns it to 320 mm.

An `M603` G-code still overrides it until the next reboot.

### Extruder current

The RMS current of the extruder motor, for an extruder with a different motor.
The stock MINI uses 400 mA.

- Range: 0 to 957 mA, the full scale of the driver.
- **0** (shown as *Default*) keeps the firmware default.
- **Reset currents** returns it to the default.

Stock firmware offers this item only in debug builds, and `M906` does not survive a reboot.
Here the value is stored and applied at every boot.
A higher current makes the motor and its driver hotter: raise it only as far as your motor is rated for.

### Move menu with custom E steps/mm

When you set your own extruder steps/mm, the **Move axis** menu feeds exactly the length you enter.
The stock firmware scales it for the stock extruder, which makes a recalibrated extruder feed less than asked.
On the MINI this changes nothing, since its stock calibration needs no scaling.

## Download

Each release on the [Releases](../../releases) page has one file per language.
The MINI has too little memory for all languages at once, so each file holds English and one other language:

| File | Languages |
|---|---|
| `mini_*.bbf` | English |
| `mini-en-cs_*.bbf` | English, Czech |
| `mini-en-de_*.bbf` | English, German |
| `mini-en-es_*.bbf` | English, Spanish |
| `mini-en-fr_*.bbf` | English, French |
| `mini-en-it_*.bbf` | English, Italian |
| `mini-en-ja_*.bbf` | English, Japanese |
| `mini-en-pl_*.bbf` | English, Polish |
| `mini-en-uk_*.bbf` | English, Ukrainian |

Versions are named after the official release they are based on, for example `9.2.0+custom-ext.1` for the first release based on official 9.2.0.
Under semantic versioning it counts as equal to that official release, not older, so a tool comparing versions should not offer that release as an update.
The printer shows this version in **Info > Version Info**.

## Installing

These files are not signed by Prusa.
The MINI accepts unsigned firmware only after you break the *appendix* on its board, which cannot be undone.
Follow Prusa's guide: [Flashing custom firmware](https://help.prusa3d.com/article/zoiw36imrs-flashing-custom-firmware).

After that, install the `.bbf` file the same way as official firmware, from a USB drive, as the guide describes.

## Going back to the official firmware

Flash the official firmware the usual way; it needs nothing extra.

- Your other settings and calibrations are kept.
- The bowden length goes back to 320 mm and the extruder current to 400 mA.
  Put back the stock tube and motor first, or the printer will load the wrong length.

If you later return to this fork, your bowden length and current may come back, or may be reset to their defaults.

## Building it yourself

Building works as described in the upstream [README](README.md).
The MINI presets are `mini` and `mini-en-cs` to `mini-en-uk`, for example:

```
python utils/build.py --preset mini-en-de --build-type release --bootloader yes
```

## License

Like the upstream firmware, this fork is licensed under the GNU General Public License v3.0; see [LICENSE.md](LICENSE.md).
The source of every release is the tag of the same name in this repository.

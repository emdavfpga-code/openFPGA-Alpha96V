# Alpha Denshi 68K96V for Analogue Pocket

## Supported games

All three games are confirmed working on physical Analogue Pocket hardware with v0.2.1.

| Game | Arcade version | ROM set |
| --- | --- | --- |
| Gang Wars | World | `gangwars.zip` |
| Sky Adventure | World | `skyadvnt.zip` |
| Super Champion Baseball | US | `sbasebal.zip` |

## Installation

Extract the core release ZIP to the microSD root. Use PowerShell 7 and the source archive’s `Pack-96V.ps1` with your own arcade ZIP and the matching MRA.

```powershell
./Pack-96V.ps1 -Definition "./Sky Adventure.mra" -Archive "./skyadvnt.zip" -Output "./Sky Adventure.rom"
```

Place the packed `.rom` files in `Assets/alpha96v/common/`. Choose **openFPGA → Arcade Multi → Alpha Denshi 68K96V**. Select inserts a coin and Start begins play.

## Credits

Arcade hardware based on Erin Olafson’s Alpha68k MiSTer implementation. See the source archive for component notices and build instructions.

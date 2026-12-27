## Shah65
A custom 65% compact, minimalist, aesthetic & cute mechanical keyboard, Uses RP2040 as the MCU and Kalih Hot-swapable sockets.

65% layout
Hot-Swappable Switches
Middle Type C port
Lock and Snap in fit Case

## Features

- 65% layout with 67 switch positions and hot-swap sockets
- RP2040 controller with USB C connection
- Four-layer PCB with the switch matrix and controller on the same board
- the top and bottom case use a lock and snap fit to avoid case screws
- Kailh style hot swap switch footprints and MX compatible stabilizers

## Design and build

Me chose the 65% layout to keep the keyboard compact. The RP2040 let me put the controller directly on the keyboard PCB.
The plate locate the switches and the top and bottom case lock together with snap feature so the assembly does not rely on case screws.

## Assembly files

- [Full keyboard assembly STEP](<CAD/Assembly 1.step>)
- [PCB and electronic parts STEP](CAD/Shah65.step)
- [Case top STEP](CAD/Top.step)
- [Case bottom STEP](CAD/Bottom.step)
- [Plate STEP](CAD/Plate.step)
- [Existing assembly animation](Blender/animation.mp4)
- [Original Blender project files](Blender/)
- [Fusion derived from Blender files](fusion/)

## Assembly screenshot
<img width="1672" height="941" alt="9bdf4878-26cc-44a0-a75b-3b1c8b9a46c3" src="https://github.com/user-attachments/assets/5528923b-b98a-412d-bb60-c969177c276a" />

### Schematic

![Matrix](/img/image.png)
![MCU](/img/Screenshot%202026-11-23%20043732.png)

### PCB

![PCB](/img/Screenshot%202026-11-23%20043416.png)

### 3D case
Onshape: [Link](https://cad.onshape.com/documents/f1803f145455ec0103fb0303/w/ed14bef00e1f0e3e76f49260/e/63a18fe0a0e5d5b9d507f784?renderMode=0&uiState=6b055399905bbdc01cb6fa95)

![](https://fabricate.hackclub-assets.com/578026c0a380bb3508e10e1d5e8477dd19939e528b074ce0be7e0e1064bc2df1/image-png/image.png)

![](https://fabricate.hackclub-assets.com/54d099bce1feaa8fb9b26a8eacf80ca60a07a9d54258cab1c5b176dad33b172c/image-png/image.png)

![](https://fabricate.hackclub-assets.com/f3787e985fbc78ab7ba6e1753d6697e4f1efb997b06ccb9556ad941f19847f36/image-png/image.png)

![](https://fabricate.hackclub-assets.com/04b65a020d100c997c82698c23eda7597a308aaa28af1afb4336cadbce4cc16a/image-png/image.png)

## Firmware

The firmware source is in [`Firmware/code.py`](Firmware/code.py).

### BOM

| PART | TYPE | QUANTITY | UNIT PRICE (USD) | UNIT PRICE (INR) | LINE TOTAL (USD) | LINE TOTAL (INR) | LINK | VENDOR | FUNDING | NOTES |
|---|---|---:|---:|---:|---:|---:|---|---|---|---|
| Shah65_v2_Y4 | PCBA | 2 | $49.52 | ₹4,599.91 | $99.04 | ₹9,199.83 | [JLCPCB PCBA](https://jlcpcb.com/pcb-assembly) | JLCPCB | Grant | Existing estimate; assemble bottom side; shipping excluded. |
| Akko Botany Switches (Pack of 45) | Part | 2 | $12.91 | ₹1,199.00 | $25.82 | ₹2,398.00 | [Akko Botany switches](https://stackskb.com/store/akko-botany-switch-pack-of-45/) | Stackskb | Already own | Listing price includes GST. |
| Sikakeyb Doubleshot PBT Keycaps (Two-Tone White and Green) | Part | 1 | $23.67 | ₹2,199.00 | $23.67 | ₹2,199.00 | [Sikakeyb keycaps](https://stackskb.com/store/sikakeyb-doubleshot-pbt-keycaps-two-tone-white-and-green/) | Stackskb | Grant | Listing price includes GST. |
| Shipping | Shipping | 1 | $2.00 | ₹185.78 | $2.00 | ₹185.78 |  | Stackskb | Grant | Existing estimate. |
| **Total** |  |  |  |  | **$150.53** | **₹13,982.61** |  |  |  |  |
| **Grant total** |  |  |  |  | **$124.71** | **₹11,584.61** |  |  |  |  |

USD conversions use an exchange rate of $1 = ₹92.89 (2026-12-24). The JLCPCB PCBA price is the existing estimate, not a confirmed quote.

Download the [BOM as CSV](BOM.csv).

### License
[MIT LICENSE](/LICENSE)

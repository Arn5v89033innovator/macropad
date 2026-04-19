# Macropad

A custom-designed 16-key mechanical keyboard PCB for left-hand gaming. It features Cherry MX switches in a 4×4 grid, powered by the Raspberry Pi RP2040 microcontroller over USB-C, with anti-ghosting diodes on every key and a ground copper pour for signal integrity. The entire board was designed in KiCad 7.

---

## Table of Contents

- [Project Description](#project-description)
- [Key Layout](#key-layout)
- [Steps Taken](#steps-taken)
- [Pictures](#pictures)
- [Bill of Materials](#bill-of-materials)
- [Manufacturing Specs](#manufacturing-specs)
- [Firmware](#firmware)

---

## Project Description

The **Macropad** is a 16-key gaming keypad designed to sit to the left of a standard keyboard and give gamers one-hand access to the most commonly used gaming keys — WASD, Shift, Ctrl, Tab, ESC, and hotkeys.

Instead of buying an off-the-shelf keypad, we designed the PCB from scratch. This lets us choose exactly which switches, MCU, and layout we want, and produce a board that is smaller, cheaper, and more customisable than anything available commercially.

The board uses a **4×4 key matrix**, which means only 8 microcontroller GPIO pins are needed to scan all 16 keys. Each switch has its own **1N4148 diode** to prevent ghosting — so pressing multiple keys at the same time always registers correctly.

The brain of the board is the **Raspberry Pi RP2040**, a powerful dual-core 32-bit ARM chip with native USB hardware built in. It connects to a PC via a **USB-C** port and runs open-source **QMK firmware**, which means the key layout can be remapped by the user at any time.

### Key design decisions

- **Cherry MX switches** — industry-standard, widely available, compatible with any MX keycap set
- **19.05 mm grid spacing** — standard MX spacing so the keys feel like a real keyboard
- **RP2040 MCU** — native USB, cheap, powerful, well-supported by QMK and KMK
- **SOD-123 SMD diodes** — small footprint, one per key for full N-key rollover
- **USB-C** — modern, reversible connector for power and data
- **12 MHz crystal** — required by the RP2040 for accurate USB timing
- **GND flood fill on B.Cu** — reduces electrical noise across the whole board
- **Ergonomic board outline** — slightly angled left edge to follow the natural angle of the hand
- **RESET + BOOT buttons** — onboard tact switches so firmware can be flashed without tools

---

## Key Layout

```
┌─────────┬─────────┬─────────┬─────────┐
│   ESC   │    1    │    2    │    3    │
├─────────┼─────────┼─────────┼─────────┤
│   Tab   │    Q    │    W    │    E    │
├─────────┼─────────┼─────────┼─────────┤
│  Caps   │    A    │    S    │    D    │
├─────────┼─────────┼─────────┼─────────┤
│  Shift  │    Z    │    X    │  Ctrl   │
└─────────┴─────────┴─────────┴─────────┘
```

Matrix wiring:

```
         COL0    COL1    COL2    COL3
ROW0  →  ESC      1       2       3
ROW1  →  Tab      Q       W       E
ROW2  →  Caps     A       S       D
ROW3  →  Shift    Z       X      Ctrl
```

---

## Steps Taken

### Step 1 — Research and Planning

Before opening KiCad we planned the full design on paper:

- Decided on 16 keys in a 4×4 grid to cover all essential gaming inputs
- Selected the RP2040 as the MCU — native USB, QMK support, widely used in custom keyboards
- Chose Cherry MX PCB-mount switches and the standard 19.05 mm spacing
- Planned the matrix: 4 rows + 4 columns = 16 keys on only 8 GPIO pins
- Decided every key needs its own diode to support N-key rollover

### Step 2 — Schematic in KiCad

Opened KiCad 7, created a new project, and drew the schematic:

- Placed 16 switch symbols (`Device:SW_Push`) — one per key
- Placed 16 diode symbols (`Device:D`, value = 1N4148) — one per switch
- Wired switch pin 1 of each key to its row net: `ROW0`, `ROW1`, `ROW2`, `ROW3`
- Wired switch pin 2 through its diode to its column net: `COL0`, `COL1`, `COL2`, `COL3`
- Added the RP2040 symbol (`MCU_RaspberryPi:RP2040`) and connected all ROW/COL nets to GPIO pins
- Added the USB-C connector symbol and wired `USB_D+`, `USB_D-`, `VBUS`, `GND`
- Added power symbols: `+3.3V`, `+5V`, `GND`
- Added 4× 100 nF decoupling capacitors and 1× 10 µF bulk capacitor near the MCU VCC pins
- Added a 12 MHz crystal on the RP2040 XTAL pins
- Added RESET tact switch (pin connected to RUN pin of RP2040)
- Added BOOT tact switch (pin connected to GPIO pin for bootloader entry)
- Ran **ERC (Electrical Rules Check)** and resolved all errors

### Step 3 — Footprint Assignment

Used KiCad's footprint assignment tool to give every schematic symbol a real physical footprint:

- Switches → `Button_Switch_Keyboard:SW_Cherry_MX_PCB`
- Diodes → `Diode_SMD:D_SOD-123`
- RP2040 → `Package_DFN_QFN:QFN-56-1EP_7x7mm_P0.4mm_EP3.2x3.2mm`
- USB-C → `Connector_USB:USB_C_Receptacle_GCT_USB4105-GF-A`
- 100 nF caps → `Capacitor_SMD:C_0402_1005Metric`
- 10 µF cap → `Capacitor_SMD:C_0805_2012Metric`
- Crystal → `Crystal:Crystal_SMD_3225-4Pin_3.2x2.5mm`
- Tact switches → `Button_Switch_SMD:SW_SPST_PTS645`
- Mounting holes → `MountingHole:MountingHole_3.2mm_M3_Pad`

### Step 4 — PCB Layout

Opened the PCB editor and placed all components:

- Set grid to **19.05 mm** and placed all 16 key switches in a 4×4 grid
- Placed each diode directly below its switch to keep wiring short
- Placed the RP2040 to the right of the key matrix
- Placed USB-C connector at the top near the MCU
- Placed decoupling caps as close as possible to the MCU VCC pins
- Placed the crystal next to the RP2040 XTAL pins
- Placed RESET and BOOT buttons near the bottom of the MCU area
- Drew the **board outline** on `Edge.Cuts` — ergonomic shape with angled left edge and rounded corners
- Added 4 M3 mounting holes in the corners of the board

### Step 5 — Routing

- Routed **row traces** on `F.Cu` (front copper) — 0.5 mm width, horizontal
- Routed **column traces** on `B.Cu` (back copper) — 0.5 mm width, vertical
- Routed power traces at **1.0 mm** width for lower resistance
- Added a full **GND copper pour (flood fill)** on `B.Cu` covering the entire board

### Step 6 — Silkscreen

- Added key labels on `F.SilkS` inside each switch courtyard
- Added project name **"MACROPAD REV 2.0"** in large bold text on the front
- Added **"RP2040 · USB-C · QMK"** subtitle
- Added RESET and BOOT button labels
- Added a decorative border frame around the key matrix
- Added large **"MACROPAD"** text on `B.SilkS` (back of board)

### Step 7 — DRC and Verification

- Ran KiCad's **DRC (Design Rule Check)**
- Verified minimum clearance (0.2 mm), track width (0.25 mm), drill size (0.4 mm)
- Confirmed no unconnected nets (no ratsnest lines remaining)
- Inspected all footprints visually in the 3D viewer

### Step 8 — Gerber Export

- Exported Gerber files for: `F.Cu`, `B.Cu`, `F.SilkS`, `B.SilkS`, `F.Mask`, `B.Mask`, `Edge.Cuts`
- Exported drill file in Excellon format
- Verified Gerbers using KiCad's built-in Gerber viewer
- Files are ready to upload to a PCB manufacturer

---

## Pictures

### PCB Front — Component Layout

```
╔══════════════════════════════════════════════════════════╗
║                                                          ║
║  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐                 ║
║  │ ESC  │  │  1   │  │  2   │  │  3   │   ┌─────────┐  ║
║  └──────┘  └──────┘  └──────┘  └──────┘   │ USB-C   │  ║
║  [D1]      [D2]      [D3]      [D4]        └─────────┘  ║
║                                                          ║
║  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐   ┌─────────┐  ║
║  │ Tab  │  │  Q   │  │  W   │  │  E   │   │         │  ║
║  └──────┘  └──────┘  └──────┘  └──────┘   │ RP2040  │  ║
║  [D5]      [D6]      [D7]      [D8]        │  U1     │  ║
║                                            │         │  ║
║  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐   └─────────┘  ║
║  │ Caps │  │  A   │  │  S   │  │  D   │   [C1..C5]     ║
║  └──────┘  └──────┘  └──────┘  └──────┘   [Y1] [RST]  ║
║  [D9]      [D10]     [D11]     [D12]            [BOOT] ║
║                                                          ║
║  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐                 ║
║  │Shift │  │  Z   │  │  X   │  │ Ctrl │                 ║
║  └──────┘  └──────┘  └──────┘  └──────┘                 ║
║  [D13]     [D14]     [D15]     [D16]    MACROPAD REV2.0 ║
╚══════════════════════════════════════════════════════════╝
```

### PCB Back — GND Copper Pour

The entire back of the board is covered with a GND copper flood fill. Column traces run vertically through this layer.

```
╔══════════════════════════════════════════════════════════╗
║▓▓▓▓▓▓▓▓│▓▓▓▓▓▓▓▓│▓▓▓▓▓▓▓▓│▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓║
║▓▓▓▓▓▓▓▓│▓▓▓▓▓▓▓▓│▓▓▓▓▓▓▓▓│▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓║
║▓▓▓▓▓▓▓▓│▓▓▓▓▓▓▓▓│▓▓▓▓▓▓▓▓│▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓║
║▓▓COL0▓▓│▓▓COL1▓▓│▓▓COL2▓▓│▓▓COL3▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓║
║▓▓▓▓▓▓▓▓│▓▓▓▓▓▓▓▓│▓▓▓▓▓▓▓▓│▓▓▓▓▓▓▓▓  M A C R O P A D ║
║▓▓▓▓▓▓▓▓│▓▓▓▓▓▓▓▓│▓▓▓▓▓▓▓▓│▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓║
╚══════════════════════════════════════════════════════════╝
```

### Schematic — One Row of the Key Matrix

```
        SW1          D1
ROW0 ───/  ──────────▷|─────── COL0

        SW2          D2
ROW0 ───/  ──────────▷|─────── COL1

        SW3          D3
ROW0 ───/  ──────────▷|─────── COL2

        SW4          D4
ROW0 ───/  ──────────▷|─────── COL3
```

> Physical photographs will be added once the board is manufactured and assembled. The KiCad project files and Gerbers are included in this submission and can be viewed in KiCad 7 or any Gerber viewer.

---

## Bill of Materials

| Reference | Description | Value / Model | Package | Qty |
|-----------|-------------|---------------|---------|-----|
| SW1–SW16 | Mechanical key switch | Cherry MX (any colour) | PCB-mount 5-pin | 16 |
| D1–D16 | Switching diode | 1N4148 | SOD-123 SMD | 16 |
| U1 | Microcontroller | Raspberry Pi RP2040 | QFN-56 | 1 |
| J1 | USB-C receptacle | GCT USB4105-GF-A | SMD | 1 |
| C1–C4 | Bypass capacitor | 100 nF | 0402 SMD | 4 |
| C5 | Bulk capacitor | 10 µF | 0805 SMD | 1 |
| Y1 | Crystal oscillator | 12 MHz | SMD 3225 4-pin | 1 |
| SW17 | Tact switch (RESET) | PTS645 or equivalent | SMD | 1 |
| SW18 | Tact switch (BOOT) | PTS645 or equivalent | SMD | 1 |
| MH1–MH4 | Mounting hole | M3 | — | 4 |
| — | PCB | 2-layer FR4 1.6 mm | 136 × 126 mm | 1 |
| — | M3 brass standoffs | 5 mm height | M3 | 4 |
| — | M3 screws | 6 mm length | M3 | 8 |
| — | MX-compatible keycaps | 1U, any colour | — | 16 |

**Total unique components: 14 types, 70 parts**

---

## Manufacturing Specs

| Parameter | Value |
|-----------|-------|
| Board size | 136 × 126 mm |
| Layers | 2 (F.Cu + B.Cu) |
| Board thickness | 1.6 mm |
| Copper weight | 1 oz (35 µm) |
| Min track width | 0.25 mm |
| Min clearance | 0.2 mm |
| Min drill size | 0.4 mm |
| Surface finish | HASL or ENIG |
| Solder mask colour | Green |
| Silkscreen colour | White |

---

## Firmware

The Macropad runs **QMK firmware**, which is open source and allows full key remapping.

### Matrix configuration

```c
// config.h
#define MATRIX_ROWS 4
#define MATRIX_COLS 4
#define MATRIX_ROW_PINS { GP0, GP1, GP2, GP3 }
#define MATRIX_COL_PINS { GP4, GP5, GP6, GP7 }
#define DIODE_DIRECTION COL2ROW
```

### Default keymap

```c
// keymap.c
const uint16_t PROGMEM keymaps[][MATRIX_ROWS][MATRIX_COLS] = {
    [0] = LAYOUT(
        KC_ESC,  KC_1,    KC_2,    KC_3,
        KC_TAB,  KC_Q,    KC_W,    KC_E,
        KC_CAPS, KC_A,    KC_S,    KC_D,
        KC_LSFT, KC_Z,    KC_X,    KC_LCTL
    )
};
```

### How to flash firmware

1. Hold the **BOOT** button on the board while plugging in the USB-C cable
2. The RP2040 appears as a USB mass storage device (like a USB drive) on your PC
3. Drag and drop the compiled `.uf2` firmware file onto it
4. The board resets automatically and starts running QMK

---

*Macropad · Designed in KiCad 7 · RP2040 · USB-C · Cherry MX · QMK Compatible*

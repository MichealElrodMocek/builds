# 🛠️ Builds

The bigger things I've designed and built, hardware and software — from a scratch-built 8-bit
CPU to a robot that deals blackjack.

<sub>**9 builds · 442 files · ~350 MB** · CAD, CAM, firmware, source, and reference art</sub>

---

## 📇 Naming Convention

```
BNNNN_Build_Name/
│
└── B + 4-digit index ─── underscore ─── human-readable name
```

Indexes are assigned in the order builds were catalogued (**not** chronologically) and are
never reused. `README.md` is this index. Small one-off projects are kept
separately in Tinkering. When the two were split in December 2026, 0025, 0029 and 0035
became B0005, B0006 and B0007. B0007 and B0010 have since moved to Tinkering.

---

## 🔗 How This Repo Fits Together

Every build is its own repo, included here as a Git submodule. This repo holds the index and
records which commit of each build it points to. Models and images are stored in Git LFS, so
install that first.

```sh
git clone --recurse-submodules https://github.com/MichealElrodMocek/builds.git
```

---

## 🗂️ Index

| # | Build | What It Is | Primary Tools | Files |
|---|-------|-----------|---------------|------:|
| [B0001](#b0001--t-shirt-cannon) | [T-Shirt Cannon](https://github.com/MichealElrodMocek/B0001-t-shirt-cannon) | Pneumatic launcher w/ motorized turret, 10 design revisions | SketchUp | 31 |
| [B0002](#b0002--magellan-isa) | [Magellan ISA](https://github.com/MichealElrodMocek/B0002-magellan-isa) | Custom 8-bit CPU + instruction set, from logic gates up | Logisim, Arduino | 22 |
| [B0003](#b0003--black-jack-dealer-robot) | [Black Jack Dealer Robot](https://github.com/MichealElrodMocek/B0003-blackjack-robot) | 3-axis gantry robot that deals and plays blackjack | SketchUp, PIC32, RPi 5 | 234 |
| [B0004](#b0004--connect-four-robot) | [Connect Four Robot](https://github.com/MichealElrodMocek/B0004-connect-four-robot) | Gantry robot with vision + minimax solver | MATLAB, SketchUp | 67 |
| [B0005](#b0005--printed-circuit-board-mill) | [Printed Circuit Board Mill](https://github.com/MichealElrodMocek/B0005-pcb-mill) | Benchtop PCB milling machine + plating research | SketchUp, Carbide Create | 14 |
| [B0006](#b0006--the-christmas-houses) | [The Christmas Houses](https://github.com/MichealElrodMocek/B0006-christmas-houses) | Animated Christmas display: SPWM inverter, servo, lights | Arduino AVR | 4 |
| B0008 | [Automatic Toolpath Generator](https://github.com/MichealElrodMocek/B0008-automatic-toolpath-generator) | Turns an STL into 2.5D roughing toolpaths for 3-axis CNC milling | Python | 20 |
| B0009 | [Verdant Works](https://github.com/MichealElrodMocek/B0009-verdant-works) | Cozy colony-builder game with steam and power systems | HTML, JavaScript | 1 |
| B0011 | [Distribution Fuse Calculator](https://github.com/MichealElrodMocek/B0011-dist-fuse-calculator) | Sizes and places fuses on a medium-voltage feeder | Python | 35 |

---

## 🔩 Robotics & Machines

### B0001 · T-Shirt Cannon
A pneumatic T-shirt launcher on a powered turret. The archive is a **design lineage**, not
a single model — the body went MkII → MkIII → MkIV (with two collaborator revisions and a
dedicated board-breakdown / cut-analysis model for sheet-goods nesting), and the turret ran
MkIII → MkVI with six backup saves of the final revision.

- `Body/` — 9 body revisions incl. electronics-enclosure cut analysis
- `Turret/` — 12 turret revisions, plus `_SIM` variants for motion simulation
- `Parts/` — sourced-component models: pneumatic cylinder, solenoid, valve, barrel coupler, battery, 10 A gearmotor, Century MM-44CS motors

<sub>SketchUp · 31 files · 280 MB · files span Nov 2019 – Mar 2025</sub>

### B0003 · Black Jack Dealer Robot
Clemson senior design project, Spring 2025, built by a team of four. A 3-axis gantry with a
vacuum end effector picks cards off a deck, presents them to a camera, and deals them to
player positions on a felt table — then plays out the hand under dealer rules.

**Architecture** (from `Presentation Info/Electrical Block Diagram.png`)

- **Raspberry Pi 5** — main play loop + ORB-based computer-vision card recognition
- **PIC32MX** motion controller over USB-to-UART — X, Y (dual-motor) and Z steppers, homing and probing limit switches, servo, and three relay boards
- **Pneumatics** — solenoid valve + vacuum pump for card pickup, with suction-cup impact detection

**In the folder**

- `STL/` — 41 printed parts: gantry supports, motor and truss plates, cable-chain hardware, electronics enclosure (4 levels), card holder, flip arm, Z-axis end effector
- `Senior Design II.skp/.obj` — full assembly model
- `Code/demo_code_04_18_25/` — the Raspberry Pi demo: game loop, card recognition and serial motion control
- `Gantry Control Instructions.pdf` — the G-code commands the gantry accepts
- Assembly renders and board-hole layout drawings

<sub>SketchUp · PIC32 · Raspberry Pi 5 · OpenCV · 234 files · 24 MB · Jan – May 2025</sub>

### B0004 · Connect Four Robot
A gantry robot that plays Connect Four against a human. Fall 2024.

- **Vision** — `BoardProcessing.m` grabs webcam frames, converts to HSV and thresholds orange vs. purple chips to read board state
- **Solver** — a negamax + alpha-beta engine for a 5 × 4 board (`Position.m`, `Solver.m`, `MoveSorter.m`), based on Pascal Pons' [Connect 4 solver](https://github.com/PascalPons/connect4)
- **UI** — nine MATLAB App Designer iterations (`GUI.mlapp` → `GUI_V21.mlapp`)
- **Firmware** — four Arduino sketches, ending at `FinalNonCalibrated`
- `Model/` — 40 printed parts: cartridge plates, belt clamps and tensioners, gantry holders, idler mounts, cable-chain fittings, camera holder foot, chip disk

<sub>MATLAB · Arduino · SketchUp · DRV8825 drivers · 67 files · 7.8 MB · Oct 2024 – Mar 2025</sub>

### B0005 · Printed Circuit Board Mill
A benchtop CNC for milling PCBs — enclosed gantry over a fixed bed, iterated through
`PCB Mill` → `PCB CNC Router R2` → `PCB Mill R3`. Includes CAM for the machine's own
`MainSlidePanel`, so parts of the mill were cut on another CNC.

The project also went past the machine into **making the boards themselves**, with research
into electroless nickel and immersion-gold plating.

<sub>SketchUp · Carbide Create · 14 files · 26 MB</sub>

---

## 💾 Electronics & Digital Logic

### B0002 · Magellan ISA
A CPU designed from scratch — instruction set, microcode and datapath — simulated in
Logisim and then driven on real hardware.

**The ISA:** 109 opcodes defined in a 256-entry space (`Magellan Instructions V4.csv`).
Registers are `A`, `B` and `RPT`, backed by RAM, an immediate operand (`$`), and a stack:

| Class | Examples |
|---|---|
| Arithmetic / logic | `A = A + B`, `B = A ^ RAM`, `RPT = RPT + $` |
| Moves | `A = RAM`, `RAM = RPT`, `B = $` |
| Stack | `PUSH A`, `POP PC`, `POP RPT` |
| Clears | `A = 0`, `RAM = 0` |
| Branches | `JMP NC`, `JMP A = B`, `JMP A + B > 255`, `JMP B >= A` |

The CSV doubles as the **microcode source** — 24 control columns (`LDA`, `LDB`, `LDRAM`,
`SPTINC`, `PC+2`, `NEGY`, `OPP0-2`, …) that assemble into `microcode_output.mem` for the
instruction-decode ROM.

- `Magellan_Mk_I` → `Mk_IV.circ` — four generations; Mk IV splits out `ALU`, `IDU` and `CombinationalAdders` subcircuits
- `Logisim Circuits/` — the earlier `8bit_Computer_V10/V11` line the design grew out of, with its instruction-set spreadsheet
- `Logisim Memory Saves/` — decode matrices (8-bit and two 32-bit marks), cycle-timer memory, binary-to-decimal converter, keystroke read
- `MagellanInstructionHandler/` — AVR firmware (Timer1 CTC at 1 Hz, direct register control) that clocks and drives the breadboard prototype's control lines
- `PrototypeBreadBoard.circ` — the physical build's schematic

<sub>Logisim Evolution · Arduino/AVR · 22 files · 1.6 MB · Oct 2021 – May 2025</sub>

### B0006 · The Christmas Houses
Firmware for an animated Christmas display, four sketches deep:

- `SPWM_Generation` — two 200-entry sine lookup tables normalised to a 1600-count period, clocked out on Timer1 in Fast PWM with `TOP = ICR1`: a **100 kHz** switching frequency giving 200 subdivisions per 50 Hz mains cycle
- `DC_to_AC_Inverter` — H-bridge drive with a pot on `A0` setting frequency
- `Stepping_Servo_Contorol` — servo sweep
- `Spining_Light_Deal` — the spinning-light effect

<sub>Arduino/AVR · 4 files</sub>

---

## 📁 File Type Legend

| Ext | What It Is | Opens With |
|---|---|---|
| `.skp` / `.skb` | 3D model / auto-backup | SketchUp |
| `.stl` | Printable mesh | Any slicer |
| `.blend` / `.obj` / `.3ds` / `.x3d` | Sculpted mesh + interchange exports | Blender |
| `.c2d` | CAM project | Carbide Create |
| `.tap` / `.nc` | Posted G-code (inch mode, G20) | CNC controller |
| `.xcs` | Laser project | xTool Creative Space |
| `.svg` | Vector cut/engrave art | Inkscape |
| `.xcf` | Layered raster art | GIMP |
| `.circ` | Digital logic circuit | Logisim Evolution |
| `.ino` | Firmware sketch | Arduino IDE |
| `.m` / `.mlapp` | Script / App Designer UI | MATLAB |
| `.drawio` | Block diagram | draw.io |

---

## 📝 Notes on Dates

Many folders share a **July 2024** filesystem timestamp from a bulk migration, so modified
dates are not reliable provenance. Where this index gives a date it comes from evidence
inside the files themselves, such as source-code comments or the filename.

## ⚖️ License

Each build carries its own license. All of them are GPL-3.0 except the Connect Four Robot,
which is AGPL-3.0 because its solver is.

## ➕ Adding a Build

1. Create `BNNNN_Build_Name/` using the next unused index, and give it its own GitHub repo named `BNNNN-build-name`.
2. Keep the working files, the posted output (G-code / STL / firmware) and any reference art in the same folder — subfolder them by stage once there are more than a handful.
3. Add it here with `git submodule add -b main <repo URL> BNNNN_Build_Name`.
4. Add a row to the index table and a section under the matching category.

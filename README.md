# Builds

Index of my larger hardware and software projects. Each build has its own repo and is included here as a Git submodule.

| ID | Build | Description | Tools |
|---|---|---|---|
| B0001 | [T-Shirt Cannon](https://github.com/MichealElrodMocek/B0001-t-shirt-cannon) | Pneumatic T-shirt launcher on a wheeled base (CAD) | SketchUp |
| B0002 | [Magellan ISA](https://github.com/MichealElrodMocek/B0002-magellan-isa) | 8-bit CPU and instruction set | Logisim Evolution, Arduino |
| B0003 | [Black Jack Dealer Robot](https://github.com/MichealElrodMocek/B0003-blackjack-robot) | 3-axis gantry that deals blackjack using a camera and vacuum pickup | Raspberry Pi 5, PIC32, OpenCV, SketchUp |
| B0004 | [Connect Four Robot](https://github.com/MichealElrodMocek/B0004-connect-four-robot) | Gantry that plays Connect Four | MATLAB, Arduino, SketchUp |
| B0005 | [Printed Circuit Board Mill](https://github.com/MichealElrodMocek/B0005-pcb-mill) | Benchtop CNC mill for PCBs (CAD and CAM) | SketchUp, Carbide Create |
| B0006 | [The Christmas Houses](https://github.com/MichealElrodMocek/B0006-christmas-houses) | Arduino sketches for a Christmas display | Arduino |
| B0008 | [Automatic Toolpath Generator](https://github.com/MichealElrodMocek/B0008-automatic-toolpath-generator) | STL to 2.5D roughing G-code for 3-axis mills | Python |
| B0009 | [Verdant Works](https://github.com/MichealElrodMocek/B0009-verdant-works) | Browser colony builder with steam, power grid and rail simulation | JavaScript |
| B0011 | [Distribution Fuse Calculator](https://github.com/MichealElrodMocek/B0011-dist-fuse-calculator) | Fuse placement and sizing for medium-voltage feeders | Python, PySide6 |

## Cloning

Models and images are stored in Git LFS. Install it first. The full download is about 350 MB.

```sh
git lfs install
git clone --recurse-submodules https://github.com/MichealElrodMocek/builds.git
```

## Naming

- Folders: `B0001_Build_Name`
- Repos: `B0001-build-name`

Numbers are assigned in the order builds are added and are not reused. B0007 and B0010 are retired.

## Adding a build

```sh
git submodule add -b main <repo URL> B0012_Build_Name
```

Then add a row to the table above.

## License

Each build has its own license file. All are GPL-3.0 except B0004, which is AGPL-3.0 because its solver is derived from AGPL code.

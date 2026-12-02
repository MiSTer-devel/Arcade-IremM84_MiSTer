# Irem M84 Core

![](docs/header_kengo.png)

Implemention of the Irem M84 arcade hardware with the NEC V35 CPU (https://www.system16.com/hardware.php?id=738) for the MiSTer FPGA platform. The core grew out of the Irem M72 core.

## Features

- Save States
- Pause
- Hi-score Saving
- CRT Adjust

## Supported Games

This core is just for the M84 boards that use a NEC V35 CPU in place of the
V30, with the V35's own interrupt controller and no uPD71059 or i8751. It runs only these games:

|Name|Region|Notes|
|---|---|---|
|Ken-Go|World|M84 hardware, V35 in secure mode (opcode table loaded from the MRA).|
|Ken-Go|Japan|Alternative, as Ken-Go (World).|
|Lightning Swords|World|Alternative, as Ken-Go (World).|
|Cosmic Cop|World|M84 hardware, plain V35.|
|Armed Police Unit Gallop|Japan|Alternative, as Cosmic Cop (M84 hardware set; the M72 set is not supported).|


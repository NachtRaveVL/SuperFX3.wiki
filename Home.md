# SuperFX3 Technical Overview

This page is a quick reference for the SuperFX3 firmware, its major pieces, and the Super FX / GSU terms used throughout the source.

The current hardware target is an RP2350B running at 150 MHz. Core 0 handles the SNES cartridge bus while core 1 runs the GSU processor.

## System Overview

| Component | Purpose |
| --- | --- |
| RP2350B Core 0 | SNES bus service, PIO coordination, register access, reset handling, and cross-core communication |
| RP2350B Core 1 | Runs the Super FX / GSU instruction core |
| PIO | Handles timing-sensitive SNES address decoding, reads, writes, reset detection, and bus control |
| Shared SRAM | 128 KiB used as SuperFX RAM in SNES banks `$70-$71` |
| QSPI flash | Lower 1 MiB holds firmware, upper 3 MiB holds the private FX3 ROM |
| Parallel ROM | Normal game ROM used by the SNES 65816 |
| Level shifters | Translate the SNES 5 V bus and RP2350B 3.3 V signals |

FX3 has its own private ROM in QSPI flash. This is separate from the parallel ROM used by the SNES CPU.

## Source Layout

| Path | Purpose |
| --- | --- |
| `src/main.cpp` | Firmware startup and multicore setup |
| `src/fx/fx_core.*` | Main GSU execution core |
| `src/fx/fx_state.h` | Complete GSU processor state |
| `src/fx/fx_decode.cpp` | Opcode decoder |
| `src/fx/fx_ops_*.cpp` | GSU instruction implementations |
| `src/fx/fx_registers.cpp` | SNES-visible GSU register interface |
| `src/fx/fx_memory.cpp` | ROM, RAM, cache, and delayed memory operations |
| `src/fx/fx_graphics.cpp` | PLOT, RPIX, pixel cache, and planar graphics |
| `src/fx/fx3_commands.cpp` | FX3 MERGE command handling |
| `src/fx/fx3_graphics.cpp` | FX3 clear commands |
| `src/fx/fx3_layout.h` | FX3 framebuffer layout |
| `src/platform/rp2350/fx_backend.*` | RP2350 RAM, QSPI ROM, and IRQ backend |
| `src/platform/rp2350/fx_sync.*` | Core 0 / core 1 synchronization |
| `src/platform/rp2350/snes_bus.*` | Cartridge bus ownership and board-level control |
| `src/platform/rp2350/snes_pio.*` | PIO setup and SNES transaction handling |
| `boards/snes_fx3.h` | RP2350B GPIO and board configuration |
| `src/tests/` | Host, integration, PIO, and coverage tests |
| `testrom/` | SNES-side FX3 diagnostic ROM |

## Startup

The firmware starts in roughly this order:

1. Verify the RP2350B is running at 150 MHz.
2. Clear the 128 KiB shared RAM.
3. Put the cartridge bus into a safe listening state.
4. Locate the private FX3 ROM in QSPI flash.
5. Initialize the GSU core and RP2350 backend.
6. Initialize cross-core synchronization.
7. Start the SNES PIO front end.
8. Launch core 1.
9. Core 0 remains in the SNES bus service loop.

## GSU Execution

The processor has sixteen 16-bit registers named `R0` through `R15`.

`R15` is the program counter. Writing its high byte from the SNES CPU starts execution.

`R14` is used for buffered ROM reads. Writing R14 starts a delayed ROM fetch. Instructions such as GETB later consume the completed ROM byte.

The GSU uses a one-byte instruction prefetch pipeline. The current prefetched opcode executes while the next program byte is fetched.

FX3 currently runs in `Unlimited` timing mode. GSU1 and GSU2 retain the cycle-accounted timing path.

## Important Registers

| Name | Purpose |
| --- | --- |
| `R0-R15` | General-purpose GSU registers |
| `R14` | Buffered ROM-read address |
| `R15` | Program counter and FX3 completion indicator |
| `SFR` | Status and execution flags |
| `PBR` | Program bank register |
| `ROMBR` | ROM data bank |
| `RAMBR` | RAM bank |
| `SCBR` | Screen buffer base |
| `SCMR` | Screen mode, color depth, and memory ownership control |
| `CLSR` | Memory timing selection |
| `CFGR` | Speed and legacy IRQ configuration |
| `CBR` | Program cache base |
| `VCR` | GSU version identification |

FX3 reports VCR value `$52`.

### GO and STOP

Writing R15 starts the GSU.

`STOP` ends execution.

On FX3, STOP also sets R15 to zero. The SNES CPU polls R15 to determine when execution has finished.

FX3 does not use the legacy GSU completion IRQ.

GSU1 and GSU2 retain the older IRQ behavior.

## Prefix Instructions

Several GSU instructions change how the following instruction behaves.

| Term | Purpose |
| --- | --- |
| `TO Rn` | Selects a destination register |
| `FROM Rn` | Selects a source register |
| `WITH Rn` | Selects the same register as both source and destination |
| `ALT1` | Selects an alternate opcode behavior |
| `ALT2` | Selects another alternate opcode behavior |
| `ALT3` | ALT1 and ALT2 together |

Some instruction combinations become different operations. For example, `WITH` followed by `TO` becomes MOVE.

Most instructions clear the current prefix state when finished.

## Memory

### Shared RAM

SuperFX RAM is backed by 128 KiB of RP2350 SRAM.

```text
$70:0000-$70:FFFF   RAM bank 0
$71:0000-$71:FFFF   RAM bank 1
```

The SNES CPU and FX3 can both access this memory.

The FX3 planar framebuffer begins at offset `$10000`, which places it in bank `$71`.

### FX3 Private ROM

FX3 code and data use the upper 3 MiB of the RP2350 QSPI flash.

```text
0x000000-0x0FFFFF   RP2350 firmware
0x100000-0x3FFFFF   FX3 private ROM
```

This ROM is read through the RP2350 XIP mapping and does not use the external parallel ROM bus.

### SNES Parallel ROM

The SNES CPU reads the normal game ROM from external parallel flash.

The SNES address lines reach the ROM directly. PIO controls `/ROM0_OE`, optional `/ROM1_OE`, `/BUS_OE`, and `DATA_DIR`.

An optional second ROM uses A23 as the device selection boundary.

## GSU Program Mapping

GSU program fetches use the normal Super FX bank scheme.

| Banks | Mapping |
| --- | --- |
| `$00-$3F` | 32 KiB ROM banks mirrored through the bank |
| `$40-$6F` | Linear FX3 private ROM |
| `$70-$71` | Executable shared RAM |
| Other banks | Unmapped |

The core also contains the original 512-byte GSU instruction cache.

## SNES Register Interface

GSU1 and GSU2 use the traditional `$3000` register area.

FX3 relocates the CPU-visible interface into `$7000-$7FFF`.

The register and cache block is mirrored every `$400`. The `$x300-$x3FF` portion of each mirror is treated as open bus.

Internally, the core still uses the original `$3000-$32FF` register numbering. The FX3 address is translated before reaching the common register code.

While FX3 is running, the SNES CPU can still read:

- `SFR`
- `VCR`
- `R15`

R15 access is important because it is the normal FX3 completion mechanism.

## Delayed Memory Operations

ROM reads and RAM writes are not always immediate.

The core tracks pending operations with:

- `rom_delay`
- `rom_read_buffer`
- `ram_delay`
- `ram_write_address`
- `ram_write_value`

This matters around STOP and other instruction boundaries. A delayed RAM write must finish before FX3 publishes completion.

## Graphics

### PLOT

`PLOT` draws the current color at:

```text
R1 = X
R2 = Y
```

After plotting, R1 increments.

The graphics path uses two eight-pixel caches:

- Primary pixel cache
- Secondary pixel cache

The primary cache collects pixels from the current eight-pixel span. When that span changes or becomes full, it moves into the secondary cache. The previous secondary cache is then written to RAM.

### RPIX

`RPIX` reads a pixel from the framebuffer.

Pending pixel-cache writes are flushed before the read so RPIX sees the current graphics state.

### Planar Graphics

The firmware keeps the original GSU pixel-cache design and extends it to 8bpp.

In FX3 SCMR mode 3, cache writeback produces all eight SNES planar bitplanes directly.

This differs internally from the real FX3 chunky framebuffer path, but produces the final SNES planar representation without allocating a second framebuffer.

### Framebuffer Layout

The visible FX3 area is:

```text
216 x 144 pixels
27 x 18 tiles
8bpp planar
```

Framebuffer data lives in RAM bank `$71`.

The current planar storage uses a 20-tile vertical stride with 18 visible tile rows.

## FX3 MERGE Commands

FX3 repurposes `MERGE` as a command interface selected by R0.

| R0 | Command | Current firmware behavior |
| ---: | --- | --- |
| 0 | C2P A | No operation |
| 1 | C2P B | No operation |
| 2 | C2P C | No operation |
| 3 | CLEAR A | Clears tile columns 0-8 |
| 4 | CLEAR B | Clears tile columns 9-17 |
| 5 | CLEAR C | Clears tile columns 18-26 |

The C2P commands are intentionally skipped because the retained PLOT pixel cache already writes final planar data.

The three CLEAR commands still perform the FX3 patterned framebuffer clears.

## SNES Bus and PIO

The RP2350B does not poll the entire cartridge bus in software.

PIO state machines handle the timing-sensitive portions.

### Address Decode

PIO0 watches the low address bus and generates the internal SuperFX service-select signal on GPIO27.

That signal tells the read and write paths when a transaction belongs to the GSU register area.

### Writes

A PIO0 state machine captures `A0-A15`.

Another state machine captures `A16-A23` and `D0-D7`.

DMA joins the low-address capture to the PIO write handler so the complete SNES transaction can be reconstructed.

Register writes are sent through the cross-core synchronization layer.

Writes to banks `$70-$71` go directly to shared RAM.

### Reads

PIO handles normal parallel-ROM reads directly.

Reads that target FX registers or shared RAM are handed to core 0 for a generated response.

The PIO read path also controls:

- `/ROM0_OE`
- `/ROM1_OE`
- `/BUS_OE`
- `DATA_DIR`

## Core Synchronization

Only one RP2350 core should directly modify `FxState` at a time.

`fx_sync.cpp` handles this boundary.

When core 1 owns the running GSU:

- CPU register writes are queued
- Safe register values are published through snapshots
- Shared RAM remains accessible through atomic byte operations
- Reset is either applied immediately or queued
- Core 0 can still answer permitted SNES reads

This keeps the SNES bus responsive without allowing both RP2350 cores to modify the processor state at the same time.

## Cartridge Signals

### Required

- `A0-A23`
- `D0-D7`
- `/RD`
- `/WR`
- `/CART` / `/ROMSEL`
- `/RESET`
- `/ROM0_OE`
- `/BUS_OE`
- `DATA_DIR`

`/ROM1_OE` is required when a second parallel ROM is fitted.

### Optional

`SYSCK` is connected for possible future timing work but is not currently required by the FX3 execution path.

### Legacy GSU1 / GSU2

These signals remain for legacy Super FX operation:

- `/IRQ`
- `/PARD`
- `/PAWR`

FX3 does not require them for normal operation.

GPIO16 through GPIO18 are currently unused.

## Backend

`FxBackend` keeps the processor core independent from the RP2350 hardware.

The backend provides callbacks for:

- FX ROM reads
- CPU-side ROM reads where applicable
- RAM reads
- RAM writes
- IRQ state

The RP2350 backend maps those operations to QSPI flash, atomic shared SRAM, and the cartridge IRQ output.

## Diagnostic ROM

`testrom/` contains a separate SNES application used to exercise the FX3 implementation.

The 65816 handles:

- Menus
- Controller input
- Test setup
- Timeouts
- Validation
- Result display

Small GSU programs perform the actual operations being tested.

This keeps the test supervisor separate from the processor under test.

Tests currently cover the main register, execution, RAM, ROM, graphics, CLEAR, and FX3 command paths.

## Quick Term Lookup

| Term | Meaning |
| --- | --- |
| GSU | Graphics Support Unit, the processor used by Super FX |
| FX3 | Extended Super FX hardware targeted by this firmware |
| PIO | RP2350 programmable I/O used for cartridge bus handling |
| XIP | Execute-in-place flash mapping used to read the private QSPI ROM |
| PBR | Program Bank Register |
| ROMBR | ROM Bank Register |
| RAMBR | RAM Bank Register |
| SFR | Status/Flag Register |
| SCMR | Screen Mode Register |
| SCBR | Screen Base Register |
| CBR | Cache Base Register |
| PLOT | Writes a pixel through the GSU pixel cache |
| RPIX | Reads a pixel from planar framebuffer data |
| MERGE | Normal GSU instruction, repurposed as the FX3 command interface |
| C2P | Chunky-to-planar conversion |
| Planar | SNES graphics layout where pixel bits are separated into bitplanes |
| Pixel cache | Eight-pixel staging area used by PLOT |
| GO | Running state entered when R15 is started |
| STOP | Ends GSU execution |
| RON | Legacy SCMR ROM ownership bit |
| RAN | Legacy SCMR RAM ownership bit |
| QSPI FX ROM | Private ROM used by the FX3 processor |
| Parallel ROM | Normal external ROM used by the SNES CPU |
| Service select | Internal GPIO27 decode signal used between PIO state machines |
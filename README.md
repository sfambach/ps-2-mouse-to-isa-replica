# PS/2 mouse to ISA adapter – replica firmware

Firmware (ATmega8A) and CPLD logic (EPM3064A) for the **"Another PS/2 Mouse ISA (ISA8) card adapter"** by Rio444,
discussed on [VOGONS](https://www.vogons.org/viewtopic.php?p=1126954#p1126954).
The original firmware was never published; this is a re-creation.

> **Fork notice:** this is a fork of [Yftul/ps-2-mouse-to-isa-replica](https://github.com/Yftul/ps-2-mouse-to-isa-replica)
> by Pyshchev Alexander (Yftul). All firmware and CPLD work is his. This fork only adds English documentation and
> programming notes. Please report firmware issues upstream.

Build and programming notes in German: [fambach.net – PS/2 mouse ISA card](https://www.fambach.net/?p=15683)

## How it works

The card looks like a serial port (8250/16450 subset) to the PC, so any standard serial mouse driver works.

- **CPLD (`CPLD/uart_isa.vhd`)** – ISA address decoder for COM1–COM4 (0x3F8, 0x2F8, 0x3E8, 0x2E8) and the UART
  registers (data, IER, IIR, LCR/DLAB, MCR, LSR, MSR). Receive only; the divisor latch is accepted but not used.
  IRQ4 for COM1/3, IRQ3 for COM2/4, or IRQX (2/5/6/7 by jumper).
- **MCU (`MCU/main.c`)** – reads the PS/2 mouse, translates the packets into serial mouse bytes
  (Microsoft / Logitech / wheel) and sends them to the CPLD over a 3‑wire link (clock, data, reset/sync).
  The first word after reset carries the COM port and IRQ selection read from the jumpers.
- **DTR/RTS** from the driver switch the mouse on; the MCU then sends the mouse ID.

## Files

| File | Use |
|------|-----|
| `BIN/uart_isa.pof` | CPLD programming file (EPM3064ATC44) |
| `BIN/main.hex` | ATmega8A firmware, 8 MHz |
| `BIN/uart_isa.pin` | CPLD pin report |
| `CPLD/` | VHDL source and test bench |
| `MCU/main.c` | firmware source (`make` with avr-gcc) |
| `MISC/Prog_pinout.jpg` | programming header pinout (photo) |
| `3d-print/` | 3D-printable ISA bracket with PS/2 cut-out (STL, OpenSCAD, drawing; CERN-OHL-S v2) |

Note: `BIN/fuses.BIN` contains program data, not fuse values.

## Programming

Power the card in the PC, or outside the PC with +5 V on XS1 pin 1 and GND on XS1 pin 5.
Pin 1 of XS1 and XS2 is the end towards the ISA edge connector.

### CPLD – XS1 → USB-Blaster / ByteBlaster (10-pin)

| XS1 | Signal | Blaster pin |
|-----|--------|-------------|
| 1 | Ext +5 V | – (do not connect) |
| 2 | TMS | 5 |
| 3 | TDI | 9 |
| 4 | Vcc 3.3 V | 4 |
| 5 | GND | 2 (and 10) |
| 6 | TCK | 1 |
| 7 | TDO | 3 |

Quartus II 13.0 SP1 Programmer (newer versions dropped MAX3000A): hardware USB-Blaster, mode JTAG,
add `BIN/uart_isa.pof`, tick *Program/Configure* and *Verify*, start.

### ATmega8A – XS2 → USBasp (10-pin ISP)

| XS2 | Signal | USBasp pin |
|-----|--------|------------|
| 1 | RESET | 5 |
| 2 | GND | 4 (and 6, 8, 10) |
| 3 | Vcc | 2 |
| 4 | SCK | 7 |
| 5 | MISO | 9 |
| 6 | MOSI | 1 |

Remove the USBasp power jumper, then:

```bash
avrdude -c usbasp -p m8 -U lfuse:w:0xE4:m -U hfuse:w:0xD9:m
avrdude -c usbasp -p m8 -U flash:w:BIN/main.hex:i
```

The fuse values (internal RC oscillator 8 MHz) are derived from the firmware: it runs at 8 MHz and uses PB7
(XTAL2) as PS/2 data line, so no crystal is fitted.

## Verified against the PCB

The CPLD pin assignment in `BIN/uart_isa.pin` was checked against the card's Gerber files (Gerber_3.14):
all ISA signals (SA0–SA9, D0–D7, IOR, IOW, AEN, RESET, IRQ3/4) and the CPLD ↔ ATmega8 link
(ATmega pins 28–32) match. The header pinouts above were traced from the Gerbers as well.

## License

GPL-3.0, see [LICENSE](LICENSE) (unchanged from upstream). Exception: `3d-print/` is CERN-OHL-S v2 (derived from skiselev/isa8_eth).

## Authors

- **Pyshchev Alexander** (Yftul) – original replica firmware and CPLD logic – https://github.com/Yftul
- **Rio444** – original hardware design (VOGONS)
- **Stefan Fambach** (SteFam) – fork, documentation review and testing of this fork – https://www.fambach.net
- **Claude** (Anthropic AI) – documentation and PCB cross-check of this fork, via Claude Code

## AI disclosure

The documentation of this fork was written with AI assistance. Stefan Fambach had the idea and reviews the
changes; the README, the pinout tables and the Gerber cross-check were done largely by Claude (Anthropic) via
Claude Code. The firmware and CPLD logic are unchanged upstream work.

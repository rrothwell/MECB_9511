# MECB AM9511 APU card: merged PLD logic (rev 01)

Source files: `MECB_ChipSelect_AM9511_APU_16V8.PLD` (WinCUPL, DigicoolThings style) and `am9511-mecb-logic.pld` (Galette, same pin-out).

## What the MECB 6502 card puts on the bus
From `MECB_ChipSelect_6502_CPU_16V8.PLD` (default equations):
`ecb_iorq = ioaddr & clk; ecb_rd = cpu_rw & clk; ecb_wr = !cpu_rw & clk; ecb_clk = clk`.
So IORQ, RD and WR are only asserted while CLK (PHI2) is high, and there is no R/W line.

## Harris original
```
RDEN = Q1 + Q2
/CLK1 = /CS*RWB
/WTRG = PHI2*/CS*/RWB
/RD   = /CS*RWB*RDEN
/RESET = RESB
```

## Merged equations (CUPL)
```
apu_sel   = a7 & !a6 & !a5 & a4 & !a3;      /* IO $90-$97 */
hold      = q1 # q2;
apu_cs    = apu_sel;
apu_rd    = apu_sel & ((iorq & rd) # hold);
clk1      = !(apu_sel & iorq & rd);
wtrg      = apu_sel & iorq & wr;
apu_reset = reset;
rden      = hold;                           /* test point */
```

## Pin map (g16v8as)
| Pin | Signal | Net | Pin | Signal | Net |
|---|---|---|---|---|---|
| 1 | a3 | MECB A3 | 20 | VCC | +5 V |
| 2 | a4 | MECB A4 | 19 | a7 | MECB A7 |
| 3 | a5 | MECB A5 | 18 | rden | test point |
| 4 | a6 | MECB A6 | 17 | !wr | MECB /WR |
| 5 | q1 | 74HC112 1Q (5) | 16 | !wtrg | 74HC123 /1A |
| 6 | !rd | MECB /RD | 15 | !apu_rd | AM9511 /RD |
| 7 | q2 | 74HC112 2Q (9) | 14 | !apu_cs | AM9511 /CS |
| 8 | !iorq | MECB /IORQ | 13 | clk1 | 74HC112 1CLK (1) |
| 9 | clk | MECB CLK (unused) | 12 | apu_reset | AM9511 RESET |
| 10 | GND | 0 V | 11 | !reset | MECB /RESET |

## External wiring
- 74HC112 FF1: 1CLK=clk1, 1J=VCC, **1K=GND**, 1/SD=VCC, 1/RD=2/Q (7), 1/Q (6) to the CPU RDY bodge through a Schottky diode (cathode to 1/Q).
- 74HC112 FF2: 2CLK=MECB CLK, 2J=1Q, 2K=1/Q, 2/SD=VCC, 2/RD=AM9511 /PAUSE.
- 74HC123: /1A=!wtrg, 1B=VCC, 1/Q to AM9511 /WR. **R1 is changed from 2k4 to about 5k1** with 68 pF, giving about 160 ns. 75 ns is too short for the AM9511's data setup to WR high (about 150 ns). At 2 MHz the pulse must still end at least 60 ns before CS rises, so trim R1 on a scope.
- AM9511 C/D connects directly to MECB A0.

## Bus additions (rev 01b)
- RDY goes over MECB pin 15C: D1 (BAT85) anode to 15C and cathode to FF1 /Q, so the line is open-drain. The 6502 card needs a bodge from 15C to the CPU's RDY pin, plus a pull-up of about 3k3.
- /IRQ is AM9511 /END (pin 24, open drain, needs a pull-up to +5V). No transistor is needed. Use one pull-up per system, on the CPU card. R3 (4k7) is DNP unless the CPU card has none.
- /EACK (pin 3) is tied high, so /END stays low until the next APU read or write. /SVACK (pin 4) is tied high.
- Schematic page: https://claude.ai/artifact/6DvUWbSaGhG7QadhuhxAtc

## CPU: Rockwell R65C02P4
- Its RDY halts all cycles, including writes, so writes could be stretched too. It has no WAI, so RDY never fights a driver; the D1 diode is still needed because 15C is a shared bus line.
- At 2 MHz or less, rev 01 is fine (with R1 at about 5k1).
- At 4 MHz (PHI2 high 125 ns), rev 01 fails in two places:
  (1) Reads: PAUSE can arrive up to about 170 ns after PHI2 rises, after FF2's first sample. Fix: force one wait state with an extra flop, Q0, between Q1 and FF2 J. AMD's 8085 interface does the same.
  (2) Writes: about 150 ns of data setup can't fit inside a 125 ns PHI2-high. A write needs RDY stretching, or a data latch with a delayed write.
- **Decision (2026-11-28):** the CPU clock goes back to 2 MHz and rev 01 stays as designed (R1 about 5k1). The 4 MHz changes are deferred until the card has been tried in practice.

## Constraints
- PHI2 high time must be at least about 200 ns (≤ 2 MHz is comfortable). RD starts at PHI2 rise and PAUSE can lag RD by up to 150 ns, and FF2 samples on the PHI2 fall.
- FF1 must be wired set-only (J=1, K=0), because CLK1 fires again on every stalled cycle.
- Read wait states: PAUSE stays low for at least 1.5 TCY + 50 ns for a status read and 3.5 TCY + 50 ns for a data read. At 2 MHz PHI2 with a 4 MHz APU, a status read takes 3 CPU cycles and a data read takes 4, longer while the APU is busy.
- Writes are not stalled, so poll status bit 7 (busy) or wait for END before writing.
- Software: use only LDA/STA/BIT (absolute) on APU registers. Avoid RMW instructions and NMOS `STA abs,X`, whose dummy reads would pop the APU stack.
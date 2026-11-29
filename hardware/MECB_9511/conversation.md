I wish to produce an MECB (minimalist eurocard bus) card with an AM9511
APU, compatible with a 6502 microprocessor and possibly a 6809
microprocessor. Decoding and transformation of incoming and outgoing
signals using an ATF16V8 PLD.

Use the circuit created by ceharris.

See:
https://digicoolthings.com/minimalist-europe-card-bus-mecb-bus-pinout-
documented/

See: https://github.com/rrothwell/MECB_digicoolthings

See: https://github.com/rrothwell/am9511-6502

The schematic has been mostly written, but I wish to merge the ceharris
PLD logic equations into a Digicoolthings PLD logic equations. Using
digicoolthings naming conventions.

The digicoolthings MECB bus already provides RD and WR as well as the
data and address bus lines. In addition there is the interrupt line,
reset line and clock.

The digicoolthings bus does not provide the RDY signal, but a bodge wire
on the 6502 CPU card will make the connection.

The digicoolthings PLD on card  provides a chip select via address
decoding. This can be inferred from an existing MECB card.

The merge of the ceharris PLD will need to provide Q1, Q2, CLK1, RESET,
/WTRG. ------------------------------------------------ I'll pull the
three references (MECB bus pinout, your MECB fork, and the am9511-6502
repo) and then work out the merged equations and pin map.

Now the DigicoolThings prototype/Motorola IO PLD sources (naming
conventions) and the 6502 CPU card PLD (what it puts on the bus).

Let me quickly simulate a stalled read cycle to make sure the APU sees
one unbroken RD.

The APU sees one unbroken RD in every case. RDY is released one cycle
before RD ends, and the CPU latches the data on that final PHI2 fall.
Next, the pin diagram.

I've written the merged equations as a WinCUPL file in the
DigicoolThings style and as a matching Galette file, and the pin diagram
is above. I haven't compiled or programmed either file, because no PLD
tools are available here. I did check the read handshake with a quick
logic simulation: the AM9511 sees one unbroken RD across 0, 1 and 3
stall cycles. The equations depend on the MECB 6502 card's PLD source,
which I read; I couldn't open its schematic PDF.

**Merged equations** ``` apu_sel   = a7 & !a6 & !a5 & a4 & !a3;    /* IO
$90-$97 */ hold      = q1 # q2; apu_cs    = apu_sel; apu_rd    = apu_sel
& ((iorq & rd) # hold); clk1      = !(apu_sel & iorq & rd); wtrg      =
apu_sel & iorq & wr; apu_reset = reset; rden      = hold;               
         /* test point */ ```

**Why they differ from ceharris's.** The 6502 card only asserts `iorq`,
`rd` and `wr` while `clk` (PHI2) is high, and the bus has no R/W line.
During a RDY stall the CPU repeats the read, so those bus signals switch
on and off every cycle. The AM9511 must see a single RD, or each extra
pulse would pop its stack. So: - **RD:** while Q1 or Q2 is set, the PLD
holds RD low. This is safe because the CPU's address doesn't change
during the stall. - **CS:** it decodes the address only. The AM9511
ignores CS unless RD or WR is also low, and this gives CS the same early
start and late finish as the original. - **PHI2:** it drops out of
`wtrg` because the bus `wr` is already gated by PHI2.

**Wiring and limits to check** - **Flip-flops:** they stay external on a
74HC112, because the 16V8 can't host two flip-flops with different
clocks and async clears. The PLD drives CLK1 and reads Q1 and Q2. -
**FF1 wiring:** wire FF1 as J=1, K=0. CLK1 now pulses on every stalled
cycle, so a toggling J=K=1 hookup would break the handshake. - **CPU
speed:** PHI2 needs to stay high for at least about 200 ns, so 2 MHz or
slower is comfortable. RD now starts when PHI2 rises rather than earlier
in the cycle, and PAUSE can lag RD by up to 150 ns. Above about 2.5 MHz
you'd need one extra wait-state flip-flop. - **RDY bodge:** drive RDY
through a Schottky diode from FF1 /Q. A W65C02S pulls RDY low itself
when it executes WAI, which would fight a direct connection. -
**Software:** use plain `LDA`/`STA`/`BIT` on the APU registers.
Read-modify-write instructions and NMOS `STA abs,X` do dummy reads that
would pop the stack. - **Pin map:** the address, RD, IORQ, WR and CLK
pins keep their template positions. The template's unused a11–a15 and
mreq pins carry RESET, Q1, Q2 and the outputs, and the outputs sit on
the side facing the AM9511 and the logic chips. - **IO address:** I
picked $90–$97 so it doesn't clash with the existing DigicoolThings
cards. Change `apu_sel` if your map differs. A0 goes straight to C/D.

I also saved a write-up of the equations, pin table and wiring to the
project as `claude/MECB_AM9511_PLD_notes.md`.

Files are in this conversation: - MECB_ChipSelect_AM9511_APU_16V8.PLD -
am9511-mecb-logic.pld ------------------------------------------------
No artifact type covers a schematic, so I'll build a net-labelled
schematic page, KiCad style, with a netlist under it. I'll generate the
SVG with a script so the pin coordinates stay consistent.

Now the page wrapper, then a rendered check.

Mostly clean. The passive parts on the right are clipped and collide
with the decoupling note, so I'll move them into their own column.

Clean now. Publishing it.

No, /IRQ doesn't need a transistor. END is an open drain output and
requires a pull up to +5V, so you can wire-OR AM9511 pin 24 straight
onto MECB /IRQ. Use only one pull-up for the whole system, normally the
one on the CPU card. I've put an optional 4k7 on the APU card, marked
"do not fit", for use only if the CPU card has none.

Tie /EACK (pin 3) high. Then END stays low until the CPU next reads or
writes the APU, which is what the 6502's level-triggered IRQ needs. If
EACK is tied LOW, the END output will be a pulse. AMD's own interrupt
example does the same: by pulling the EACK HIGH, the END output will
stay LOW until the first read/write operation is performed on the
Am9511A, thus clearing the interrupt request.

**RDY on 15C:** because RDY is now a shared backplane line, it should be
open-drain like /IRQ. The schematic drives it through a BAT85 diode,
with the anode on RDY and the cathode on FF1's inverted output. The 6502
card then needs a pull-up of about 3k3 on RDY, as well as the bodge wire
from 15C to the CPU. I couldn't read the MECB pinout image, so please
confirm that 15C is otherwise unused.

**The schematic page** uses net labels, KiCad style: labels with the
same name are connected. A netlist and a short list of check points
follow the drawing. The AM9511 pin numbers come from the symbol in the
ceharris KiCad schematic, and the 74HC112 and 74HC123 pins follow the
standard pinouts. I've only labelled pin 15C on the MECB connector;
check the other bus pin numbers against the MECB pinout. The points most
likely to differ from your sheet: - FF1 is wired set-only (1J to +5V, 1K
to GND). - /SVACK (pin 4) is tied high, since it isn't used. - The
unused second half of the 74HC123 is tied off. - Your schematic has a
470 Ω resistor (R2), but I couldn't tell which net it's on.

I've also added the RDY and /IRQ changes to
`claude/MECB_AM9511_PLD_notes.md` in the project.
------------------------------------------------ I'll check the
AM9511A's AC timing parameters first, so the diagrams can show real
margins rather than guesses.

Updating the project notes with the timing findings.

I've added four timing diagrams to the schematic page, under a new
Timing section. They assume a 2 MHz PHI2 and a 4 MHz AM9511A-4. The gate
and flip-flop delays are typical figures I assumed, not measured. The
read diagrams show one unbroken RD through all the wait cycles, which
matches the earlier simulation.

1. **Write a byte (data or command):** one bus cycle, no wait states. 2.
**Read status:** three CPU cycles, two of them waits. 3. **Read data
(stack pop):** four CPU cycles, three of them waits. 4. **Command to
interrupt (not to scale):** a command write, the APU busy, END pulling
/IRQ low, and the next access clearing it.

Drawing them turned up three things to check against your design:

- **The write pulse is too short.** The data-to-WR setup requirement is
long enough that 75 ns won't do it. The pulse also has to end early,
because it does require the WR signal to rise 60ns (or for Am9511A-1
30ns) before the CS signal. At 2 MHz both are met with a pulse of about
150–165 ns, so I've changed R1 from 2k4 to about 5k1 with the same 68
pF. Trim it on a scope, because the window at 2 MHz is only about 15 ns
wide. At 1 MHz there's plenty of room. - **Reads always wait.** The APU
outputs a LOW on PAUSE 150ns (max) after RD or WR has become active,
which is just early enough for the flip-flop handshake. PAUSE then lasts
long enough that a status read always costs two wait cycles and a data
read three. Reading while a command is still running stalls the CPU
until it finishes. - **Writes aren't stalled.** PAUSE output responds to
a data read, data write, or command write request received while the
Am9511A is busy, but the fixed write pulse can't wait for it. A write to
a busy APU would be lost. Software should check status bit 7 (busy), or
wait for the END interrupt, before writing operands or commands.

I've updated the R1 value and these timing rules in the project notes.
Next, I can redo the write timing at your 6502 card's actual clock
speed, if you tell me what it is.
------------------------------------------------ The Rockwell part
matters. I need to check two things: whether its RDY can stall write
cycles, and the AM9511's write setup times at 4 MHz.

The R65C02P4 is rated for 4 MHz, but whether the current design works
depends on the clock your card actually runs at. At 2 MHz or below, rev
01 (with R1 at 5k1) is fine. At 4 MHz it fails on both reads and writes.

**What the Rockwell part helps with** - **RDY stalls writes too.** On
this chip RDY works on all cycles including write cycles, unlike the
NMOS 6502. That opens a way to stretch APU writes, which the current
design can't do. - **No bus conflict on RDY.** The Rockwell chip has no
WAI instruction, so it never pulls RDY low itself. Keep the diode
anyway, because pin 15C is a shared bus line. - **Indexed stores are
safe.** On a 65C02, `STA abs,X` doesn't do a stray read of the target
address, so you can use it on the APU. Read-modify-write instructions
are still out, because they read the target twice.

**What breaks at 4 MHz** (PHI2 is high for only 125 ns) - **Reads.**
PAUSE can arrive up to about 170 ns after PHI2 rises, after the second
flip-flop (FF2) has already sampled it. The fix is to force one wait
state before PAUSE is checked, with one more flip-flop between Q1 and
FF2. AMD's own 8085 interface does the same; it uses a flip-flop to
force one wait state whenever the Am9511A is accessed. That costs
nothing at 2 MHz, because PAUSE already causes longer waits. -
**Writes.** The APU needs about 150 ns of valid data before WR rises.
The CPU's data is only valid for about 85 ns of the 125 ns window, so a
single bus cycle can't meet it. There are two ways to fix it: - Stretch
the write with RDY, which this CPU allows. I'm not sure the R65C02 keeps
the data on the bus through the stall, so check that on a scope first. -
Latch the data on the card with a 74HC574 and write it to the APU in the
following cycles, holding RDY low if the CPU accesses the APU again
before that write finishes.

I'm also not sure how early in the cycle RDY has to be low at 4 MHz. On
this design it falls about 45 ns after PHI2 rises, which leaves about 80
ns before PHI2 falls.

What clock is your 6502 card running at? If it's 2 MHz or slower, rev 01
stands. If it's 4 MHz, I'll design rev 02 with the forced wait state and
stretched writes, then redo the timing diagrams. I've added these points
to the project notes. ------------------------------------------------
That makes sense. At 2 MHz, rev 01 should meet all the timings in the
diagrams, and the earlier PLD files, schematic page and timing diagrams
still apply. I've noted the decision and the deferred 4 MHz changes in
the project notes.

When you bring the card up, check these first on a scope: - **/APU_WR
pulse:** trim R1 so the pulse is 150–165 ns and ends at least 60 ns
before /APU_CS rises. - **First read:** /PAUSE should fall before the
first PHI2 fall after /APU_RD goes low. - **RDY on 15C:** it should fall
during the first PHI2-high of an APU read and release one cycle before
/APU_RD rises. - **A status read:** it should take three CPU cycles. A
different count means the handshake isn't behaving as designed.

If anything looks off once it's running, send me the scope captures and
I'll compare them against the diagrams.

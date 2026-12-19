# 3D Printed Desktop CNC Router for a Rotary Tool

![Photo of the desktop CNC router: printed carriages on steel rods over a 2020 aluminium frame with the rotary tool in its holder](images/cover.jpg)

A desktop 3-axis CNC router you can build from 3D printed parts and common hardware. The frame is 2020 aluminium extrusion with a plywood table; the carriages ride on 12 mm steel rods with LM12UU linear bearings and are driven by T8 lead screws and four NEMA 17 stepper motors. A Dremel 3000 rotary tool clamps into the printed holder as the spindle. An Arduino Uno with a CNC Shield V3 and A4988 drivers runs GRBL, and you send G-code from a computer with CNCjs. It cuts wood, MDF and acrylic, engraves, and takes light passes in aluminium.

Remix of [DIY 3D Printed Dremel CNC](https://www.instructables.com/DIY-3D-Printed-Dremel-CNC/) by Nikodem Bartnik (Nikus), updated/refurbished for modern use. Print files unchanged.

## Install and build guide

The 14 files this build uses (13 STL print files and the STEP assembly) are in `print-files/`; the files attached to the original Instructable (print files, the STEP and IGES assembly and the author's step photos) are in `source/upstream/`.

This is a small 3-axis CNC router. The base is a rectangle of 2020 aluminium extrusion with a plywood table on top. Two
printed X carriages ride along the Y axis on two 12 mm steel rods and are pushed by two T8 lead screws, one per side.
Between them, two more rods carry the spindle carriage across the machine (X axis), and that carriage holds two short
vertical rods on which the rotary tool holder moves up and down (Z axis). A Dremel 3000 rotary tool clamps into the
holder as the spindle. Four NEMA 17 stepper motors move the axes; an Arduino Uno with a CNC Shield V3 and four A4988
drivers runs the free GRBL firmware, and a computer sends it G-code through CNCjs.

The machine cuts wood, MDF and acrylic, engraves, and takes very light passes in aluminium. The rotary tool takes
1/8 in (3.175 mm) shank bits only.

### What you need

- The printed parts (section 2), about 700 g of PETG.
- Everything in the Bill of Material: electronics, extrusion, rods, lead screws, bearings, couplers, screws and hammer
  nuts, threaded inserts, the plywood table and the wasteboard, the rotary tool, end mills and filament.
- Tools: hex keys (2.5, 4 and 5 mm), an M6 tap with a 5 mm drill, a drill with 5.5 and 6.5 mm bits, an angle grinder
  with metal cut-off discs, a multimeter, a small vise to press the bearings, safety glasses. A saw for the plywood.
- A computer (Windows, macOS or Linux) with a USB port for flashing and for running the machine.

### Safety first

- The spindle spins at up to 32,000 rpm. Wear safety glasses for every cut, and hearing protection for long jobs.
  Wear a dust mask when cutting MDF.
- Never reach into the work area while a job runs. Use Feed Hold in CNCjs to pause, and the rotary tool's own switch
  to stop the spindle. Unplugging the 12 V adapter stops all motors at once: keep the plug within reach.
- The rotary tool plugs into a wall outlet as sold. Do not open it or wire it into anything; switch it on and off by
  hand.
- Bits and the work piece are hot after cutting. Let the machine finish and stop before you touch anything.
- Clamp the work piece every time (section 9). A loose piece can be thrown by the bit.

### 1. Flash GRBL first

GRBL is free firmware (GPL-3.0) that turns the Arduino into a CNC controller. This guide uses GRBL 1.1h, the current
release: https://github.com/gnea/grbl/releases/tag/v1.1h.20190825

1. Install the Arduino IDE from arduino.cc.
2. On the GRBL release page, download the source code ZIP and unpack it. Inside is a folder named `grbl` (next to
   `doc`, `build` and others). In the Arduino IDE choose Sketch > Include Library > Add .ZIP Library and select that
   inner `grbl` folder (not the outer folder).
3. Open File > Examples > grbl > grblUpload. The sketch holds only one line; that is correct.
4. Plug the Arduino Uno in with its USB cable. Select Tools > Board > Arduino Uno and the right port, then Upload.
   Boards with a CH340 USB chip may need the CH340 driver on older Windows and macOS versions.
5. Open the Serial Monitor at 115200 baud with "Both NL & CR". You should see `Grbl 1.1h ['$' for help]`.

Send these settings one line at a time, each followed by Enter. They are starting values for this machine with
1/16 microstepping and 8 mm lead screws:

| Setting | Value | Meaning |
|---|---|---|
| $100 | 400 | X steps per mm |
| $101 | 400 | Y steps per mm |
| $102 | 400 | Z steps per mm |
| $110 | 1000 | X maximum speed, mm/min |
| $111 | 1000 | Y maximum speed, mm/min |
| $112 | 500 | Z maximum speed, mm/min |
| $120 | 50 | X acceleration, mm/s2 |
| $121 | 50 | Y acceleration, mm/s2 |
| $122 | 50 | Z acceleration, mm/s2 |

400 steps per mm comes from 200 motor steps x 16 microsteps / 8 mm per turn. If your lead screws have a 2 mm lead
instead of 8 mm, use 1600. GRBL's own defaults (250 steps, 500 mm/min, 10 mm/s2) are wrong for this machine. Send `$$`
to list all settings and check them. Homing and limit switches stay off: this build has no endstops.

### 2. Print the parts

Print in PETG (PLA works but is more brittle), 20-40 % infill, 3 or more perimeters. Use supports only where a part
needs them and orient parts so supports are easy to remove. Print:

| File | Qty | What it is |
|---|---|---|
| y axis motor holder left / right | 1 each | Y motors at the back end of the long rails |
| y axis rod holder left / right | 1 each | front end of the long rails, holds the 608ZZ for each Y lead screw |
| x axis carriage left / right | 1 each | ride the Y rods, carry the two X rods; right one holds the X motor |
| spindle carriage | 1 | rides the X rods, holds the Z rods and the Z motor |
| z axis carriage | 1 | rotary tool holder, slides on the Z rods |
| clamp | 1 | closes around the rotary tool body |
| corner connector | 12 | joins the three middle cross members to the long rails |
| case and case top | 1 each | electronics box and lid |
| coupler | 4 | only if you do not use the metal couplers |

The STEP file is the full assembly for editing or checking dimensions; you do not print it.

Clean the parts carefully: thin walls break if you pry too hard. Check that the bearings and the pegs that slide into
the extrusion fit; sand a peg lightly if it is too tight.

### 3. Cut list, drilling and tapping

The printed parts stay the same for any machine size; the lengths below give the original 600 x 340 mm frame.

| Part | Length | Qty | Cut from |
|---|---|---|---|
| 2020 extrusion, long rail | 600 mm | 2 | buy at 600 mm |
| 2020 extrusion, end rail and cross member | 300 mm | 5 | buy at 300 mm |
| 12 mm rod, Y axis | 530 mm | 2 | 600 mm rods |
| 12 mm rod, X axis | 310 mm | 2 | 500 mm rods |
| 12 mm rod, Z axis | 140 mm | 2 | the rest of the 500 mm rods |
| T8 lead screw, Y axis | 500 mm | 2 | as bought |
| T8 lead screw, X axis | 280 mm | 1 | 300 mm screw |
| T8 lead screw, Z axis | 120 mm | 1 | 150 mm screw |
| Plywood table, 9-10 mm | 500 x 340 mm | 1 | plywood sheet |
| Wasteboard, 6 mm | 500 x 340 mm | 1 | 6 mm sheet |

- All five 300 mm extrusions must be the same length. If you cut extrusion yourself, use a mitre saw with a blade for
  aluminium and file the ends square.
- The rods are hardened: a hand saw will not cut them. Clamp the rod in a vise, cut with the angle grinder and a thin
  cut-off disc, then grind a small chamfer on the end so the bearings slide on without damage. Mark each rod before
  cutting and keep the factory end on the side that goes into a bearing first.
- Cut the lead screws the same way. Thread the brass nut on before cutting and screw it off over the cut end
  afterwards: that clears the burr from the thread.
- Long rails: drill one 6.5 mm hole through each end, 10 mm from the end, square to the side face and through the
  centre of the profile. These take the M6 screws that hold the end rails.
- End rails: two of the 300 mm pieces join the long rails. Drill the centre bore of both ends with the 5 mm drill
  about 15 mm deep, then tap M6 with cutting oil. Back the tap out often to clear chips.

Then press the bearings in with a vise, square and slowly:

- LM12UU linear bearings, 12 in total: two end to end in each of the two bores of the spindle carriage and in each of
  the two bores of the z axis carriage (8), and the last four two to each X carriage bore. An X carriage bore is 50 mm
  long and a pair is 60 mm, so centre the pair: each end stands out about 5 mm. Push them in square.
- 608ZZ bearings, 4 in total: one in each Y rod holder, one in the left X carriage, and one in the bottom of the spindle
  carriage. These carry the free ends of the lead screws.

### 4. Build the Z axis

1. Mount the Z motor on top of the spindle carriage with four M3 x 12 screws, connector facing back (towards the
   electronics). Fit a 5-8 mm coupler on the motor shaft.
2. Screw the T8 brass nut to the z axis carriage (tool holder) with M3 x 12 screws.
3. Push the two 140 mm rods down through the top of the spindle carriage, slide the z axis carriage onto them, then
   push the rods on into their lower holes. The holder must slide freely.
4. Thread the 120 mm lead screw through the brass nut, into the coupler at the top and into the 608ZZ at the bottom.
   Tighten the coupler on both shafts. Secure each rod with an M3 screw at the bottom where the part has a hole for it.

### 5. Build the X axis

1. Screw the brass nuts of the two Y lead screws to both X carriages with M3 x 12 screws.
2. Mount the X motor on the right X carriage with four M3 x 12 screws and fit a coupler.
3. Push the two 310 mm rods into the left X carriage, slide the spindle carriage (with the Z axis on it) onto the rods,
   then close with the right X carriage.
4. Thread the 280 mm lead screw through the spindle carriage's nut, into the coupler and into the 608ZZ of the left
   carriage. Tighten the coupler. Move the carriage by turning the lead screw: it must run end to end without binding.

### 6. Build the frame and the Y axis

The guide says "hammer nuts" for the M5 T-slot nuts. The nuts in the Bill of Material slide in: they only enter a slot
from the open end of a rail. Before you close a rail end (holder, M6 screw or corner connector), slide in every nut that
rail still needs: corner connectors, the two table screws on its top slot, and the case. A spare nut per slot does no
harm. Drop-in hammer-head nuts, if you have them, turn into place in any slot at any time.

1. Mount a Y motor in each Y motor holder with four M3 x 12 screws, connectors facing down or back, and fit the
   couplers.
2. Put M5 x 10 screws with hammer nuts loosely into the holder screw holes. Slide each motor holder onto one end of a
   long rail, with the nuts running in the slot, and tighten the screws. The left and right holders must face each
   other.
3. Fix an end rail across the motor end: an M6 x 25 screw goes through the 6.5 mm hole in each long rail into the
   tapped end of the end rail. Do the same with the second end rail at the other end, then slide the Y rod holders onto
   the front ends of the long rails and lock them with M5 x 10 screws and hammer nuts.
4. Fit the three cross members between the long rails, evenly spaced, with four corner connectors each (two at each
   end), M5 x 10 screws and hammer nuts. Measure both diagonals of the frame: they must be equal.
5. Push the 530 mm Y rods into the motor holders, through the X carriage bearings and into the rod holders. Thread the
   500 mm lead screws into the couplers, through the brass nuts in the X carriages and into the 608ZZ bearings of the
   rod holders. Turn the lead screws by hand to move the gantry back and forth; it should move evenly on both sides.
   If it binds, loosen the holder screws, push the gantry to both ends and tighten again.

### 7. The table and wasteboard

1. Cut the 9-10 mm plywood to 500 x 340 mm. Lay it on the frame between the holders and mark the centre lines of the
   three cross members and both end rails.
2. Drill ten 5.5 mm holes on those lines (two per rail) and fix the table with M5 x 16 screws into hammer nuts in the
   top slots. Countersink the heads slightly if they stand proud.
3. Drill a grid of pilot holes for the M5 threaded inserts (about 8 mm, or the size on the insert packet) between the
   rails, for example 3 rows of 4, and screw the inserts in flush with a hex key. These take the hold-down screws.
4. Cut the 6 mm wasteboard to the same size and drill matching clearance holes over the inserts. It sits on top so
   the bit can cut through the work without touching the table. Replace it when it gets worn.

### 8. Mount the rotary tool

The holder is sized for the Dremel 3000. Remove the rotary tool's nose cap, push the tool into the holder from above so
the threaded nose sits in the bottom ring, and refit the nose cap from below to pull it tight. Close the clamp around
the body with M3 x 20 screws and nuts; tighten evenly until the tool cannot rotate or slide. Lead the power cord up and
away so it cannot catch on the gantry.

### 9. Electronics

Mount the Arduino Uno in the case and plug the CNC Shield V3 on top.

1. Jumpers first, because they sit under the drivers. Put three jumper caps under each of the four driver sockets
   (MS1, MS2, MS3): that sets 1/16 microstepping, which the 400 steps/mm assume. Then put two jumpers on the A-axis
   clone header so the A slot copies the Y step and Y direction signals (the pins marked Y next to the A socket). The
   second Y motor then runs on the A slot.
2. Power, with the drivers still out of their sockets (the shield has no reverse-polarity protection). From inside the
   case, push the round socket end of the DC jack adapter into the 7.2 mm round hole in the case wall, as in the
   original (ream the hole slightly if your print came out tight; glue it if it is loose). The 12 V plug goes in from
   outside. Run red and black 18 AWG wire (about 15 cm) from its + and - screws to the shield's power terminal, plus to
   plus and minus to minus. Plug in the 12 V adapter, measure 12 V with + on the shield's + terminal, then unplug it.
3. Plug the four A4988 drivers in with their EN pin on the shield's EN mark. A driver plugged in backwards is destroyed
   at power-up. Stick the heatsinks on.
4. Plug the motors in: X motor to X, Z to Z, the two Y motors to Y and A.
5. Bundle each motor cable in braided sleeve and route it so the gantry cannot pull or pinch it. Screw the case to the
   frame with two M5 x 10 screws and hammer nuts, and close the lid with M3 x 20 screws.

Never plug or unplug a motor while the 12 V supply is on.

#### Set the driver current

Each A4988 has a small potentiometer that sets the motor current. Read the sense resistors next to the chip: R100
(0.1 ohm) is the most common; some boards use R200 or R050.

| Sense resistor | Vref for 1.0 A | Formula |
|---|---|---|
| R100 | 0.80 V | Vref = 0.8 x current |
| R200 | 1.60 V | Vref = 1.6 x current |
| R050 | 0.40 V | Vref = 0.4 x current |

With 12 V on and USB connected, measure between the potentiometer's metal top and the GND pin of the shield, and turn
it with a small plastic or insulated screwdriver. Start at 1.0 A per motor (about 60 % of the 17HS4401's 1.7 A rating).
If an axis skips steps, raise it in small steps; if a motor gets too hot to touch, lower it.

### 10. First moves

1. Install CNCjs (https://cnc.js.org), plug in the USB cable and the 12 V adapter, and connect at 115200 baud with the
   Grbl controller selected.
2. With the spindle off and no bit fitted, jog each axis 10 mm in both directions. If an axis moves the wrong way,
   either turn that motor plug around (with 12 V off) or set the GRBL direction invert mask with `$3`. Both Y motors
   must turn the same way; if they fight each other, turn the A motor plug around.
3. Measure travel: jog X by 100 mm and check with a ruler. If it is off, correct the steps value: new = old x 100 /
   measured.
4. Set the work zero: jog to the front left corner of your work piece and use "zero out" in CNCjs. Lower the bit to
   just touch a piece of paper on the work, and zero Z.

### 11. First cut

Make G-code with any CAM program that writes GRBL-compatible G-code (Fusion with a personal licence, Estlcam, Carbide
Create and others). Clamp the work: hold-down screws M5 x 30 with large washers into the inserts, the washers pressing on
the edge of the work.

Starting points from the original designer, for a 1/8 in end mill (adjust to your machine and bits):

| Material | Feed | Depth per pass | Rotary tool speed |
|---|---|---|---|
| Wood, MDF | 800 mm/min | 3 mm | 8 of 10 |
| Acrylic | 500 mm/min | 1 mm | 6 of 10 |
| Aluminium | 800 mm/min | 0.2 mm | full |

Start slower and shallower than this, then increase. Going too slow also burns wood and melts acrylic. Switch the
rotary tool on by hand before you start the job, and off after the machine has stopped.

### Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| CNCjs will not connect | wrong port or baud | choose the Uno's port, 115200 baud; close the Arduino Serial Monitor |
| Motor hums but does not turn | one coil not connected, or current too low | check the plug and wiring; raise Vref a little |
| Axis moves the wrong way | motor plug orientation | turn the plug around with 12 V off, or use `$3` |
| Gantry twists on Y | the two Y motors fight | Y and A motor must turn the same way; check the clone jumpers |
| Moves are too short or too long | wrong steps per mm or lead screw lead | 400 for 8 mm lead at 1/16; 1600 for 2 mm lead |
| Feeds above 500 mm/min ignored | GRBL default max rate | set `$110`, `$111` to 1000 |
| Steps lost in hard cuts | too deep or too fast | lower depth per pass and feed; check the couplers are tight |
| Carriage binds at one end | rods not parallel | loosen the holder screws, run the axis end to end, retighten |
| Driver very hot | current too high | lower Vref; keep the heatsink on |

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-dremel-cnc-3d-printed/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=dremel-cnc-3d-printed)
- [Bill of Material (PDF)](docs/3D%20Printed%20Desktop%20CNC%20Router%20for%20a%20Rotary%20Tool%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/3D%20Printed%20Desktop%20CNC%20Router%20for%20a%20Rotary%20Tool%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the 13 print files (STL) this build uses: X, Y and Z carriages, spindle carriage, rotary tool clamp, Y motor and rod holders, corner connector, coupler, electronics case and lid, plus the STEP assembly for editing (renamed `cnc assembly v57.step`), unchanged from the original.
- `source/upstream/` - the files attached to the original Instructable (`Instructable, published 2019-03-28`): the 13 STL files, the STEP and IGES assembly in `files/` and the author's step photos in `images/`. Unchanged.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifest with hashes, the Instructable record and its licence record.
- `images/` - cover image.

## Credits and license

Original design, files and photos: Nikodem Bartnik (Nikus), DIY 3D Printed Dremel CNC - https://www.instructables.com/DIY-3D-Printed-Dremel-CNC/ (Instructable `Instructable, published 2019-03-28`).

Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0) - see `LICENSE.md`. The original Instructable, its print files and photos were published by Nikodem Bartnik (Nikus) under CC BY-NC-SA 4.0 (Instructables licence record in `docs/upstream-license.txt`). This remix is shared under the same licence: credit the original author, non-commercial use only, and share changes under the same terms. GRBL, the firmware the guide installs, is a separate GPL-3.0 project and is linked, not included. Dremel is a trademark of Robert Bosch Tool Corporation; this project is not connected with it.

Changes in this repository: a new build guide (flashing GRBL 1.1h with speed and acceleration values first, printing, a cut list, cutting, drilling and tapping, Z, X and Y assembly, frame, table and wasteboard, mounting the rotary tool, electronics with driver current, first moves, first cut, safety and troubleshooting) and a Bill of Material with current US-available parts, one row per screw size and stock length, metal couplers and a 12 V 5 A plug-in adapter. Print files unchanged.

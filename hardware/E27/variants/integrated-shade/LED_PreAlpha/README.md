# Velluneo LED PreAlpha

This branch records the A1 study for the replaceable LED and diffuser module. Open
[Velluneo_LED_D40.kicad_pro](Velluneo_LED_D40.kicad_pro) in KiCad 10. The checkpoint
covers the LED board, schematic, local libraries and previews. Its base revision is
`f52c440eeec655a3e7bda829f08033818973f28b`.

![A1 3D view with the mounting band highlighted](preview/3d-mounting-band.png)

[Top layout](preview/top-layout.png) · [3D assembly model](preview/Velluneo_LED_D40_A1.glb)

## Board and interface

- 40 mm diameter, 1.6 mm nominal thickness and one populated copper layer. The
  fabrication proposal is an aluminium-core PCB with white solder mask, 1 oz
  copper and lead-free HASL. KiCad's B.Cu placeholder is empty.
- 20 Everlight 2835 LEDs in series, with eight at a radius of 9.5 mm and twelve
  at 14.5 mm. Top traces are 0.60 mm wide and use curved routing with no vias.
- A provisional 5 mm centre opening carries two insulated wires. The flat
  2 mm band at the board edge is reserved for clamping to the heat spreader.
  The band colour on the PNG is an annotation.
- [SC09-SB01-R2 J2](../../../workflow/integrated-shade/compact-09/startup-correction-SB01-R2/source/driver-led-interface.proposed.json)
  supplies J1.1 `LED_PLUS` and J1.2 `DC_RETURN`. The current target is about
  133 mA at a nominal string voltage of 60 V. The driver output is mains-referenced.
- LED footprint follows the manufacturer's package and land-pattern drawing.
  Pin 1 is cathode and pin 2 is anode. The STEP model represents nominal package
  geometry. The LED symbol is adapted from KiCad Device:LED.
  [Everlight datasheet](https://evelta.com/content/datasheets/012-67-21S-KK7C-H407034Z15-DT-GC.pdf)
  · [KiCad library license](https://www.kicad.org/libraries/license/)

## Colour variants

- Warm white, 3000 K: Everlight `67-21S/KK7C-H306534Z15/DT(GC)`, JLCPCB
  [C22362735](https://jlcpcb.com/partdetail/C22362735).
- Neutral white, 4000 K: Everlight `67-21S/KK7C-H407034Z15/DT(GC)`, JLCPCB
  [C182223](https://jlcpcb.com/partdetail/193622-67_21S_KK7C_H407034Z15_DT_GC/C182223).
  This is the population recorded in the A1 schematic.
- Cool white, 6500 K: Everlight `67-21S/KK7C-H657034Z15/DT(GC)`, JLCPCB
  [C385305](https://jlcpcb.com/partdetail/359140-67_21S_KK7C_H657034Z15_DT_GC/C385305).

Use one of these part numbers for all 20 LEDs on a board. Check stock, assembly
minimums, voltage at cold start and stabilised flux with the actual diffuser for
each selected population.

## Checkpoint and open items

KiCad 10.0.6 reported zero [ERC findings](checks/erc.json), zero
[DRC findings, unrouted connections and schematic parity findings](checks/drc.json).
The design check covers 20 LEDs, 42 pads and the intended 21-net series graph.
This checkpoint has no independent stage review or manufacturing release.

The mechanical design still needs the wire protection, clamp tolerances and
heat-spreader interface. The baseline prototype assumes an open lighting fixture
and heat transfer through the section between the E27 base and the light module.
Use aluminium as the cooling baseline. A thermally conductive printed part
remains a comparison candidate for bench testing. Confirm electrical isolation
from accessible parts and validate thermal performance and fabrication settings
for the selected MCPCB assembly service before release.

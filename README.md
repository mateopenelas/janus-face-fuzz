# Janus Face: Dual Silicon/Germanium Fuzz

A dual fuzz pedal based on the classic Fuzz Face, with two independent circuits on one board: a germanium stage (MP16B, PNP) and a silicon stage (BC108, NPN), selected with a toggle switch. Designed in KiCad 9.

<p align="center">
  <img width="420" alt="Main board 3D render, control side" src="docs/images/main-board-3d-controls.png" />
  <img width="420" alt="Main board 3D render, component side" src="docs/images/main-board-3d-components.png" />
</p>

> **Status:** fabricated (JLCPCB, July 2026), **not yet assembled or tested**. See [Bring-up checklist](#bring-up-checklist).

<p align="center">
  <img width="640" alt="Fabricated main boards and footswitch boards from JLCPCB" src="docs/images/fabricated-boards.jpg" />
</p>

## Features

- **Silicon / germanium selector:** a DPDT switch routes input and output to one of the two Fuzz Face circuits. The inactive circuit has 1 MΩ pull-downs on its input and output so it does not float.
- **Socketed transistors and ICs:** the four transistors sit in sockets, so pairs can be tested and matched for gain and leakage without exposing them to soldering heat. The LT1054 and TL072 are socketed too.
- **Fixed fuzz, pre-gain control:** in the original Fuzz Face the fuzz pot was usually left at maximum, so here the second-stage emitter resistor of each circuit is fully bypassed (C6 and C12, 47 µF), fixing the gain at its maximum. The amount of fuzz is controlled instead by a pre-gain potentiometer before the selector, which attenuates the guitar signal without changing the bias of the fuzz. Both ideas come from the JHS 3 Series Fuzz.
- **Bias control with calibration trimpots:** as in the JHS 3 Series Fuzz, a panel potentiometer varies the bias of the circuit. Here it is a dual-gang pot (one gang per circuit), and each circuit adds internal trimpots, not present in the JHS design, to calibrate the range of the panel control so the sweet spot falls where wanted on the knob.
- **Fat switch:** as in the JHS 3 Series Fuzz, adds 4.7 µF in parallel with the input capacitor, here in both circuits at once.
- **Optional output buffer:** TL072 at unity gain, switched in or out with a DPDT. The unused half of the op-amp is terminated.
- **True bypass:** 3PDT footswitch on a separate board, which also switches the status LED.

## Power: running a PNP germanium circuit from a standard 9 V supply

The original germanium Fuzz Face uses PNP transistors and needs the opposite polarity to the rest of a pedalboard, so it cannot share a standard center-negative 9 V supply.

This design generates a negative rail on board with an **LT1054** switched-capacitor converter. The idea of a charge-pump negative rail comes from the PedalPCB Twin Face, which uses a TC1044SCPA (a pin-compatible upgrade of the 7660); this design uses an LT1054 instead, with the power stage designed from its datasheet:

- Reverse-polarity protection (1N5817) and RC filtering on the +9 V rail.
- LT1054 in regulation mode, with a low-ESR tantalum flying capacitor and the feedback network from the datasheet's basic regulator configuration.
- Additional RC filtering between the negative rail and the germanium stage.

### Negative rail voltage

The output voltage is set by R18 (VREF to FB) and R19 (FB to VOUT):

$$
|V_{OUT}| = \left(\frac{V_{REF}}{2} - 40\ \text{mV}\right)\left(\frac{R_{19}}{R_{18}} - 1\right) = 1.21\ \text{V}\cdot\left(\frac{150\ \text{k}\Omega}{20\ \text{k}\Omega} - 1\right) \approx 7.87\ \text{V}
$$

−9 V cannot be reached from a 9 V supply: after the protection diode and the converter's switch losses, the most negative voltage the converter can reach unregulated is roughly −8.2 V. The value is set below that limit so the regulator keeps headroom and the rail does not follow supply variations. VREF has a ±6 % tolerance, so the actual voltage can vary between units and R19 may need adjusting after assembly.

A lower supply is not a problem for a germanium Fuzz Face: the bias controls re-center the transistors' operating point.

## PCB

| Board | Size | Notes |
|---|---|---|
| Main board | 50 × 80 mm, 2 layers | Controls on the top side, components on the bottom. Hand-routed. |
| Footswitch board | 30 × 22 mm, 2 layers | 3PDT footswitch and jack connections. Linked to the main board by 4 wires (IN, GND, LED, OUT). |

The footswitch is on a separate board because the pots and the footswitch have different mounting heights.

<p align="center">
  <img width="320" alt="Footswitch board 3D render with the 3PDT switch" src="docs/images/footswitch-board-3d.png" />
</p>

Main board layout details:

- Net classes: 0.3 mm for signal, 0.8 mm for power and the LT1054 capacitor loop, 1.0 mm for ground.
- Teardrops on pads, 1 oz copper, lead-free HASL finish.
- Short traces in the LT1054 flying-capacitor loop.
- Before fabrication, the audio input was rerouted to avoid running parallel to the +9 V rail.

| Top | Bottom |
|---|---|
| ![Main board, top](docs/images/main-board-top.png) | ![Main board, bottom](docs/images/main-board-bottom.png) |
| ![Footswitch board, top](docs/images/footswitch-board-top.png) | ![Footswitch board, bottom](docs/images/footswitch-board-bottom.png) |

## Bring-up checklist

- [ ] Measure the +9 V rail and the negative rail before inserting the transistors. Expected negative rail: about −7.9 V.
- [ ] If needed, adjust R19 so the negative rail sits about 0.4 V below the converter's unregulated maximum.
- [ ] Check each transistor's pinout against the socket before inserting it.
- [ ] Set the bias trimpots for each circuit.
- [ ] Check the selector, Fat switch, buffer switch, true bypass and LED.

## Repository contents

```
hardware/
  main-board/          KiCad project (schematic and PCB)
  footswitch-board/    KiCad project (schematic and PCB)
  libraries/           Custom symbols (00pedales.kicad_sym) and footprints (Pedales.pretty)
  3d-models/           Third-party STEP models, not included (see README inside)
gerbers/               Gerbers for rev 1.0 (same geometry as the boards fabricated in July 2026)
docs/                  Schematics in PDF and board renders
```

Open the `.kicad_pro` files with KiCad 9. Each project includes its own library tables pointing to `hardware/libraries/`, so no extra setup is needed. The schematics are also available as PDF: [main board](docs/schematic-main-board.pdf), [footswitch board](docs/schematic-footswitch-board.pdf).

## Credits

- **Fuzz Face** (Arbiter, 1966): base circuit for both stages.
- **JHS 3 Series Fuzz:** fixed fuzz with pre-gain control, bias control and Fat switch concepts.
- **PedalPCB Twin Face:** an existing dual PNP/NPN Fuzz Face, consulted as a reference during design. The idea of generating the negative rail with a charge pump comes from it.

## License

Hardware design files are licensed under the [CERN Open Hardware Licence Version 2 – Permissive](LICENSE) (CERN-OHL-P-2.0).

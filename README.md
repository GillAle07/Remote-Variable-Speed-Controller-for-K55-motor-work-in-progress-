# Remote SlumberQuiet K55 Motor Controller

A work-in-progress, remote-controlled variable-speed controller for a Casablanca ceiling fan with a K55 motor. The design is split across a control board and a power/interface board intended to fit within the fan's switch cap.

The project aims to provide incremental speed adjustment, fan direction control, light control, and audible feedback. The DS1804 digital potentiometer is a 100-position device; the exact relationship between its positions and usable fan speeds still needs testing. Earlier project descriptions also mention two light functions and a linear-pass MOSFET for quiet operation, but the current board files do not establish the complete implementation of either feature.

> **Safety and project status:** This is an unverified, mains-related design, not a finished or certified product. Do not fabricate, connect to a fan, or energize the assembly based on this README. Mains voltages can cause serious injury, fire, or death. An appropriately qualified engineer must review the design, protection, isolation, components, and intended installation before any testing. Do not work on or probe an energized assembly.

## Repository contents

Open the two KiCad projects to inspect their schematics and PCB layouts:

| Board | Project | Schematic | PCB | Description |
| --- | --- | --- | --- | --- |
| Top | [KiCad project](Remote%20Slumber%20Quiet%20top%20board.kicad_pro) | [Schematic](Remote%20Slumber%20Quiet%20top%20board.kicad_sch) | [PCB](Remote%20Slumber%20Quiet%20top%20board.kicad_pcb) | Control and logic; rectangular, 85 × 45 mm, two copper layers. |
| Bottom | [KiCad project](Remote%20Slumber%20Quiet%20bottom%20board.kicad_pro) | [Schematic](Remote%20Slumber%20Quiet%20bottom%20board.kicad_sch) | [PCB](Remote%20Slumber%20Quiet%20bottom%20board.kicad_pcb) | Power and switching interface; stepped, approximately 85 × 65 mm overall, four copper layers. |

The [component inventory and circuit description](SlumberQuiet_Component_Inventory_and_Circuit_Description_UPDATED.txt) documents the component references, footprints, design corrections, and outstanding engineering checks for the current boards. Matching schematic references and PCB footprints does **not** establish electrical connectivity, manufacturability, or safety.

## Circuit overview

The diagram is a **functional overview**, not a wiring diagram or a verified pin-level signal path. Links represent conceptual associations or intended interfaces; their detailed routing and behavior require verification. Blocks on the same board are grouped for clarity, not to assert an isolation boundary.

```mermaid
flowchart LR
	Remote[Remote-control interface] -.-> J1[Bottom J1: RMTCTRL]
	Mains[Mains supply] -.-> Power
	subgraph Bottom[Bottom board: power and interface]
		J1
		Power[HLK-5M05 AC/DC supply]
		Rectifier[D8–D11 rectifier group and associated circuitry]
		Interface[PC817 optocoupler and MCP6001U op-amp]
		Relays[Fan, light and direction relays]
		Headers[Board-to-board connectors J2 and J3]
	end
	subgraph Top[Top board: control and logic]
		TopHeaders[Board-to-board connectors J4 and J3]
		Speed[DS1804 digital potentiometer and minimum-speed trim]
		Logic[NE555 timers, LM393 comparator, op-amp and flip-flop logic]
		Sounder[Transistor-driven sounder]
	end
	Headers <-.->|Control and supply interfaces; pinout unverified| TopHeaders
	TopHeaders -.- Speed
	Speed -.- Logic
	Logic -.- Sounder
	J1 -.- Headers
	Power -.- Headers
	Interface -.- Headers
	Rectifier -.- Interface
	Relays -.- Headers
	Relays -.-> Loads[Fan, direction and light connections]
	Rectifier -.-> MotorPath[Motor-control power path: verify implementation]
```

### Major circuit elements

- **Remote and board interfaces:** Bottom-board J1 is labelled `RMTCTRL`. Bottom J2 (four pins) and J3 (six pins) are labelled “To Top”; top J4 (four pins) and J3 (six pins) are labelled “From bot.” These are apparent mating pairs, not a verified wiring specification. Confirm each pin, signal direction, voltage domain, and connector orientation before making a harness.
- **Speed setting:** Top-board U1 is a DS1804 digital potentiometer. The schematic includes `UP`, `DWN`, and `Wiper` labels, and RV1 is marked for minimum speed. The digital pot provides an adjustable setting; the complete mapping from commands to motor speed remains to be verified.
- **Timing, comparison, and logic:** Four NE555P timers, an LM393 dual comparator, an MCP6001U op-amp, and 74LS74/74LVC1G74 flip-flops make up the top-board signal-processing and control logic. Timers provide timing functions, comparators compare signals against thresholds, and flip-flops can retain logic states. Trace and test the actual nets before assigning a specific timing or latching function to each stage.
- **Audible feedback:** The top board includes a sounder and transistor driver. LS1 is labelled “Speaker” in the schematic and “Beeper” on the PCB; confirm the actual component and make the values consistent.
- **Power and signal interface:** The bottom board contains an HLK-5M05 AC/DC module, a PC817 optocoupler, and an MCP6001U op-amp. The module provides an isolated AC/DC supply and the optocoupler transfers a signal optically; the actual power domains, signal routing, and isolation integrity must be checked in the complete design. The presence of isolated components alone does not establish that the assembled circuit is safely isolated.
- **Rectification and switching:** Bottom-board D8–D11 are 1N5406 rectifier diodes. Relays K1, K2, and K3 are labelled Fan, Light, and Direction; associated connectors and nets provide motor, light, and direction interfaces. Verify the relay drive, contact ratings, connected loads, and exact switching behavior.

**Motor-control limitation:** Neither current schematic nor PCB contains the previously described IXTP15N50L2 main linear-pass MOSFET. The top-board Q1 is a 2N7000, not that power device. If a separate pass device or motor-control assembly is intended, its components, power path, wiring, and protection must be documented and reviewed separately. Labels such as `PWM` and `Gate Out` do not by themselves establish a complete motor-drive circuit.

## Verification needed

- Run KiCad electrical-rule checks (ERC) on both schematics and design-rule checks (DRC) on both PCBs; resolve or document violations. Compare schematic netlists with PCB connectivity and check all external and board-to-board connections.
- Establish the 5 V, 12 V, isolated, and mains-referenced domains from actual pin-level connectivity. Verify each MCP6001U supply against its datasheet, as well as optocoupler current and transfer-ratio margins.
- Select and document component ratings: relay coil voltage and inductive-load contact ratings; capacitor voltage and safety class; resistor power and voltage ratings, especially bottom-board 2 Ω R15; connector and wire ratings; and exact device packages and pinouts.
- Review fusing, fault and surge protection, relay flyback suppression, isolation, creepage, clearance, thermal behavior, and enclosure/mechanical fit against the applicable requirements and component datasheets.
- Confirm the intended operating behavior, including speed range and steps, light functions, direction switching, audible feedback, and any external motor-control stage. No operating or safety certification is implied by the component inventory.

## Suggested repository improvements

1. Add a verified bill of materials with manufacturer part numbers, ratings, quantities, and datasheet links; document substitutions and the KiCad version used.
2. Add reviewed connector pinout and voltage-domain diagrams, including mating orientation and the external motor-control assembly if required.
3. Record ERC/DRC results, schematic-to-PCB connectivity checks, known issues, and a revision history. Reconcile the LS1 value between schematic and PCB.
4. Document a qualified engineering review and a test plan covering protection, isolation, motor-load ratings, heat, enclosure fit, and functional behavior before declaring a release.
5. Review the tracked KiCad local-preference and lock files and add appropriate ignore rules for machine-specific or temporary files; retain shared project settings deliberately.

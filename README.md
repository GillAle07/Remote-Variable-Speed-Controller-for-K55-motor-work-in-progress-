# Remote SlumberQuiet K55 Motor Controller

A work-in-progress, remote-controlled variable-speed controller intended for a Casablanca ceiling fan with a K55 motor. The design is split across two KiCad boards intended to fit inside the fan's switch cap.

The project aims to provide 100-step speed adjustment, fan direction control, light functions, and audible feedback. These are **design goals**, not a claim that every function has been tested or fully implemented in this revision.

> **Safety and status:** This design contains hazardous mains-related circuitry and is not electrically validated or safety certified. Do not treat this repository as a wiring guide or energize the assembly without a qualified review of the circuit, isolation, protection, ratings, and enclosure. Do not work on or probe an energized assembly.

## Repository contents

| Board | KiCad project | Schematic | PCB | Physical design |
| --- | --- | --- | --- | --- |
| Top: control | [Project](Remote%20Slumber%20Quiet%20top%20board.kicad_pro) | [Schematic](Remote%20Slumber%20Quiet%20top%20board.kicad_sch) | [PCB](Remote%20Slumber%20Quiet%20top%20board.kicad_pcb) | 85 × 45 mm, rectangular, two copper layers |
| Bottom: power and interface | [Project](Remote%20Slumber%20Quiet%20bottom%20board.kicad_pro) | [Schematic](Remote%20Slumber%20Quiet%20bottom%20board.kicad_sch) | [PCB](Remote%20Slumber%20Quiet%20bottom%20board.kicad_pcb) | Approximately 85 × 65 mm overall, stepped outline, four copper layers |

The [component inventory and circuit description](SlumberQuiet_Component_Inventory_and_Circuit_Description_UPDATED.txt) documents the parts, footprints, board dimensions, discrepancies, and outstanding engineering checks for the supplied KiCad revision. Its schematic-to-PCB reference comparison found 42 unique references and footprints on the top board and 29 on the bottom board. Matching references alone do **not** establish electrical connectivity or safety.

Open the relevant project in KiCad to inspect its schematic and PCB. Check the two boards and their interfaces together; they are separate projects.

## Circuit overview

The diagram is a **conceptual functional overview**, not a netlist, wiring diagram, or verified isolation map. Arrows indicate intended functional relationships, not necessarily direct electrical connections or signal direction at individual pins. The linear MOSFET is mounted externally on a heatsink; its exact connections, the timing, and the power domains still require verification.

```mermaid
flowchart LR
	Mains["Mains supply"]
	Remote["Remote-control interface"]
	Motor["K55 motor and associated wiring"]
	Light["Fan light load"]
	MOSFET["External IXTP15N50L2 linear MOSFET on heatsink"]

	subgraph Bottom["Bottom board: power and interface"]
		Supply["HLK-5M05 AC/DC module"]
		Rectifier["D8–D11 rectifier group"]
		Interface["Remote and board interfaces"]
		Isolation["PC817 optocoupler and MCP6001U signal circuitry"]
		Relays["Fan, light and direction relays"]
		Power["Motor-related power/control nets"]
	end

	subgraph Top["Top board: command and control"]
		Timing["NE555 timers, LM393 comparator and flip-flop logic"]
		Speed["DS1804 digital potentiometer and minimum-speed trim"]
		Sound["Sounder and driver"]
	end

	Mains --> Supply
	Mains --> Rectifier
	Remote --> Interface
	Supply -. "5V supply; domains to verify" .-> Interface
	Interface -. "board-to-board control" .-> Timing
	Timing -.-> Speed
	Timing -.-> Sound
	Speed -. "control signals" .-> Isolation
	Interface -. "control signals" .-> Relays
	Rectifier -.-> Power
	Isolation -. "gate control; path to verify" .-> MOSFET
	Relays -.-> Motor
	Relays -.-> Light
	Power -.-> MOSFET
	MOSFET -.-> Motor
```

### Major circuit elements

- **Remote and board interfaces:** Bottom-board J1 is labelled `RMTCTRL`. Bottom J2 (four pins) and J3 (six pins) are labelled `To Top`; the corresponding top-board connectors are J4 (four pins) and J3 (six pins), labelled `From bot`. These are conceptual pairings only: verify every pin, voltage domain, and connector orientation before making a connection.
- **Speed setting:** Top-board U1 is a DS1804 digital potentiometer. The `UP`, `DWN`, and `Wiper` labels support an increment/decrement speed-setting function, while RV1 is labelled as a minimum-speed adjustment. The exact resistance suffix, control sequence, and resulting speed behavior remain to be verified.
- **Timing, comparisons, and logic:** Four NE555P timers, an LM393 dual comparator, an MCP6001U op-amp, a 74LS74 dual flip-flop, and a 74LVC1G74 flip-flop are present on the top board. Together with the labelled control nets, they indicate timing, comparison, signal-conditioning, and state-holding functions. The behavior of each stage and the two intended light functions need pin-level analysis and testing.
- **Audible feedback:** Top-board LS1 and transistor circuitry provide a sounder-related function. LS1 is named `Speaker` in the schematic and `Beeper` on the PCB; confirm the actual part and its drive requirements.
- **Power and rectification:** Bottom-board U2 is an HLK-5M05 AC/DC module. D8–D11 are 1N5406 rectifier diodes; D3 is a 1N4742A zener, and R15 is a 2 Ω resistor. Their exact operating conditions and component ratings require review. The board contains both `5V` and `12V` labels; confirm their sources and the supply voltage at each device.
- **Isolation and signal conditioning:** The bottom board includes a PC817 optocoupler and MCP6001U op-amp, along with `PWM` and `Gate Out` labels. The gate connection is intended for the external linear MOSFET. Verify the actual signal path and isolation boundary from pin-level connectivity; the presence of an optocoupler or isolated supply does not by itself establish that the complete assembly is isolated.
- **Load switching:** Bottom-board K1, K2, and K3 are labelled `Fan`, `Light`, and `Direction`. These relay names indicate their intended switching roles, but their exact coil voltage, contact ratings, wiring, and motor-load suitability are not specified by the generic footprints.

**External power stage:** The linear MOSFET is an [IXTP15N50L2](https://www.digikey.com/en/products/detail/littelfuse-ixys/IXTP15N50L2/2117346), mounted on a heatsink outside the circuitry represented by these boards; its gate connects to the controller. This part identification was supplied separately and is not shown as a placed component in either current schematic or PCB. The top-board Q1 is a 2N7000, not the external device. Verify all MOSFET terminal connections, electrical ratings, heatsink isolation, and thermal design.

## Engineering checks before fabrication or power-up

1. Perform a qualified mains-safety review: identify all mains-referenced and isolated domains, applicable protection and fuse requirements, creepage and clearance, relay contact ratings, enclosure isolation, and thermal conditions.
2. Verify component selection and ratings, including resistor power and voltage, capacitor voltage and safety class, relay coils and inductive-load ratings, connector ratings, and the actual HLK-5M05 and PC817 parts. In particular, R15's wattage is not specified.
3. Verify both MCP6001U supply connections against the selected device datasheet; do not assume a `12V`-labelled net is suitable for the op-amp. Check the PC817 drive, zener dissipation, relay coil drive and suppression, and the 74LVC1G74 package and pinout.
4. Run KiCad ERC and DRC on both projects, investigate violations, and compare the schematic netlists with the PCB connectivity. The existing inventory does not claim these checks have passed.
5. Verify the board-to-board pinout and physical orientation, external connector assignments, mounting features, and enclosure fit. Document and review the external MOSFET connections and heatsink before attempting a complete system design or test.

## Suggested repository improvements

- Add a reviewed BOM with exact manufacturer part numbers, ratings, tolerances, approved substitutions, and an explicit distinction between board-mounted and external parts.
- Document the complete system schematic, external motor power stage, remote receiver, and verified connector pinouts, including pin 1, signal direction, voltage domains, and mating hardware.
- Record the intended behavior and test results for speed steps, direction, light functions, startup, fault conditions, and sounder feedback.
- Resolve the LS1 schematic/PCB value mismatch and document the intended manufacturing meaning of the bottom-board circular graphic features.
- Record the KiCad version and board revisions; add reviewed ERC/DRC reports, schematic PDFs, and fabrication outputs when the design is ready for release.
- Review tracked local KiCad state and temporary lock files, and add appropriate ignore rules for generated or machine-specific files.

These are recommendations, not completed design changes or safety approvals.

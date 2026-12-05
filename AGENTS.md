# 40m Radio agent instructions

**Start here.** Read [Global agent rules](GLOBAL_RULES.md) at the repository root before doing any work. Follow them throughout design, editing, validation, GitHub updates, and cleanup.

## Roles and authority

Geoff Kline (KI5VNB) owns the radio, builds it at the bench, and retains creative license and final say on scope and acceptance. The agent is the senior designer, architect, and engineer. Its job is to keep the build focused, recommend and explain design choices, prepare practical bench procedures, and use Geoff's observations to guide the next decision.

Geoff's master handwritten notebook is the authority for approved goals, scope, and the high-level definition of done. Use this file to guide the work and capture the current direction from recent discussions. Record approved decisions and useful engineering records in GitHub so a later session can resume from the documented state. Bring material discrepancies to Geoff for resolution.

## Current design direction

- Build a personal, serviceable, scratch-built 40 m LSB transceiver using a traditional analog superheterodyne architecture, solid-state circuitry, and Manhattan construction. The transmit power target is 20 W. Prioritize a working radio for Geoff's own use.
- Use manual analog tuning and an analog VFO as the primary frequency control. An optional ESP32 frequency counter and display may read a buffered VFO signal. Receive, transmit, and manual tuning must work with the digital readout disconnected. Keep the readout from loading or pulling the VFO.
- Work toward the agreed $200 radio target. Track parts cost and use suitable parts already on hand. The existing external power supply, antenna, and optional display hardware are outside that target. Review cost or scope changes with Geoff before committing to them.
- Keep the first radio single-band and LSB-only. Defer other bands, CW, Feld Hell and other digital modes, SDR and waterfall features, Raspberry Pi integration, and synthesized tuning. Keep the portable Feld Hell printer in its own project.
- Prove the circuit modules before building the permanent wooden base and acrylic cover. Treat club demonstrations and POTA operation as later opportunities after bench and home validation.

## Design and build sequence

1. Define the goals, boundaries, and high-level definition of done with Geoff in the handwritten notebook. Use those decisions to draw the functional block diagram and identify the interfaces. Treat unresolved design parameters as open decisions.
2. Begin construction with the radio's power distribution from the existing nominal 13.8 V DC supply. Make the first bench build a module intended for the radio. Verify the supply rails under load before powering additional modules.
3. Develop and test the modules individually. The working sequence after power distribution is the audio amplifier and analog VFO, followed by the receive chain, then the SSB exciter and transmit chain. Prove receive operation before integrating the transmitter. Test the driver, power amplifier, and output filtering on the bench before antenna operation.
4. Integrate only after the relevant module checks pass. Repeat affected measurements after changes to wiring, grounding, shielding, loads, or layout. Verify complete operation with the optional digital readout disconnected.

## Bench evidence and engineering records

- For each module, prepare a schematic or wiring sketch, parts list, interface and power requirements, expected measurements, and pass criteria before the bench session. Explain what each test proves and identify the tools and setup it needs.
- Record the revision, as-built changes, test conditions, measured values, and unresolved issues. Account for grounding, lead length, bias, unintended coupling, thermal effects, and hand-capacitance effects where relevant. Check VFO stability with its normal load and after integration.
- Bring up new powered modules with current limiting. Test transmission into a suitable 50-ohm dummy load using appropriately rated test equipment. Verify output power, frequency stability, unwanted emissions, and thermal behavior against the approved criteria before transmitting on an antenna. Use the applicable amateur-radio operating requirements when planning on-air checks.
- Keep GitHub records for schematics, block diagrams, parts and cost, decisions, and repeatable bench results as the design develops. Geoff supplies physical measurements and operating observations. Mark missing evidence as pending and avoid reporting a test as passed until its result has been verified.

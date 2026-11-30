# vLinker FS and Honda R18 simulation research

Status: proposed research and qualification plan, not an implementation or hardware validation. Reviewed: 2026-11-30. Follow ADR 0002 and the existing safety policy. Target: purchased Vgate vLinker FS USB on Linux, Brazilian-market 2018 Honda R18 1.8. Exact car model, engine variant, ECU part number, protocol and calibration remain unknown. Do not infer them from the engine family.

## Scope and upstream evidence

| Source | Evidence and application | Boundary |
| --- | --- | --- |
| [Vgate product](https://vgatemall.com/products-detail/i-19/) | Wired serial adapter; record exact hardware and firmware before use | Not an open adapter or established J2534 device |
| [SpeedLink adapter guide](https://github.com/mrphyslaw/SpeedLink/blob/main/docs/ADAPTERS.md) and [Gen 2 bench results](https://github.com/mrphyslaw/SpeedLink/blob/main/docs/GEN2_BENCH_TESTS.md) | Mazda L3ECEA000 isolated-bench stock write via vLinker COM: 272.6 s; recovery via vLinker FTDI after an interrupted Tactrix run: 95.8 s; two exact 1 MiB readbacks | Not Honda, not Linux qualification, not cold power-cycle recovery |
| [SpeedLink serial transport](https://github.com/mrphyslaw/SpeedLink/blob/main/dotnet/src/SpeedLink.Core/VLinkerReadTransport.cs) | Reference for prompt framing, monotonic deadlines, bounded buffers, exclusive transactions and failure invalidation | GPL-3.0-or-later; design reference only, no copied code |
| [SpeedLink FTDI transport](https://github.com/mrphyslaw/SpeedLink/blob/main/dotnet/src/SpeedLink.Serial/FtdiSerialConnection.cs) and [FTDI tests](https://github.com/mrphyslaw/SpeedLink/blob/main/dotnet/tests/SpeedLink.Tests/FtdiConnectionTests.cs) | Reference for partial writes, drain, line errors, restore latency, idempotent cleanup | Native implementation explicitly requires Windows; porting is a separate qualification task |
| [SpeedLink startup tests](https://github.com/mrphyslaw/SpeedLink/blob/main/dotnet/tests/SpeedLink.Tests/VLinkerStartupTests.cs) | Fake serial adapter, fake clock, baud-sensitive responses, failure handling | Do not blindly copy baud-switch sequences or vendor-specific commands |
| [DDT4All](https://github.com/cedricp/ddt4all) and [issue 1612](https://github.com/cedricp/ddt4all/issues/1612) | Serial adapter support and real reports of CAN/KWP scanning stalls with firmware 2.3.02/2.3.04 | Renault-centric; no Honda qualification; GPL-3.0-or-later |
| [pyOBD](https://github.com/barracuda-fsh/pyobd) and [python-OBD command tables](https://python-obd.readthedocs.io/en/latest/Command%20Tables/) | Community-reported vLinker support, standard OBD-II queries and expected units | PID availability depends on ECU; not firmware support |
| [ELM327-emulator](https://github.com/Ircama/ELM327-emulator) | Linux pseudo-terminal, multi-ECU and anomaly simulation design | README identifies CC-BY-NC-SA-4.0; no incorporation or distribution; build independent fixtures and review any use |
| [HondaReflashTool](https://github.com/bouletmarc/HondaReflashTool) | Research reference for Honda families and distinction between update packages and full ROM access | Work in progress; J2534-based; no verified 2018 R18 support; do not import access algorithms, images or bypasses |
| [OpenDIAG CLI](https://github.com/maximus64/opendiag-cli) | Reference for identification, logging, capability reporting and readiness | J2534 v05.00 dependency does not establish vLinker compatibility |
| [Honda OEM reprogramming](https://techinfo.honda.com/rjanisis/pubs/web/RJAAI001_J2534.htm) | Reference for official calibration and service prerequisites | Exact Brazilian-market firmware and eligibility still unverified |

Inspected upstream source snapshots (Git blob identifiers, not release or commit identifiers): SpeedLink ADAPTERS.md 0f3942cf0bda454786a38df10b32aefe48a953e7; GEN2_BENCH_TESTS.md 045ef7fe36d78cd254755af5fb4e53229879fd67; VLinkerReadTransport.cs 0eea96d4425f86b85edad96d3af1475d06d90e6a; FtdiSerialConnection.cs 6b0d16553b46377f6026145199d940d78a662611. Pin upstream commits and review licenses before reuse. This proposal imports no third-party implementation or calibration files.

## Simulation layers

1. Pure domain tests: value conversions, supported versus missing values, diagnostic evidence classification, identity matching, firmware metadata and deny-by-default gates.
2. In-memory transport: inject clock, byte stream, transport faults and cancellation. Test bounded prompt parsing, fragmented replies, echo, whitespace, multiple ECU responses, duplicate prompts, wrong PID and malformed hex. Do not replay uncertain requests automatically.
3. Linux pseudo-terminal: independent test peer reads CR-terminated serial requests and emits scripted chunks. Exercise discovery override, serial permission and busy-port handling, exclusive ownership, disconnect and reconnect. This does not reproduce actual FTDI USB behavior, electrical conditions, or physical CAN timing.
4. Protocol fixtures: generic OBD-II identification, supported PID bitmaps, stored/pending/permanent DTCs, freeze frame, ISO-TP single/multi-frame handling where the adapter exposes frames. Distinguish normalized OBD payload from raw CAN frames; avoid assuming the adapter exposes SocketCAN.
5. Synthetic ECU state machine: ignition off/on, engine stopped/cranking/running, unsupported sensors, response delay, no response, reset and simulated power loss. Simulate firmware readiness and failure states with dummy data only. Never issue real write, reset, erase, security access or programming-voltage requests from the simulator.
6. Hardware-in-the-loop after delivery: separately qualify USB VCP; consider D2XX only when measured performance or control requires it. Keep the two modes mutually exclusive and preserve driver settings on cleanup.

## Scenario contract

[testdata/vlinker/obd2_synthetic.json](../testdata/vlinker/obd2_synthetic.json) contains independent fictional examples for parser and decoder tests. These are not Honda captures. Include request bytes, response fragments, events, expected outcomes and units. Extend with synthetic multi-frame Mode 09, DTCs, freeze-frame responses, bounded oversize and wrong response identity. Keep all live VINs and raw captures private.

| Scenario | Required result |
| --- | --- |
| Adapter identification with echo | Extract identity; record firmware separately; do not assert authenticity |
| Prompt split across reads | Complete only after prompt; never assume one serial read equals one message |
| RPM zero / cranking / idle | Decode supported PID 0C in RPM; do not treat zero as missing |
| Module voltage | Decode PID 42 in V; distinguish from adapter supply voltage |
| Missing, malformed or truncated response | Explicit missing/error; never fabricate a reading |
| Timeout, cancellation, disconnect or partial write | Stop session, no automatic retry of uncertain requests, bounded cleanup |
| Multiple responders or wrong PID | Attribute by response context; refuse ambiguity |
| DTC and freeze frame | Preserve original diagnostic history; no clear/reset commands |
| Low voltage or unknown identity | Report condition; keep programming disabled |
| Dummy firmware and interrupted transfer | Simulate state and audit trail only; block real hardware operations |

## First physical test runbook

Prerequisites: authorized stationary vehicle, safe ventilation, park/neutral and parking brake, sufficient battery charge, no other diagnostic application using the device. Record model, engine variant and transmission; do not publish VIN or real calibration files.

### Stage A: Linux adapter qualification

- Record exact purchased label, hardware revision, USB VID/PID, stable path under /dev/serial/by-id/ when present, kernel driver and adapter firmware. Use lsusb, journalctl or dmesg and inspect permissions. Do not update adapter firmware before baseline qualification.
- The adapter may require vehicle-side power. If no approved bench supply/harness is available, record that limitation and perform identification with ignition on only.
- Use least-privilege serial access. Start with documented read-only adapter identification, then verify bounded parsing and exclusive session ownership. No arbitrary pin routing, programming voltage or undocumented vendor commands.
- Check disconnect and clean reopen with no pending vehicle request. Record actual baud settings and timings. Do not claim advertised maximum speed as a measured CAN speed.

### Stage B: read-only Honda identification and starting diagnosis

- With ignition on, engine stopped, identify protocol and supported PIDs. Query Mode 09 VIN/calibration/CVN only when supported; record exact ECU part number from authorized sources if unavailable through generic OBD.
- Collect stored, pending and permanent DTCs and freeze frame if available, preserving history. Report ECU unreachable separately from no DTCs.
- Sample RPM, control module voltage, coolant temperature, MAP, throttle and other supported signals. Record timestamp, monotonic elapsed time, request latency, units and missing-value reason. Distinguish module voltage from measured battery voltage.
- If safe and authorized, record a brief normal start attempt and compare before, during and after. Avoid repeated prolonged cranking. Zero reported RPM or voltage drop is evidence, not proof of a particular failed component.
- Export a local structured report and sanitized evidence. Do not clear DTCs, reset adaptations, actuate components, write memory or flash during this first visit.

### Stage C: promotion criteria

Adapter qualification and vehicle read-only qualification are separate. Record driver/adapter revision, exact test scope, response timing, pass/fail, and evidence. Successful read-only sessions do not establish calibration or firmware compatibility. Unknown ECU identity, unverified firmware provenance or missing bench recovery evidence always blocks programming. Future reflash research requires an equivalent spare ECU, authorized OEM calibration, qualified electrical setup, documented procedure, independent review and controlled recovery validation.

## Deliverables for implementation PR

| Backlog | Deliverable and acceptance criteria |
| --- | --- |
| ECU-003 | Deterministic fake byte stream and Linux PTY peer; synthetic scenarios; no hardware dependency in default tests |
| ECU-004 | Go serial adapter behind domain port; bounded response, deadlines, exclusive lock, cleanup and no uncertain automatic retries |
| ECU-005/006 | Read-only identification, DTC and freeze-frame parsers with explicit availability and redaction |
| ECU-007 | Timestamped start-attempt logger and replay; no diagnosis presented as confirmed solely from a DTC |
| ECU-013 | Every proposed safety-gate combination tested using dummy metadata; real write path unavailable |

Follow the existing development guide: pinned Go toolchain, license decision, reproducible make targets, English and PR policy, lint/test/audit/architecture checks and coverage definition. Use independent review. First implement an offline fake transport; add a PTY integration test after that. No new runtime dependency or vendor code is introduced by this research PR.

## Verification limits

This change defines scenarios and runbooks, not an implemented simulator. Fixture IDs and standard RPM, coolant and voltage conversion values were checked during authoring. No application build, unit tests, hardware measurements, Linux FTDI integration, Honda vehicle access or programming tests were executed. Review remaining links and evidence during PR review.

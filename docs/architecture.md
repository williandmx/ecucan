# Architecture

Status: proposed. Platform: Ubuntu LTS on a local host. No runtime versions or dependencies have been selected and qualified yet.

## Scope

Start with a Brazilian-market 2018 Honda R18 1.8, using the purchased Vgate vLinker FS USB adapter. Identify the precise vehicle model, engine variant, transmission, ECU hardware and calibration before claiming vehicle-specific support. The application is local-first and must work offline.

## Layers

The proposed architecture is a modular Go application: presentation calls application use cases; application depends on domain contracts; infrastructure implements domain ports; the composition root wires adapters. Domain code must not import USB, HTTP, persistence or vendor-specific dependencies. Python is a separate research/test toolchain, not a mandatory production service.

| Layer | Proposed path | Responsibility |
| --- | --- | --- |
| Composition | cmd/ecucan/ | configuration and wiring |
| Presentation | internal/api/ and CLI | local commands and net/http boundary |
| Application | internal/application/ | use cases and session orchestration |
| Domain | internal/domain/ | vehicle profiles, capability policies, firmware metadata, audit invariants |
| Infrastructure | internal/infrastructure/ | serial transport, optional D2XX, simulator, persistence |
| Shared | internal/shared/ | dependency-light utilities |

## Transport design

Define a transport interface with discovery, capability reporting, exclusive session ownership, bounded requests, cancellation and explicit cleanup. Start with USB virtual COM port and documented AT commands. Evaluate FTDI D2XX separately for performance and timing after the baseline works. Consider SocketCAN, SLCAN, OpenDIAG and J2534 as future adapters, not implicit capabilities of vLinker FS.

Protocols and manufacturer-specific behavior belong behind defined boundaries: OBD-II diagnostics first; ISO-TP and other ECU-specific protocols only after validation. A capability matrix must distinguish simulated, bench-qualified and vehicle-qualified behavior. Unknown capabilities are denied by default.

## Storage and UI

Start with CLI and local structured JSON/CSV exports; consider SQLite for session indexing and a loopback-only HTTP UI once requirements justify it. Use English identifiers and localized display text. No external network service or cloud account should be required for basic diagnosis. Keep raw captures and firmware images outside Git.

## Firmware lifecycle

The initial release does not write ECU memory. The eventual update workflow is a deterministic, audited state machine, not free-form agent commands. It requires exact ECU compatibility evidence, authorized firmware provenance and integrity checks, verified procedures, a stable electrical environment, bench tests, recovery qualification and explicit human authorization. Diagnostic mode and programming mode must be isolated. An uncertain ECU state blocks further writing and requires a qualified recovery decision.

## Architecture decisions

- [ADR 0001: local-first modular architecture](adr/0001-local-first-modular-architecture.md)
- [ADR 0002: vLinker FS as initial adapter](adr/0002-initial-vlinker-adapter.md)

Open decisions: software license and upstream reuse, exact runtime versions, persistence, hardware qualification thresholds, manufacturer-specific protocol and recovery support. See [roadmap](roadmap.md) and [hardware qualification](hardware.md).

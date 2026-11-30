# Roadmap

| Milestone | Outcome | Gate |
| --- | --- | --- |
| v0.1.0 | Governance, simulator, local serial transport and adapter discovery | Reproducible checks and hardware-independent tests |
| v0.2.0 | Read-only OBD-II scanner, DTCs and freeze frames | Verified simulated and physical read-only sessions |
| v0.3.0 | Live data logger, report, local dashboard and exact Honda ECU identification | Sanitized evidence and supported-parameter matrix |
| v0.4.0 | Research and qualify Honda-specific calibration procedures | Exact module, authorized procedure, bench evidence and review |
| v0.5.0 | Authorized firmware metadata and backup/read research | Exact profile, legal provenance and integrity evidence; read support not guaranteed |
| v1.0.0 | First qualified Honda ECU update and recovery capability | Validated procedure, equivalent bench ECU, stable power, recovery, independent approval |

## Now

Finalize the foundation PR, select the project license, establish a pinned Go toolchain, implement a simulator and serial adapter discovery.

## Next

Qualify the purchased vLinker FS on Linux. Identify the actual Honda model, engine variant, transmission, ECU hardware and calibration. Collect read-only diagnostic data and investigate the starting fault before considering calibration changes.

## Later

Evaluate D2XX, OpenDIAG, SocketCAN, a local web interface, additional vehicle profiles and heavy-duty J1939. Design a PCB only after requirements and electrical safeguards are validated.

## Blockers

Exact Honda ECU identity and authorized regional firmware are unknown. Linux D2XX implementation and vehicle-specific read/write procedures are unqualified. A spare matching ECU and recovery procedure are needed before programming. Public distribution license remains undecided.

## Out of scope

Immobilizer or access-control bypass, safety or emissions defeat, unauthorized firmware, generic remapping and unattended or remote ECU programming. No promise of vehicle-wide support.

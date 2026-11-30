# Initial backlog

Priorities: P0 establishes the diagnostic baseline; P1 adds validated features; P2 is later research. All items are proposed or pending, not completed implementations.

| ID | Priority | Deliverable | Acceptance criteria |
| --- | --- | --- | --- |
| ECU-001 | P0 | Project governance | Reviewed foundation PR, license decision, reproducible CI |
| ECU-002 | P0 | Hardware inventory | Exact purchased revision, USB identity and firmware recorded |
| ECU-003 | P0 | Simulator | Deterministic responses; timeout and malformed-response tests |
| ECU-004 | P0 | Serial transport | Exclusive open, bounded requests, cancellation and cleanup tested |
| ECU-005 | P0 | Honda identification | Exact ECU identity recorded privately; redacted compatibility evidence |
| ECU-006 | P0 | Read-only diagnostics | DTC, freeze frame and supported PIDs; no fault clearing |
| ECU-007 | P0 | Start-attempt logger | Timestamped RPM, voltage and available parameters; missing values explicit |
| ECU-008 | P1 | Local API/CLI | Versioned contract, loopback default and denied writes |
| ECU-009 | P1 | Dashboard | Replay/export and stale-data indicators |
| ECU-010 | P1 | Honda profile registry | Versioned exact compatibility entries and evidence states |
| ECU-011 | P1 | Calibration research | Documented procedure, independent review and bench qualification |
| ECU-012 | P1 | Firmware inventory | Authorized source, exact compatibility and integrity evidence |
| ECU-013 | P1 | Programming safety policy | All incomplete gate cases rejected in simulation |
| ECU-014 | P1 | Bench qualification | Matching spare ECU, power and controlled test results |
| ECU-015 | P1 | Recovery qualification | Documented and demonstrated recovery for the exact profile |
| ECU-016 | P2 | First firmware update | Only after all gates; independent review and verified result |
| ECU-017 | P2 | Open adapter hardware | Requirements, license, electrical and environmental validation |
| ECU-018 | P2 | Heavy-duty research | Separate J1939 profile and authorized bench testing |

Convert items into scoped GitHub issues as work is scheduled. The first production implementation will define a measurable coverage threshold and enforce critical safety tests; proposed baseline: 80% application coverage, with every defined safety-gate scenario exercised.

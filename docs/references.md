# Upstream research and evidence

These projects are candidates for research and integration, not a declaration that their code has been imported or that they support the target Honda ECU. Pin upstream commit IDs and record licenses, maintenance, tests, security and integration costs before adoption.

| Source | Intended use | Evidence boundary |
| --- | --- | --- |
| [SpeedLink](https://github.com/mrphyslaw/SpeedLink) | vLinker transport, FTDI timing, audit and recovery architecture | Windows Mazda tool; GPL-3.0-or-later; Honda compatibility not demonstrated |
| [SpeedLink adapter guide](https://github.com/mrphyslaw/SpeedLink/blob/main/docs/ADAPTERS.md) | Adapter qualification model | Bench validation varies by calibration |
| [SpeedLink Gen 2 bench tests](https://github.com/mrphyslaw/SpeedLink/blob/main/docs/GEN2_BENCH_TESTS.md) | Evidence of vLinker writing and controlled recovery | Mazda L3ECEA000; no proof of cold power-cycle recovery or Honda support |
| [DDT4All](https://github.com/cedricp/ddt4all) | Serial diagnostics and manufacturer-specific profiles | Primarily Renault ecosystem; review adapter issues |
| [HondaReflashTool](https://github.com/bouletmarc/HondaReflashTool) | Honda reflash research and compatibility evidence | Experimental; exact R18 ECU not qualified |
| [OpenDIAG hardware](https://github.com/maximus64/opendiag-hardware) | Future PCB research | Review CERN-OHL-S obligations and current hardware revision |
| [OpenDIAG firmware](https://github.com/maximus64/opendiag-firmware) | Open adapter protocols | Verify implementation coverage and GPL obligations |
| [OpenDIAG CLI](https://github.com/maximus64/opendiag-cli) | Identification and programming readiness design | Verify current implementation and supported profiles |
| [python-OBD](https://github.com/brendan-w/python-OBD) | Reference for standard diagnostics | Vehicle support varies by PID |
| [pyOBD](https://github.com/barracuda-fsh/pyobd) | Community vLinker compatibility evidence | Does not establish Honda firmware writing |
| [python-can](https://github.com/hardbyte/python-can) | CAN test tooling | Requires a compatible backend |
| [can-isotp](https://github.com/pylessard/python-can-isotp) | Transport research | Protocol alone is not a manufacturer procedure |
| [udsoncan](https://github.com/pylessard/python-udsoncan) | UDS research | Only when the exact ECU supports it |
| [Go Serial](https://github.com/bugst/go-serial) | Candidate Go serial transport | Pin and evaluate license and tests |
| [CAN-Go](https://github.com/einride/can-go) | Future CAN integration | Not required for initial serial adapter |
| [FTDI Linux drivers](https://ftdichip.com/drivers/d2xx-drivers/) | Candidate direct USB access | Vendor driver; review distribution terms and Linux validation |
| [Honda official J2534 documentation](https://techinfo.honda.com/rjanisis/pubs/web/RJAAI001_J2534.htm) | OEM procedure baseline | Regional firmware availability and exact ECU compatibility require confirmation |

No upstream implementation code or proprietary calibration data has been copied. The first implementation PR must document the selected license and attribution strategy before introducing dependencies or reused source.

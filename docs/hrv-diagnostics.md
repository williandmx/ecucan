# What we can read on the Brazilian HR-V 1.8 CVT

The owner identified the test vehicle as a Brazilian Honda HR-V 1.8 flex-fuel CVT, built in 2017 for model year 2018. A local read-only scan verified 36 current-data parameters, six readiness monitors and 18 stored on-board test results. This inventory describes one vehicle. The exact PCM hardware and software revision remain unverified. Honda Brazil documents the 1.8 flex engine and the CVT option in its [2018 HR-V owner's manual, specifications](https://www.honda.com.br/automoveis/sites/customer_service/files/2017-11/HR-V%202018%20-%20Manual%20do%20propriet%C3%A1rio.pdf#page=278).

## How the evidence was collected

Linux opened the vLinker FS through the FTDI serial driver at 115200 baud. The adapter identified the vehicle protocol as ISO 15765-4 CAN with 29-bit identifiers at 500 kbit/s. The scan followed the ECU's supported-parameter bitmaps to the last advertised range, then checked for a positive reply to each advertised data PID. Each monitor result below came from a returned test record. A second request was needed for control-module voltage. Header-free replies establish what the diagnostic connection returned, but do not identify the transmitting module individually.

The public record contains field names, standard diagnostic codes and aggregate counts. Private captures, vehicle and adapter serial numbers, vehicle-information values and operating history stay outside Git.

## Current data verified on the vehicle

All IDs in this table are hexadecimal service 01 PIDs. The three discovery pages (00, 20 and 40) are excluded from the total. B1 is the engine's first cylinder bank. S1 and S2 refer to the first and second oxygen sensors on that bank. Units and channel names follow the [python-OBD command reference](https://python-obd.readthedocs.io/en/latest/Command%20Tables/) and the [CSS Electronics PID reference](https://www.csselectronics.com/pages/obd2-pid-table-on-board-diagnostics-j1979).

| PID | Available reading | Unit or interpretation |
| --- | --- | --- |
| 01 | Malfunction indicator, confirmed code count and readiness since clearing | Status and count |
| 03 | Fuel-system feedback status | Open or closed loop |
| 04 | Calculated engine load | % |
| 05 | Engine coolant temperature | °C |
| 06 | Short-term fuel trim, B1 | % correction |
| 0B | Intake manifold absolute pressure | kPa |
| 0C | Engine speed | rpm |
| 0D | Vehicle speed | km/h |
| 0E | Ignition timing advance | Degrees relative to top dead center |
| 0F | Intake air temperature | °C |
| 10 | Mass airflow | g/s |
| 11 | Absolute throttle position | % |
| 13 | Oxygen sensor locations | B1S1 and B1S2 reported present |
| 15 | B1S2 oxygen sensor voltage and associated short-term trim | V and % |
| 1C | OBD standard reported by ECU | Enumeration |
| 1F | Engine run time since start | s |
| 21 | Distance driven with malfunction indicator on | km |
| 2C | Commanded exhaust gas recirculation (EGR) | % |
| 2D | EGR error | % |
| 2E | Commanded evaporative purge | % |
| 2F | Fuel tank level input | % |
| 30 | Warm-ups since diagnostic codes were cleared | Count |
| 31 | Distance since diagnostic codes were cleared | km |
| 33 | Barometric pressure | kPa |
| 34 | B1S1 wide-range oxygen sensor | Equivalence ratio and pump current in mA |
| 3C | Catalyst temperature B1S1 | °C reported by ECU |
| 42 | Control-module supply voltage | V, independent of the adapter's supply reading |
| 43 | Absolute engine load | % |
| 44 | Commanded equivalence ratio | Dimensionless |
| 45 | Relative throttle position | % |
| 47 | Absolute throttle position, channel B | % |
| 49 | Accelerator pedal position, channel D | % |
| 4A | Accelerator pedal position, channel E | % |
| 4C | Commanded throttle actuator | % |
| 51 | Fuel type | ECU-reported category |
| 52 | Ethanol content | ECU-reported %, provenance of the estimate unverified |

These fields support a warm-up trace, comparison of commanded mixture with the upstream sensor, pedal-versus-throttle graphs and flex-fuel monitoring. Long-term fuel trim (07), ambient air temperature (46), oil temperature (5C) and engine fuel rate (5E) were absent from the advertised set. The tank percentage is distinct from fuel consumption. Catalyst temperature and ethanol percentage are ECU values whose physical measurement methods remain unknown.

## Fault memory, readiness and on-board tests

| Service | Result on this vehicle |
| --- | --- |
| 01, PID 01 | Six readiness monitors complete since clearing: misfire, comprehensive components, catalyst, oxygen sensor, oxygen sensor heater and EGR/VVT. Readiness records completion of a monitor. |
| 02, freeze frame | Frame zero's trigger-code query succeeded with no associated DTC. A populated fault snapshot still needs a naturally occurring stored event for validation. |
| 03, confirmed emissions faults | Positive response with an empty list. |
| 07, pending emissions faults | Positive response with an empty list. |
| 0A, permanent emissions faults | Two requests returned NO DATA. Permanent-code support and list contents remain unknown. |
| 06, stored monitor tests | Eight monitor IDs supplied 18 records with a result and comparison limits. See breakdown below. |
| 09, vehicle information | The support bitmap advertised 02 (VIN), 04 (calibration ID), 06 (calibration verification number) and 0A (ECU name). Only the bitmap was read. Performance-tracking counters 08 and 0B were absent. |

Service 05 is the older oxygen-monitor interface. This CAN vehicle delivered monitor results through service 06. Services 04 (clear diagnostic information) and 08 (request system operation) change state and were outside this inventory of readable data. SAE defines the emissions diagnostic services, while Brazil's OBDBr regulations describe the regional emissions context. The model year alone cannot establish the vehicle's certification details. [SAE J1979](https://saemobilus.sae.org/standards/j1979_201202-e-e-diagnostic-test-modes) · [Ibama emissions legislation](https://www.gov.br/ibama/pt-br/assuntos/emissoes-e-residuos/emissoes/legislacao-emissoes)

| Service 06 monitor ID | Monitor | Returned test IDs (hex) | Records |
| --- | --- | --- | ---: |
| 01 | Oxygen sensor B1S1 | 80, 87, 84, 85 | 4 |
| 02 | Oxygen sensor B1S2 | 9D, 9E | 2 |
| 21 | Catalyst, bank 1 | A1 | 1 |
| 31 | EGR/VVT, bank 1 | D0, D1, D2 | 3 |
| A2, A3, A4, A5 | Misfire, cylinders 1 through 4 respectively | 0B and 0C per cylinder | 8 |

All 18 stored values fell within the limits returned alongside them. The four cylinder monitors each supplied two zero counts. These results describe the ECU's stored observation windows. Individual manufacturer-defined test IDs still need Honda documentation before assigning a physical failure mode or a descriptive test name.

## Honda-specific data to investigate

Honda's service tools can display a system's Data List, record a snapshot over time and read system-specific faults. American Honda documents an i-HDS subscription and a J2534-1/-2 interface. Brazilian model coverage and compatibility with the vLinker FS remain open. A Brazilian scanner vendor lists the HR-V 1.8 Flex under its PGMFI-13 application. That is the vendor's application label, not a PCM part number or a list of fields. [Honda diagnostic tools](https://techinfo.honda.com/Rjanisis/pubs/web/RJAAI001_TOOLS1.htm) · [Honda interface requirements](https://techinfo.honda.com/rjanisis/pubs/web/RJAAI001_J2534.htm) · [Planatc Brazil application table, p. 26](https://www.planatc.com.br/config/templates/pt_BR/manuais/TB13935.pdf#page=26)

| System | Read-only channels worth checking | What the public evidence establishes |
| --- | --- | --- |
| PGM-FI and i-VTEC | VTEC oil-pressure switch and solenoid status, knock control, valve timing duty, oil temperature and extended misfire counters | OBDb lists model-family definitions with several variants. Some even describe six cylinders. Only four-cylinder standard misfire monitors were verified here. |
| Charging and air conditioning | Generator status, A/C clutch and refrigerant pressure | HR-V community definitions exist. The verified generic measurement is module voltage. |
| CVT | Transmission DTCs, fluid temperature, input/output speed, selected range and pulley pressure where exposed | A regional owner manual confirms the CVT. American Honda documents software-dependent belt monitoring on some North American HR-Vs. The precise Brazilian Data List, units and accessible channels remain unknown. |
| ABS/VSA and brakes | Module DTCs, wheel speeds, brake switch and hydraulic pressure | The Brazilian manual documents VSA. The community profile includes brake switch, pressure and pedal travel. Wheel speeds remain a channel to check in a regional scan. |
| EPS, airbags, electric parking brake and body electronics | System DTCs and each fitted module's Data List | The Brazilian manual identifies these systems. The generic engine scan provides no module inventory or condition assessment for them. |
| Instrument cluster and maintenance | Outside temperature, fuel level, odometer and maintenance counters where equipped | The community profile lists these categories across model years. Vehicle-specific readings and usage history stay private. |

The community source has a single default HR-V signal set and published test folders for 2020, 2022, 2023, 2024 and 2025 at the revision reviewed. There is no 2018 Brazilian fixture there. No signal definitions or captures were imported. The North American bulletin is evidence of a diagnostic feature that depends on PCM software and market. It does not establish campaign eligibility or a fault on the Brazilian vehicle. [OBDb HR-V signal set](https://github.com/OBDb/Honda-HR-V/blob/df1fbfc444f574f80622a540db5abdbc08207091/signalsets/v3/default.json) · [OBDb test coverage](https://github.com/OBDb/Honda-HR-V/tree/df1fbfc444f574f80622a540db5abdbc08207091/tests/test_cases) · [Honda Brazil manual](https://www.honda.com.br/automoveis/sites/customer_service/files/2017-11/HR-V%202018%20-%20Manual%20do%20propriet%C3%A1rio.pdf) · [American Honda HR-V CVT bulletin 21-046](https://static.nhtsa.gov/odi/tsbs/2021/MC-10200408-0001.pdf)

## What would establish full coverage?

The missing evidence is a read-only system inventory and per-module Data List from a tool with confirmed coverage for the Brazilian 2018 HR-V 1.8 CVT. Compare its channel names, units and repeatable readings with this baseline, starting with PGM-FI and the CVT. Record each signal's source system and evidence for the exact application. Publish only field names and verified capabilities. The public sources reviewed do not provide an exhaustive manufacturer channel list for this calibration.

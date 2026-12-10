# ECUCAN

Linux-first automotive diagnostics and ECU research, starting with the Honda R18 1.8 engine family and the Vgate vLinker FS USB adapter.

## Project status

A read-only scan on the Brazilian HR-V verified Linux USB communication, 36 current-data parameters and 18 stored monitor test results. Hardware qualification continues. No application code or vehicle-specific firmware programming support has been validated. The initial milestone is read-only diagnostics using a simulator and a local USB serial connection.

## Target

- Brazilian-market 2017/2018 Honda HR-V 1.8 flex CVT (R18 family). ECU part number and calibration remain unverified.
- Vgate vLinker FS USB, local Linux host, proposed Go application and Python research tooling.
- Device discovery, OBD-II identification, DTCs, freeze frames, timestamped live data and diagnostic reports.
- Research into documented Honda-specific calibration and authorized firmware updates, subject to exact compatibility and bench/recovery qualification.

## Documentation

| Document | Purpose |
| --- | --- |
| [Architecture](docs/architecture.md) | Proposed components, boundaries and interfaces |
| [Hardware](docs/hardware.md) | Purchased adapter, limitations and qualification |
| [HR-V diagnostic inventory](docs/hrv-diagnostics.md) | Verified readings, emissions monitors and Honda-specific research |
| [Roadmap](docs/roadmap.md) | Milestones and release gates |
| [Backlog](docs/backlog.md) | Priorities and acceptance criteria |
| [References](docs/references.md) | Upstream projects, evidence and license constraints |
| [vLinker and Honda simulation research](docs/vlinker-honda-simulation.md) | Offline test scenarios, upstream evidence and first physical test runbook |
| [Development guide](docs/development-guide.md) | Toolchain and delivery requirements |
| [ADRs](docs/adr/README.md) | Proposed architectural decisions |
| [Agent instructions](AGENTS.md) | Codex scope and safety boundaries |
| [Security](SECURITY.md) | Vehicle, software and data safeguards |
| [Contributing](CONTRIBUTING.md) | Review workflow and conventions |

## Getting started

The repository is documentation-only. Read the architecture, hardware checklist and backlog before implementing. No application build or runtime command is verified yet. The first implementation should establish a reproducible Go toolchain and simulator.

## Safety and licensing

Real ECU writing is disabled by design until the required gates have been independently qualified. Do not use an in-service vehicle for experimental firmware writing. Do not publish proprietary firmware, real VINs, credentials or unsanitized vehicle data. The distribution license remains undecided; a public repository alone does not grant open-source reuse rights.

The initial README commit was a bootstrap exception because the repository had no existing branch. All subsequent work should go through reviewed pull requests.

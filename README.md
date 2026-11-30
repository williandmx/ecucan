# ECUCAN

Linux-first automotive diagnostics and ECU research, starting with the Honda R18 1.8 engine family and the Vgate vLinker FS USB adapter.

## Project status

Planning and hardware qualification. No vehicle-specific firmware programming support has been validated. The first milestone is read-only diagnostics using a simulator and a local USB serial connection.

## Scope

- Device discovery, identification, OBD-II diagnostics, freeze frames and timestamped live data.
- Research into documented Honda-specific calibration and authorized firmware update procedures, subject to exact ECU identification and bench qualification.
- A modular, local-first architecture with auditable operations and explicit safety gates.

## Development

The initial architecture, roadmap, contribution rules and hardware qualification plan will be proposed through a reviewed pull request. This first commit is a bootstrap exception because the repository had no branch to target.

Do not connect experimental programming tools to a vehicle or publish proprietary firmware, personal identifiers or credentials. Real ECU writing is not enabled.

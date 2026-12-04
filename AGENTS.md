# ECUCAN agent instructions

## Purpose and map

ECUCAN is a local-first automotive diagnostic research project for the Honda R18 1.8 engine family. The first adapter is the Vgate vLinker FS USB. The initial vehicle target is a Brazilian-market 2017/2018 Honda HR-V 1.8 flex CVT. Its ECU part number and calibration are unverified.

- `docs/architecture.md`: boundaries, interfaces and proposed stack.
- `docs/hardware.md`: adapter qualification and limitations.
- `docs/roadmap.md` and `docs/backlog.md`: milestones and acceptance criteria.
- `docs/references.md`: upstream evidence and reuse constraints.
- `SECURITY.md`: vehicle and data safety rules.
- `docs/adr/`: durable decisions.

## Development

Use English for code, configuration, documentation, commits and issues. Localized user-facing strings are allowed. Use a short-lived branch, Conventional Commits, a reviewed pull request and squash merge. The empty repository required a single initial bootstrap commit.

The repository is currently documentation-only. No build, lint, test or run command for an application has been verified yet. Do not claim otherwise. The first implementation must provide reproducible `make lint`, `make test`, `make audit` and `make run` targets, dependency pinning and architecture checks.

## Boundaries

Keep domain logic independent of hardware and frameworks. Use explicit, versioned ECU profiles. Default to simulation and read-only operations. Never infer firmware compatibility from an engine family or VIN alone. Do not execute calibration, erase, programming, arbitrary CAN transmission or security-sensitive commands on a real vehicle without an independently validated procedure, documented authorization and the applicable safety gate.

Do not include private handbook material, proprietary firmware, credentials, keys, real VINs or unsanitized captures in this public repository. Review upstream licenses before reuse. Do not bypass immobilizers, access controls or safety/emissions mechanisms.

## Delivery

Update relevant documentation and tests in the same change. State verification evidence, limitations and outstanding hardware checks. Never mark an untested adapter/ECU combination as supported.

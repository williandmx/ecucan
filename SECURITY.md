# Security and vehicle safety

Report suspected vulnerabilities privately to the repository owner; do not post exploitable details, VINs, proprietary firmware or raw vehicle captures in public issues. Configure a verified private reporting channel before releasing a production build.

ECUCAN initially permits simulator operations and allowlisted read-only diagnostics. Hardware connections are local, explicit and exclusive. Bind any development API to loopback by default, deny access to write operations, and avoid running the application as root. Validate all external inputs and limit request size, rate and concurrency. Redact identifiers in logs and exports. Keep actual vehicle and module serial numbers, VINs and serial-bearing adapter paths out of Git history, pull requests, issues and attachments.

Programming is not enabled. A future programming release requires exact physical ECU identification, authorized compatible firmware and integrity evidence, a documented procedure, controlled bench qualification, stabilized power, validated recovery, independent technical review and explicit operator approval. A failure or uncertain acknowledgement must not cause an automatic destructive retry. Keep programming separate from free-form agent commands. Never assume a generic backup can restore a module.

Do not implement access-control bypass, immobilizer defeat, emissions defeat or disabling vehicle safety systems. Use only authorized vehicles and test equipment. Production or in-vehicle validation is distinct from simulation and bench validation.

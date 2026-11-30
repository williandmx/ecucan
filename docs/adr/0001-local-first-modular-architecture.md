# ADR 0001: Local-first modular architecture

Status: Proposed
Date: 2026-11-30

## Context

The first use case is a Linux-connected automotive adapter and an authorized Honda R18. Diagnosis must work without an internet connection. The project needs deterministic operations, testability and interchangeable adapters.

## Decision

Start with an idiomatic Go module using the standard library for CLI and eventual HTTP boundaries. Apply inward domain dependencies and keep hardware interfaces behind ports. Use Python separately for research and test tooling. Keep storage and UI minimal until the diagnostics baseline is stable. Exact supported toolchain and dependency versions are pending.

## Alternatives

A Python-only implementation offers fast automotive integration but would change the selected primary stack. A Rust-first approach is attractive for systems programming but adds a separate ecosystem to the first milestone. Multiple services introduce deployment and operational overhead without an established need.

## Consequences

A single local process is easier to reproduce and audit. Adapter portability and advanced protocol support require explicit contracts and tests. Revisit when a concrete protocol, performance or maintainability constraint demonstrates the need for another stack. Review before the first implementation release.

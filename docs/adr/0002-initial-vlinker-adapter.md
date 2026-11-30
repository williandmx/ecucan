# ADR 0002: vLinker FS as initial adapter

Status: Proposed
Date: 2026-11-30

## Context

The owner purchased a Vgate vLinker FS USB. It integrates the OBD-II connector and uses FTDI serial communication. Independent SpeedLink tests demonstrate ECU writing on selected Mazda bench profiles; they do not establish Honda R18 compatibility.

## Decision

Implement and qualify a USB serial adapter for read-only diagnosis first. Preserve a generic transport boundary. Evaluate D2XX only after baseline qualification. Do not require J2534 or SocketCAN features from this adapter without evidence. Do not enable real ECU writing in the initial release.

## Alternatives

OpenDIAG offers open hardware and firmware but local availability is unconfirmed. CANable offers raw CAN with a separate harness. An independently validated J2534 interface with official OEM software is an alternative for an authorized Honda update.

## Consequences

The first adapter has closed firmware and may impose protocol and throughput constraints. A change in hardware must not invalidate the domain architecture. Revisit if serial reliability, specific protocol support or qualified programming requirements cannot be met. Record physical revision and evidence before marking support.

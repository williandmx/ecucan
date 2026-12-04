# Hardware qualification

## Initial equipment

Vgate vLinker FS USB, purchased from [Mercado Livre](https://www.mercadolivre.com.br/scanner-automotivo-vlinker-fs-vgate-usb-forscan-ford-obd2/up/MLBU3926895157). The physical adapter communicated with the HR-V over USB. The hardware revision and vendor firmware version remain unverified. Manufacturer: [Vgate product information](https://vgatemall.com/products-detail/i-19/).

| Capability | Current evidence |
| --- | --- |
| OBD-II physical connector | Manufacturer specification |
| USB serial on Linux | Verified locally with the Linux ftdi_sio driver at 115200 baud |
| OBD-II diagnostics | Read-only engine and emissions data verified on one HR-V. See the [diagnostic inventory](hrv-diagnostics.md) |
| Bidirectional communication | Documented by vendor; protocol-dependent |
| ECU firmware writing | SpeedLink reports Mazda bench success; Honda R18 unverified |
| J2534 | Not established for this adapter |
| SocketCAN native | Not established |
| Open adapter firmware | No verified open firmware |

The adapter is not itself open hardware. ECUCAN's independent software and future open hardware research are separate goals.

## First connection checklist

1. Confirm exact label, model revision and genuine supplier.
2. Identify USB VID/PID, driver and stable device path using `lsusb` and `ls -l /dev/serial/by-id/` on Linux.
3. Record adapter firmware version; do not update it before recording a baseline.
4. Verify least-privilege serial access, exclusive ownership and clean disconnect.
5. Validate simulator and adapter identification without a vehicle before read-only vehicle diagnostics.
6. Identify ECU model, calibration and available parameters without clearing diagnostic history.

Test reconnect, timeout, malformed responses, partial messages and USB removal. Capture sanitized logs and timing evidence. Measure serial performance without confusing it with CAN bus speed. Do not activate manufacturer-specific programming voltage or arbitrary bus pin routing.

## Alternatives

OpenDIAG and CANable are future research platforms; OpenDIAG is open hardware and firmware, while CANable requires suitable firmware and an appropriate vehicle cable. A validated J2534 tool with official Honda software remains an alternative for authorized OEM updates. Availability, license, voltage protection and exact ECU support require verification.

A spare matching ECU, appropriate bench harness and stabilized power supply are prerequisites for future programming tests. Do not use the in-service vehicle as the initial experimental programming target.

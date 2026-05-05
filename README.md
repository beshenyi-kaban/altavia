# altavia

Civil-aviation Flight Management System (FMS) core, written in
**JOVIAL J73** (MIL-STD-1589C). Targets a triplex IMA-class flight-deck
computer with ARINC 429 / AFDX (ARINC 664p7) avionics buses.

## Scope

Altavia implements the airborne portion of the FMS:

* Lateral navigation (LNAV) — great-circle / rhumb-line legs, hold
  patterns, RF / TF / CF / DF / VI ARINC-424 path terminators.
* Vertical navigation (VNAV) — climb/cruise/descent profile, idle and
  geometric paths, RTA, speed/altitude constraints.
* Performance computation — TAS, Mach, fuel flow, climb gradient,
  takeoff/landing distance, ISA deviation.
* Sensor fusion — IRS / GNSS / DME-DME / VOR-DME hybrid position via
  18-state extended Kalman filter (EKF).
* Navigation database — ARINC 424 cycle data, CRC-32 integrity.
* Bus I/O — ARINC 429 (32-bit BNR/BCD/discrete), AFDX virtual links.
* Autopilot / autothrottle interface — roll, pitch, thrust commands.

## Build

```
make all
```

Targets the `J73CC` cross-compiler (any J73 compiler conforming to
MIL-STD-1589C should work). Object files are linked against the
RTOS-supplied COMPOOL `FMS_CP`.

## Layout

```
compool/        Shared COMPOOL declarations (FMS_CP)
src/nav/        Lateral / vertical nav, waypoint sequencer
src/perf/       Performance & wind models
src/sensors/    IRS, GNSS, EKF fusion
src/bus/        ARINC 429 / AFDX drivers
src/control/    Autopilot interface
src/db/         Nav-DB lookup, CRC verification
src/util/       Geodesy, units, CRC
src/main/       FMS frame scheduler
tests/          Unit and integration harness
docs/           Architecture notes
```

## Certification posture

The codebase is a reference implementation. It is **not** flight-cleared
under DO-178C. See `docs/architecture.md` for the intended design
intent, partitioning, and the assumed PSAC.

## License

Proprietary. Internal use only.

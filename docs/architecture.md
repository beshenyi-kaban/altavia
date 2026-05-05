# Altavia FMS — architectural notes

## Frame model

The FMS executes in a 50 Hz major frame, subdivided into eight 6.25 ms
minor frames. Tasks are statically scheduled; there is no preemption
inside a minor frame. The frame layout is:

| Minor | Owner               | Worst-case (us) |
|-------|---------------------|-----------------|
| 0     | IRS sample, EKF prop|            1450 |
| 1     | GNSS, DME, VOR ingest|           1100 |
| 2     | EKF measurement upd |            2100 |
| 3     | LNAV (active leg)   |            1800 |
| 4     | VNAV path           |            1700 |
| 5     | PERF                |             900 |
| 6     | Bus I/O (429/AFDX)  |            1300 |
| 7     | BIT, logging, slack |            ---- |

## Partitioning

Three independent FMS instances run on separate IMA partitions
(left/right/centre). They cross-compare position at 5 Hz. The
cross-compare logic lives in `src/main/triplex.jov`.

## Coordinates

Internal navigation coordinates are WGS-84 geodetic (lat, lon, geodetic
height). The EKF state vector carries position in ECEF metres for
numerical conditioning; the conversion happens in `src/util/geo.jov`.

## Units

SI internally. Display units are converted at the HMI boundary.
Altitudes are stored as **metres** and exposed to the autopilot bus as
feet × 1 (BNR scale = 65 536 ft full scale, ARINC 429 label 203).

## Nav DB

ARINC 424 cycle data is loaded from a sealed PCMCIA cartridge at power
on. The 32-bit CRC is verified before the cartridge is admitted into the
active set; see `src/db/navdb_load.jov`.

## EKF

18-state EKF: position (3), velocity (3), tilt (3), accel bias (3), gyro
bias (3), clock bias / drift (2), DME bias (1). Discretisation is via
the matrix exponential expanded to second order.

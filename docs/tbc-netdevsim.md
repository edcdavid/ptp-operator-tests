# T-BC in the netdevsim simulator

This page describes the Telecom Boundary Clock (T-BC) scenario that the PTP
conformance suite runs on netdevsim, and the exact boundary between what the
simulator emulates and what it does not.

## What a T-BC is

A Telecom Boundary Clock (ITU-T G.8275.1) is a network element that:

1. Recovers frequency, phase, and time from an upstream Telecom Grandmaster
   (T-GM) or another T-BC using PTP (Sync/Follow_Up, Announce, Delay_Req).
2. Filters and regenerates that reference through a DPLL. The receiver PHC is
   disciplined by `ptp4l`; `ts2phc` transfers the PHC's 1PPS to the DPLL, and
   the DPLL removes short-term noise and holds the phase/frequency.
3. Re-distributes the clean reference to downstream clocks on its transmitter
   ports.
4. Advertises quality through `clockClass`, for example 6 (locked to a T-GM),
   135 (holdover within specification), 165 (holdover out of specification),
   and 248 (free-run).

The hard part of a T-BC is the **phase-recovery path**: the T-GM's phase is
measured at the receiver PHC, steered into the DPLL by `ts2phc`, and the DPLL's
phase offset is kept within a few nanoseconds while serving downstream ports.

## netdevsim T-BC topology

The simulator uses a software local grandmaster so a T-BC can be exercised
without a second WPC/GNSS NIC:

| Node | Role | Interfaces |
|------|------|------------|
| `kind-netdevsim-worker` | Clock under test (T-BC) | `ens1f0` receiver, `ens1f1`/`ens1f2` transmitters on one 3-port WPC NIC (shared mock PHC) |
| `kind-netdevsim-worker2` | Local grandmaster | `ens3f0` (`test-grandmaster`, software `ptp4l` GM) |
| `kind-netdevsim-worker3` | Peers for the third port | `ens7f2` |

`ens1f0` is directly connected to the GM `ens3f0`. The L2 discovery/graph
solver requires the receiver and both transmitters to share the same WPC NIC,
and the GM to be on the receiver's LAN but a different node.

`run-tests.sh` sets `PTP_TBC_SOFT_GM=true` on a Kind/netdevsim cluster. The
T-BC configuration then deploys `test-grandmaster` as a regular software
`ptp4l` GM instead of a WPC T-GM. Hardware labs leave the variable unset and
keep the WPC/GNSS T-GM.

## Emulated

| Area | What netdevsim provides |
|------|--------------------------|
| NIC/PHC | netdevsim WPC devices with shared logical PHC (`ens1f0`/`ens1f1`/`ens1f2`), fake PCI functions, netdevsim point-to-point links |
| DPLL | PPS and EEC DPLL devices, GNSS/SMA/U.FL/SDP/SyncE pins, lock status, notifications |
| Pin control | `state_on_dpll`/`state_on_pin`, priority, direction, frequency, phase-adjust, and FFO get/set so the E810 plugin can configure the T-BC |
| E810 pins | `GNSS-1PPS`, `SMA1`, `SMA2`, `U.FL1`, `U.FL2`, `CVL-SDP20`…`CVL-SDP23`, plus per-port SyncE pins |
| PPS | Mock PHC EXTTS 1PPS event generation; `PTP_CLK_REQ_PEROUT` is accepted so the T-BC's SDP22 1PPS setup succeeds |
| GNSS | Virtual NMEA/UBX device, gpsFix transitions, signal block/restore |
| Control plane | Operator, linuxptp-daemon, PtpConfig generation (`tbc-tr` receiver + `tbc-tt` transmitters), L2 discovery, cloud events, CEP crash recovery |
| Data plane | PTP frames over netdevsim links, `ptp4l` role/state/offset metrics, relaxed offset assertions |

## Not emulated

| Area | Limitation |
|------|------------|
| **T-GM → T-BC phase recovery** | The precise phase-recovery loop is not modeled. The mock PHC PEROUT/1PPS is not physically routed into the DPLL, `ts2phc` cannot steer a real DPLL, and DPLL phase offset/frequency accuracy is synthetic. The tests cannot assert nanosecond-level phase transfer from the T-GM. |
| DPLL phase/frequency quality | Pin phase offset, FFO, and lock status are emulated values; they do not reflect a real oscillator or DPLL servo. |
| Holdover class transitions | The software T-BC GM has no GNSS/DPLL pipeline, so the 6→135→165→248 holdover transition is not modeled. The corresponding holdover spec is skipped for `PTP_TBC_SOFT_GM`. |
| GNSS RF | No antenna, RF path, u-blox hardware, satellite constellation, or real signal quality. GNSS data is synthesized through the virtual NMEA/UBX device. |
| SyncE / ESMC | No real Ethernet equipment clock, ESMC frames, or SyncE frequency transfer. |
| SMA/U.FL/SDP electrical behavior | Pins are logical DPLL objects; there is no electrical loopback, GPIO muxing, or real 1PPS output. |
| Per-NIC DPLL isolation | DPLL `clock_id` is a single global value; all WPC NICs share one DPLL/pin namespace in the simulator. |
| Hardware timestamping | netdevsim uses software timestamps, so jitter is much higher than hardware. The T-BC source qualification threshold is relaxed to 1000 ns and the suite's offset check uses `MAX_OFFSET_IN_NS=10000`. |

## What the suite still validates

The TBC run is a control-plane and relaxed data-plane test. It verifies:

- TBC topology discovery and profile generation (`tbc-tr` + `tbc-tt`).
- Receiver lock (`LOCKED` cloud event) and `SLAVE` role.
- Clock synchronization at the simulator's relaxed offset.
- Higher-priority profile selection and revert behavior.
- Event delivery, CEP crash recovery, event API v2 behavior.
- Operator/daemon lifecycle and cleanup.

It does **not** verify the T-BC's precise phase-recovery performance or
holdover quality; those require real WPC/E810 hardware with a GNSS-disciplined
T-GM and must be validated in the hardware lab.

## Related documentation

- [netdevsim PTP simulation](netdevsim-ptp-simulation.md)
- [PTP conformance test README](../test/README.md)
- [netdevsim-dkms README](https://github.com/redhat-cne/netdevsim-dkms)

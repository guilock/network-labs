# Module 13 Exam — Packet Tracer Activity (Technical Summary)

Cisco Networking Academy — Networking Basics, Module 13 checkpoint exam, hands-on Packet Tracer task.
Done on 2026-12-18, in the same session that closed Module 13.

## Topology (as built in the activity file)

- `PC0` (PC-PT) → `Switch0` (2960-24TT) → `R1` (Cisco 1841, Fa0/1)
- `R1` (Fa0/0) → `Switch2` (2960-24TT) → `R2` (Fa0/0)
- `R2` (Fa0/1) → `Switch1` (2960-24TT) → `Web Server` (Server-PT)

Two routed segments with an intermediate switch between the routers — addressing has to be read per interface, not per device.

## Addressing read from R2 during the activity

| Interface | Status | IPv4 | MAC |
|---|---|---|---|
| FastEthernet0/0 | Up | 10.0.1.2/30 | 0001.C972.4201 |
| FastEthernet0/1 | Up | 172.17.1.254/24 | 0001.C972.4202 |
| Vlan1 | Down | — | 0001.9756.6278 |

- The `/30` on Fa0/0 is a point-to-point style link toward R1 (two usable addresses).
- `172.17.1.254/24` on Fa0/1 is the last usable address of its LAN — the classic gateway position for the Web Server segment.

## Screenshot

Final topology with R2's interface table open, captured at the end of the activity (2026-12-18):

![Final Module 13 exam topology with two routers and R2 interface table](images/01-exam-topology-two-routers.png)

## Note

The graded `.pka` file stays out of the public repo (it is an exam artifact). This summary records only the topology and the addressing observed, for study and review purposes.

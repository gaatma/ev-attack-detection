Testbed v4 — Session S3 (HELD-OUT TEST SET)
===========================================
Recorded: 2026-11-20 (third independent session). CitrineOS + EVerest restarted
before this session. S3 is the untouched test set — not used for training/val.
Testbed: CitrineOS (CSMS) + EVerest; EVSE 2 (connector 2), station cp001.
All data recorded live — no edited, copied or generated rows.

Power layer: MeterValues ~3-5 s (median 3.0 s this session).
Protocol: 24 runs, randomized order (run_order.txt), >=2 min between runs;
idle block (unplugged) then charging block (plugged).
Benign windows shortened for time (V4_IDLE_S=300, V4_CHARGE_S=600); coverage
and labels identical to S1/S2.

Self-check
----------
runs/scenario: benign_admin 4, benign_charging 2, benign_idle 1, coordinated 2,
  demand_response 3, heartbeat_flood 4, load_manipulation 4, recon 4 (TOTAL 24)
duplicate run_ids: NONE   START/END mismatches: NONE
median MeterValues gap: 3.0 s (n=3717)
load-changing runs (before -> during -> after, A):
  load_manipulation 12A: 15.90 -> 11.89 -> 16.03
  load_manipulation 10A: 15.91 -> 10.03 -> 15.97
  load_manipulation  6A: 16.01 ->  5.95 -> 15.93
  load_manipulation  2A: 15.94 ->  0.00 -> 16.06  (full stop, below min current)
  demand_response:       16.02 ->  9.91 -> 15.85
  demand_response:       16.15 -> 10.01 -> 16.12
  demand_response:       16.15 -> 10.01 -> 15.86
  coordinated:           15.96 ->  6.02 -> 15.93
  coordinated:           15.86 ->  6.01 -> 16.13

Deviations: demand_response uses gradual TxProfile (not ChargingStationMaxProfile,
which fully curtails on this sim); load_manipulation 2A -> full stop. Same as S1/S2.

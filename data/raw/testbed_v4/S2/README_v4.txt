Testbed v4 — Session S2
=======================
Recorded: 2026-11-19 (second independent session). CitrineOS + EVerest were
restarted before this session (between-session reset for independence).
Testbed: CitrineOS (CSMS) + EVerest on one VM; target EVSE 2 (connector 2),
station cp001. All data recorded live — no edited, copied or generated rows.

Power layer: MeterValues at 5 s. Measured median gap 5.0 s.
Protocol: 24 runs, randomized order (run_order.txt), >=2 min between runs;
idle block (unplugged) then charging block (plugged).

NOTE: benign windows shortened for time (V4_IDLE_S=300 -> benign_idle 5 min;
V4_CHARGE_S=600 -> benign_charging 10 min). Attack/DR holds and 2-min gaps
unchanged. Scenario coverage and labels identical to S1.

Files: frames_v4.csv, labeled_frames_v4.csv, metervalues_v4.csv,
scenario_log_v4.txt, api_log_v4.csv, run_manifest_v4.csv,
testbed_capture_v4.pcap, run_order.txt.

Self-check
----------
runs/scenario: benign_admin 4, benign_charging 2, benign_idle 1, coordinated 2,
  demand_response 3, heartbeat_flood 4, load_manipulation 4, recon 4 (TOTAL 24)
duplicate run_ids: NONE   START/END mismatches: NONE
median MeterValues gap: 5.0 s (n=4625)
load-changing runs (before -> during -> after, A):
  load_manipulation 12A: 16.06 -> 12.05 -> 16.00
  load_manipulation  6A: 16.12 ->  6.05 -> 16.10
  load_manipulation 10A: 16.09 -> 10.04 -> 16.11
  load_manipulation  2A: 15.91 ->  0.00 -> 16.12  (full stop, below min current)
  demand_response:       16.02 ->  9.99 -> 15.89
  demand_response:       16.11 ->  9.97 -> 15.89
  demand_response:       16.16 -> 10.10 -> 15.89
  coordinated:           16.08 ->  6.02 -> 16.11
  coordinated:           16.08 ->  6.06 -> 16.09

Deviations: demand_response uses gradual TxProfile (not ChargingStationMaxProfile,
which fully curtails on this sim); load_manipulation 2A -> full stop. See S1 README.

Testbed v4 — Session S1
=======================
Recorded: 2026-11-19 (UTC window 16:58:02 .. 19:38:57), ~2h40m.
Testbed: CitrineOS (CSMS) + EVerest (charger sim) on one VM; target EVSE 2
(connector 2, Basic Charging), station cp001. All data recorded live on the
real testbed — no edited, copied or generated rows.

Power layer: MeterValues at 5 s (SampledDataCtrlr.TxUpdatedInterval=5,
AlignedDataCtrlr.Interval=5), set before charging. Measured median gap ~4 s.

Protocol: 24 runs in randomized order (see run_order.txt), >=2 min of normal
traffic between runs. Idle block (car unplugged) then charging block (car
plugged). run_id = S1_<scenario>_NN; labels in labeled_frames_v4.csv.

Files
-----
frames_v4.csv          OCPP messages (OCPPMessages) for the session window
labeled_frames_v4.csv  frames + label, run_id, session_id
metervalues_v4.csv     MeterValues (power layer)
scenario_log_v4.txt    START/END per run (UTC, ms)
api_log_v4.csv         admin API calls at call time (incl. rejected)
run_manifest_v4.csv    per-run row + current before/during/after
testbed_capture_v4.pcap  full packet capture, OCPP ports (8080/8081)
run_order.txt          the randomized order used

Self-check
----------
runs/scenario: benign_admin 4, benign_charging 2, benign_idle 1, coordinated 2,
  demand_response 3, heartbeat_flood 4, load_manipulation 4, recon 4  (TOTAL 24)
duplicate run_ids: NONE   START/END mismatches: NONE
median MeterValues gap: 4.0 s (n=5428)
load-changing runs (before -> during -> after, A):
  load_manipulation 12A: 16.02 -> 12.12 -> 15.87
  load_manipulation  2A: 16.02 ->  0.00 -> 16.01  (full stop, EV below min current)
  load_manipulation 10A: 15.85 -> 10.00 -> 16.02
  load_manipulation  6A: 16.10 ->  5.99 -> 15.97
  demand_response:       16.10 ->  9.99 -> 16.05
  demand_response:       15.99 ->  9.98 -> 16.02
  demand_response:       16.01 ->  9.98 -> 16.04
  coordinated:           15.97 ->  6.04 -> 15.99
  coordinated:           16.03 ->  6.02 -> 15.93

Notes / deviations
------------------
- demand_response uses a gradual TxProfile (16->12->10 A, benign-labeled) rather
  than ChargingStationMaxProfile: on this simulator a station-max profile fully
  curtails the charge to 0 A. Benign DR and the load-manipulation attack thus
  share the same mechanism; the distinguishing signal is gradual/mild vs
  abrupt/aggressive plus context, not the profile type.
- load_manipulation 2 A drives the EV below its minimum current -> full stop
  (0 A) with the transaction still active. Expected.

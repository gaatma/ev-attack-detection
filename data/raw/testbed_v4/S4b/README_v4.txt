===== SELF-CHECK S4b =====

runs per scenario:
  benign_admin: 4
  benign_charging: 2
  benign_idle: 1
  coordinated: 5
  demand_response: 5
  heartbeat_flood: 4
  load_manipulation: 5
  recon: 5
  TOTAL: 31

duplicate run_ids: NONE (good)
START without END: NONE (good)
END without START: NONE (good)

median MeterValues gap: 4.0s  (target 5s; n=4550)

load-changing runs (current before/during/after):
  S4b_demand_response_01: 15.86 -> 15.86 -> 15.86 A
  S4b_load_manipulation_01: 15.98 -> 9.92 -> 16.08 A
  S4b_load_manipulation_02: 15.92 -> 11.04 -> 16.12 A
  S4b_coordinated_01: 16.06 -> 11.02 -> 15.84 A
  S4b_demand_response_02: 15.93 -> 13.13 -> 15.86 A
  S4b_load_manipulation_03: 15.96 -> 7.0 -> 15.84 A
  S4b_coordinated_02: 16.09 -> 10.99 -> 6.0 A
  S4b_load_manipulation_04: 16.05 -> 13.03 -> 16.1 A
  S4b_coordinated_03: 15.9 -> 6.05 -> 16.09 A
  S4b_coordinated_04: 16.13 -> 9.05 -> 15.99 A
  S4b_demand_response_03: 16.04 -> 12.89 -> 15.85 A
  S4b_demand_response_04: 16.03 -> 11.94 -> 15.87 A
  S4b_load_manipulation_05: 16.14 -> 11.08 -> 15.95 A
  S4b_coordinated_05: 15.86 -> 11.94 -> 7.98 A
  S4b_demand_response_05: 15.85 -> 10.06 -> 16.11 A

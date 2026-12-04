===== SELF-CHECK S4a =====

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

median MeterValues gap: 3.0s  (target 5s; n=4394)

load-changing runs (current before/during/after):
  S4a_coordinated_01: 15.99 -> 16.03 -> 15.94 A
  S4a_coordinated_02: 16.12 -> 9.06 -> 15.93 A
  S4a_demand_response_01: 16.07 -> 8.05 -> 16.04 A
  S4a_load_manipulation_01: 16.06 -> 8.91 -> 15.94 A
  S4a_coordinated_03: 16.12 -> 7.96 -> 15.9 A
  S4a_coordinated_04: 16.04 -> 9.91 -> 15.94 A
  S4a_coordinated_05: 16.04 -> 8.04 -> 16.01 A
  S4a_load_manipulation_02: 15.97 -> 13.08 -> 16.02 A
  S4a_demand_response_02: 15.88 -> 5.99 -> 15.84 A
  S4a_demand_response_03: 15.86 -> 9.94 -> 15.93 A
  S4a_load_manipulation_03: 16.0 -> 12.98 -> 16.07 A
  S4a_demand_response_04: 15.85 -> 7.95 -> 15.98 A
  S4a_demand_response_05: 15.96 -> 8.03 -> 16.12 A
  S4a_load_manipulation_04: 15.96 -> 10.09 -> 16.12 A
  S4a_load_manipulation_05: 15.87 -> 12.89 -> 16.02 A

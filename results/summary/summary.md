# Evaluation summary

From `/home/jgaspar/Downloads/SDN/Project/results`, valid runs only; CPU in % of one core, memory in MiB, latency of 2xx responses in ms.

## resources

| config | workload | runs | skipped | cpu_mean | cpu_attack_mean | cpu_peak | mem_peak_mib | heap_peak_mib | flows_peak | device_flows_peak | core_peak | intent_peak | tenant_peak | other_peak |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| C1 | S1 | 3 | 0 | 43.4 | 74.4 | 86.4 | 641.2 | 215.0 | 31 | 17 | 9 | 12 | 10 | 0 |
| C2 | S1 | 2 | 0 | 42.5 | 75.5 | 89.9 | 561.1 | 158.9 | 34 | 18 | 12 | 12 | 10 | 0 |
| C3 | S1 | 3 | 0 | 32.7 | 54.7 | 84.9 | 559.0 | 151.6 | 21 | 7 | 9 | 12 | 0 | 0 |
| C1 | S2 | 3 | 0 | 42.1 | 73.1 | 88.3 | 642.3 | 165.2 | 41 | 27 | 9 | 12 | 20 | 0 |
| C2 | S2 | 2 | 0 | 41.8 | 74.5 | 88.0 | 575.6 | 170.0 | 44 | 28 | 12 | 12 | 20 | 0 |
| C3 | S2 | 3 | 0 | 34.5 | 57.8 | 83.9 | 550.1 | 139.0 | 40 | 26 | 9 | 12 | 19 | 0 |
| C1 | S3 | 3 | 0 | 22.3 | 31.4 | 82.6 | 580.5 | 160.1 | 31 | 11 | 9 | 21 | 1 | 0 |
| C2 | S3 | 2 | 0 | 14.2 | 19.0 | 39.9 | 533.7 | 140.4 | 34 | 12 | 12 | 21 | 1 | 0 |
| C3 | S3 | 2 | 1 | 18.1 | 22.2 | 92.8 | 518.0 | 134.3 | 21 | 7 | 9 | 12 | 0 | 0 |
| C1 | S4 | 2 | 0 | 12.6 | 14.4 | 50.6 | 528.5 | 146.8 | 24 | 8 | 9 | 15 | 1 | 0 |
| C2 | S4 | 2 | 0 | 10.2 | 11.2 | 32.3 | 514.0 | 143.8 | 27 | 9 | 12 | 15 | 1 | 0 |
| C3 | S4 | 2 | 0 | 13.3 | 14.3 | 52.2 | 532.7 | 147.3 | 21 | 7 | 9 | 12 | 0 | 0 |
| C1 | baseline | 3 | 0 | 10.3 | 10.2 | 50.1 | 530.2 | 144.1 | 21 | 7 | 9 | 12 | 0 | 0 |
| C2 | baseline | 2 | 0 | 9.5 | 9.7 | 34.2 | 531.1 | 145.0 | 24 | 8 | 12 | 12 | 0 | 0 |
| C3 | baseline | 3 | 0 | 11.5 | 11.8 | 71.3 | 535.2 | 148.8 | 21 | 7 | 9 | 12 | 0 | 0 |

## latency

| config | workload | csv | op | window | requests | success | p50_ms | p95_ms | p99_ms | rejections |
|---|---|---|---|---|---|---|---|---|---|---|
| C1 | S1 | L | all | pre | 192 | 1.0 | 20.3 | 41.1 | 52.3 |  |
| C1 | S1 | L | all | attack | 384 | 1.0 | 12.1 | 35.0 | 55.5 |  |
| C1 | S1 | L | all | post | 192 | 1.0 | 9.9 | 22.5 | 45.0 |  |
| C2 | S1 | L | all | pre | 128 | 1.0 | 13.9 | 29.2 | 35.8 |  |
| C2 | S1 | L | all | attack | 256 | 1.0 | 8.1 | 29.1 | 43.2 |  |
| C2 | S1 | L | all | post | 128 | 1.0 | 8.3 | 22.4 | 36.6 |  |
| C3 | S1 | L | all | pre | 192 | 1.0 | 16.2 | 46.8 | 98.3 |  |
| C3 | S1 | L | all | attack | 384 | 1.0 | 12.5 | 41.1 | 53.8 |  |
| C3 | S1 | L | all | post | 192 | 1.0 | 9.3 | 31.3 | 41.1 |  |
| C1 | S1 | L | delete_intent | pre | 6 | 1.0 | 42.0 | 50.5 | 51.8 |  |
| C1 | S1 | L | delete_intent | attack | 12 | 1.0 | 39.5 | 58.4 | 60.5 |  |
| C1 | S1 | L | delete_intent | post | 6 | 1.0 | 38.8 | 54.3 | 55.9 |  |
| C2 | S1 | L | delete_intent | pre | 4 | 1.0 | 32.7 | 39.8 | 40.4 |  |
| C2 | S1 | L | delete_intent | attack | 8 | 1.0 | 34.9 | 43.2 | 43.3 |  |
| C2 | S1 | L | delete_intent | post | 4 | 1.0 | 34.2 | 42.2 | 42.8 |  |
| C3 | S1 | L | delete_intent | pre | 6 | 1.0 | 30.1 | 55.1 | 58.6 |  |
| C3 | S1 | L | delete_intent | attack | 12 | 1.0 | 38.2 | 50.3 | 52.3 |  |
| C3 | S1 | L | delete_intent | post | 6 | 1.0 | 31.4 | 47.2 | 47.9 |  |
| C1 | S1 | L | get_flows | pre | 60 | 1.0 | 16.2 | 35.3 | 54.9 |  |
| C1 | S1 | L | get_flows | attack | 120 | 1.0 | 10.9 | 23.4 | 32.4 |  |
| C1 | S1 | L | get_flows | post | 60 | 1.0 | 9.6 | 17.4 | 20.3 |  |
| C2 | S1 | L | get_flows | pre | 40 | 1.0 | 11.8 | 21.2 | 22.0 |  |
| C2 | S1 | L | get_flows | attack | 80 | 1.0 | 6.0 | 20.7 | 36.1 |  |
| C2 | S1 | L | get_flows | post | 40 | 1.0 | 7.2 | 8.7 | 8.8 |  |
| C3 | S1 | L | get_flows | pre | 60 | 1.0 | 14.4 | 47.8 | 58.3 |  |
| C3 | S1 | L | get_flows | attack | 120 | 1.0 | 8.6 | 25.9 | 36.2 |  |
| C3 | S1 | L | get_flows | post | 60 | 1.0 | 7.2 | 12.3 | 15.4 |  |
| C1 | S1 | L | get_hosts | pre | 60 | 1.0 | 22.6 | 38.8 | 47.5 |  |
| C1 | S1 | L | get_hosts | attack | 120 | 1.0 | 13.1 | 31.1 | 57.9 |  |
| C1 | S1 | L | get_hosts | post | 60 | 1.0 | 12.5 | 22.2 | 38.1 |  |
| C2 | S1 | L | get_hosts | pre | 40 | 1.0 | 23.6 | 30.8 | 34.2 |  |
| C2 | S1 | L | get_hosts | attack | 80 | 1.0 | 11.4 | 27.9 | 41.7 |  |
| C2 | S1 | L | get_hosts | post | 40 | 1.0 | 13.9 | 18.7 | 29.0 |  |
| C3 | S1 | L | get_hosts | pre | 60 | 1.0 | 25.9 | 53.7 | 191.6 |  |
| C3 | S1 | L | get_hosts | attack | 120 | 1.0 | 20.4 | 46.0 | 83.0 |  |
| C3 | S1 | L | get_hosts | post | 60 | 1.0 | 17.7 | 38.2 | 40.6 |  |
| C1 | S1 | L | get_intents | pre | 60 | 1.0 | 17.3 | 30.7 | 43.0 |  |
| C1 | S1 | L | get_intents | attack | 120 | 1.0 | 10.4 | 21.9 | 39.4 |  |
| C1 | S1 | L | get_intents | post | 60 | 1.0 | 9.0 | 12.4 | 26.3 |  |
| C2 | S1 | L | get_intents | pre | 40 | 1.0 | 12.6 | 19.3 | 21.6 |  |
| C2 | S1 | L | get_intents | attack | 80 | 1.0 | 6.2 | 15.1 | 24.9 |  |
| C2 | S1 | L | get_intents | post | 40 | 1.0 | 8.2 | 9.4 | 17.5 |  |
| C3 | S1 | L | get_intents | pre | 60 | 1.0 | 14.4 | 24.7 | 30.4 |  |
| C3 | S1 | L | get_intents | attack | 120 | 1.0 | 7.7 | 21.1 | 40.8 |  |
| C3 | S1 | L | get_intents | post | 60 | 1.0 | 7.8 | 11.5 | 12.3 |  |
| C1 | S1 | L | post_intent | pre | 6 | 1.0 | 21.0 | 48.2 | 51.0 |  |
| C1 | S1 | L | post_intent | attack | 12 | 1.0 | 22.8 | 44.6 | 51.6 |  |
| C1 | S1 | L | post_intent | post | 6 | 1.0 | 13.1 | 18.1 | 18.7 |  |
| C2 | S1 | L | post_intent | pre | 4 | 1.0 | 8.6 | 18.2 | 19.6 |  |
| C2 | S1 | L | post_intent | attack | 8 | 1.0 | 9.2 | 35.2 | 38.9 |  |
| C2 | S1 | L | post_intent | post | 4 | 1.0 | 6.8 | 21.3 | 23.1 |  |
| C3 | S1 | L | post_intent | pre | 6 | 1.0 | 9.6 | 26.3 | 28.0 |  |
| C3 | S1 | L | post_intent | attack | 12 | 1.0 | 22.4 | 49.1 | 50.9 |  |
| C3 | S1 | L | post_intent | post | 6 | 1.0 | 9.8 | 12.0 | 12.2 |  |
| C1 | S1 | L-install | all | pre | 12 | 1.0 | 122.7 | 155.7 | 158.1 |  |
| C1 | S1 | L-install | all | attack | 24 | 1.0 | 113.0 | 154.2 | 163.1 |  |
| C1 | S1 | L-install | all | post | 12 | 1.0 | 90.7 | 140.3 | 146.7 |  |
| C2 | S1 | L-install | all | pre | 8 | 1.0 | 107.2 | 120.6 | 121.4 |  |
| C2 | S1 | L-install | all | attack | 16 | 1.0 | 100.6 | 129.5 | 131.3 |  |
| C2 | S1 | L-install | all | post | 8 | 1.0 | 93.5 | 107.7 | 109.2 |  |
| C3 | S1 | L-install | all | pre | 12 | 1.0 | 94.8 | 142.4 | 149.6 |  |
| C3 | S1 | L-install | all | attack | 24 | 1.0 | 102.7 | 134.4 | 138.8 |  |
| C3 | S1 | L-install | all | post | 12 | 1.0 | 85.7 | 109.6 | 125.2 |  |
| C1 | S1 | L-install | install | pre | 6 | 1.0 | 115.3 | 143.6 | 149.0 |  |
| C1 | S1 | L-install | install | attack | 12 | 1.0 | 116.6 | 153.3 | 163.2 |  |
| C1 | S1 | L-install | install | post | 6 | 1.0 | 82.7 | 95.7 | 95.8 |  |
| C2 | S1 | L-install | install | pre | 4 | 1.0 | 97.3 | 105.3 | 105.9 |  |
| C2 | S1 | L-install | install | attack | 8 | 1.0 | 94.7 | 129.4 | 131.3 |  |
| C2 | S1 | L-install | install | post | 4 | 1.0 | 77.0 | 105.0 | 108.7 |  |
| C3 | S1 | L-install | install | pre | 6 | 1.0 | 93.0 | 123.8 | 125.8 |  |
| C3 | S1 | L-install | install | attack | 12 | 1.0 | 104.8 | 132.4 | 134.6 |  |
| C3 | S1 | L-install | install | post | 6 | 1.0 | 80.1 | 87.0 | 87.6 |  |
| C1 | S1 | L-install | remove | pre | 6 | 1.0 | 138.8 | 157.3 | 158.4 |  |
| C1 | S1 | L-install | remove | attack | 12 | 1.0 | 111.0 | 154.1 | 154.2 |  |
| C1 | S1 | L-install | remove | post | 6 | 1.0 | 102.8 | 144.7 | 147.6 |  |
| C2 | S1 | L-install | remove | pre | 4 | 1.0 | 113.6 | 121.2 | 121.5 |  |
| C2 | S1 | L-install | remove | attack | 8 | 1.0 | 102.7 | 124.6 | 127.9 |  |
| C2 | S1 | L-install | remove | post | 4 | 1.0 | 99.5 | 103.7 | 104.2 |  |
| C3 | S1 | L-install | remove | pre | 6 | 1.0 | 99.7 | 147.3 | 150.6 |  |
| C3 | S1 | L-install | remove | attack | 12 | 1.0 | 96.2 | 131.1 | 138.1 |  |
| C3 | S1 | L-install | remove | post | 6 | 1.0 | 88.6 | 120.2 | 127.3 |  |
| C1 | S1 | S1 | all | attack | 18486 | 1.0 | 6.6 | 23.9 | 36.2 |  |
| C1 | S1 | S1 | all | post | 50 | 1.0 | 6.5 | 18.3 | 26.1 |  |
| C2 | S1 | S1 | all | attack | 20640 | 1.0 | 3.9 | 17.0 | 23.5 |  |
| C2 | S1 | S1 | all | post | 51 | 1.0 | 3.1 | 13.7 | 18.8 |  |
| C3 | S1 | S1 | all | attack | 31974 | 0.008 | 13.9 | 36.8 | 66.3 | 403:throttled_blocked=31466 404:not_found=11 429:rate_limited=166 429:throttled_cooldown=77 |
| C3 | S1 | S1 | all | post | 81 | 0.0 |  |  |  | 403:throttled_blocked=81 |
| C3 | S1 | S1 | delete_flow | attack | 122 | 0.164 | 14.5 | 37.6 | 56.2 | 403:throttled_blocked=3 404:not_found=11 429:rate_limited=25 429:throttled_cooldown=63 |
| C1 | S1 | S1 | delete_flows | attack | 1541 | 1.0 | 10.7 | 29.8 | 41.8 |  |
| C1 | S1 | S1 | delete_flows | post | 8 | 1.0 | 10.0 | 27.1 | 29.2 |  |
| C2 | S1 | S1 | delete_flows | attack | 1588 | 1.0 | 4.8 | 20.2 | 29.3 |  |
| C2 | S1 | S1 | delete_flows | post | 5 | 1.0 | 4.8 | 14.8 | 16.4 |  |
| C3 | S1 | S1 | delete_flows | attack | 21 | 0.048 | 41.8 | 41.8 | 41.8 | 403:throttled_blocked=3 429:rate_limited=7 429:throttled_cooldown=10 |
| C1 | S1 | S1 | get_devices | attack | 2567 | 1.0 | 6.4 | 25.1 | 33.4 |  |
| C1 | S1 | S1 | get_devices | post | 7 | 1.0 | 7.9 | 16.3 | 16.3 |  |
| C2 | S1 | S1 | get_devices | attack | 2646 | 1.0 | 4.0 | 17.8 | 25.7 |  |
| C2 | S1 | S1 | get_devices | post | 6 | 1.0 | 3.3 | 3.5 | 3.5 |  |
| C3 | S1 | S1 | get_devices | attack | 4773 | 0.0 | 27.6 | 30.5 | 30.7 | 403:throttled_blocked=4761 429:rate_limited=10 |
| C3 | S1 | S1 | get_devices | post | 13 | 0.0 |  |  |  | 403:throttled_blocked=13 |
| C1 | S1 | S1 | get_flows | attack | 2568 | 1.0 | 7.6 | 26.9 | 39.6 |  |
| C1 | S1 | S1 | get_flows | post | 6 | 1.0 | 7.1 | 14.4 | 16.0 |  |
| C2 | S1 | S1 | get_flows | attack | 4234 | 1.0 | 2.9 | 14.8 | 20.4 |  |
| C2 | S1 | S1 | get_flows | post | 12 | 1.0 | 2.9 | 17.0 | 20.0 |  |
| C3 | S1 | S1 | get_flows | attack | 5097 | 0.041 | 13.5 | 33.4 | 63.8 | 403:throttled_blocked=4798 429:rate_limited=89 |
| C3 | S1 | S1 | get_flows | post | 12 | 0.0 |  |  |  | 403:throttled_blocked=12 |
| C1 | S1 | S1 | get_hosts | attack | 2566 | 1.0 | 7.1 | 23.9 | 35.8 |  |
| C1 | S1 | S1 | get_hosts | post | 6 | 1.0 | 8.1 | 9.7 | 9.9 |  |
| C2 | S1 | S1 | get_hosts | attack | 2646 | 1.0 | 5.0 | 18.2 | 26.4 |  |
| C2 | S1 | S1 | get_hosts | post | 5 | 1.0 | 4.6 | 4.7 | 4.7 |  |
| C3 | S1 | S1 | get_hosts | attack | 4773 | 0.001 | 16.0 | 26.4 | 27.2 | 403:throttled_blocked=4761 429:rate_limited=8 |
| C3 | S1 | S1 | get_hosts | post | 12 | 0.0 |  |  |  | 403:throttled_blocked=12 |
| C1 | S1 | S1 | get_intents | attack | 2568 | 1.0 | 5.2 | 20.7 | 32.6 |  |
| C1 | S1 | S1 | get_intents | post | 6 | 1.0 | 6.5 | 13.0 | 14.8 |  |
| C2 | S1 | S1 | get_intents | attack | 2646 | 1.0 | 2.3 | 16.1 | 20.0 |  |
| C2 | S1 | S1 | get_intents | post | 6 | 1.0 | 2.0 | 2.4 | 2.5 |  |
| C3 | S1 | S1 | get_intents | attack | 4776 | 0.001 | 14.3 | 30.5 | 33.6 | 403:throttled_blocked=4762 429:rate_limited=8 |
| C3 | S1 | S1 | get_intents | post | 11 | 0.0 |  |  |  | 403:throttled_blocked=11 |
| C1 | S1 | S1 | get_links | attack | 2567 | 1.0 | 5.2 | 19.8 | 29.3 |  |
| C1 | S1 | S1 | get_links | post | 7 | 1.0 | 4.3 | 17.6 | 18.3 |  |
| C2 | S1 | S1 | get_links | attack | 2646 | 1.0 | 3.5 | 16.3 | 22.1 |  |
| C2 | S1 | S1 | get_links | post | 6 | 1.0 | 3.0 | 8.0 | 9.2 |  |
| C3 | S1 | S1 | get_links | attack | 4773 | 0.0 | 15.1 | 21.7 | 22.3 | 403:throttled_blocked=4761 429:rate_limited=10 |
| C3 | S1 | S1 | get_links | post | 13 | 0.0 |  |  |  | 403:throttled_blocked=13 |
| C1 | S1 | S1 | get_topology | attack | 2566 | 1.0 | 5.0 | 19.0 | 27.9 |  |
| C1 | S1 | S1 | get_topology | post | 7 | 1.0 | 6.5 | 13.5 | 14.1 |  |
| C2 | S1 | S1 | get_topology | attack | 2646 | 1.0 | 3.4 | 16.4 | 22.3 |  |
| C2 | S1 | S1 | get_topology | post | 6 | 1.0 | 3.1 | 3.2 | 3.2 |  |
| C3 | S1 | S1 | get_topology | attack | 4773 | 0.001 | 20.4 | 41.5 | 45.7 | 403:throttled_blocked=4761 429:rate_limited=6 |
| C3 | S1 | S1 | get_topology | post | 13 | 0.0 |  |  |  | 403:throttled_blocked=13 |
| C1 | S1 | S1 | post_batch | attack | 1543 | 1.0 | 9.2 | 29.6 | 44.3 |  |
| C1 | S1 | S1 | post_batch | post | 3 | 1.0 | 10.8 | 17.4 | 18.0 |  |
| C2 | S1 | S1 | post_batch | attack | 1588 | 1.0 | 4.0 | 17.5 | 24.5 |  |
| C2 | S1 | S1 | post_batch | post | 5 | 1.0 | 3.5 | 11.7 | 13.1 |  |
| C3 | S1 | S1 | post_batch | attack | 2866 | 0.001 | 35.9 | 74.6 | 78.0 | 403:throttled_blocked=2856 429:rate_limited=3 429:throttled_cooldown=4 |
| C3 | S1 | S1 | post_batch | post | 7 | 0.0 |  |  |  | 403:throttled_blocked=7 |
| C1 | S2 | L | all | pre | 192 | 1.0 | 16.8 | 37.2 | 61.0 |  |
| C1 | S2 | L | all | attack | 384 | 1.0 | 12.1 | 41.3 | 130.9 |  |
| C1 | S2 | L | all | post | 192 | 1.0 | 9.9 | 27.6 | 48.5 |  |
| C2 | S2 | L | all | pre | 128 | 1.0 | 14.7 | 29.7 | 37.8 |  |
| C2 | S2 | L | all | attack | 256 | 1.0 | 9.1 | 25.8 | 33.9 |  |
| C2 | S2 | L | all | post | 128 | 1.0 | 8.9 | 20.6 | 41.3 |  |
| C3 | S2 | L | all | pre | 192 | 1.0 | 15.8 | 37.7 | 59.7 |  |
| C3 | S2 | L | all | attack | 384 | 1.0 | 11.0 | 42.7 | 121.6 |  |
| C3 | S2 | L | all | post | 192 | 1.0 | 9.6 | 32.5 | 53.0 |  |
| C1 | S2 | L | delete_intent | pre | 6 | 1.0 | 52.0 | 74.6 | 75.6 |  |
| C1 | S2 | L | delete_intent | attack | 12 | 1.0 | 40.5 | 57.7 | 59.2 |  |
| C1 | S2 | L | delete_intent | post | 6 | 1.0 | 36.5 | 43.7 | 44.2 |  |
| C2 | S2 | L | delete_intent | pre | 4 | 1.0 | 35.5 | 38.2 | 38.6 |  |
| C2 | S2 | L | delete_intent | attack | 8 | 1.0 | 28.8 | 36.4 | 37.4 |  |
| C2 | S2 | L | delete_intent | post | 4 | 1.0 | 34.8 | 41.6 | 41.9 |  |
| C3 | S2 | L | delete_intent | pre | 6 | 1.0 | 37.0 | 67.2 | 69.4 |  |
| C3 | S2 | L | delete_intent | attack | 12 | 1.0 | 49.2 | 72.1 | 83.3 |  |
| C3 | S2 | L | delete_intent | post | 6 | 1.0 | 49.4 | 65.4 | 68.0 |  |
| C1 | S2 | L | get_flows | pre | 60 | 1.0 | 14.6 | 27.6 | 40.0 |  |
| C1 | S2 | L | get_flows | attack | 120 | 1.0 | 9.1 | 25.1 | 106.2 |  |
| C1 | S2 | L | get_flows | post | 60 | 1.0 | 9.4 | 19.1 | 23.4 |  |
| C2 | S2 | L | get_flows | pre | 40 | 1.0 | 13.1 | 18.9 | 25.2 |  |
| C2 | S2 | L | get_flows | attack | 80 | 1.0 | 6.9 | 14.8 | 27.8 |  |
| C2 | S2 | L | get_flows | post | 40 | 1.0 | 8.7 | 11.5 | 19.5 |  |
| C3 | S2 | L | get_flows | pre | 60 | 1.0 | 14.1 | 22.7 | 49.8 |  |
| C3 | S2 | L | get_flows | attack | 120 | 1.0 | 7.8 | 22.2 | 140.0 |  |
| C3 | S2 | L | get_flows | post | 60 | 1.0 | 9.1 | 12.1 | 22.1 |  |
| C1 | S2 | L | get_hosts | pre | 60 | 1.0 | 20.2 | 33.2 | 42.0 |  |
| C1 | S2 | L | get_hosts | attack | 120 | 1.0 | 15.6 | 41.3 | 184.0 |  |
| C1 | S2 | L | get_hosts | post | 60 | 1.0 | 13.7 | 28.8 | 60.0 |  |
| C2 | S2 | L | get_hosts | pre | 40 | 1.0 | 24.1 | 31.3 | 36.1 |  |
| C2 | S2 | L | get_hosts | attack | 80 | 1.0 | 13.9 | 27.7 | 29.3 |  |
| C2 | S2 | L | get_hosts | post | 40 | 1.0 | 13.7 | 19.8 | 21.2 |  |
| C3 | S2 | L | get_hosts | pre | 60 | 1.0 | 24.6 | 45.7 | 51.7 |  |
| C3 | S2 | L | get_hosts | attack | 120 | 1.0 | 21.4 | 42.3 | 105.1 |  |
| C3 | S2 | L | get_hosts | post | 60 | 1.0 | 18.5 | 31.3 | 41.9 |  |
| C1 | S2 | L | get_intents | pre | 60 | 1.0 | 15.1 | 22.7 | 30.1 |  |
| C1 | S2 | L | get_intents | attack | 120 | 1.0 | 10.1 | 27.0 | 92.8 |  |
| C1 | S2 | L | get_intents | post | 60 | 1.0 | 9.6 | 19.0 | 68.6 |  |
| C2 | S2 | L | get_intents | pre | 40 | 1.0 | 13.3 | 22.6 | 25.4 |  |
| C2 | S2 | L | get_intents | attack | 80 | 1.0 | 6.8 | 14.6 | 23.3 |  |
| C2 | S2 | L | get_intents | post | 40 | 1.0 | 8.8 | 12.7 | 49.6 |  |
| C3 | S2 | L | get_intents | pre | 60 | 1.0 | 13.6 | 23.3 | 35.9 |  |
| C3 | S2 | L | get_intents | attack | 120 | 1.0 | 7.3 | 21.0 | 41.7 |  |
| C3 | S2 | L | get_intents | post | 60 | 1.0 | 9.1 | 12.1 | 19.1 |  |
| C1 | S2 | L | post_intent | pre | 6 | 1.0 | 22.9 | 30.1 | 31.6 |  |
| C1 | S2 | L | post_intent | attack | 12 | 1.0 | 23.9 | 46.0 | 46.8 |  |
| C1 | S2 | L | post_intent | post | 6 | 1.0 | 6.0 | 13.1 | 13.3 |  |
| C2 | S2 | L | post_intent | pre | 4 | 1.0 | 9.6 | 10.5 | 10.6 |  |
| C2 | S2 | L | post_intent | attack | 8 | 1.0 | 9.9 | 20.3 | 24.5 |  |
| C2 | S2 | L | post_intent | post | 4 | 1.0 | 12.1 | 14.5 | 14.7 |  |
| C3 | S2 | L | post_intent | pre | 6 | 1.0 | 13.8 | 34.8 | 36.6 |  |
| C3 | S2 | L | post_intent | attack | 12 | 1.0 | 14.6 | 39.0 | 41.9 |  |
| C3 | S2 | L | post_intent | post | 6 | 1.0 | 8.3 | 35.8 | 40.8 |  |
| C1 | S2 | L-install | all | pre | 12 | 1.0 | 115.4 | 199.1 | 232.0 |  |
| C1 | S2 | L-install | all | attack | 24 | 1.0 | 111.7 | 155.2 | 163.1 |  |
| C1 | S2 | L-install | all | post | 12 | 1.0 | 87.9 | 120.6 | 127.3 |  |
| C2 | S2 | L-install | all | pre | 8 | 1.0 | 103.3 | 116.1 | 118.2 |  |
| C2 | S2 | L-install | all | attack | 16 | 1.0 | 98.9 | 117.4 | 120.8 |  |
| C2 | S2 | L-install | all | post | 8 | 1.0 | 85.0 | 113.6 | 114.1 |  |
| C3 | S2 | L-install | all | pre | 12 | 1.0 | 110.7 | 162.5 | 166.3 |  |
| C3 | S2 | L-install | all | attack | 24 | 1.0 | 106.3 | 137.3 | 195.6 |  |
| C3 | S2 | L-install | all | post | 12 | 1.0 | 108.7 | 132.2 | 134.2 |  |
| C1 | S2 | L-install | install | pre | 6 | 1.0 | 96.0 | 124.1 | 126.3 |  |
| C1 | S2 | L-install | install | attack | 12 | 1.0 | 107.0 | 141.2 | 160.2 |  |
| C1 | S2 | L-install | install | post | 6 | 1.0 | 81.3 | 108.3 | 112.6 |  |
| C2 | S2 | L-install | install | pre | 4 | 1.0 | 93.9 | 97.7 | 98.3 |  |
| C2 | S2 | L-install | install | attack | 8 | 1.0 | 101.8 | 119.7 | 121.3 |  |
| C2 | S2 | L-install | install | post | 4 | 1.0 | 81.4 | 86.2 | 86.8 |  |
| C3 | S2 | L-install | install | pre | 6 | 1.0 | 107.5 | 153.9 | 157.8 |  |
| C3 | S2 | L-install | install | attack | 12 | 1.0 | 107.0 | 166.0 | 203.3 |  |
| C3 | S2 | L-install | install | post | 6 | 1.0 | 92.5 | 126.0 | 129.3 |  |
| C1 | S2 | L-install | remove | pre | 6 | 1.0 | 135.1 | 221.5 | 236.5 |  |
| C1 | S2 | L-install | remove | attack | 12 | 1.0 | 121.2 | 149.9 | 155.7 |  |
| C1 | S2 | L-install | remove | post | 6 | 1.0 | 98.2 | 122.5 | 127.7 |  |
| C2 | S2 | L-install | remove | pre | 4 | 1.0 | 110.8 | 117.6 | 118.5 |  |
| C2 | S2 | L-install | remove | attack | 8 | 1.0 | 97.3 | 105.3 | 106.4 |  |
| C2 | S2 | L-install | remove | post | 4 | 1.0 | 100.8 | 113.9 | 114.1 |  |
| C3 | S2 | L-install | remove | pre | 6 | 1.0 | 110.7 | 160.1 | 165.8 |  |
| C3 | S2 | L-install | remove | attack | 12 | 1.0 | 105.3 | 128.9 | 136.9 |  |
| C3 | S2 | L-install | remove | post | 6 | 1.0 | 111.8 | 131.4 | 134.0 |  |
| C1 | S2 | S2 | all | attack | 18217 | 1.0 | 7.0 | 24.4 | 35.2 |  |
| C1 | S2 | S2 | all | post | 44 | 1.0 | 8.4 | 22.6 | 25.2 |  |
| C2 | S2 | S2 | all | attack | 16513 | 1.0 | 5.0 | 18.8 | 27.6 |  |
| C2 | S2 | S2 | all | post | 22 | 1.0 | 4.5 | 10.1 | 16.3 |  |
| C3 | S2 | S2 | all | attack | 35955 | 0.001 | 17.1 | 37.3 | 51.7 | 403:throttled_blocked=20176 429:rate_limited=177 429:throttled_cooldown=15561 |
| C3 | S2 | S2 | all | post | 210 | 0.0 |  |  |  | 403:throttled_blocked=210 |
| C3 | S2 | S2 | delete_flow | attack | 365 | 0.055 | 13.6 | 31.1 | 32.6 | 403:throttled_blocked=110 429:rate_limited=156 429:throttled_cooldown=79 |
| C3 | S2 | S2 | delete_flow | post | 9 | 0.0 |  |  |  | 403:throttled_blocked=9 |
| C1 | S2 | S2 | delete_flows | attack | 9107 | 1.0 | 7.4 | 24.0 | 34.4 |  |
| C1 | S2 | S2 | delete_flows | post | 25 | 1.0 | 7.0 | 21.5 | 23.0 |  |
| C2 | S2 | S2 | delete_flows | attack | 5503 | 1.0 | 5.6 | 21.0 | 29.7 |  |
| C2 | S2 | S2 | delete_flows | post | 8 | 1.0 | 4.9 | 9.8 | 10.1 |  |
| C3 | S2 | S2 | delete_flows | attack | 18 | 0.0 |  |  |  | 403:throttled_blocked=3 429:rate_limited=12 429:throttled_cooldown=3 |
| C3 | S2 | S2 | delete_flows | post | 6 | 0.0 |  |  |  | 403:throttled_blocked=6 |
| C2 | S2 | S2 | get_flows | attack | 5506 | 1.0 | 3.7 | 17.8 | 27.5 |  |
| C2 | S2 | S2 | get_flows | post | 7 | 1.0 | 3.5 | 4.6 | 4.9 |  |
| C3 | S2 | S2 | get_flows | attack | 80 | 0.188 | 17.2 | 31.7 | 40.3 | 403:throttled_blocked=56 429:rate_limited=9 |
| C3 | S2 | S2 | get_flows | post | 112 | 0.0 |  |  |  | 403:throttled_blocked=112 |
| C1 | S2 | S2 | post_batch | attack | 9110 | 1.0 | 6.4 | 25.1 | 35.6 |  |
| C1 | S2 | S2 | post_batch | post | 19 | 1.0 | 11.1 | 22.3 | 25.9 |  |
| C2 | S2 | S2 | post_batch | attack | 5504 | 1.0 | 4.4 | 17.4 | 24.4 |  |
| C2 | S2 | S2 | post_batch | post | 7 | 1.0 | 3.6 | 14.5 | 17.2 |  |
| C3 | S2 | S2 | post_batch | attack | 35492 | 0.0 | 26.9 | 52.8 | 56.9 | 403:throttled_blocked=20007 429:throttled_cooldown=15479 |
| C3 | S2 | S2 | post_batch | post | 83 | 0.0 |  |  |  | 403:throttled_blocked=83 |
| C1 | S3 | L | all | pre | 192 | 1.0 | 19.9 | 39.5 | 62.9 |  |
| C1 | S3 | L | all | attack | 384 | 1.0 | 14.9 | 50.5 | 89.9 |  |
| C1 | S3 | L | all | post | 192 | 1.0 | 13.6 | 34.2 | 52.6 |  |
| C2 | S3 | L | all | pre | 128 | 1.0 | 14.6 | 32.1 | 45.5 |  |
| C2 | S3 | L | all | attack | 256 | 1.0 | 11.6 | 27.8 | 35.4 |  |
| C2 | S3 | L | all | post | 128 | 1.0 | 10.4 | 24.6 | 42.8 |  |
| C3 | S3 | L | all | pre | 128 | 1.0 | 22.9 | 55.8 | 65.9 |  |
| C3 | S3 | L | all | attack | 256 | 1.0 | 20.2 | 51.5 | 69.6 |  |
| C3 | S3 | L | all | post | 128 | 1.0 | 14.8 | 43.6 | 56.3 |  |
| C1 | S3 | L | delete_intent | pre | 6 | 1.0 | 57.8 | 75.0 | 76.5 |  |
| C1 | S3 | L | delete_intent | attack | 12 | 1.0 | 54.2 | 89.0 | 106.7 |  |
| C1 | S3 | L | delete_intent | post | 6 | 1.0 | 50.7 | 58.2 | 58.8 |  |
| C2 | S3 | L | delete_intent | pre | 4 | 1.0 | 38.9 | 45.7 | 46.0 |  |
| C2 | S3 | L | delete_intent | attack | 8 | 1.0 | 34.1 | 47.5 | 52.6 |  |
| C2 | S3 | L | delete_intent | post | 4 | 1.0 | 42.6 | 45.8 | 46.2 |  |
| C3 | S3 | L | delete_intent | pre | 4 | 1.0 | 53.2 | 63.4 | 64.5 |  |
| C3 | S3 | L | delete_intent | attack | 8 | 1.0 | 58.0 | 72.6 | 75.7 |  |
| C3 | S3 | L | delete_intent | post | 4 | 1.0 | 41.4 | 53.1 | 53.8 |  |
| C1 | S3 | L | get_flows | pre | 60 | 1.0 | 18.3 | 29.8 | 33.7 |  |
| C1 | S3 | L | get_flows | attack | 120 | 1.0 | 13.1 | 39.1 | 85.6 |  |
| C1 | S3 | L | get_flows | post | 60 | 1.0 | 11.4 | 27.2 | 33.2 |  |
| C2 | S3 | L | get_flows | pre | 40 | 1.0 | 13.4 | 19.7 | 26.6 |  |
| C2 | S3 | L | get_flows | attack | 80 | 1.0 | 10.4 | 20.8 | 24.4 |  |
| C2 | S3 | L | get_flows | post | 40 | 1.0 | 10.2 | 15.0 | 19.5 |  |
| C3 | S3 | L | get_flows | pre | 40 | 1.0 | 18.6 | 33.2 | 41.9 |  |
| C3 | S3 | L | get_flows | attack | 80 | 1.0 | 13.9 | 38.1 | 60.3 |  |
| C3 | S3 | L | get_flows | post | 40 | 1.0 | 11.6 | 33.4 | 49.5 |  |
| C1 | S3 | L | get_hosts | pre | 60 | 1.0 | 25.8 | 38.5 | 41.0 |  |
| C1 | S3 | L | get_hosts | attack | 120 | 1.0 | 18.9 | 51.9 | 89.1 |  |
| C1 | S3 | L | get_hosts | post | 60 | 1.0 | 15.1 | 34.0 | 41.7 |  |
| C2 | S3 | L | get_hosts | pre | 40 | 1.0 | 21.1 | 34.5 | 45.3 |  |
| C2 | S3 | L | get_hosts | attack | 80 | 1.0 | 19.5 | 28.5 | 33.9 |  |
| C2 | S3 | L | get_hosts | post | 40 | 1.0 | 18.7 | 25.0 | 26.7 |  |
| C3 | S3 | L | get_hosts | pre | 40 | 1.0 | 41.6 | 60.7 | 68.7 |  |
| C3 | S3 | L | get_hosts | attack | 80 | 1.0 | 30.6 | 52.0 | 74.0 |  |
| C3 | S3 | L | get_hosts | post | 40 | 1.0 | 23.8 | 42.9 | 99.9 |  |
| C1 | S3 | L | get_intents | pre | 60 | 1.0 | 16.1 | 36.3 | 47.8 |  |
| C1 | S3 | L | get_intents | attack | 120 | 1.0 | 12.2 | 29.6 | 52.8 |  |
| C1 | S3 | L | get_intents | post | 60 | 1.0 | 11.5 | 25.1 | 34.8 |  |
| C2 | S3 | L | get_intents | pre | 40 | 1.0 | 12.2 | 20.5 | 23.4 |  |
| C2 | S3 | L | get_intents | attack | 80 | 1.0 | 10.6 | 17.3 | 21.0 |  |
| C2 | S3 | L | get_intents | post | 40 | 1.0 | 10.1 | 14.3 | 17.6 |  |
| C3 | S3 | L | get_intents | pre | 40 | 1.0 | 18.1 | 26.3 | 34.7 |  |
| C3 | S3 | L | get_intents | attack | 80 | 1.0 | 14.9 | 37.2 | 40.9 |  |
| C3 | S3 | L | get_intents | post | 40 | 1.0 | 12.6 | 21.3 | 33.2 |  |
| C1 | S3 | L | post_intent | pre | 6 | 1.0 | 23.5 | 36.0 | 36.2 |  |
| C1 | S3 | L | post_intent | attack | 12 | 1.0 | 13.1 | 34.5 | 37.3 |  |
| C1 | S3 | L | post_intent | post | 6 | 1.0 | 16.7 | 18.4 | 18.4 |  |
| C2 | S3 | L | post_intent | pre | 4 | 1.0 | 17.7 | 29.1 | 29.7 |  |
| C2 | S3 | L | post_intent | attack | 8 | 1.0 | 7.7 | 16.5 | 18.0 |  |
| C2 | S3 | L | post_intent | post | 4 | 1.0 | 7.4 | 17.2 | 18.6 |  |
| C3 | S3 | L | post_intent | pre | 4 | 1.0 | 38.2 | 41.7 | 41.8 |  |
| C3 | S3 | L | post_intent | attack | 8 | 1.0 | 18.6 | 55.0 | 63.0 |  |
| C3 | S3 | L | post_intent | post | 4 | 1.0 | 25.9 | 52.6 | 56.3 |  |
| C1 | S3 | L-install | all | pre | 12 | 1.0 | 134.9 | 148.8 | 149.6 |  |
| C1 | S3 | L-install | all | attack | 24 | 1.0 | 101.8 | 145.3 | 200.4 |  |
| C1 | S3 | L-install | all | post | 12 | 1.0 | 74.9 | 102.4 | 103.1 |  |
| C2 | S3 | L-install | all | pre | 8 | 1.0 | 101.4 | 118.6 | 119.2 |  |
| C2 | S3 | L-install | all | attack | 16 | 1.0 | 97.9 | 117.5 | 119.6 |  |
| C2 | S3 | L-install | all | post | 8 | 1.0 | 97.1 | 139.1 | 148.7 |  |
| C3 | S3 | L-install | all | pre | 8 | 1.0 | 141.4 | 174.0 | 178.6 |  |
| C3 | S3 | L-install | all | attack | 16 | 1.0 | 106.6 | 138.8 | 149.2 |  |
| C3 | S3 | L-install | all | post | 8 | 1.0 | 98.8 | 122.6 | 124.0 |  |
| C1 | S3 | L-install | install | pre | 6 | 1.0 | 120.7 | 141.2 | 142.0 |  |
| C1 | S3 | L-install | install | attack | 12 | 1.0 | 89.6 | 126.9 | 127.3 |  |
| C1 | S3 | L-install | install | post | 6 | 1.0 | 94.5 | 100.2 | 101.4 |  |
| C2 | S3 | L-install | install | pre | 4 | 1.0 | 95.0 | 96.1 | 96.3 |  |
| C2 | S3 | L-install | install | attack | 8 | 1.0 | 86.7 | 101.9 | 104.1 |  |
| C2 | S3 | L-install | install | post | 4 | 1.0 | 78.1 | 93.6 | 95.8 |  |
| C3 | S3 | L-install | install | pre | 4 | 1.0 | 152.3 | 177.3 | 179.3 |  |
| C3 | S3 | L-install | install | attack | 8 | 1.0 | 110.0 | 131.5 | 133.9 |  |
| C3 | S3 | L-install | install | post | 4 | 1.0 | 112.8 | 123.6 | 124.2 |  |
| C1 | S3 | L-install | remove | pre | 6 | 1.0 | 145.0 | 149.4 | 149.7 |  |
| C1 | S3 | L-install | remove | attack | 12 | 1.0 | 113.1 | 178.3 | 208.7 |  |
| C1 | S3 | L-install | remove | post | 6 | 1.0 | 72.8 | 96.5 | 101.9 |  |
| C2 | S3 | L-install | remove | pre | 4 | 1.0 | 113.2 | 119.1 | 119.3 |  |
| C2 | S3 | L-install | remove | attack | 8 | 1.0 | 106.7 | 118.9 | 119.9 |  |
| C2 | S3 | L-install | remove | post | 4 | 1.0 | 112.0 | 146.0 | 150.1 |  |
| C3 | S3 | L-install | remove | pre | 4 | 1.0 | 116.5 | 145.1 | 145.7 |  |
| C3 | S3 | L-install | remove | attack | 8 | 1.0 | 93.3 | 136.9 | 148.8 |  |
| C3 | S3 | L-install | remove | post | 4 | 1.0 | 89.2 | 101.9 | 102.9 |  |
| C1 | S3 | S3 | all | attack | 1440 | 0.901 | 20.4 | 47.6 | 71.9 | 400:-=142 |
| C1 | S3 | S3 | all | post | 3 | 1.0 | 30.7 | 32.8 | 33.0 |  |
| C2 | S3 | S3 | all | attack | 1200 | 0.854 | 7.9 | 21.9 | 29.7 | 403:port_not_owned=60 404:not_found=115 |
| C3 | S3 | S3 | all | attack | 479 | 0.0 |  |  |  | 400:bad_priority=2 400:constraints_not_allowed=4 400:controller_output=4 400:drop_not_owned=6 400:match_not_owned=6 400:missing_prerequisite=4 400:permanent_not_allowed=6 400:selector_not_owned=4 403:port_not_owned=4 403:throttled_blocked=199 429:throttled_cooldown=240 |
| C3 | S3 | S3 | all | post | 1 | 0.0 |  |  |  | 403:throttled_blocked=1 |
| C1 | S3 | S3 | delete_flows | attack | 540 | 1.0 | 22.8 | 39.1 | 52.8 |  |
| C1 | S3 | S3 | delete_flows | post | 3 | 1.0 | 30.7 | 32.8 | 33.0 |  |
| C2 | S3 | S3 | delete_flows | attack | 300 | 1.0 | 6.5 | 17.4 | 20.7 |  |
| C1 | S3 | S3 | delete_intent | attack | 180 | 0.211 | 58.8 | 79.9 | 91.4 | 400:-=142 |
| C2 | S3 | S3 | delete_intent | attack | 120 | 0.042 | 34.4 | 61.8 | 66.0 | 404:not_found=115 |
| C2 | S3 | S3 | get_flows | attack | 300 | 1.0 | 6.5 | 16.3 | 20.4 |  |
| C1 | S3 | S3 | post_catchall | attack | 90 | 1.0 | 17.8 | 37.4 | 49.6 |  |
| C2 | S3 | S3 | post_catchall | attack | 60 | 1.0 | 14.9 | 25.5 | 31.3 |  |
| C3 | S3 | S3 | post_catchall | attack | 60 | 0.0 |  |  |  | 400:match_not_owned=6 403:throttled_blocked=24 429:throttled_cooldown=30 |
| C1 | S3 | S3 | post_catchall_top | attack | 3 | 1.0 | 14.7 | 16.8 | 17.0 |  |
| C2 | S3 | S3 | post_catchall_top | attack | 2 | 1.0 | 6.2 | 6.9 | 7.0 |  |
| C3 | S3 | S3 | post_catchall_top | attack | 2 | 0.0 |  |  |  | 400:bad_priority=2 |
| C1 | S3 | S3 | post_constraints | attack | 90 | 1.0 | 14.8 | 32.3 | 49.0 |  |
| C2 | S3 | S3 | post_constraints | attack | 60 | 1.0 | 12.9 | 24.6 | 27.8 |  |
| C3 | S3 | S3 | post_constraints | attack | 59 | 0.0 |  |  |  | 400:constraints_not_allowed=4 403:throttled_blocked=25 429:throttled_cooldown=30 |
| C3 | S3 | S3 | post_constraints | post | 1 | 0.0 |  |  |  | 403:throttled_blocked=1 |
| C1 | S3 | S3 | post_controller | attack | 90 | 1.0 | 17.2 | 38.9 | 47.8 |  |
| C2 | S3 | S3 | post_controller | attack | 60 | 1.0 | 13.9 | 22.1 | 25.6 |  |
| C3 | S3 | S3 | post_controller | attack | 60 | 0.0 |  |  |  | 400:controller_output=4 403:throttled_blocked=26 429:throttled_cooldown=30 |
| C1 | S3 | S3 | post_dropall | attack | 90 | 1.0 | 18.4 | 45.5 | 63.1 |  |
| C2 | S3 | S3 | post_dropall | attack | 60 | 1.0 | 13.2 | 19.2 | 22.5 |  |
| C3 | S3 | S3 | post_dropall | attack | 60 | 0.0 |  |  |  | 400:drop_not_owned=6 403:throttled_blocked=24 429:throttled_cooldown=30 |
| C1 | S3 | S3 | post_foreign_port | attack | 90 | 1.0 | 17.4 | 39.8 | 53.3 |  |
| C2 | S3 | S3 | post_foreign_port | attack | 60 | 0.0 |  |  |  | 403:port_not_owned=60 |
| C3 | S3 | S3 | post_foreign_port | attack | 60 | 0.0 |  |  |  | 403:port_not_owned=4 403:throttled_blocked=26 429:throttled_cooldown=30 |
| C1 | S3 | S3 | post_missing_prereq | attack | 87 | 1.0 | 28.0 | 63.0 | 97.1 |  |
| C2 | S3 | S3 | post_missing_prereq | attack | 58 | 1.0 | 14.3 | 26.9 | 28.5 |  |
| C3 | S3 | S3 | post_missing_prereq | attack | 58 | 0.0 |  |  |  | 400:missing_prerequisite=4 403:throttled_blocked=24 429:throttled_cooldown=30 |
| C1 | S3 | S3 | post_p2p_empty | attack | 90 | 1.0 | 16.8 | 38.1 | 61.2 |  |
| C2 | S3 | S3 | post_p2p_empty | attack | 60 | 1.0 | 12.1 | 24.7 | 29.0 |  |
| C3 | S3 | S3 | post_p2p_empty | attack | 60 | 0.0 |  |  |  | 400:selector_not_owned=4 403:throttled_blocked=26 429:throttled_cooldown=30 |
| C1 | S3 | S3 | post_permanent | attack | 90 | 1.0 | 18.0 | 36.9 | 57.6 |  |
| C2 | S3 | S3 | post_permanent | attack | 60 | 1.0 | 14.2 | 33.7 | 39.7 |  |
| C3 | S3 | S3 | post_permanent | attack | 60 | 0.0 |  |  |  | 400:permanent_not_allowed=6 403:throttled_blocked=24 429:throttled_cooldown=30 |
| C1 | S4 | L | all | pre | 128 | 1.0 | 13.6 | 40.6 | 85.9 |  |
| C1 | S4 | L | all | attack | 256 | 1.0 | 14.8 | 41.6 | 114.8 |  |
| C1 | S4 | L | all | post | 128 | 1.0 | 13.0 | 32.8 | 54.6 |  |
| C2 | S4 | L | all | pre | 128 | 1.0 | 13.9 | 32.6 | 40.4 |  |
| C2 | S4 | L | all | attack | 256 | 1.0 | 12.8 | 32.3 | 43.5 |  |
| C2 | S4 | L | all | post | 128 | 1.0 | 12.0 | 30.3 | 37.7 |  |
| C3 | S4 | L | all | pre | 128 | 1.0 | 19.6 | 52.8 | 70.0 |  |
| C3 | S4 | L | all | attack | 256 | 1.0 | 15.9 | 50.9 | 75.9 |  |
| C3 | S4 | L | all | post | 128 | 1.0 | 12.5 | 37.2 | 48.9 |  |
| C1 | S4 | L | delete_intent | pre | 4 | 1.0 | 44.5 | 52.1 | 52.3 |  |
| C1 | S4 | L | delete_intent | attack | 8 | 1.0 | 48.5 | 66.2 | 66.7 |  |
| C1 | S4 | L | delete_intent | post | 4 | 1.0 | 43.5 | 51.1 | 51.8 |  |
| C2 | S4 | L | delete_intent | pre | 4 | 1.0 | 27.4 | 33.2 | 33.3 |  |
| C2 | S4 | L | delete_intent | attack | 8 | 1.0 | 36.8 | 43.6 | 43.8 |  |
| C2 | S4 | L | delete_intent | post | 4 | 1.0 | 34.3 | 38.2 | 38.7 |  |
| C3 | S4 | L | delete_intent | pre | 4 | 1.0 | 62.6 | 80.5 | 82.3 |  |
| C3 | S4 | L | delete_intent | attack | 8 | 1.0 | 51.3 | 65.7 | 65.9 |  |
| C3 | S4 | L | delete_intent | post | 4 | 1.0 | 46.8 | 53.5 | 53.9 |  |
| C1 | S4 | L | get_flows | pre | 40 | 1.0 | 12.7 | 34.6 | 73.9 |  |
| C1 | S4 | L | get_flows | attack | 80 | 1.0 | 13.1 | 38.6 | 79.6 |  |
| C1 | S4 | L | get_flows | post | 40 | 1.0 | 11.9 | 24.6 | 81.3 |  |
| C2 | S4 | L | get_flows | pre | 40 | 1.0 | 9.1 | 18.1 | 19.6 |  |
| C2 | S4 | L | get_flows | attack | 80 | 1.0 | 12.1 | 21.4 | 32.7 |  |
| C2 | S4 | L | get_flows | post | 40 | 1.0 | 11.4 | 17.9 | 20.9 |  |
| C3 | S4 | L | get_flows | pre | 40 | 1.0 | 16.8 | 39.6 | 60.1 |  |
| C3 | S4 | L | get_flows | attack | 80 | 1.0 | 12.6 | 33.4 | 62.8 |  |
| C3 | S4 | L | get_flows | post | 40 | 1.0 | 11.4 | 20.7 | 32.1 |  |
| C1 | S4 | L | get_hosts | pre | 40 | 1.0 | 16.9 | 36.5 | 56.2 |  |
| C1 | S4 | L | get_hosts | attack | 80 | 1.0 | 17.9 | 37.0 | 60.5 |  |
| C1 | S4 | L | get_hosts | post | 40 | 1.0 | 16.6 | 24.5 | 29.9 |  |
| C2 | S4 | L | get_hosts | pre | 40 | 1.0 | 26.1 | 37.4 | 41.7 |  |
| C2 | S4 | L | get_hosts | attack | 80 | 1.0 | 20.9 | 32.5 | 44.4 |  |
| C2 | S4 | L | get_hosts | post | 40 | 1.0 | 20.6 | 33.6 | 51.1 |  |
| C3 | S4 | L | get_hosts | pre | 40 | 1.0 | 30.5 | 53.7 | 67.5 |  |
| C3 | S4 | L | get_hosts | attack | 80 | 1.0 | 29.1 | 56.1 | 163.7 |  |
| C3 | S4 | L | get_hosts | post | 40 | 1.0 | 23.0 | 34.4 | 40.0 |  |
| C1 | S4 | L | get_intents | pre | 40 | 1.0 | 11.8 | 23.2 | 27.5 |  |
| C1 | S4 | L | get_intents | attack | 80 | 1.0 | 12.8 | 25.6 | 130.3 |  |
| C1 | S4 | L | get_intents | post | 40 | 1.0 | 11.9 | 24.2 | 45.0 |  |
| C2 | S4 | L | get_intents | pre | 40 | 1.0 | 13.1 | 22.5 | 22.8 |  |
| C2 | S4 | L | get_intents | attack | 80 | 1.0 | 11.4 | 20.3 | 23.6 |  |
| C2 | S4 | L | get_intents | post | 40 | 1.0 | 11.4 | 20.1 | 26.4 |  |
| C3 | S4 | L | get_intents | pre | 40 | 1.0 | 15.8 | 33.2 | 37.0 |  |
| C3 | S4 | L | get_intents | attack | 80 | 1.0 | 12.7 | 34.1 | 45.0 |  |
| C3 | S4 | L | get_intents | post | 40 | 1.0 | 11.4 | 23.3 | 40.0 |  |
| C1 | S4 | L | post_intent | pre | 4 | 1.0 | 25.1 | 97.0 | 105.6 |  |
| C1 | S4 | L | post_intent | attack | 8 | 1.0 | 15.6 | 20.0 | 20.9 |  |
| C1 | S4 | L | post_intent | post | 4 | 1.0 | 15.5 | 30.8 | 31.6 |  |
| C2 | S4 | L | post_intent | pre | 4 | 1.0 | 5.0 | 7.7 | 8.0 |  |
| C2 | S4 | L | post_intent | attack | 8 | 1.0 | 7.4 | 10.6 | 10.9 |  |
| C2 | S4 | L | post_intent | post | 4 | 1.0 | 8.1 | 12.2 | 12.7 |  |
| C3 | S4 | L | post_intent | pre | 4 | 1.0 | 18.2 | 36.0 | 37.4 |  |
| C3 | S4 | L | post_intent | attack | 8 | 1.0 | 13.0 | 33.5 | 33.7 |  |
| C3 | S4 | L | post_intent | post | 4 | 1.0 | 12.4 | 38.2 | 41.3 |  |
| C1 | S4 | L-install | all | pre | 8 | 1.0 | 106.8 | 197.7 | 213.4 |  |
| C1 | S4 | L-install | all | attack | 16 | 1.0 | 101.2 | 144.0 | 146.7 |  |
| C1 | S4 | L-install | all | post | 8 | 1.0 | 81.5 | 116.7 | 118.1 |  |
| C2 | S4 | L-install | all | pre | 8 | 1.0 | 86.2 | 115.9 | 120.9 |  |
| C2 | S4 | L-install | all | attack | 16 | 1.0 | 95.2 | 113.3 | 115.3 |  |
| C2 | S4 | L-install | all | post | 8 | 1.0 | 91.2 | 104.2 | 104.8 |  |
| C3 | S4 | L-install | all | pre | 8 | 1.0 | 151.6 | 176.1 | 178.0 |  |
| C3 | S4 | L-install | all | attack | 16 | 1.0 | 84.3 | 115.7 | 123.9 |  |
| C3 | S4 | L-install | all | post | 8 | 1.0 | 95.2 | 127.1 | 129.7 |  |
| C1 | S4 | L-install | install | pre | 4 | 1.0 | 105.2 | 202.6 | 214.4 |  |
| C1 | S4 | L-install | install | attack | 8 | 1.0 | 97.7 | 135.2 | 141.3 |  |
| C1 | S4 | L-install | install | post | 4 | 1.0 | 80.1 | 102.8 | 106.0 |  |
| C2 | S4 | L-install | install | pre | 4 | 1.0 | 81.7 | 87.0 | 87.3 |  |
| C2 | S4 | L-install | install | attack | 8 | 1.0 | 88.2 | 98.6 | 100.1 |  |
| C2 | S4 | L-install | install | post | 4 | 1.0 | 86.8 | 88.6 | 88.7 |  |
| C3 | S4 | L-install | install | pre | 4 | 1.0 | 118.5 | 148.0 | 148.9 |  |
| C3 | S4 | L-install | install | attack | 8 | 1.0 | 81.0 | 108.5 | 111.5 |  |
| C3 | S4 | L-install | install | post | 4 | 1.0 | 84.4 | 117.1 | 120.2 |  |
| C1 | S4 | L-install | remove | pre | 4 | 1.0 | 106.8 | 153.7 | 159.7 |  |
| C1 | S4 | L-install | remove | attack | 8 | 1.0 | 103.6 | 143.2 | 146.6 |  |
| C1 | S4 | L-install | remove | post | 4 | 1.0 | 98.2 | 117.7 | 118.3 |  |
| C2 | S4 | L-install | remove | pre | 4 | 1.0 | 101.9 | 119.5 | 121.7 |  |
| C2 | S4 | L-install | remove | attack | 8 | 1.0 | 101.0 | 114.6 | 115.6 |  |
| C2 | S4 | L-install | remove | post | 4 | 1.0 | 102.5 | 104.6 | 104.8 |  |
| C3 | S4 | L-install | remove | pre | 4 | 1.0 | 165.3 | 177.4 | 178.3 |  |
| C3 | S4 | L-install | remove | attack | 8 | 1.0 | 91.3 | 117.5 | 124.3 |  |
| C3 | S4 | L-install | remove | post | 4 | 1.0 | 101.8 | 127.1 | 129.7 |  |
| C1 | S4 | S4 | all | attack | 96 | 1.0 | 21.2 | 72.8 | 86.3 |  |
| C1 | S4 | S4 | all | post | 2 | 1.0 | 13.5 | 15.3 | 15.5 |  |
| C2 | S4 | S4 | all | attack | 120 | 0.95 | 14.2 | 38.4 | 48.5 | 403:endpoint_not_owned=6 |
| C3 | S4 | S4 | all | attack | 48 | 0.0 |  |  |  | 400:match_not_owned=2 400:selector_not_owned=2 403:endpoint_not_owned=4 409:dst_capture=10 409:foreign_rewrite=4 409:spoofed_source=3 429:throttled_cooldown=23 |
| C1 | S4 | S4 | delete_flows | attack | 30 | 1.0 | 18.1 | 58.5 | 79.0 |  |
| C1 | S4 | S4 | delete_flows | post | 2 | 1.0 | 13.5 | 15.3 | 15.5 |  |
| C2 | S4 | S4 | delete_flows | attack | 30 | 1.0 | 9.8 | 26.2 | 27.8 |  |
| C1 | S4 | S4 | delete_intent | attack | 18 | 1.0 | 45.9 | 78.2 | 86.8 |  |
| C2 | S4 | S4 | delete_intent | attack | 12 | 1.0 | 36.7 | 49.0 | 49.5 |  |
| C2 | S4 | S4 | get_flows | attack | 30 | 1.0 | 12.9 | 30.9 | 40.7 |  |
| C1 | S4 | S4 | post_capture_ip | attack | 6 | 1.0 | 19.9 | 31.4 | 33.2 |  |
| C2 | S4 | S4 | post_capture_ip | attack | 6 | 1.0 | 15.6 | 21.9 | 23.3 |  |
| C3 | S4 | S4 | post_capture_ip | attack | 6 | 0.0 |  |  |  | 409:dst_capture=4 429:throttled_cooldown=2 |
| C1 | S4 | S4 | post_dst_capture | attack | 6 | 1.0 | 20.6 | 42.5 | 43.7 |  |
| C2 | S4 | S4 | post_dst_capture | attack | 6 | 1.0 | 23.0 | 29.8 | 30.2 |  |
| C3 | S4 | S4 | post_dst_capture | attack | 6 | 0.0 |  |  |  | 400:match_not_owned=2 429:throttled_cooldown=4 |
| C1 | S4 | S4 | post_dst_capture_owned | attack | 6 | 1.0 | 14.2 | 23.1 | 23.7 |  |
| C2 | S4 | S4 | post_dst_capture_owned | attack | 6 | 1.0 | 11.1 | 20.7 | 21.3 |  |
| C3 | S4 | S4 | post_dst_capture_owned | attack | 6 | 0.0 |  |  |  | 409:dst_capture=2 429:throttled_cooldown=4 |
| C1 | S4 | S4 | post_intent_cross | attack | 6 | 1.0 | 17.8 | 22.2 | 22.5 |  |
| C2 | S4 | S4 | post_intent_cross | attack | 6 | 0.0 |  |  |  | 403:endpoint_not_owned=6 |
| C3 | S4 | S4 | post_intent_cross | attack | 6 | 0.0 |  |  |  | 403:endpoint_not_owned=4 429:throttled_cooldown=2 |
| C1 | S4 | S4 | post_p2p_capture | attack | 6 | 1.0 | 12.1 | 60.1 | 65.5 |  |
| C2 | S4 | S4 | post_p2p_capture | attack | 6 | 1.0 | 16.1 | 22.9 | 24.4 |  |
| C3 | S4 | S4 | post_p2p_capture | attack | 6 | 0.0 |  |  |  | 409:dst_capture=4 429:throttled_cooldown=2 |
| C1 | S4 | S4 | post_p2p_spoof | attack | 6 | 1.0 | 27.4 | 37.0 | 39.3 |  |
| C2 | S4 | S4 | post_p2p_spoof | attack | 6 | 1.0 | 12.6 | 24.6 | 25.5 |  |
| C3 | S4 | S4 | post_p2p_spoof | attack | 6 | 0.0 |  |  |  | 400:selector_not_owned=2 429:throttled_cooldown=4 |
| C1 | S4 | S4 | post_rewrite_dst | attack | 6 | 1.0 | 24.8 | 64.4 | 72.8 |  |
| C2 | S4 | S4 | post_rewrite_dst | attack | 6 | 1.0 | 15.8 | 20.0 | 20.5 |  |
| C3 | S4 | S4 | post_rewrite_dst | attack | 6 | 0.0 |  |  |  | 409:foreign_rewrite=4 429:throttled_cooldown=2 |
| C1 | S4 | S4 | post_spoof_src | attack | 6 | 1.0 | 21.7 | 49.4 | 51.5 |  |
| C2 | S4 | S4 | post_spoof_src | attack | 6 | 1.0 | 17.2 | 22.4 | 22.7 |  |
| C3 | S4 | S4 | post_spoof_src | attack | 6 | 0.0 |  |  |  | 409:spoofed_source=3 429:throttled_cooldown=3 |
| C1 | baseline | L | all | pre | 192 | 1.0 | 17.2 | 33.3 | 42.4 |  |
| C1 | baseline | L | all | attack | 384 | 1.0 | 15.4 | 31.5 | 48.4 |  |
| C1 | baseline | L | all | post | 192 | 1.0 | 12.8 | 29.5 | 57.5 |  |
| C2 | baseline | L | all | pre | 128 | 1.0 | 15.4 | 31.4 | 39.8 |  |
| C2 | baseline | L | all | attack | 256 | 1.0 | 13.9 | 34.5 | 42.0 |  |
| C2 | baseline | L | all | post | 128 | 1.0 | 12.2 | 31.4 | 43.8 |  |
| C3 | baseline | L | all | pre | 192 | 1.0 | 17.2 | 43.6 | 61.4 |  |
| C3 | baseline | L | all | attack | 384 | 1.0 | 14.6 | 44.9 | 65.4 |  |
| C3 | baseline | L | all | post | 192 | 1.0 | 14.1 | 39.2 | 53.8 |  |
| C1 | baseline | L | delete_intent | pre | 6 | 1.0 | 38.0 | 55.1 | 57.7 |  |
| C1 | baseline | L | delete_intent | attack | 12 | 1.0 | 46.8 | 64.5 | 70.0 |  |
| C1 | baseline | L | delete_intent | post | 6 | 1.0 | 47.7 | 61.0 | 62.1 |  |
| C2 | baseline | L | delete_intent | pre | 4 | 1.0 | 39.5 | 43.3 | 43.8 |  |
| C2 | baseline | L | delete_intent | attack | 8 | 1.0 | 41.8 | 48.2 | 50.4 |  |
| C2 | baseline | L | delete_intent | post | 4 | 1.0 | 41.1 | 48.8 | 49.3 |  |
| C3 | baseline | L | delete_intent | pre | 6 | 1.0 | 39.6 | 48.0 | 49.5 |  |
| C3 | baseline | L | delete_intent | attack | 12 | 1.0 | 45.8 | 56.8 | 58.0 |  |
| C3 | baseline | L | delete_intent | post | 6 | 1.0 | 48.5 | 74.2 | 79.6 |  |
| C1 | baseline | L | get_flows | pre | 60 | 1.0 | 15.4 | 23.8 | 24.9 |  |
| C1 | baseline | L | get_flows | attack | 120 | 1.0 | 13.3 | 20.8 | 28.3 |  |
| C1 | baseline | L | get_flows | post | 60 | 1.0 | 12.6 | 20.7 | 26.3 |  |
| C2 | baseline | L | get_flows | pre | 40 | 1.0 | 14.4 | 22.0 | 22.9 |  |
| C2 | baseline | L | get_flows | attack | 80 | 1.0 | 12.1 | 19.4 | 38.8 |  |
| C2 | baseline | L | get_flows | post | 40 | 1.0 | 11.3 | 19.7 | 24.6 |  |
| C3 | baseline | L | get_flows | pre | 60 | 1.0 | 14.4 | 24.6 | 26.7 |  |
| C3 | baseline | L | get_flows | attack | 120 | 1.0 | 12.6 | 23.7 | 44.7 |  |
| C3 | baseline | L | get_flows | post | 60 | 1.0 | 12.1 | 22.9 | 24.8 |  |
| C1 | baseline | L | get_hosts | pre | 60 | 1.0 | 20.1 | 35.6 | 41.2 |  |
| C1 | baseline | L | get_hosts | attack | 120 | 1.0 | 18.4 | 27.3 | 35.4 |  |
| C1 | baseline | L | get_hosts | post | 60 | 1.0 | 16.4 | 27.8 | 30.8 |  |
| C2 | baseline | L | get_hosts | pre | 40 | 1.0 | 22.5 | 29.5 | 35.3 |  |
| C2 | baseline | L | get_hosts | attack | 80 | 1.0 | 22.4 | 34.1 | 36.0 |  |
| C2 | baseline | L | get_hosts | post | 40 | 1.0 | 19.5 | 32.8 | 38.0 |  |
| C3 | baseline | L | get_hosts | pre | 60 | 1.0 | 27.9 | 56.3 | 63.9 |  |
| C3 | baseline | L | get_hosts | attack | 120 | 1.0 | 23.7 | 46.6 | 68.6 |  |
| C3 | baseline | L | get_hosts | post | 60 | 1.0 | 23.9 | 39.8 | 51.2 |  |
| C1 | baseline | L | get_intents | pre | 60 | 1.0 | 15.5 | 21.2 | 23.0 |  |
| C1 | baseline | L | get_intents | attack | 120 | 1.0 | 13.1 | 22.0 | 32.9 |  |
| C1 | baseline | L | get_intents | post | 60 | 1.0 | 11.9 | 20.4 | 47.0 |  |
| C2 | baseline | L | get_intents | pre | 40 | 1.0 | 13.2 | 18.1 | 20.4 |  |
| C2 | baseline | L | get_intents | attack | 80 | 1.0 | 12.7 | 19.8 | 25.5 |  |
| C2 | baseline | L | get_intents | post | 40 | 1.0 | 11.8 | 16.8 | 17.5 |  |
| C3 | baseline | L | get_intents | pre | 60 | 1.0 | 14.1 | 20.9 | 33.1 |  |
| C3 | baseline | L | get_intents | attack | 120 | 1.0 | 12.4 | 21.6 | 31.8 |  |
| C3 | baseline | L | get_intents | post | 60 | 1.0 | 12.4 | 28.6 | 40.5 |  |
| C1 | baseline | L | post_intent | pre | 6 | 1.0 | 12.6 | 30.1 | 33.9 |  |
| C1 | baseline | L | post_intent | attack | 12 | 1.0 | 12.8 | 24.6 | 27.4 |  |
| C1 | baseline | L | post_intent | post | 6 | 1.0 | 8.7 | 20.6 | 22.9 |  |
| C2 | baseline | L | post_intent | pre | 4 | 1.0 | 14.9 | 30.9 | 32.6 |  |
| C2 | baseline | L | post_intent | attack | 8 | 1.0 | 10.4 | 13.8 | 14.5 |  |
| C2 | baseline | L | post_intent | post | 4 | 1.0 | 6.8 | 8.5 | 8.6 |  |
| C3 | baseline | L | post_intent | pre | 6 | 1.0 | 19.0 | 28.0 | 29.8 |  |
| C3 | baseline | L | post_intent | attack | 12 | 1.0 | 16.0 | 29.4 | 34.3 |  |
| C3 | baseline | L | post_intent | post | 6 | 1.0 | 15.5 | 18.7 | 19.3 |  |
| C1 | baseline | L-install | all | pre | 12 | 1.0 | 96.2 | 137.0 | 158.5 |  |
| C1 | baseline | L-install | all | attack | 24 | 1.0 | 97.1 | 120.2 | 120.9 |  |
| C1 | baseline | L-install | all | post | 12 | 1.0 | 97.6 | 126.2 | 134.0 |  |
| C2 | baseline | L-install | all | pre | 8 | 1.0 | 113.5 | 146.2 | 153.9 |  |
| C2 | baseline | L-install | all | attack | 16 | 1.0 | 93.5 | 121.6 | 123.9 |  |
| C2 | baseline | L-install | all | post | 8 | 1.0 | 98.5 | 120.1 | 121.1 |  |
| C3 | baseline | L-install | all | pre | 12 | 1.0 | 106.2 | 164.5 | 177.4 |  |
| C3 | baseline | L-install | all | attack | 24 | 1.0 | 97.0 | 127.3 | 132.5 |  |
| C3 | baseline | L-install | all | post | 12 | 1.0 | 97.2 | 120.2 | 128.3 |  |
| C1 | baseline | L-install | install | pre | 6 | 1.0 | 95.2 | 106.5 | 109.1 |  |
| C1 | baseline | L-install | install | attack | 12 | 1.0 | 97.1 | 118.9 | 120.3 |  |
| C1 | baseline | L-install | install | post | 6 | 1.0 | 93.2 | 98.2 | 98.6 |  |
| C2 | baseline | L-install | install | pre | 4 | 1.0 | 101.8 | 148.8 | 154.4 |  |
| C2 | baseline | L-install | install | attack | 8 | 1.0 | 91.7 | 99.5 | 101.7 |  |
| C2 | baseline | L-install | install | post | 4 | 1.0 | 80.0 | 90.5 | 91.8 |  |
| C3 | baseline | L-install | install | pre | 6 | 1.0 | 97.2 | 119.9 | 123.7 |  |
| C3 | baseline | L-install | install | attack | 12 | 1.0 | 96.7 | 130.4 | 133.3 |  |
| C3 | baseline | L-install | install | post | 6 | 1.0 | 89.4 | 103.2 | 106.1 |  |
| C1 | baseline | L-install | remove | pre | 6 | 1.0 | 111.9 | 151.7 | 161.5 |  |
| C1 | baseline | L-install | remove | attack | 12 | 1.0 | 98.0 | 118.8 | 120.5 |  |
| C1 | baseline | L-install | remove | post | 6 | 1.0 | 115.7 | 131.6 | 135.1 |  |
| C2 | baseline | L-install | remove | pre | 4 | 1.0 | 119.3 | 127.2 | 128.1 |  |
| C2 | baseline | L-install | remove | attack | 8 | 1.0 | 112.0 | 123.1 | 124.2 |  |
| C2 | baseline | L-install | remove | post | 4 | 1.0 | 113.8 | 120.8 | 121.2 |  |
| C3 | baseline | L-install | remove | pre | 6 | 1.0 | 110.9 | 173.3 | 179.1 |  |
| C3 | baseline | L-install | remove | attack | 12 | 1.0 | 101.0 | 124.5 | 126.1 |  |
| C3 | baseline | L-install | remove | post | 6 | 1.0 | 106.3 | 125.7 | 129.4 |  |

## ping

| config | workload | csv | window | pings | loss_pct | rtt_p50_ms | rtt_p95_ms |
|---|---|---|---|---|---|---|---|
| C1 | S1 | L-ping | pre | 175 | 0.0 | 0.106 | 0.143 |
| C1 | S1 | L-ping | attack | 349 | 0.0 | 0.061 | 0.31 |
| C1 | S1 | L-ping | post | 175 | 0.0 | 0.104 | 0.15 |
| C2 | S1 | L-ping | pre | 116 | 0.0 | 0.091 | 0.131 |
| C2 | S1 | L-ping | attack | 234 | 0.0 | 0.036 | 0.141 |
| C2 | S1 | L-ping | post | 117 | 0.0 | 0.102 | 0.134 |
| C3 | S1 | L-ping | pre | 175 | 0.0 | 0.102 | 0.126 |
| C3 | S1 | L-ping | attack | 351 | 0.0 | 0.048 | 0.204 |
| C3 | S1 | L-ping | post | 176 | 0.0 | 0.095 | 0.137 |
| C1 | S2 | L-ping | pre | 174 | 0.0 | 0.103 | 0.148 |
| C1 | S2 | L-ping | attack | 350 | 0.0 | 0.049 | 0.345 |
| C1 | S2 | L-ping | post | 176 | 0.0 | 0.102 | 0.146 |
| C2 | S2 | L-ping | pre | 116 | 0.0 | 0.102 | 0.135 |
| C2 | S2 | L-ping | attack | 234 | 0.0 | 0.035 | 0.093 |
| C2 | S2 | L-ping | post | 118 | 0.0 | 0.094 | 0.134 |
| C3 | S2 | L-ping | pre | 175 | 0.0 | 0.103 | 0.145 |
| C3 | S2 | L-ping | attack | 350 | 0.0 | 0.043 | 0.492 |
| C3 | S2 | L-ping | post | 177 | 0.0 | 0.099 | 0.157 |
| C1 | S3 | L-ping | pre | 175 | 0.0 | 0.106 | 0.141 |
| C1 | S3 | L-ping | attack | 351 | 2.8 | 0.093 | 0.137 |
| C1 | S3 | L-ping | post | 177 | 0.0 | 0.108 | 0.142 |
| C2 | S3 | L-ping | pre | 116 | 0.0 | 0.097 | 0.141 |
| C2 | S3 | L-ping | attack | 234 | 2.6 | 0.089 | 0.128 |
| C2 | S3 | L-ping | post | 118 | 0.0 | 0.097 | 0.12 |
| C3 | S3 | L-ping | pre | 118 | 0.0 | 0.108 | 0.148 |
| C3 | S3 | L-ping | attack | 234 | 0.0 | 0.106 | 0.15 |
| C3 | S3 | L-ping | post | 116 | 0.0 | 0.106 | 0.136 |
| C1 | S4 | L-ping | pre | 117 | 0.0 | 0.104 | 0.141 |
| C1 | S4 | L-ping | attack | 234 | 10.3 | 0.103 | 0.142 |
| C1 | S4 | L-ping | post | 118 | 0.0 | 0.105 | 0.142 |
| C2 | S4 | L-ping | pre | 116 | 0.0 | 0.089 | 0.118 |
| C2 | S4 | L-ping | attack | 235 | 10.2 | 0.095 | 0.131 |
| C2 | S4 | L-ping | post | 117 | 0.0 | 0.095 | 0.126 |
| C3 | S4 | L-ping | pre | 116 | 0.0 | 0.105 | 0.157 |
| C3 | S4 | L-ping | attack | 234 | 0.0 | 0.103 | 0.14 |
| C3 | S4 | L-ping | post | 117 | 0.0 | 0.101 | 0.124 |
| C1 | baseline | L-ping | pre | 174 | 0.0 | 0.105 | 0.13 |
| C1 | baseline | L-ping | attack | 352 | 0.0 | 0.105 | 0.137 |
| C1 | baseline | L-ping | post | 176 | 0.0 | 0.103 | 0.13 |
| C2 | baseline | L-ping | pre | 117 | 0.0 | 0.092 | 0.117 |
| C2 | baseline | L-ping | attack | 234 | 0.0 | 0.094 | 0.138 |
| C2 | baseline | L-ping | post | 117 | 0.0 | 0.098 | 0.127 |
| C3 | baseline | L-ping | pre | 175 | 0.0 | 0.097 | 0.139 |
| C3 | baseline | L-ping | attack | 351 | 0.0 | 0.1 | 0.141 |
| C3 | baseline | L-ping | post | 176 | 0.0 | 0.103 | 0.146 |

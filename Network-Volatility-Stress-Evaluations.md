## Network Volatility Stress Evaluations

We evaluate the nine queries under 4 vCPU / 8 GB. Each run streams the input dataset over TCP from a host-side driver into the system under test. To ensure tests complete and to isolate timing perturbations (rather than pure saturation), the driver uses query-specific mean rates:
- Q1 / Q2 / Q6 / Q7: 1000 events/s  
- Q3 / Q4 / Q5 / Q8: 200 events/s  
- Q9: 20 events/s  

Runs include a fixed 60-second warm-up interval and a 600-second measurement interval.

We compute event-time latency per window as the delay between the window end-time and the timestamp when the corresponding window result is emitted at the sink. Latency percentiles (p50 / p95) are computed over completed windows only.

The baseline scenario uses a steady stream with no jitter, bursts, or outages.

- J1 / J2 / J3 add per-batch jitter of ±20 / ±80 / ±200 ms.
- B1 / B2 / B3 create periodic burst cycles with on/off durations of 2 s / 2 s, 1 s / 3 s, and 0.5 s / 3.5 s, respectively, while keeping the same long-run mean rate.
- O1 / O2 / O3 inject periodic outages of 10 / 20 / 30 s every 60 / 90 / 120 s, respectively.
- Combined applies J2 + B2 + O1 simultaneously (±80 ms jitter, 1 s on / 3 s off bursts, and a 10 s outage every 60 s).

<img src="https://github.com/user-attachments/assets/e60f63da-2612-4a80-bcd9-38109dfe2835" alt="network_volatility_cpu_avg" style="max-width: 900px; width: 100%; height: auto;" />

<img src="https://github.com/user-attachments/assets/6153d42f-437f-42cc-80b6-4f2e1bfe9518" alt="network_volatility_latency_p50" style="max-width: 900px; width: 100%; height: auto;" />

<img src="https://github.com/user-attachments/assets/4f4abedb-94d3-415d-9ee1-a452d89e7d8b" alt="network_volatility_mem_avg" style="max-width: 900px; width: 100%; height: auto;" />

<img src="https://github.com/user-attachments/assets/26677795-f03e-4653-87ab-847c2b111fe2" alt="network_volatility_throughput" style="max-width: 900px; width: 100%; height: auto;" />

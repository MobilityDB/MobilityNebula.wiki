## Edge Constrained Evaluation Results

To validate the edge deployability of MobilityNebula, we test our implementation under strict container resource caps in Docker.

We implement the nine queries (for supported queries per system) in:
- TStream (SpatialFlink): https://github.com/marianaGarcez/SpatialFlink
- GeoEKuiper: https://github.com/marianaGarcez/GeoEkuiper
- MobyDick: https://github.com/marianaGarcez/mobydick

All systems are evaluated with the same TCP stream input workload of **20k events/s**. During these tests, we measure **CPU usage**, **memory usage**, **throughput**, and **latency**. Each query runs for **30 seconds**.

We tested multiple configurations on a single-node setup under three memory caps: **512 MB**, **2 GB**, and **8 GB** of RAM. We utilized:
- **4 vCPU + 8 GB RAM** to simulate a **Raspberry Pi 5**
- **2 vCPU + 8 GB RAM** to simulate an **nROK device**

Furthermore, we evaluated the conditions under which queries were either **terminated** or **timed out** without producing any sink output.

### Throughput under Resource Caps

#### Input Throughput vs Memory
![Input Throughput vs Memory by System](images/2_throughput_vs_memory.png)
<img width="4200" height="3000" alt="2_throughput_vs_memory" src="https://github.com/user-attachments/assets/2e9dc7a6-1d74-4399-badd-ffb9f6600bd7" />



#### Input Throughput vs vCPU
![Input Throughput vs vCPU by System](images/1_throughput_vs_vcpu.png)
<img width="4200" height="3000" alt="1_throughput_vs_vcpu" src="https://github.com/user-attachments/assets/f9ee4aa2-5a2e-47f2-b39d-b62d84b74a83" />

### Latency under Resource Caps

#### P95 Latency vs Memory Configuration (Successful Queries)
![P95 Lat
<img width="4200" height="3000" alt="8_latency_vs_memory" src="https://github.com/user-attachments/assets/5a57e721-e2b6-4c97-8f93-6cb66c2757b6" />
ency vs Memory Configuration (Successful Queries)](images/8_latency_vs_memory.png)


### CPU Usage per Query

#### Avg CPU Usage per Query (512m RAM, 1 vCPU)
![Avg 
<img width="4200" height="3000" alt="5_cpu_usage_512m_1vcpu" src="https://github.com/user-attachments/assets/155c186b-a2f6-4689-8f81-1afcb0c6c6ca" />
CPU Usage per Query (512m RAM, 1 vCPU)](images/5_cpu_usage_512m_1vcpu.png)


#### Avg CPU Usage per Query (2g RAM, 1 vCPU)
![Avg CPU Usage per Query (2g RAM, 1 vCPU)](images/9_cpu_usage_2g_1vcpu.png)
<img width="4200" height="3000" alt="9_cpu_usage_2g_1vcpu" src="https://github.com/user-attachments/assets/cd020d0f-2a9b-4b39-b70c-2a097299e9fb" />


#### Avg CPU Usage per Query (8g RAM, 2 vCPU)
![Avg CPU Usage per Query (8g RAM, 2 vCPU)](images/3_cpu_usage_per_query.png)
<img width="4200" height="3000" alt="3_cpu_usage_per_query" src="https://github.com/user-attachments/assets/5218b8a6-cf39-4baf-9afd-88c7df62e383" />


#### Avg CPU Usage per Query (8g RAM, 4 vCPU)
![Avg CPU Usage per Query (8g RAM, 4 vCPU)](images/11_cpu_usage_8g_4vcpu.png)
<img width="4200" height="3000" alt="11_cpu_usage_8g_4vcpu" src="https://github.com/user-attachments/assets/f1f3b371-55a9-4231-b167-e1d66b14d12b" />


### Memory Usage per Query

#### Peak Memory Usage per Query (512m RAM, 1 vCPU)
![Peak Memory Usage per Query (512m RAM, 1 vCPU)](images/6_memory_usage_512m_1vcpu.png)
<img width="4200" height="3000" alt="6_memory_usage_512m_1vcpu" src="https://github.com/user-attachments/assets/7cec3af2-3c24-4906-bce0-273a6a14e6a2" />


#### Peak Memory Usage per Query (2g RAM, 1 vCPU)
![Peak Memory Usage per Query (2g RAM, 1 vCPU)](images/10_memory_usage_2g_1vcpu.png)
<img width="4200" height="3000" alt="10_memory_usage_2g_1vcpu" src="https://github.com/user-attachments/assets/d12d50e6-90ef-45de-a3f6-bdd5afd786f0" />


#### Peak Memory Usage per Query (8g RAM, 2 vCPU)
![Peak Memory Usage per Query (8g RAM, 2 vCPU)](images/4_memory_usage_per_query.png)
<img width="4200" height="3000" alt="4_memory_usage_per_query" src="https://github.com/user-attachments/assets/cb231a0a-b55a-4880-bc2d-94874045ca77" />


#### Peak Memory Usage per Query (8g RAM, 4 vCPU)
![Peak Memory Usage per Query (8g RAM, 4 vCPU)](images/12_memory_usage_8g_4vcpu.png)
<img width="4200" height="3000" alt="12_memory_usage_8g_4vcpu" src="https://github.com/user-attachments/assets/be59a5d9-4245-4298-9572-c20ceea87456" />

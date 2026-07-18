# Vultr vs Lightsail Performance: Why Your $5 VPS Crawls at 3 AM — 5 Reasons Vultr Wins on Raw Speed, Burst Limits, and NVMe Storage (With Full Plan Pricing and $300 Free Credit Setup)

There's a particular kind of panic that hits at 11:30 PM on a Tuesday. You SSH into the server you spun up last month, and your keystrokes show up three seconds after you type them. The WordPress admin takes 45 seconds to load a single page. You restart Apache, then MySQL, then the whole box. Nothing helps. You start wondering if you've been hacked, or DDoS'd, or if the kernel just decided to retire early.

Nine times out of ten, none of that is true. What's actually happening is that your AWS Lightsail instance ran out of CPU burst credits, and AWS quietly throttled it down to roughly 5% of a core. That's the burstable performance trap, and it's the single most common reason people end up searching "vultr vs lightsail performance" at weird hours of the night. This piece is for those people — the ones who already suspect the answer and just need somebody to lay out the numbers, the trade-offs, and the actual plan pricing side by side, without the marketing fluff.

## Why People Even Compare Vultr and Lightsail

Both Vultr and Lightsail sit in the same general neighborhood of the cloud world: simple, fixed-price virtual servers aimed at developers, small businesses, and people running a WordPress site or a side project without wanting to read a 400-page AWS certification manual. Lightsail is Amazon's "VPS-like" wrapper around EC2, designed to hide the complexity. Vultr is an independent cloud provider that has been doing this since 2014, with 32 regions across six continents and a product lineup that has quietly grown to include GPU instances, Kubernetes, managed databases, and bare metal.

The reason the comparison keeps coming up isn't really about features. It's about a nagging feeling that Lightsail's $5 plan should be faster than it is, and a curiosity about whether Vultr's $5 or $6 plan would do better for the same money. The honest answer, after looking at the benchmark data, is: yes, in most raw-performance categories, Vultr pulls ahead — sometimes significantly — and the reason comes down to two architectural differences that don't show up on the marketing page.

## The Burstable CPU Trap: Where Lightsail Quietly Loses

This is the part that took me a while to fully internalize. Lightsail instances (with the exception of certain heavy-duty tiers) run on AWS's "burstable performance" hardware — the same T2/T3 family that powers the cheaper end of EC2. The way burstable instances work is that you get a baseline CPU allocation, typically 5% to 20% of a core depending on instance size, and you earn "CPU credits" over time that let you burst above that baseline when traffic spikes.

The problem is what happens when the credits run out. AWS hard-throttles the CPU down to the baseline. On the $3.50 Lightsail plan, that baseline is around 5% of a core. On the $5 plan, it's slightly higher but still well below what most people imagine they're buying. Once throttled, a modern MySQL query can take seconds, SSH lags, and a WordPress site with a backup plugin running in the background can feel like it's running on a floppy disk.

The kicker is that this isn't a bug — it's the design. Burstable instances are great for sites that sit idle 95% of the time and occasionally get a traffic spike. They're terrible for anything with sustained CPU load: a busy WooCommerce store, a database that does real work, a CI runner, a game server, anything that compiles code on a schedule. The TechResolve writeup on this is unusually blunt about it — they describe the "Burst Capacity Percentage" graph in the Lightsail console flatlining at 0%, and the only real fixes are to upsize the instance or decouple the database to a managed Lightsail Database (which adds at least $15/month to your bill).

Vultr's Cloud Compute plans, by contrast, don't have this credit system. The Regular Performance, High Performance, and High Frequency tiers all give you a share of a real CPU core that you can pin at 100% for as long as you want without getting throttled. There's no "burst bucket" to empty. You're not winning any benchmark against a dedicated EC2 M-series instance, but you're also not getting sandbagged by a credit system designed for idle websites.

## The NVMe Storage Gap

The second architectural difference is storage. Lightsail's standard plans use regular SSD-backed storage, and the disk IO performance reflects that — VPSBenchmarks gave the Lightsail 4GB 2-core plan an F grade for disk IO performance in their July 2025 trial, with a score of 1.5 out of 20. That's not a typo. The same plan got an F for raw CPU capacity and an F for web performance, with a stability grade of E.

Vultr's High Performance and High Frequency tiers, by contrast, run on NVMe SSDs. The January 2025 joshtronic VPS Showdown benchmarked Vultr's Cloud Compute (regular), High Frequency, High Performance AMD, and High Performance Intel side by side at the $5–$6 price point. The High Frequency plan, running on 3GHz+ Intel Xeon Skylake processors with NVMe, came out ahead in essentially every category:

- **CPU events per second**: High Frequency hit 1,339 versus Cloud Compute's 844
- **Memory read ops/sec**: 6.6 million versus 4.1 million
- **File IO reads/sec**: 4,264 versus 2,061
- **MySQL read-only transactions/sec**: 7,197 versus 4,044
- **Redis PING_INLINE**: 55,203 versus 36,636

The High Performance AMD plan actually beat High Frequency on raw CPU events per second (2,620 vs 1,339), thanks to the EPYC-Rome architecture, though it had higher latency spikes on memory and file IO. High Performance Intel sat in the middle. The takeaway: at the same $6/month price point, Vultr gives you three meaningfully different performance profiles to choose from, all on NVMe, all without burst credit throttling.

## Vultr's Full Plan Lineup: What You're Actually Buying

Vultr's product structure can be a little confusing at first because they've layered multiple generations of CPU hardware under different product names. Here's the way to think about it: **Cloud Compute** is the shared-CPU lineup (your vCPU shares a physical core with other tenants), and **Optimized Cloud Compute** is the dedicated-CPU lineup (you get the whole vCPU to yourself). Within each, there are tiers based on what hardware generation powers them.

### Cloud Compute (Shared CPU)

**Regular Performance** — previous-generation Intel CPUs and regular SSD. The cheapest entry point. Good for personal blogs, low-traffic sites, dev/test environments. Starts at $2.50/month for 1 vCPU, 0.5GB RAM, 10GB storage, 0.5TB bandwidth (IPv6-only variant) or $3.50/month for the same with IPv4.

**High Performance** — current-generation AMD EPYC or Intel Xeon CPUs with NVMe SSD. Available in both AMD and Intel variants at identical pricing. Better for dev environments, small databases, anything where disk IO matters. Starts at $6/month for 1 vCPU, 1GB RAM, 25GB NVMe storage, 2TB bandwidth.

**High Frequency** — 3GHz+ Intel Xeon CPUs with NVMe SSD. The standout for raw single-threaded performance. Ideal for content management systems, small game servers, anything latency-sensitive. Starts at $6/month for 1 vCPU, 1GB RAM, 32GB NVMe storage, 1TB bandwidth.

### Optimized Cloud Compute (Dedicated CPU)

These run on fully dedicated, current-generation AMD EPYC vCPUs — no sharing, no bursting, consistent performance. Four flavors depending on what you're bottlenecked on:

**General Purpose** — balanced CPU/RAM/storage. The default starting point for production web servers, e-commerce, game servers, video streaming. Starts at $28/month for 1 vCPU, 2GB RAM, 25GB NVMe, 4TB bandwidth (CPU Optimized entry), or $30/month for 1 vCPU, 4GB RAM, 30GB NVMe, 4TB bandwidth (General Purpose entry).

**CPU Optimized** — proportionally more CPU, less RAM. For video encoding, batch processing, CI/CD, HPC, ad serving, analytics. Starts at $28/month.

**Memory Optimized** — proportionally more RAM. For MySQL, Memcached, in-memory databases, real-time analytics. Starts at $40/month for 1 vCPU, 8GB RAM, 50GB NVMe, 5TB bandwidth.

**Storage Optimized** — large NVMe storage allocations. For Cassandra, MongoDB, high-frequency OLTP. Starts at $75/month for 1 vCPU, 8GB RAM, 150GB NVMe, 4TB bandwidth.

### Cloud GPU

Vultr has gone deep on GPU in the last couple of years. The lineup now includes NVIDIA GH200 ($2,913/month, 36-month reserved), H100 ($13,432/month for an 8-GPU HGX node), A100, L40S, A40, and A16, with hourly pricing available on most. This is well beyond the Lightsail comparison — Lightsail doesn't offer GPU instances at all — but it's worth knowing Vultr has the option if you ever need to scale into AI/ML workloads.

## Full Plan Comparison Table

The table below covers all currently displayed Vultr Cloud Compute and Optimized Cloud Compute plans from the official pricing page. Prices are monthly, billed hourly on actual usage. Bandwidth overages are a consistent $0.01/GB worldwide.

### Cloud Compute — Regular Performance (Shared CPU, regular SSD)

| Plan | vCPU | RAM | Storage | Bandwidth | Price/mo | Purchase |
|------|------|-----|---------|-----------|----------|----------|
| Regular Performance 0.5GB (IPv6 Only) | 1 | 0.5 GB | 10 GB | 0.50 TB | $2.50 |  [Deploy on Vultr](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| Regular Performance 0.5GB | 1 | 0.5 GB | 10 GB | 0.50 TB | $3.50 |  [Deploy on Vultr](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| Regular Performance 1GB | 1 | 1 GB | 25 GB | 1.00 TB | $5.00 |  [Deploy on Vultr](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| Regular Performance 2GB | 1 | 2 GB | 55 GB | 2.00 TB | $10.00 |  [Deploy on Vultr](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| Regular Performance 2GB (2 core) | 2 | 2 GB | 65 GB | 3.00 TB | $15.00 |  [Deploy on Vultr](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| Regular Performance 4GB | 2 | 4 GB | 80 GB | 3.00 TB | $20.00 |  [Deploy on Vultr](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| Regular Performance 8GB | 4 | 8 GB | 160 GB | 4.00 TB | $40.00 |  [Deploy on Vultr](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| Regular Performance 16GB | 6 | 16 GB | 320 GB | 5.00 TB | $80.00 |  [Deploy on Vultr](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| Regular Performance 32GB | 8 | 32 GB | 640 GB | 6.00 TB | $160.00 |  [Deploy on Vultr](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| Regular Performance 64GB | 16 | 64 GB | 1280 GB | 10.00 TB | $320.00 |  [Deploy on Vultr](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| Regular Performance 96GB | 24 | 96 GB | 1600 GB | 15.00 TB | $640.00 |  [Deploy on Vultr](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |

### Cloud Compute — High Performance AMD (Shared CPU, NVMe)

| Plan | vCPU | RAM | Storage (NVMe) | Bandwidth | Price/mo | Purchase |
|------|------|-----|----------------|-----------|----------|----------|
| High Performance AMD 1GB | 1 | 1 GB | 25 GB | 2.00 TB | $6.00 |  [Deploy on Vultr](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| High Performance AMD 2GB | 1 | 2 GB | 50 GB | 3.00 TB | $12.00 |  [Deploy on Vultr](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| High Performance AMD 2GB (2 core) | 2 | 2 GB | 60 GB | 4.00 TB | $18.00 |  [Deploy on Vultr](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| High Performance AMD 4GB | 2 | 4 GB | 100 GB | 5.00 TB | $24.00 |  [Deploy on Vultr](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| High Performance AMD 8GB | 4 | 8 GB | 180 GB | 6.00 TB | $48.00 |  [Deploy on Vultr](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| High Performance AMD 12GB | 4 | 12 GB | 260 GB | 7.00 TB | $72.00 |  [Deploy on Vultr](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| High Performance AMD 16GB | 8 | 16 GB | 350 GB | 8.00 TB | $96.00 |  [Deploy on Vultr](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| High Performance AMD 24GB | 12 | 24 GB | 500 GB | 12.00 TB | $144.00 |  [Deploy on Vultr](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |

### Cloud Compute — High Performance Intel (Shared CPU, NVMe)

| Plan | vCPU | RAM | Storage (NVMe) | Bandwidth | Price/mo | Purchase |
|------|------|-----|----------------|-----------|----------|----------|
| High Performance Intel 1GB | 1 | 1 GB | 25 GB | 2.00 TB | $6.00 |  [Deploy on Vultr](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| High Performance Intel 2GB | 1 | 2 GB | 50 GB | 3.00 TB | $12.00 |  [Deploy on Vultr](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| High Performance Intel 2GB (2 core) | 2 | 2 GB | 60 GB | 4.00 TB | $18.00 |  [Deploy on Vultr](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| High Performance Intel 4GB | 2 | 4 GB | 100 GB | 5.00 TB | $24.00 |  [Deploy on Vultr](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| High Performance Intel 8GB | 4 | 8 GB | 180 GB | 6.00 TB | $48.00 |  [Deploy on Vultr](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| High Performance Intel 12GB | 4 | 12 GB | 260 GB | 7.00 TB | $72.00 |  [Deploy on Vultr](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| High Performance Intel 16GB | 8 | 16 GB | 350 GB | 8.00 TB | $96.00 |  [Deploy on Vultr](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| High Performance Intel 24GB | 12 | 24 GB | 500 GB | 12.00 TB | $144.00 |  [Deploy on Vultr](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |

### Cloud Compute — High Frequency (Shared CPU, 3GHz+ Xeon, NVMe)

| Plan | vCPU | RAM | Storage (NVMe) | Bandwidth | Price/mo | Purchase |
|------|------|-----|----------------|-----------|----------|----------|
| High Frequency 1GB | 1 | 1 GB | 32 GB | 1.00 TB | $6.00 |  [Deploy High Frequency](https://www.vultr.com/products/high-frequency-compute/?ref=9738262-9J) |
| High Frequency 2GB | 1 | 2 GB | 64 GB | 2.00 TB | $12.00 |  [Deploy High Frequency](https://www.vultr.com/products/high-frequency-compute/?ref=9738262-9J) |
| High Frequency 2GB (2 core) | 2 | 2 GB | 80 GB | 3.00 TB | $18.00 |  [Deploy High Frequency](https://www.vultr.com/products/high-frequency-compute/?ref=9738262-9J) |
| High Frequency 4GB | 2 | 4 GB | 128 GB | 3.00 TB | $24.00 |  [Deploy High Frequency](https://www.vultr.com/products/high-frequency-compute/?ref=9738262-9J) |
| High Frequency 8GB | 3 | 8 GB | 256 GB | 4.00 TB | $48.00 |  [Deploy High Frequency](https://www.vultr.com/products/high-frequency-compute/?ref=9738262-9J) |
| High Frequency 16GB | 4 | 16 GB | 384 GB | 5.00 TB | $96.00 |  [Deploy High Frequency](https://www.vultr.com/products/high-frequency-compute/?ref=9738262-9J) |
| High Frequency 24GB | 6 | 24 GB | 448 GB | 6.00 TB | $144.00 |  [Deploy High Frequency](https://www.vultr.com/products/high-frequency-compute/?ref=9738262-9J) |
| High Frequency 32GB | 8 | 32 GB | 512 GB | 7.00 TB | $192.00 |  [Deploy High Frequency](https://www.vultr.com/products/high-frequency-compute/?ref=9738262-9J) |
| High Frequency 48GB | 12 | 48 GB | 768 GB | 8.00 TB | $256.00 |  [Deploy High Frequency](https://www.vultr.com/products/high-frequency-compute/?ref=9738262-9J) |

### Optimized Cloud Compute — General Purpose (Dedicated CPU, NVMe)

| Plan | vCPU | RAM | Storage (NVMe) | Bandwidth | Price/mo | Purchase |
|------|------|-----|----------------|-----------|----------|----------|
| General Purpose 4GB | 1 | 4 GB | 30 GB | 4.00 TB | $30.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| General Purpose 8GB | 2 | 8 GB | 50 GB | 5.00 TB | $60.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9838262-9J) |
| General Purpose 16GB | 4 | 16 GB | 80 GB | 6.00 TB | $120.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| General Purpose 32GB | 8 | 32 GB | 160 GB | 7.00 TB | $240.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| General Purpose 64GB | 16 | 64 GB | 320 GB | 8.00 TB | $480.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| General Purpose 96GB | 24 | 96 GB | 480 GB | 9.00 TB | $720.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| General Purpose 128GB | 32 | 128 GB | 640 GB | 9.00 TB | $960.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| General Purpose 160GB | 40 | 160 GB | 768 GB | 10.00 TB | $1,200.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| General Purpose 192GB | 64 | 192 GB | 960 GB | 11.00 TB | $1,920.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| General Purpose 256GB | 96 | 256 GB | 1280 GB | 12.00 TB | $3,840.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |

### Optimized Cloud Compute — CPU Optimized (Dedicated CPU, NVMe)

| Plan | vCPU | RAM | Storage (NVMe) | Bandwidth | Price/mo | Purchase |
|------|------|-----|----------------|-----------|----------|----------|
| CPU Optimized 2GB | 1 | 2 GB | 25 GB | 4.00 TB | $28.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| CPU Optimized 4GB (50GB) | 2 | 4 GB | 50 GB | 5.00 TB | $40.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| CPU Optimized 4GB (75GB) | 2 | 4 GB | 75 GB | 5.00 TB | $45.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| CPU Optimized 8GB (75GB) | 4 | 8 GB | 75 GB | 6.00 TB | $80.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| CPU Optimized 8GB (150GB) | 4 | 8 GB | 150 GB | 6.00 TB | $90.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| CPU Optimized 16GB (150GB) | 8 | 16 GB | 150 GB | 7.00 TB | $160.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| CPU Optimized 16GB (300GB) | 8 | 16 GB | 300 GB | 7.00 TB | $180.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| CPU Optimized 32GB (300GB) | 16 | 32 GB | 300 GB | 8.00 TB | $320.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| CPU Optimized 32GB (500GB) | 16 | 32 GB | 500 GB | 8.00 TB | $360.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| CPU Optimized 64GB (500GB) | 32 | 64 GB | 500 GB | 9.00 TB | $640.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| CPU Optimized 64GB (1000GB) | 32 | 64 GB | 1000 GB | 10.00 TB | $720.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |

### Optimized Cloud Compute — Memory Optimized (Dedicated CPU, NVMe)

| Plan | vCPU | RAM | Storage (NVMe) | Bandwidth | Price/mo | Purchase |
|------|------|-----|----------------|-----------|----------|----------|
| Memory Optimized 8GB (50GB) | 1 | 8 GB | 50 GB | 5.00 TB | $40.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| Memory Optimized 16GB (100GB) | 2 | 16 GB | 100 GB | 6.00 TB | $80.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| Memory Optimized 16GB (200GB) | 2 | 16 GB | 200 GB | 6.00 TB | $100.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| Memory Optimized 16GB (400GB) | 2 | 16 GB | 40 GB | 6.00 TB | $125.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| Memory Optimized 32GB (200GB) | 4 | 32 GB | 200 GB | 8.00 TB | $160.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| Memory Optimized 32GB (400GB) | 4 |  tiers.

### Optimized Cloud Compute — Storage Optimized (Dedicated CPU, large NVMe)

| Plan | vCPU | RAM | Storage (NVMe) | Bandwidth | Price/mo | Purchase |
|------|------|-----|----------------|-----------|----------|----------|
| Storage Optimized 8GB (150GB) | 1 | 8 GB | 150 GB | 4.00 TB | $75.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| Storage Optimized 16GB (320GB) | 2 | 16 GB | 320 GB | 6.00 TB | $125.00 | Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| Storage Optimized 16GB (480GB) | 2 | 16 GB | 480 GB | 6.00 TB | $155.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| Storage Optimized 32GB (640GB) | 4 | 32 GB | 640 GB | 7.00 TB | $250.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| Storage Optimized 32GB (960GB) | 4 | 32 GB | 960 GB | 7.00 TB | $310.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| Storage Optimized 64GB (1280GB) | 8 | 64 GB | 1280 GB | 8.00 TB | $500.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| Storage Optimized 64GB (1920GB) | 8 | 64 GB | 1920 GB | 8.00 TB | $620.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| Storage Optimized 128GB (2560GB) | 16 | 128 GB | 2560 GB | 9.00 TB | $1,000.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| Storage Optimized 128GB (3840GB) | 16 | 128 GB | 3840 GB | 9.00 TB | $1,240.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| Storage Optimized 192GB (3840GB) | 24 | 192 GB | 3840 GB | 10.00 TB | $1,500.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| Storage Optimized 192GB (5760GB) | 24 | 192 GB | 5760 GB | 10.00 TB | $1,850.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-com/ec-compute/?ref=9738262-9J) |
| Storage Optimized 256GB (5760GB) | 32 | 256 GB | 5760 GB | 12.00 TB | $2,000.00 |  [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |

### Cloud GPU (Selected — NVIDIA H100 8-GPU HGX and GH200 shown; full lineup includes A100, L40S, A40, A16)

| Plan | GPU | GPU RAM | vCPU | RAM | Storage | Bandwidth | Price/mo | Purchase |
|------|-----|---------|------|-----|---------|-----------|----------|----------|
| NVIDIA GH200 (1 GPU, 36-mo reserved) | 1 | 96 GB | 72 | 480 GB | 4800 GB | 25 TB | $2,913 |  [Deploy Cloud GPU](https://www.vultr.com/products/cloud-gpu/?ref=9738262-9J) |
| NVIDIA H100 HGX (8 GPU, 36-mo reserved) | 8 | 640 GB | 224 | 2048 GB | 32640 GB | 15 TB | $13,432 |  [Deploy Cloud GPU](https://www.vultr.com/products/cloud-gpu/?ref=9738262-9J) |

> Pricing shown is on-demand and billed hourly (730 hours/month basis). GPU monthly prices listed above are for 36-month, 100% prepaid reserved instance contracts; contact Vultr for other contract terms.

## Where Lightsail Still Has the Edge

This isn't a one-sided beatdown, and it's worth being honest about where Lightsail wins. The biggest one is **ecosystem integration with AWS**. If your architecture already uses RDS, S3, CloudFront, SES, or any of the dozens of AWS services, Lightsail instances live inside the same VPC and can talk to them privately without any egress gymnastics. Vultr is a standalone cloud — you can certainly connect to AWS services, but you're doing it over the public internet or via Direct Connect, and you're paying for that egress.

The second is **simplicity and fixed billing**. Lightsail's bundle price includes a static IP, DNS management, managed database options, and a fixed monthly cost that doesn't surprise you. Vultr bills hourly on actual usage, which is more flexible but means you need to be a little more careful about leaving instances running. The third is **Lightsail's vertical scaling workflow**, which, while clunky (stop, snapshot, recreate, reattach static IP), is at least well-documented and works reliably.

And there's a category of user for whom none of this matters: if you're running a personal blog that gets 200 visitors a day and never spikes, Lightsail's $3.50 plan is genuinely fine and the burst credit system will never bite you. The comparison only becomes meaningful once you're doing actual work on the box.

## How to Actually Move From Lightsail to Vultr

The migration itself is not glamorous. The high-level steps:

1. **Snapshot your Lightsail instance** from the Lightsail console. Download it or keep it in-region.
2. **Spin up a Vultr instance** of equivalent or slightly larger size. For a $5 Lightsail plan (1 vCPU, 512MB or 1GB RAM depending on generation), the equivalent Vultr plan is the $5 Regular Performance 1GB or, for better disk IO, the $6 High Frequency 1GB — same price band, NVMe storage, no burst credits. 👉 [Pick your plan here](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J)
3. **Provision with the same OS** (Ubuntu, Debian, WordPress app, etc.) — Vultr has a one-click WordPress marketplace app that mirrors Lightsail's blueprint.
4. **Migrate your data**: rsync your `/var/www` and `mysqldump` your database, ship them over, import. Or use a WordPress migration plugin if you want to keep it simple.
5. **Update DNS** to point to the new Vultr instance's IP. Vultr gives you a static IP free with the instance.
6. **Tear down the Lightsail instance** once you've verified everything works.

Most people complete this in under an hour for a single WordPress site. The only slightly fiddly part is making sure you've copied over any custom nginx/apache configs and SSL certs — Vultr's one-click apps give you a stock setup, and if you've tweaked your Lightsail config, you'll need to reapply those tweaks.

## The $300 Free Credit Situation

Vultr runs a recurring promo for new accounts: promo code **FLY300VULTR** gives you **$300 in free credit**, valid for 30 days, applicable to select products. There's also **FLYTWOHUNDRED** ($200 free credit) and **VULTRMATCH** (a matching credit). These codes rotate, and the exact terms depend on what's currently displayed on the Vultr coupons page — promotional credit typically applies to compute products and excludes certain GPU and bare metal configurations. The $300 credit at the $6 High Frequency plan is enough to run a 1GB instance for roughly 50 months of equivalent compute, or, more realistically, to test-drive multiple plans side by side before committing.

To claim it: create a free account at 👉 [Vultr's signup page](https://www.vultr.com/?ref=9738262-9J), navigate to the Billing section, and enter the promo code under "Promotions." You'll need to add a payment method to verify the account, but the credit is applied before any charges.

## Real-World Numbers: Side-by-Side at the $12 Price Point

The VPSBenchmarks comparison tested both Vultr and Lightsail plans at the $12/month tier. At that price:

- **Vultr High Performance 2GB** (1 vCPU, 2GB RAM, 50GB NVMe, 3TB bandwidth) — web perf grade D, raw CPU F, stability D, disk IO D, network E
- **Lightsail 2GB 2 cores** ($12, 2 vCPU, 2GB RAM, 60GB SSD, 3TB transfer) — insufficient data for a full grade at the time of writing, but Lightsail's $24 4GB 2-core plan in the same comparison set scored F across web perf, raw CPU, and disk IO, with an E in stability

The pattern that emerges across the benchmark data is consistent: Vultr's lower-priced plans grade poorly in absolute terms (these are shared-CPU entry plans, after all), but Lightsail's plans at the same price point grade even worse, particularly on disk IO and stability. The Lightsail 4GB 2-core plan's disk IO score of 1.5/20 is the kind of number that explains why WordPress admin pages take 45 seconds to load during a backup.

Once you move up to Vultr's Optimized Cloud Compute (dedicated CPU) tier, the grades jump sharply. The Vultr VX1 General Purpose 2C 8G 120S plan at $55.48/month scored B in web perf, A in stability, and A in disk IO. The VX1 General Purpose 4C 16G 240S at $110.16/month scored B across the board. These are dedicated-CPU plans with no bursting and no shared-tenant contention — a fundamentally different performance class from anything Lightsail offers at comparable prices.

## Choosing the Right Vultr Plan: A Quick Decision Framework

If you're coming from Lightsail and trying to figure out which Vultr plan to pick, here's the rough decision tree:

- **Personal blog, low traffic, cost-sensitive** → Regular Performance 1GB at $5/month. Direct equivalent to Lightsail's $5 plan, no burst credits. 👉 [Start here](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J)
- **WordPress site with a database, moderate traffic** → High Frequency 2GB at $12/month. NVMe storage makes the database responsive, 3GHz+ Xeon handles PHP well. This is the plan I'd recommend most often. 👉 [Deploy High Frequency](https://www.vultr.com/products/high-frequency-compute/?ref=9738262-9J)
- **WooCommerce or any site with real CPU load** → General Purpose 4GB at $30/month (dedicated CPU). No sharing, no throttling, NVMe storage. This is the plan that solves the burst credit problem permanently. 👉 [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J)
- **Memory-bound workload (MySQL-heavy, Redis cache)** → Memory Optimized 8GB at $40/month. 8GB RAM on a dedicated vCPU. 👉 [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J)
- **Storage-bound workload (MongoDB, Cassandra, OLTP)** → Storage Optimized 8GB at $75/month. 150GB NVMe. 👉 [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J)
- **Anything where you need to compile, encode, or run CI/CD** → CPU Optimized. Starts at $28/month. 👉 [Deploy Optimized](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J)

## Final Take

The "vultr vs lightsail performance" question has a fairly clean answer for most people who actually ask it: if you're hitting burst credit throttling on Lightsail, or you're seeing disk IO scores in the F range and wondering why your site is slow, Vultr's High Frequency and Optimized Cloud Compute tiers will give you measurably better raw performance at the same or lower price points. The trade-off is leaving the AWS ecosystem, which matters for some architectures and doesn't matter at all for others.

The honest version is that Lightsail is fine for what it's designed for — idle sites that occasionally spike. The problem is that a lot of people buy it expecting consistent performance and discover the burst credit trap only when their site is already on fire at 11:30 PM on a Tuesday. If that's you, the path forward is pretty short: snapshot, migrate, and pick a Vultr plan that matches your actual workload. The $300 free credit makes the test-drive effectively free.

👉 [Start with the $300 credit on Vultr](https://www.vultr.com/?ref=9738262-9J) and benchmark a High Frequency 2GB instance against your current Lightsail plan. The numbers will tell you pretty quickly whether the move is worth it.

Research Document: Resolving Single-Flow UDP Ingestion Bottlenecks in High-Volume Log Architectures

1. Fundamental Mechanics of the UDP Protocol

The User Datagram Protocol (UDP), defined by RFC 768, is a minimal, connectionless transport layer protocol. Unlike TCP, UDP operates without handshaking, flow control, or error recovery, prioritizing low-latency transmission over reliability.

UDP Header Structure

The UDP header is a fixed 8-byte structure providing basic multiplexing and integrity checking.

Field	Size	Role
Source Port	16 bits	Identifies the sender's port for replies. Optional in IPv4 (set to 0 if unused).
Destination Port	16 bits	Identifies the receiver's port; required for delivery.
Length	16 bits	Specifies the total bytes of header and data (Min: 8 bytes).
Checksum	16 bits	Used for integrity verification of the header and payload.

Checksum Computation and Ones' Complement Logic

UDP provides integrity via a 16-bit checksum. This is calculated using ones' complement arithmetic on a "pseudo-header" (containing IP addresses and protocol type) combined with the UDP header and data.

Mathematical Logic: All 16-bit words are summed. During addition, if a carry-out (a 17th bit) is produced, this "carry bit" is swung around and added to the least significant bit (LSB) of the running total. The final sum is ones' complemented to produce the checksum. This lightweight check is computationally efficient but offers no protection against packet reordering or loss.

Protocol Comparison for Log Transport

Transport	Port	Reliability	Security	Overhead
UDP	514	Unreliable (Best effort)	None (Plaintext)	Minimal
TCP	514 / 601	Reliable (Ack/Retry)	None (Plaintext)	Moderate
TLS	6514	Reliable (Ack/Retry)	Encrypted (X.509)	High


--------------------------------------------------------------------------------


2. Problem Statement: The "Single Lane" Kernel Bottleneck

The Resource Contradiction

In this architecture, a 24-core system failed to ingest a massive UDP stream from a single source IP despite 23 cores remaining largely idle. This is characterized by the Bucket and Drain failure:

* The Bucket (Socket Buffer): Incoming packets fill the kernel's receive buffer.
* The Drain (CPU): The CPU must process interrupts to "drain" the buffer.
* Failure State: The fill rate exceeded the drain capacity of a single core, leading to an overflow of the 1.7GB+ buffer and over 27 billion packet receive errors (netstat -su).

Root Cause: 4-Tuple Hashing and SoftIRQ Pinning

The Linux kernel attempts to maintain packet ordering by pinning a specific "flow" to a single CPU core. A flow is identified by a 4-tuple hash: (Source IP, Source Port, Destination IP, Destination Port).

Because the ingress traffic arrived from a static source IP/port to a static destination IP/port, the resulting hash was fixed. This pinned 100% of the SoftIRQ load to Core 5. Core 5 reached saturation (90% SoftIRQ load), while the remaining 23 cores could not assist, as the kernel cannot natively split a single 4-tuple signature across multiple cores.


--------------------------------------------------------------------------------


3. Evolutionary Troubleshooting and System Tuning

Phase I: Memory and Buffer Optimization

Initial attempts focused on expanding the "Bucket" size to absorb spikes.

* Sysctl Tuning: net.core.rmem_max and net.core.rmem_default were increased to 2,147,483,647 bytes (2GB).
* Systemd Overrides: The LimitMEMLOCK parameter was changed from its default 8MB to infinity.
* Observation: While this delayed the time-to-failure, it did not increase ingestion throughput. The "Drain" (Core 5) remained the ultimate bottleneck.

Phase II: Kernel and Hypervisor Alignment

To prepare for parallelism, hardware-level steering was enabled:

* Proxmox VirtIO Multiqueue: Configured with 24 queues to match the vCPU count.
* Receive Packet Steering (RPS): Activated with bitmask ffffff. This 24-bit mask (binary 1111...) instructs the kernel to distribute packet processing interrupts across all 24 available cores.
* Flow Count: rps_flow_cnt was set to 4096 per RX queue to improve steering granularity.


--------------------------------------------------------------------------------


4. Technical Architecture: The Nginx Multiplexing Solution

To bypass the kernel's 4-tuple hashing limitation, we implemented Nginx as a user-space "Traffic Cop."

User-Space Multiplexing Logic

Nginx listens on the primary UDP port (514) and acts as a sidecar proxy. By receiving the flow and re-originating it, Nginx "shreds" the single ingress stream into four separate internal conversations.

* Ingress: UDP 514 (Single Flow).
* Handoff: Nginx proxies the traffic to 127.0.0.1 on ports 5141, 5142, 5143, and 5144.
* Kernel Bypass Mechanism: By changing the Destination Port in the 4-tuple, Nginx forces the Linux kernel to generate four distinct hashes. This allows the kernel to distribute the SoftIRQ load across different CPU cores, effectively breaking the Core 5 bottleneck.

Upstream Configuration

The upstream syslog_backend directive utilizes a default round-robin algorithm to distribute packets across the four local listeners, ensuring an even split of the ingestion load.


--------------------------------------------------------------------------------


5. High-Performance Log Pipeline Configuration

Keepalived Virtual IP (VIP) Assignments

Traffic is segregated at the ingress layer via specific VIPs:

* DHK CGNAT: 172.20.1.149
* DHK FC + ERB FC: 172.20.1.148
* ERB CGNAT: 172.20.1.150

Syslog-ng Parallel Pipeline (v4.3)

The collector is tuned for high-concurrency processing with the following global options:

* threaded(yes); - Enables multi-threaded processing.
* log-fifo-size(40000000); - Provides a massive internal queue for log messages.
* flush-lines(1000); - Optimizes batching before write operations.

Junction and Channel Balancing: Traffic is distributed across four internal lanes using a Modulo filter on the message arrival time (milliseconds):

junction {
    channel { filter { "$( % ${R_MSEC} 4 )" == "0" }; destination(d_ch_1); flags(final); };
    channel { filter { "$( % ${R_MSEC} 4 )" == "1" }; destination(d_ch_2); flags(final); };
    ...
};


Storage Integration: ClickHouse

The destination utilizes the ClickHouse HTTP interface with high-performance ingestion flags:

* async_insert=1 and wait_for_async_insert=0: Enables "fire and forget" batching, allowing the collector to move to the next packet without waiting for disk acknowledgement.
* Concurrency: 24 parallel worker threads (6 per internal pipeline) ensure the database layer matches the kernel's processing capacity.


--------------------------------------------------------------------------------


6. Performance Optimization Findings

JSON Processing Efficiency

Computational overhead was drastically reduced by avoiding the format-json template function, which is resource-intensive at 80k EPS.

* Sub-optimal: template(" $(format-json raw_log=\"$MSG\")\n");
* Optimized: template("{\"raw_log\":\"$MSG\"}\n");
* Result: A 40% reduction in CPU utilization per message.

Disk Buffering Strategy

To protect against ingestion spikes, the system utilizes a 16GB tmpfs mount at /mnt/syslog_buffer.

* Configuration: Each pipeline is assigned a 4GB disk buffer (disk-buf-size(4000000000)) residing on the tmpfs volume, providing the speed of RAM with the overflow protection of a traditional disk buffer.


--------------------------------------------------------------------------------


7. Post-Implementation Results and Observations

CPU Distribution Analysis

mpstat data validates the architectural shift:

* Ingress Core (Core 5): Continues to manage the initial SoftIRQ for the physical interface.
* Processing Array (Cores 12-23): Now perform the heavy lifting for regex parsing, JSON framing, and HTTP transmission.

Queue Health and Stability

* Backlog Metrics: The Recv-Q backlog was reduced from 1,600MB to a consistent 24MB working buffer.
* Ingress Success: "Receive Buffer Errors" in netstat -su have ceased to increment.
* Stability: The architecture successfully sustains a peak load of 80,000 Events Per Second (EPS) with zero packet loss across the 24-core vSphere/Proxmox environment.


--------------------------------------------------------------------------------


8. Troubleshooting Reference Table

Issue	Possible Cause	Resolution
No logs received	Firewall/ACL blocks	tcpdump -i any port 514 to check arrival; verify local rules.
Intermittent packet loss	Buffer overflow	sysctl -w net.core.rmem_max=2147483647 to increase receive depth.
Binding errors (514)	SELinux/AppArmor denial	semanage port -a -t syslogd_port_t -p udp 514 to allow binding.
Core saturation	Single-flow hashing	Implement Nginx stream multiplexing to break the 4-tuple signature.
Permission denied	Systemd memory limits	Set LimitMEMLOCK=infinity in the service override file.
Stale ingestion	Async wait bottleneck	Ensure wait_for_async_insert=0 in the ClickHouse destination URL.

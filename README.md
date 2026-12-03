# CCNA Lab 01 — Basic LAN & Switch Hardening

A hands-on Cisco Packet Tracer lab focused on building a small LAN, applying basic switch hardening, organizing interfaces, and validating connectivity after configuration changes.

## Topology

- 1 × Cisco 2960-24TT switch (`SW-ACCESS-01`)
- 4 × PC-PT endpoints
- 4 × copper straight-through links
- Star topology, single subnet and VLAN 1; no router or default gateway required for local communication.

![Logical design](images/01-star-topology.png)

![Packet Tracer implementation](images/02-packet-tracer-topology.png)

## IP addressing

| Endpoint | IPv4 address | Subnet mask | Switch interface | Port description |
|---|---|---|---|---|
| PC0 | 192.168.1.10 | 255.255.255.0 | Fa0/1 | EMP-01 |
| PC1 | 192.168.1.11 | 255.255.255.0 | Fa0/2 | EMP-02 |
| PC2 | 192.168.1.12 | 255.255.255.0 | Fa0/3 | EMP-03 |
| PC3 | 192.168.1.13 | 255.255.255.0 | Fa0/4 | EMP-04 |

## Implementation

### 1. Basic configuration and administrative access

Configured the hostname, disabled CLI DNS lookup, set an enable secret and a console password, enabled console login, configured a five-minute idle timeout and added an access warning banner. `logging synchronous` improves CLI usability.

![Basic switch configuration](images/03-basic-configuration.png)

### 2. Interface management

Documented the four active ports with descriptions. Administratively disabled Fa0/5–24 and Gi0/1–2 (22 unused ports) to reduce unauthorized physical access opportunities.

![Unused port shutdown](images/04-unused-ports.png)

### 3. Configuration verification

Used `show interfaces status`, `show ip interface brief` and `show running-config` to inspect interface state and configuration.

![Interface status](images/05-interface-status.png)

![IP interface summary](images/06-ip-interface-brief.png)

<details>
<summary>Running configuration evidence</summary>

![Running configuration](images/07-running-config.png)

![Console configuration](images/08-console-config.png)

</details>

### 4. Connectivity tests

| Source | Destination | Sent | Received | Loss |
|---|---|---:|---:|---:|
| PC0 | 192.168.1.11 | 4 | 4 | 0% |
| PC0 | 192.168.1.12 | 4 | 4 | 0% |
| PC0 | 192.168.1.13 | 4 | 4 | 0% |
| Total | — | 12 | 12 | 0% |

![ICMP test results](images/09-ping-results.png)

### 5. MAC address learning

`show mac address-table` initially displayed no entries. After traffic was generated, the switch displayed four dynamically learned MAC addresses on Fa0/1–4 in VLAN 1.

![MAC address table](images/10-mac-address-table.png)

### 6. Configuration persistence

Saved the active configuration using `copy running-config startup-config`. The device returned `[OK]`; `show startup-config` displayed the saved configuration.

![Saving the configuration](images/11-save-configuration.png)

## Results and limitations

- Four active interfaces were connected and up/up; 22 unused interfaces were administratively disabled.
- All three documented ping tests passed with no packet loss.
- Four dynamic MAC table entries were observed.
- Configuration saving was confirmed. A reboot or console re-authentication test was not documented.
- This is a basic simulated lab, not a throughput benchmark or complete security assessment. The switch is a single point of failure, and all endpoints share one broadcast domain.
- The simulated IOS uses legacy Type 5 for the enable secret and reversible Type 7 for the console password. These are not recommended modern production protections. Credentials and their stored representations are redacted in the screenshots.
- Port Security, SSH, BPDU Guard and VLAN segmentation are future exercises, not implemented results in this lab.

## Lab documentation

- [Design and requirements](docs/01-Design-Requirements.txt)
- [Configuration and verification commands](docs/02-Commands.txt)
- [Explanations and observed outputs](docs/03-Explanations-Outputs.txt)

A Packet Tracer `.pkt` file is not included because it was not supplied. It can be added after removing plaintext credential notes and replacing lab passwords with unique disposable values.

## Skills practiced

IPv4 addressing · Layer 2 switching · Cisco IOS CLI · basic access hardening · interface documentation · ICMP verification · MAC address learning · configuration backup

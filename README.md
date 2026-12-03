CCNA Lab 01 — Basic LAN & Switch Hardening
A hands-on Cisco Packet Tracer lab focused on building a small LAN, applying basic switch hardening, organizing interfaces, and validating connectivity after configuration changes.
Topology
- 1 × Cisco 2960-24TT switch (SW-ACCESS-01)
- 4 × PC-PT endpoints
- 4 × copper straight-through links
- Star topology, single subnet and VLAN 1; no router or default gateway required for local communication.

IP addressing
Endpoint	IPv4 address	Subnet mask	Switch interface	Port description
PC0	192.168.1.10	255.255.255.0	Fa0/1	EMP-01
PC1	192.168.1.11	255.255.255.0	Fa0/2	EMP-02
PC2	192.168.1.12	255.255.255.0	Fa0/3	EMP-03
PC3	192.168.1.13	255.255.255.0	Fa0/4	EMP-04


Implementation
1. Basic configuration and administrative access
Configured the hostname, disabled CLI DNS lookup, set an enable secret and a console password, enabled console login, configured a five-minute idle timeout and added an access warning banner. logging synchronous improves CLI usability.

Example commands (replace the placeholders with lab-only passwords):
enable
configure terminal
hostname SW-ACCESS-01
no ip domain-lookup
enable secret YOUR_LAB_ENABLE_SECRET
service password-encryption
banner motd #Authorized access only. Unauthorized access is prohibited.#
line console 0
password YOUR_LAB_CONSOLE_PASSWORD
login
exec-timeout 5 0
logging synchronous
exit

2. Interface management
Documented the four active ports with descriptions. Administratively disabled Fa0/5–24 and Gi0/1–2 (22 unused ports) to reduce unauthorized physical access opportunities.
interface fastEthernet 0/1
description EMP-01
exit
interface fastEthernet 0/2
description EMP-02
exit
interface fastEthernet 0/3
description EMP-03
exit
interface fastEthernet 0/4
description EMP-04
exit
interface range fastEthernet 0/5 - 24
description UNUSED-PORT
shutdown
exit
interface range gigabitEthernet 0/1 - 2
description UNUSED-UPLINK
shutdown
exit
end

3. Configuration verification
Used show interfaces status, show ip interface brief and show running-config to inspect interface state and configuration.

<details>
<summary>Running configuration evidence</summary>
</details>4. Connectivity tests
Source	Destination	Sent	Received	Loss
PC0	192.168.1.11	4	4	0%
PC0	192.168.1.12	4	4	0%
PC0	192.168.1.13	4	4	0%
Total	—	12	12	0%



5. MAC address learning
show mac address-table initially displayed no entries. After traffic was generated, the switch displayed four dynamically learned MAC addresses on Fa0/1–4 in VLAN 1.

6. Configuration persistence
Saved the active configuration using copy running-config startup-config. The device returned [OK]; show startup-config displayed the saved configuration.

Results and limitations
- Four active interfaces were connected and up/up; 22 unused interfaces were administratively disabled.
- All three documented ping tests passed with no packet loss.
- Four dynamic MAC table entries were observed.
- Configuration saving was confirmed. A reboot or console re-authentication test was not documented.
- This is a basic simulated lab, not a throughput benchmark or complete security assessment. The switch is a single point of failure, and all endpoints share one broadcast domain.
- The simulated IOS uses legacy Type 5 for the enable secret and reversible Type 7 for the console password. These are not recommended modern production protections. The original screenshots contain lab credentials and their stored representations. Use disposable lab-only passwords, never credentials from real systems.
- Port Security, SSH, BPDU Guard and VLAN segmentation are future exercises, not implemented results in this lab.
Packet Tracer file
The lab can be opened in Cisco Packet Tracer using LAB-01.pkt (add the saved simulation file to this folder before publishing). The screenshots show the original lab configuration. Do not reuse the displayed credentials outside this simulation.
Skills practiced
IPv4 addressing · Layer 2 switching · Cisco IOS CLI · basic access hardening · interface documentation · ICMP verification · MAC address learning · configuration backup

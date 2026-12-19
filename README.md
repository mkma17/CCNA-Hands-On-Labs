
# CCNA Lab 01 - Basic LAN and Switch Configuration

This is my first hands-on CCNA lab in Cisco Packet Tracer. I built a small LAN with four PCs connected to one Cisco switch. After setting up the IP addresses, I configured the switch, organized its ports, and checked that the PCs could communicate.

## Lab Files

- `CCNA-LAB-01-Basic-LAN.pkt` - Packet Tracer project.
- `images/` - Screenshots from the lab.

Open the `.pkt` file with Cisco Packet Tracer to view and test the lab.

## 1. Network Design

The network uses a Star Topology. Each PC has a direct connection to the switch using a Copper Straight-Through cable.

- 1 Cisco 2960-24TT switch
- 4 PCs
- 4 Ethernet connections
- Network: `192.168.1.0/24`
- VLAN 1 (default)
- No router or default gateway, because this lab only tests communication inside the same LAN.

![Star topology](images/01-star-topology.png)

This is how I built the topology in Packet Tracer:

![Packet Tracer topology](images/02-packet-tracer-topology.png)

### IP Addressing

| Device | IPv4 Address | Subnet Mask | Switch Port |
|---|---|---|---|
| PC0 / EMP-01 | 192.168.1.10 | 255.255.255.0 | Fa0/1 |
| PC1 / EMP-02 | 192.168.1.11 | 255.255.255.0 | Fa0/2 |
| PC2 / EMP-03 | 192.168.1.12 | 255.255.255.0 | Fa0/3 |
| PC3 / EMP-04 | 192.168.1.13 | 255.255.255.0 | Fa0/4 |

I assigned these addresses manually from each PC's Desktop > IP Configuration window. The default gateway was left empty.

## 2. Basic Switch Configuration

I started by opening the switch CLI and entering privileged mode. Then I changed the switch name and applied basic console and access settings.

```text
enable
configure terminal
hostname SW-ACCESS-01
no ip domain-lookup
enable secret <YOUR_LAB_ENABLE_PASSWORD>
service password-encryption
banner motd #Authorized access only. Unauthorized access is prohibited.#

line console 0
password <YOUR_LAB_CONSOLE_PASSWORD>
login
exec-timeout 5 0
logging synchronous
exit
```

A few notes about these commands:

- `hostname` gives the switch a clear name.
- `no ip domain-lookup` prevents delays when an incorrect command is entered.
- `enable secret` protects access to privileged EXEC mode.
- `line console 0`, `password`, and `login` set a password for local console access.
- `exec-timeout 5 0` ends an idle console session after five minutes.
- `logging synchronous` keeps system messages from interrupting commands while typing.
- The MOTD banner displays an access warning.

![Basic switch configuration](images/03-basic-configuration.png)

**Password note:** The screenshots show the original credentials used in this lab. They are lab-only values and must not be reused on real devices or accounts. Also, `service password-encryption` uses the weak, reversible Type 7 format for line passwords. It should not be treated as strong encryption. The `enable secret` format shown by this simulated IOS is also an older Type 5 format.

## 3. Port Descriptions and Unused Ports

I added descriptions to the four ports connected to the PCs. This makes it easier to identify which device is connected to each port when checking the switch later.

```text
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
```

Next, I labelled and shut down the ports that were not being used:

```text
interface range fastEthernet 0/5 - 24
description UNUSED-PORT
shutdown
exit

interface range gigabitEthernet 0/1 - 2
description UNUSED-UPLINK
shutdown
exit

end
```

This disabled 22 unused ports: Fa0/5-Fa0/24 and Gi0/1-Gi0/2. The four ports connected to PCs remained active.

![Unused ports being shut down](images/04-unused-ports.png)

## 4. Checking the Switch Configuration

After configuring the switch, I used these commands to check the port states and review the configuration:

```text
show interfaces status
show ip interface brief
show running-config
```

`show interfaces status` confirmed that Fa0/1-Fa0/4 were connected and that the unused ports were disabled.

![Interface status](images/05-interface-status.png)

`show ip interface brief` showed the four connected physical ports as `up/up`. Their IP addresses appeared as `unassigned`, which is normal for Layer 2 switch ports in this lab. The switch does not need an IP address on each access port to forward traffic.

![IP interface brief](images/06-ip-interface-brief.png)

I also reviewed the running configuration to make sure the hostname, port descriptions, shutdown settings, and console settings were present.

![Running configuration](images/07-running-config.png)

![Console and remaining interface configuration](images/08-console-config.png)

## 5. Testing Connectivity

From PC0, I opened Desktop > Command Prompt and pinged the other three PCs:

```text
ping 192.168.1.11
ping 192.168.1.12
ping 192.168.1.13
```

All three tests succeeded. Each test received 4 replies out of 4, with 0% packet loss.

![Ping results](images/09-ping-results.png)

## 6. Checking the MAC Address Table

I ran this command on the switch:

```text
show mac address-table
```

After generating traffic with the ping tests, the switch had learned four dynamic MAC addresses. Each address appeared on the port connected to its PC, under VLAN 1.

This is how a Layer 2 switch learns which devices are reachable through its ports.

![MAC address table](images/10-mac-address-table.png)

## 7. Saving the Configuration

Finally, I saved the running configuration so it would be available after a switch restart:

```text
copy running-config startup-config
show startup-config
```

The switch displayed `[OK]`, and I used `show startup-config` to review the saved configuration.

![Saving the configuration](images/11-save-configuration.png)

The Packet Tracer project itself should also be saved as `CCNA-LAB-01-Basic-LAN.pkt`.

## Results

- Built a star-topology LAN with four PCs and one Cisco 2960-24TT switch.
- Assigned all four PCs addresses in `192.168.1.0/24`.
- Configured the switch hostname, console access settings, idle timeout, and warning banner.
- Added descriptions to the four active ports.
- Shut down 22 unused switch ports.
- Confirmed that the four connected ports were up.
- Successfully pinged the other three PCs from PC0 with no packet loss.
- Confirmed that the switch learned four dynamic MAC addresses.
- Saved the switch configuration.

## Notes and Next Steps

This is a small beginner lab, not a complete production network or a full security assessment. All PCs are in the same VLAN and broadcast domain, and the switch is a single point of failure.

I used console access in this lab. SSH management, VLAN segmentation, Port Security, and additional protections such as PortFast and BPDU Guard were not configured or tested here. They can be added in later labs.

Before using similar settings on real equipment, replace the lab passwords with strong unique credentials. Do not publish or reuse passwords from a real network.

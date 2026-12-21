# CCNA Lab 02 - Switch Port Security

In this lab, I configured Port Security on a Cisco 2960 switch to restrict access to one MAC address on an access port. I then connected an unauthorized PC, checked the violation, and restored the original connection.

This lab builds on [Lab 01 – Building and securing a local network]([https://medium.com/@MohammedA17/ccna-lab-01-%D8%A8%D9%86%D8%A7%D8%A1-%D8%B4%D8%A8%D9%83%D8%A9-%D9%85%D8%AD%D9%84%D9%8A%D8%A9-%D9%88%D8%AA%D8%A3%D9%85%D9%8A%D9%86%D9%87%D8%A7-%D8%A8%D8%A7%D8%B3%D8%AA%D8%AE%D8%AF%D8%A7%D9%85-cisco-packet-tracer-46e931fb9ca2](https://github.com/mkma17/CCNA-Hands-On-Labs/tree/main/CCNA-LAB-01-Basic-LAN)).

## Lab setup

- Cisco Packet Tracer
- Cisco 2960 switch (`SW-ACCESS-01`)
- Four employee PCs and one unauthorized test PC
- VLAN 1, network `192.168.1.0/24`

| Device          | Port              | IP address   |
|-----------------|-------------------|--------------|
| PC0 (EMP-01)    | Fa0/1             | 192.168.1.10 |
| PC1 (EMP-02)    | Fa0/2             | 192.168.1.11 |
| PC2 (EMP-03)    | Fa0/3             | 192.168.1.12 |
| PC3 (EMP-04)    | Fa0/4             | 192.168.1.13 |
| UNAUTHORIZED-PC | Fa0/1 (test only) | 192.168.1.14 |

<figure>
<img src="screenshots/01-topology.webp" alt="Network topology" />
<figcaption aria-hidden="true">Network topology</figcaption>
</figure>

Lab-only credentials: console password `123MSA857`, enable password `123SDh402`. Do not reuse these credentials outside the lab.

## 1. Configure Port Security

I configured Fa0/1 as an access port, limited it to one MAC address, enabled sticky learning, and selected shutdown as the violation mode.

``` text
enable
configure terminal
interface fastEthernet 0/1
description EMP-01 - SECURED
switchport mode access
switchport port-security
switchport port-security maximum 1
switchport port-security mac-address sticky
switchport port-security violation shutdown
end
```

<figure>
<img src="screenshots/02-configuration.png" alt="Port Security configuration" />
<figcaption aria-hidden="true">Port Security configuration</figcaption>
</figure>

## 2. Verify the authorized MAC address

``` text
show port-security interface fastEthernet 0/1
show port-security address
```

The port was `Secure-up`, and the switch learned `0007.ECA5.6C7B` as a sticky MAC address.

<figure>
<img src="screenshots/03-secure-up.png" alt="Secure port" />
<figcaption aria-hidden="true">Secure port</figcaption>
</figure>

<figure>
<img src="screenshots/04-sticky-mac.png" alt="Sticky MAC table" />
<figcaption aria-hidden="true">Sticky MAC table</figcaption>
</figure>

## 3. Connect an unauthorized device

I disconnected PC0 and connected UNAUTHORIZED-PC to Fa0/1 instead.

<figure>
<img src="screenshots/05-unauthorized-device.webp" alt="Unauthorized device connected" />
<figcaption aria-hidden="true">Unauthorized device connected</figcaption>
</figure>

I ran `ping 192.168.1.11` from the unauthorized PC. All four packets were lost.

<figure>
<img src="screenshots/06-blocked-ping.webp" alt="Failed ping" />
<figcaption aria-hidden="true">Failed ping</figcaption>
</figure>

The switch detected MAC address `0060.2FC3.A3BB`, recorded one violation, and placed Fa0/1 in `Secure-shutdown` / `err-disabled`.

``` text
show port-security interface fastEthernet 0/1
show interfaces status
show interfaces fastEthernet 0/1
```

<figure>
<img src="screenshots/07-violation.png" alt="Security violation" />
<figcaption aria-hidden="true">Security violation</figcaption>
</figure>

<figure>
<img src="screenshots/08-interface-down.png" alt="Interface down" />
<figcaption aria-hidden="true">Interface down</figcaption>
</figure>

## 4. Recover the port

I removed the unauthorized PC, reconnected PC0, and manually recovered the port.

``` text
configure terminal
interface fastEthernet 0/1
shutdown
no shutdown
end
```

The CLI verification showed `Secure-up` and `connected`, with the original sticky MAC address still present.

I ran `ping 192.168.1.11` again from PC0. All four packets were received.

<figure>
<img src="screenshots/09-authorized-ping.png" alt="Successful ping" />
<figcaption aria-hidden="true">Successful ping</figcaption>
</figure>

## Results

| Test                                      | Result           |
|-------------------------------------------|------------------|
| Sticky MAC learning                       | Passed           |
| Unauthorized MAC detection                | Passed           |
| Port shutdown                             | Passed           |
| Unauthorized PC connectivity              | 100% packet loss |
| Port recovery                             | Passed           |
| Authorized PC connectivity after recovery | 0% packet loss   |

This lab helped me understand how Port Security works, how to identify an err-disabled port, and how to recover it without removing the security configuration. The test was limited to Fa0/1.

## Project file

Open [CCNA-LAB-02-Port-Security.pkt](CCNA-LAB-02-Port-Security.pkt) in Cisco Packet Tracer to explore the lab.

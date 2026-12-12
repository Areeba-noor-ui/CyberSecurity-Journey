# Kali Linux Network Troubleshooting Guide

> A practical, scenario-based reference for diagnosing and fixing network problems in Kali Linux, especially when running inside VMware Workstation.

---

## 📌 Table of Contents

1. [Understanding the Network Troubleshooting Process](#1-understanding-the-network-troubleshooting-process)
2. [My VMware Lab Network Setup](#2-my-vmware-lab-network-setup)
3. [First-Level Network Diagnosis](#3-first-level-network-diagnosis)
4. [Scenario-Based Troubleshooting](#4-scenario-based-troubleshooting)
   - [Scenario 1: Network Interface Is DOWN](#scenario-1-network-interface-is-down)
   - [Scenario 2: Interface Is UP but Has No IP Address](#scenario-2-interface-is-up-but-has-no-ip-address)
   - [Scenario 3: IP Address Exists but No Internet](#scenario-3-ip-address-exists-but-no-internet)
   - [Scenario 4: Multiple Default Gateways](#scenario-4-multiple-default-gateways)
   - [Scenario 5: Gateway Is Not Reachable](#scenario-5-gateway-is-not-reachable)
   - [Scenario 6: Internet by IP Works but DNS Does Not](#scenario-6-internet-by-ip-works-but-dns-does-not)
   - [Scenario 7: VMware NAT Is Not Working](#scenario-7-vmware-nat-is-not-working)
   - [Scenario 8: Custom Network Is Not Working](#scenario-8-custom-network-is-not-working)
   - [Scenario 9: NetworkManager Problems](#scenario-9-networkmanager-problems)
   - [Scenario 10: ARP and Neighbor Problems](#scenario-10-arp-and-neighbor-problems)
5. [Understanding Important Network Commands](#5-understanding-important-network-commands)
6. [Troubleshooting Decision Flowchart](#6-troubleshooting-decision-flowchart)
7. [Common Mistakes to Avoid](#7-common-mistakes-to-avoid)
8. [My Network Troubleshooting Checklist](#8-my-network-troubleshooting-checklist)

---

# 1. Understanding the Network Troubleshooting Process

When Kali Linux cannot connect to a network, do not immediately restart services or change configurations.

First, identify where the problem exists.

A network connection involves several stages:

```text
┌──────────────────────────────┐
│  1. Network Interface        │
│  Is eth0 / eth1 UP?           │
└──────────────┬───────────────┘
               ↓
┌──────────────────────────────┐
│  2. IP Configuration         │
│  Does the interface have IP? │
└──────────────┬───────────────┘
               ↓
┌──────────────────────────────┐
│  3. Gateway Connectivity     │
│  Can I reach my gateway?     │
└──────────────┬───────────────┘
               ↓
┌──────────────────────────────┐
│  4. Routing                  │
│  Is traffic using the right  │
│  network interface?          │
└──────────────┬───────────────┘
               ↓
┌──────────────────────────────┐
│  5. Internet Connectivity    │
│  Can I reach an external IP? │
└──────────────┬───────────────┘
               ↓
┌──────────────────────────────┐
│  6. DNS Resolution            │
│  Can domain names resolve?   │
└──────────────────────────────┘
```

**Important:** Diagnose in this order. If an interface has no IP address, testing DNS is premature.

## 2. My VMware Lab Network Setup

My Kali Linux VM uses two network adapters for different purposes.

| Adapter | VMware Network | Purpose | Example IP |
|---|---|---|---|
| eth0 | Custom VMnet2 | Internal cybersecurity lab | 192.168.10.40 |
| eth1 | NAT / VMnet8 | Internet connectivity | 192.168.108.147 |

### Network topology

```text
                 HOST MACHINE
                Windows 11
                     │
             VMware Workstation
                     │
           ┌─────────┴─────────┐
           │                   │
       Custom VMnet2         NAT VMnet8
       192.168.10.0/24      192.168.108.0/24
           │                   │
           │                   │
      ┌────┴─────┐         ┌───┴──────┐
      │          │         │          │
    Kali     Wazuh       Kali      Internet
    eth0     Server      eth1
             Windows
             pfSense
```

*The diagram represents the intended lab arrangement. Actual routing depends on the configured interfaces, gateways and firewall rules.*

### Important concepts

- **NAT:** Allows a virtual machine to access external networks through the host's network connection.
- **Custom VMnet:** Provides a separate virtual network for communication between lab machines.
- **IP address:** Identifies a device on a network.
- **Subnet mask:** Defines which IP addresses belong to the local network.
- **Default gateway:** The next-hop device used to reach destinations outside the local subnet.
- **Routing table:** Determines where network traffic should go.
- **DNS:** Translates domain names, such as google.com, into IP addresses.

### My intended routing arrangement

```text
Kali Linux
│
├── eth0 → Custom VMnet2
│          Internal lab communication
│          No default gateway required
│
└── eth1 → NAT VMnet8
           Internet access
           Default gateway: 192.168.108.2
```

**Key rule:** The NAT interface should normally provide the default route, while the custom interface should be used for internal lab communication.

---

# 3. First-Level Network Diagnosis

Whenever a network problem occurs, start with these commands.

### Step 1: Check available interfaces

```bash
ip link show
```

Shows the network interfaces available on the machine and their operational states.

### Step 2: Check interface status and IP addresses

```bash
ip -br addr
```

A short, readable overview of all interfaces and their IP addresses.

Example:

```text
lo       UNKNOWN   127.0.0.1/8
eth0     UP        192.168.10.40/24
eth1     UP        192.168.108.147/24
```

### Step 3: Check routing table

```bash
ip route
```

Shows where Kali sends network traffic.

### Step 4: Check NetworkManager

```bash
nmcli device status
```

Shows whether NetworkManager manages the interfaces and whether they are connected.

### Step 5: Test connectivity

```bash
ping -c 4 192.168.108.2
ping -c 4 1.1.1.1
ping -c 4 google.com
```

Replace the gateway IP with the actual gateway for your network.

| Test | What it checks |
|---|---|
| Gateway IP | Local connectivity to the gateway |
| 1.1.1.1 | External IP connectivity |
| google.com | DNS resolution and connectivity |

---

# 4. Scenario-Based Troubleshooting

## Scenario 1: Network Interface Is DOWN

### Problem

Kali Linux is not connecting to the network because the network interface is disabled or not operational.

### Step 1: Identify the interface

```bash
ip link show
```

### Step 2: Enable the interface

```bash
sudo ip link set eth0 up
```

Replace `eth0` with the interface you want to enable.

### Step 3: Verify

```bash
ip link show eth0
```

### Understanding the output

| State | Meaning |
|---|---|
| UP | Interface is administratively enabled |
| DOWN | Interface is administratively disabled |
| LOWER_UP | Physical or virtual link layer is available |
| NO-CARRIER | No usable link is detected |

**Important:** An interface showing UP does not automatically mean that it has an IP address or internet connectivity.

### If it remains disconnected

1. Open VMware Workstation.
2. Select the Kali VM.
3. Open VM Settings → Network Adapter.
4. Verify the correct network type.
5. Ensure Connected and Connect at power on are enabled.
6. Check the interface again.

---

## Scenario 2: Interface Is UP but Has No IP Address

### Problem

The interface is enabled, but it does not have an IPv4 address.

Example:

```text
eth1    UP    -
```

### Step 1: Check the interface

```bash
ip addr show eth1
```

### Step 2: Check NetworkManager

```bash
nmcli device status
```

### Step 3: Reconnect the interface

```bash
sudo nmcli device disconnect eth1
sudo nmcli device connect eth1
```

### Step 4: Request an IP address through DHCP

If the interface is configured for DHCP, you can try:

```bash
sudo dhclient -v eth1
```

`dhclient` requests an IP configuration from a DHCP server.

### Step 5: Verify the IP

```bash
ip addr show eth1
```

### If the problem continues

Check:

- Is the VMware adapter connected?
- Is the correct VMnet selected?
- Is VMware DHCP Service running?
- Is DHCP enabled for the selected virtual network?
- Is the interface configured for DHCP or static addressing?

**Remember:** DHCP assigns network configuration automatically, including an IP address, subnet mask and potentially a default gateway and DNS servers.

---

## Scenario 3: IP Address Exists but No Internet

### Problem

Kali has an IP address, but websites do not open.

An IP address alone does not guarantee internet connectivity.

### Step 1: Check the routing table

```bash
ip route
```

Look for a default route:

```text
default via 192.168.108.2 dev eth1
```

### Step 2: Check which interface will carry external traffic

```bash
ip route get 1.1.1.1
```

This is particularly useful when Kali has multiple network adapters.

### Step 3: Test the gateway

```bash
ping -c 4 192.168.108.2
```

### Step 4: Test an external IP

```bash
ping -c 4 1.1.1.1
```

### Step 5: Test DNS

```bash
ping -c 4 google.com
```

Compare the results to identify the failing stage.

---

## Scenario 4: Multiple Default Gateways

### Problem

Kali has two network adapters, and both are providing a default gateway.

Example:

```text
default via 192.168.10.1 dev eth0 metric 100
default via 192.168.108.2 dev eth1 metric 101
```

The system may select the wrong route.

### Understanding route metrics

A route metric is a preference value.

Generally:

- Lower metric = higher preference.
- Higher metric = lower preference.

In this example:

| Interface | Gateway | Metric | Preference |
|---|---|---:|---|
| eth0 | 192.168.10.1 | 100 | Higher |
| eth1 | 192.168.108.2 | 101 | Lower |

Kali may select the custom network gateway even though the custom network is not supposed to provide internet access.

### Step 1: Inspect routes

```bash
ip route
```

### Step 2: Check the selected route

```bash
ip route get 1.1.1.1
```

If the output shows:

```text
1.1.1.1 via 192.168.10.1 dev eth0
```

then external traffic is being sent through the custom interface.

### Step 3: Temporarily remove the incorrect default route

```bash
sudo ip route del default via 192.168.10.1 dev eth0
```

Use the exact gateway and interface shown in your own routing table.

### Step 4: Verify

```bash
ip route
ip route get 1.1.1.1
```

### Step 5: Test internet

```bash
ping -c 4 1.1.1.1
ping -c 4 google.com
```

### Permanent solution using NetworkManager

First, find the exact connection profile:

```bash
nmcli connection show
```

Then modify the custom network profile:

```bash
sudo nmcli connection modify "CUSTOM_PROFILE" ipv4.never-default yes
```

Replace `CUSTOM_PROFILE` with the actual connection name.

Reconnect the profile to apply the configuration:

```bash
sudo nmcli connection down "CUSTOM_PROFILE"
sudo nmcli connection up "CUSTOM_PROFILE"
```

Finally, verify:

```bash
ip route
```

**What does `ipv4.never-default yes` do?**

It tells NetworkManager not to use that connection as a source of the IPv4 default route.

This is useful when an interface is only intended for internal lab communication.

> Note: Removing a route with `ip route del` is temporary. A route may return after reconnecting or rebooting. The NetworkManager profile setting is the persistent configuration.

---

## Scenario 5: Gateway Is Not Reachable

### Problem

The interface has an IP address, but the gateway does not respond.

Example:

```bash
ping -c 4 192.168.108.2
```

Output:

```text
Destination Host Unreachable
```

or:

```text
Request timed out
```

### Step 1: Verify the IP and subnet

```bash
ip addr show eth1
```

Example:

```text
192.168.108.147/24
```

The gateway should be reachable through the same local subnet.

### Step 2: Check the routing table

```bash
ip route
```

### Step 3: Check the neighbor table

```bash
ip neigh
```

Look for the gateway entry.

Example:

```text
192.168.108.2 dev eth1 lladdr xx:xx:xx:xx:xx:xx REACHABLE
```

### Step 4: Check VMware configuration

- Verify the correct virtual network is selected.
- Check whether the virtual adapter is connected.
- Confirm the relevant VMware network services are running.
- Verify that the gateway belongs to the selected VMnet.

### Important distinction

A ping timeout does not always prove that the gateway is down. ICMP traffic may be filtered. Check the neighbor table and routing information as well.

---

## Scenario 6: Internet by IP Works but DNS Does Not

### Problem

This command works:

```bash
ping -c 4 1.1.1.1
```

But this does not:

```bash
ping -c 4 google.com
```

This suggests a DNS resolution problem.

### What is DNS?

DNS stands for Domain Name System.

It translates human-readable domain names into IP addresses.

```text
google.com
    │
    ↓
DNS Resolver
    │
    ↓
IP Address
```

### Step 1: Check DNS configuration

```bash
cat /etc/resolv.conf
```

### Step 2: Check DNS settings from NetworkManager

```bash
nmcli device show eth1
```

Look for DNS entries.

### Step 3: Test domain resolution

```bash
getent hosts google.com
```

If the command returns an IP address, name resolution is working.

### Step 4: Check DNS configuration

```bash
nmcli connection show
```

Find the active NAT profile, then inspect its DNS settings:

```bash
nmcli connection show "NAT_PROFILE" | grep -i dns
```

If you need to set DNS manually, you can configure a known resolver:

```bash
sudo nmcli connection modify "NAT_PROFILE" ipv4.dns "1.1.1.1 8.8.8.8"
```

Then reconnect the profile:

```bash
sudo nmcli connection down "NAT_PROFILE"
sudo nmcli connection up "NAT_PROFILE"
```

Verify again:

```bash
getent hosts google.com
```

Use this only when you have identified DNS as the problem. Do not change DNS settings unnecessarily.

---

## Scenario 7: VMware NAT Is Not Working

### Problem

Kali is configured to use NAT, but it cannot access the internet.

### Step 1: Verify the VMware adapter

Open:

```text
VMware Workstation
      ↓
Kali Linux
      ↓
VM Settings
      ↓
Network Adapter
      ↓
NAT
```

Ensure:

- NAT is selected.
- Connected is checked.
- Connect at power on is checked.

### Step 2: Check the Kali IP address

```bash
ip addr show eth1
```

### Step 3: Check the NAT gateway

```bash
ip route
```

### Step 4: Test the gateway

```bash
ping -c 4 192.168.108.2
```

Use the actual gateway shown in your routing table.

### Step 5: Check VMware services on Windows

Open:

```text
Win + R
services.msc
```

Look for:

| Service | Purpose |
|---|---|
| VMware NAT Service | Provides NAT functionality |
| VMware DHCP Service | Assigns IP addresses to virtual machines |

Check whether the services are running.

### Step 6: Check VMnet8 configuration

Open VMware Virtual Network Editor.

Verify:

- VMnet8 is configured as NAT.
- The subnet matches the Kali NAT IP address.
- DHCP is enabled if you are using DHCP.
- NAT settings show the expected gateway.

### Step 7: Test again

```bash
ping -c 4 192.168.108.2
ping -c 4 1.1.1.1
ping -c 4 google.com
```

**Important:** Restarting VMware services is not the first solution for every connectivity issue. First check the interface, IP, gateway and routing table.

---

## Scenario 8: Custom Network Is Not Working

### Problem

Kali cannot communicate with another VM on the internal lab network.

For example:

```text
Kali:       192.168.10.40
Wazuh:      192.168.10.10
Windows:    192.168.10.20
```

### Step 1: Verify the VMware adapter

Check that the relevant virtual machines use the same custom VMnet.

### Step 2: Check the IP addresses

On Kali:

```bash
ip addr show eth0
```

On the other virtual machine, check its IP configuration.

### Step 3: Check the subnet

For example:

```text
Kali:       192.168.10.40/24
Wazuh:      192.168.10.10/24
Windows:    192.168.10.20/24
```

All three addresses belong to the same `192.168.10.0/24` subnet.

### Step 4: Test communication

From Kali:

```bash
ping -c 4 192.168.10.10
```

Or:

```bash
ping -c 4 192.168.10.20
```

### Step 5: Check the neighbor table

```bash
ip neigh
```

### Step 6: Check firewall settings

The destination VM may block ICMP requests.

For Windows, check the applicable inbound firewall rules. For Linux, inspect the firewall configuration.

**Important:** A failed ping does not necessarily mean that two machines cannot communicate. ICMP may be blocked even when another service is reachable.

---

## Scenario 9: NetworkManager Problems

### What is NetworkManager?

NetworkManager is a Linux service that manages network connections, including wired and wireless interfaces, DHCP and connection profiles.

### Check its status

```bash
systemctl status NetworkManager
```

### Restart it if necessary

```bash
sudo systemctl restart NetworkManager
```

### Check connected devices

```bash
nmcli device status
```

### List saved connection profiles

```bash
nmcli connection show
```

### Activate a connection

```bash
sudo nmcli connection up "PROFILE_NAME"
```

### Deactivate a connection

```bash
sudo nmcli connection down "PROFILE_NAME"
```

### Inspect a connection

```bash
nmcli connection show "PROFILE_NAME"
```

**Caution:** Restarting NetworkManager can temporarily disconnect all managed interfaces. Avoid doing it during an active remote session.

---

## Scenario 10: ARP and Neighbor Problems

### What is ARP?

ARP stands for Address Resolution Protocol.

It helps a device discover the MAC address associated with an IPv4 address on the local network.

For example:

```text
Kali wants to contact 192.168.108.2
             │
             ↓
       ARP Request
             │
             ↓
       ARP Reply
             │
             ↓
      MAC Address Found
             │
             ↓
       Communication
```

### Check the neighbor table

```bash
ip neigh
```

Example:

```text
192.168.108.2 dev eth1 lladdr aa:bb:cc:dd:ee:ff REACHABLE
192.168.10.1 dev eth0 FAILED
```

### Understanding neighbor states

| State | Meaning |
|---|---|
| REACHABLE | Neighbor is confirmed reachable |
| STALE | Entry exists but has not recently been confirmed |
| DELAY | Waiting before probing the neighbor |
| PROBE | Actively checking neighbor reachability |
| FAILED | Neighbor resolution failed |
| INCOMPLETE | Address resolution is still in progress |

### If the gateway shows FAILED

1. Verify the gateway IP.
2. Verify the interface and subnet.
3. Check whether both VMs are on the same VMware network.
4. Check whether the relevant VMnet is connected.
5. Check firewall or virtual network configuration.

Do not assume that every FAILED entry requires deleting the neighbor table.

---

# 5. Understanding Important Network Commands

Keep this table as a quick reference.

| Command | Purpose |
|---|---|
| `ip link show` | Display network interfaces and their states |
| `ip addr` | Display IP addresses |
| `ip -br addr` | Display a short IP configuration overview |
| `ip link set eth0 up` | Enable an interface |
| `ip link set eth0 down` | Disable an interface |
| `ip route` | Display routing table |
| `ip route get 1.1.1.1` | Show the route selected for a destination |
| `ip route del ...` | Remove a specified route |
| `ip neigh` | Display ARP/neighbor entries |
| `ping` | Test network reachability using ICMP |
| `nmcli device status` | Check device status |
| `nmcli connection show` | List saved connections |
| `systemctl status NetworkManager` | Check NetworkManager service |
| `systemctl restart NetworkManager` | Restart NetworkManager |
| `cat /etc/resolv.conf` | Inspect resolver configuration |
| `getent hosts google.com` | Test hostname resolution |
| `dhclient -v eth1` | Request DHCP configuration |

### Useful diagnostic combination

When you are unsure what is wrong, run:

```bash
ip -br addr
ip route
ip route get 1.1.1.1
nmcli device status
ip neigh
```

These commands provide a useful overview before you start modifying configurations.

---

# 6. Troubleshooting Decision Flowchart

Use this flow whenever a network connection fails.

```text
             NETWORK NOT WORKING
                      │
                      ↓
             Is interface UP?
                 /       \
               NO         YES
               │           │
       Enable interface    ↓
                    Does it have an IP?
                       /       \
                     NO         YES
                     │           │
              Check DHCP         ↓
                         Can gateway be reached?
                            /         \
                          NO           YES
                          │             │
                  Check VMnet,          ↓
                  adapter, subnet   Can external IP work?
                                     /       \
                                   NO         YES
                                   │           │
                              Check routes    ↓
                                        Does DNS work?
                                           /    \
                                         NO      YES
                                         │        │
                                    Check DNS   Network
                                                working
```

### Quick interpretation

| Result | Likely area to investigate |
|---|---|
| Interface DOWN | Interface or VMware adapter |
| No IP address | DHCP or static configuration |
| No gateway connectivity | Subnet, VMnet, ARP or gateway |
| Gateway works, external IP fails | Routing, NAT or upstream connectivity |
| External IP works, domain fails | DNS |
| Wrong interface selected | Routing table and route metrics |

---

# 7. Common Mistakes to Avoid

1. **Changing network settings without checking the current configuration.** Always inspect `ip addr` and `ip route` first.

2. **Assuming UP means connected to the internet.** An interface can be UP without an IP address or a working route.

3. **Confusing NAT and Custom networks.** NAT is intended for external connectivity; Custom VMnet is intended for the internal lab in this setup.

4. **Configuring two default gateways unnecessarily.** Multiple default routes can cause unexpected traffic selection.

5. **Deleting routes without understanding them.** First identify which interface should handle the traffic.

6. **Changing DNS when there is no internet connectivity at the IP level.** DNS cannot repair a broken gateway or route.

7. **Restarting all services repeatedly.** Diagnose the failing layer before making changes.

8. **Assuming ping failure proves the whole network is down.** Firewalls can block ICMP.

9. **Ignoring VMware's virtual network configuration.** A correct Kali configuration cannot fix a disconnected or incorrectly configured VMnet.

10. **Forgetting to make temporary changes persistent.** Commands such as `ip route del` may not survive reconnection or reboot.

---

# 8. My Network Troubleshooting Checklist

Use this checklist whenever Kali Linux loses network connectivity.

- [ ] Check whether the correct VMware adapter is selected.
- [ ] Check whether the virtual adapter is connected.
- [ ] Run `ip link show`.
- [ ] Run `ip -br addr`.
- [ ] Confirm the expected IP address and subnet.
- [ ] Run `nmcli device status`.
- [ ] Run `ip route`.
- [ ] Check the selected route with `ip route get 1.1.1.1`.
- [ ] Ping the correct gateway.
- [ ] Ping an external IP address.
- [ ] Test DNS with `getent hosts google.com`.
- [ ] Inspect neighbor entries with `ip neigh`.
- [ ] Check VMware NAT and DHCP services if relevant.
- [ ] Apply the smallest appropriate fix.
- [ ] Verify the connection again.
- [ ] Make persistent changes where necessary.
- [ ] Document the root cause and solution.




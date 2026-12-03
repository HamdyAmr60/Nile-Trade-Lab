# NILE Trade - Enterprise Network & Security Lab (GNS3)

A multi-site enterprise network lab built in GNS3 for a fictional company, **NILE Trade**. It covers the full path from end-user access ports to internet edge: VLANs and trunking, gateway redundancy with HSRP, OSPF routing, centralized Windows Server DHCP with relays, guest-network isolation, and a FortiGate firewall doing policy and NAT at the edge.

Built and verified on real device CLI output (`show running-config`) and live DHCP/DORA tests.

![Topology](screenshots/1-01-topology-gns3.jpg)

## Topology

| Device | Role | Platform |
| --- | --- | --- |
| fgate-1 (NILE-TRADE) | Edge firewall: NAT, security policy, internet access | FortiGate-VM v7.0.5 |
| HQ-R1 | HQ gateway router 1 (HSRP active), router-on-a-stick, OSPF | Cisco IOSv 15.2 |
| HQ-R2 | HQ gateway router 2 (HSRP standby), router-on-a-stick, OSPF | Cisco IOSv 15.2 |
| HQ-SW1 | HQ access/distribution switch, trunks + access ports, rapid-PVST | Cisco IOSvL2 |
| BR-R | Branch router, branch LAN + DHCP relay, OSPF | Cisco IOSv 15.2 |
| DC1 | Domain controller + DHCP server (dc1.nile.local) | Windows Server 2019 VM |
| BR-PC1, GUEST-PC, HQ-CLIENT | End hosts | VPCS / VMs |
| NAT1 | Simulated internet (GNS3 NAT node) | GNS3 built-in |

HQ runs redundant gateways: HQ-R1 and HQ-R2 share one L2 switch (HQ-SW1) and serve all HQ VLANs. The branch connects to **both** HQ routers over point-to-point links, so it keeps working if either HQ router fails.

## Addressing and VLANs

All internal networks come from 10.10.0.0/16.

| VLAN / Segment | Network | Gateway (HSRP VIP) | HQ-R1 | HQ-R2 | Notes |
| --- | --- | --- | --- | --- | --- |
| VLAN 10 - HQ users | 10.10.10.0/24 | 10.10.10.1 | .2 | .3 | DHCP relay to DC1 |
| VLAN 20 - Servers | 10.10.20.0/24 | 10.10.20.1 | .2 | .3 | DC1 at 10.10.20.10 |
| VLAN 30 - Guests | 10.10.30.0/24 | 10.10.30.1 | .2 | .3 | GUEST-IN ACL applied inbound |
| VLAN 100 - Firewall inside | 10.10.100.0/24 | 10.10.100.254 | .2 | .3 | FortiGate port2 at 10.10.100.1 |
| Branch LAN | 10.10.50.0/24 | 10.10.50.1 (BR-R f1/1) | - | - | DHCP relay to DC1 |
| WAN link BR-R <> HQ-R1 | 10.10.200.0/30 | - | .1 | - | BR-R f1/0 = .2 |
| WAN link BR-R <> HQ-R2 | 10.10.200.4/30 | - | - | .5 | BR-R f0/0 = .6 |
| Internet edge | 192.168.14.0/24 | GNS3 NAT | - | - | FortiGate port1 = 192.168.14.133 |

## What is implemented

- **HSRP v2 on every HQ VLAN.** HQ-R1 is active (priority 110 + preempt), HQ-R2 is standby (default 100). End hosts point at the virtual IP, so gateway failover needs no client changes.
- **Router-on-a-stick.** Each HQ router terminates all four VLANs as dot1Q subinterfaces on f0/0; HQ-SW1 carries them over 802.1Q trunks (e0/0 to HQ-R1, e0/1 to HQ-R2), with access ports for DC1 (VLAN 20), HQ-CLIENT (VLAN 10), GUEST-PC (VLAN 30) and the firewall (VLAN 100). Spanning-tree mode is rapid-PVST.
- **OSPF area 0 across all three routers.** `passive-interface default` with only the transit links and VLAN 100 enabled. Both HQ routers run `default-information originate` to advertise their static default route (0.0.0.0/0 -> 10.10.100.1, the FortiGate), so the branch learns the way out via OSPF and survives losing either HQ router.
- **Centralized DHCP on Windows Server (DC1, nile.local).** Three scopes: HQ-USERS (10.10.10.0), GUESTS (10.10.30.0), BRANCH (10.10.50.0). Remote segments reach it with `ip helper-address 10.10.20.10` on the gateway interfaces (including BR-R's branch LAN).
- **Guest isolation.** The `GUEST-IN` ACL on the guest subinterfaces permits DHCP, denies guest traffic to all RFC 1918 space (10/8, 172.16/12, 192.168/16), and permits everything else - guests get internet only, never the internal network.
- **FortiGate edge policy + NAT.** Two policies, both port2 -> port1 with NAT and logging:
  - `NILETRADETOINTERNET`: internal users (address object NILETrade) -> DNS, HTTP, HTTPS, PING
  - `GUESTTOINTERNET`: guests (address object GUEST) -> DNS, HTTP, HTTPS only (no PING)
- **Symmetric routing at the edge.** The FortiGate holds one static route for the whole company: 10.10.0.0/16 via 10.10.100.254 - the **HSRP virtual IP**, not a physical router. Return traffic follows whichever HQ router is currently active, so the firewall never needs to change when HSRP fails over.

## Verification

DHCP relay and the Windows Server scopes were tested end to end:

- **BR-PC1** received 10.10.50.50 from the BRANCH scope on DC1 (across the WAN links, via `ip helper-address` on BR-R): [DHCP lease on DC1](screenshots/2-02-dhcp-branch-lease-br-pc1.jpg)
- **GUEST-PC** completed a full DORA and received 10.10.30.50/24, gateway 10.10.30.1 (the HSRP VIP), from the GUESTS scope: [VPCS DORA output](screenshots/4-04-guest-pc-dhcp-dora.jpg) - [DHCP lease on DC1](screenshots/5-05-dhcp-guests-lease-guest-pc.jpg)

Firewall configuration evidence:

- [Firewall policies (NILETRADETOINTERNET / GUESTTOINTERNET)](screenshots/6-06-fortigate-firewall-policy.jpg)
- [Static route 10.10.0.0/16 via the HSRP VIP](screenshots/7-07-fortigate-static-routes.jpg)
- [Interfaces: port1 WAN / port2 inside](screenshots/8-08-fortigate-interfaces.jpg)

## Active Directory

DC1 runs Active Directory Domain Services for the **nile.local** domain on Windows Server 2019, alongside the DHCP role.

### Domain structure

The directory is organized into organizational units per site and department. The **HQ** OU contains the **Sales** and **IT** OUs, and a **Branch** OU covers the branch office. The **IT-Admins** security group and its members (Ali Admin and Mona Admin) live in **HQ/IT**, separating administrative accounts from regular user accounts.

[Active Directory Users and Computers: OU structure for nile.local](screenshots/13-11-ad-aduc-ou-structure.jpg)

### Password and lockout hardening

The Default Domain Policy enforces a hardened password baseline for every domain account:

- Enforce password history: 24 passwords remembered
- Maximum password age: 42 days
- Minimum password age: 1 day
- Minimum password length: 10 characters
- Password must meet complexity requirements: Enabled
- Store passwords using reversible encryption: Disabled

[Group Policy: default domain password policy](screenshots/11-09-ad-gpo-password-policy.jpg)

Account lockout policy protects against password guessing:

- Account lockout duration: 30 minutes
- Account lockout threshold: 5 invalid logon attempts
- Reset account lockout counter after: 30 minutes

[Group Policy: account lockout policy](screenshots/12-10-ad-gpo-account-lockout.jpg)

## Configs

Full sanitized `show running-config` output, no credentials in any file:

- [configs/HQ-R1.cfg](configs/HQ-R1.cfg) - HSRP active, subinterfaces, DHCP relay, GUEST-IN ACL, OSPF, default route
- [configs/HQ-R2.cfg](configs/HQ-R2.cfg) - HSRP standby, same design
- [configs/BR-R.cfg](configs/BR-R.cfg) - branch router: two /30 uplinks, branch LAN with DHCP relay, OSPF
- [configs/HQ-SW1.cfg](configs/HQ-SW1.cfg) - trunks, access ports, rapid-PVST (device-generated self-signed certificate block removed for publication)

## Known limitations and notes

- **HQ-CLIENT is powered off** in the current run (lab host resource limits); user-side testing was done from GUEST-PC and BR-PC1 instead.
- **Duplex mismatch warning** between HQ-R1 f0/0 (`duplex half` in config) and HQ-SW1 e0/0. Cosmetic/performance issue in the lab; fix is `duplex auto` on the router interface.
- **FortiGate shows "time is out of sync"** - NTP was not configured on the firewall VM in this run.
- **HTTP administrative access is enabled** on the FortiGate interfaces (visible in the interfaces screenshot). Acceptable for an isolated lab; on anything real, admin access should be HTTPS/SSH only.
- FortiGate-VM trial license limits the number of interfaces and policies, which is why the design terminates everything on two ports.
- Further AD hardening, computers and the remaining lab stages are **in progress** and will be added to this repo.

## Environment

GNS3 2.2.61 on Windows with a GNS3 VM, Cisco IOSv 15.2 routers, an IOSvL2 switch, FortiGate-VM 7.0.5, a Windows Server VM (DC1), and VPCS end hosts.

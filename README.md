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

Internet access from a lab user, tested end to end:

- **HQ-CLIENT, logged on as NILE\ssales, pinged 8.8.8.8**: 4 replies, 0% loss, 101-130 ms, TTL 126. The traffic left VLAN 10, hit the HSRP virtual gateway, was routed to the FortiGate inside interface, matched the NILETRADETOINTERNET policy and was NATed out port1. TTL 126 instead of the Windows default 128 is consistent with the packet crossing two routed hops (HQ gateway + firewall): [ping 8.8.8.8 from the client](screenshots/20-18-client-ping-internet.jpg)

## Active Directory

DC1 runs Active Directory Domain Services for the **nile.local** domain on Windows Server 2019, alongside the DHCP role. This section covers the directory structure, the password and lockout baseline, fine-grained password settings for IT admins, a group policy restriction for Sales, and the client-side evidence that the policy actually lands on HQ-CLIENT.

### Domain structure

The directory is organized into organizational units per site and department. The **HQ** OU contains the **Sales** and **IT** OUs, and a **Branch** OU covers the branch office. The **IT-Admins** security group and its members (Ali Admin and Mona Admin) live in **HQ/IT**, separating administrative accounts from regular user accounts.

[Active Directory Users and Computers: OU structure for nile.local](screenshots/13-11-ad-aduc-ou-structure.jpg)

### Password and lockout hardening

#### Default domain password policy

**What it shows:** the password settings every account in nile.local inherits unless a fine-grained policy overrides them - password history 24, maximum age 42 days, minimum age 1 day, minimum length 10 characters, complexity enabled, reversible encryption disabled.

**Where it is:** Group Policy Management > Forest: nile.local > Domains > nile.local > Default Domain Policy > Edit > Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Password Policy

**Why it matters:** this is the baseline the whole domain shares. History plus minimum age stops a user cycling back to the same password, maximum age forces periodic change, and complexity plus a 10-character minimum raises the cost of guessing.

[Group Policy: default domain password policy](screenshots/11-09-ad-gpo-password-policy.jpg)

#### Account lockout policy

**What it shows:** account lockout duration 30 minutes, lockout threshold 5 invalid logon attempts, reset lockout counter after 30 minutes.

**Where it is:** same Default Domain Policy > Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Account Lockout Policy

**Why it matters:** five wrong attempts lock the account for half an hour, so online password guessing against a single account stalls quickly, while a legitimate user recovers on their own after 30 minutes.

[Group Policy: account lockout policy](screenshots/12-10-ad-gpo-account-lockout.jpg)

### Fine-grained password policy for IT admins

#### Password Settings Container

**What it shows:** one Password Settings Object, **IT-Admin-PSO** (precedence 10), inside the domain's Password Settings Container.

**Where it is:** Active Directory Administrative Center > nile (local) > System > Password Settings Container

**Why it matters:** PSOs let different password rules apply to different groups without extra domains. The privileged IT-Admins group gets its own object, so admin rules can be tightened independently of the domain baseline.

[AD Administrative Center: Password Settings Container](screenshots/14-12-ad-pso-list.jpg)

#### IT-Admin-PSO properties

**What it shows:** minimum length 10, history 24, maximum age 42 days, minimum age 1 day, complexity enabled, lockout threshold 5, lockout duration 30 minutes, applied directly to the **IT-Admins** group.

**Where it is:** same container > IT-Admin-PSO > Properties

**Why it matters:** the plumbing is in place per group. The values currently mirror the domain baseline, which is the deliberate lab tradeoff recorded under Design decisions; in production this is exactly the object that would move admin accounts to roughly 14 characters and 3 attempts / 60 minutes without touching regular users.

[PSO properties: IT-Admin-PSO](screenshots/15-13-ad-pso-properties.jpg)

### Restricting Control Panel for Sales

#### Sales-NoControlPanel GPO

**What it shows:** a GPO named **Sales-NoControlPanel** with "Prohibit access to Control Panel and PC settings" set to Enabled.

**Where it is:** Group Policy Management Editor for the Sales-NoControlPanel GPO > User Configuration > Policies > Administrative Templates > Control Panel > Prohibit access to Control Panel and PC settings

**Why it matters:** the restriction is delivered by group policy and linked to the Sales OU, so it follows every Sales user on any domain machine, with nothing to configure per PC.

[GPO setting: prohibit Control Panel](screenshots/16-14-ad-gpo-no-control-panel.jpg)

### Client-side verification (HQ-CLIENT)

#### IP configuration from the lab DHCP

**What it shows:** HQ-CLIENT received 10.10.10.50/24 with gateway 10.10.10.1 (the HSRP VIP), DHCP server and DNS both 10.10.20.10 (DC1), connection-specific DNS suffix nile.local, on an 8-day lease.

**Where it is:** `ipconfig /all` on HQ-CLIENT

**Why it matters:** one screenshot proves the whole chain - the DHCP relay on the gateway, the HQ-USERS scope on DC1, and the scope options (gateway, DNS, suffix) - all work end to end.

[ipconfig /all on HQ-CLIENT](screenshots/19-17-ad-client-ipconfig.jpg)

#### gpresult for NILE\ssales

**What it shows:** `gpresult /r` run as NILE\ssales on HQ-CLIENT (DESKTOP-QCF1N3T): the user's DN is CN=Sara Sales,OU=Sales,OU=HQ,DC=nile,DC=local, policy was applied from DC1.nile.local, and **Sales-NoControlPanel** appears under Applied Group Policy Objects with nothing filtered out.

**Where it is:** Command Prompt as NILE\ssales on HQ-CLIENT, `gpresult /r`

**Why it matters:** this is the proof the GPO is linked to the Sales OU and actually reaching the user - no WMI filter or security-group filtering is silently dropping it.

[gpresult /r for NILE\ssales](screenshots/17-15-ad-gpresult-sales-user.jpg)

#### The restriction in effect

**What it shows:** the same user tries to open Control Panel and gets the Restrictions dialog: "This operation has been cancelled due to restrictions in effect on this computer."

**Where it is:** HQ-CLIENT desktop, logged on as NILE\ssales

**Why it matters:** end-to-end proof, from the GPO setting to a blocked Control Panel on the client.

[Control Panel blocked on the client](screenshots/18-16-ad-client-control-panel-blocked.jpg)

## High availability: HSRP failover test

Failover was tested with the link to HQ-R1 disconnected during a continuous ping from HQ-CLIENT:

- **`ping 8.8.8.8 -t` from HQ-CLIENT (as NILE\ssales):** two requests timed out when the link dropped, then replies resumed on their own with TTL 126. No client action, no reconfiguration - the default gateway 10.10.10.1 never changed. [Continuous ping during failover](screenshots/21-19-hsrp-failover-ping-client.jpg)
- **HQ-R2 console at the same moment:** the `%HSRP-5-STATECHANGE` log shows groups 10, 20, 30 and 100 moving to Active, the OSPF adjacency to HQ-R1 (1.1.1.1) dropping when its dead timer expired, and `show standby brief` listing all four groups Active on the local router with the standby router unknown and virtual IPs 10.10.10.1, 10.10.20.1, 10.10.30.1 and 10.10.100.254. [HQ-R2: HSRP state changes and show standby brief](screenshots/22-20-hsrp-failover-hq-r2-console.jpg)

Two honest notes on this test:

- The takeover was immediate because the interface itself went down, which HSRP detects at once. A device failure where the link stays up would wait for the HSRP hold timer (10 seconds by default) before the standby takes over.
- The router clocks are not synchronized with NTP, so the timestamps in the console log are not reliable (see Design decisions and known limitations).

## Configs

Full sanitized `show running-config` output, no credentials in any file:

- [configs/HQ-R1.cfg](configs/HQ-R1.cfg) - HSRP active, subinterfaces, DHCP relay, GUEST-IN ACL, OSPF, default route
- [configs/HQ-R2.cfg](configs/HQ-R2.cfg) - HSRP standby, same design
- [configs/BR-R.cfg](configs/BR-R.cfg) - branch router: two /30 uplinks, branch LAN with DHCP relay, OSPF
- [configs/HQ-SW1.cfg](configs/HQ-SW1.cfg) - trunks, access ports, rapid-PVST (device-generated self-signed certificate block removed for publication)

## Design decisions and known limitations

- **The password and lockout baseline is deliberately left at the Default Domain Policy values** (minimum length 10, history 24, maximum age 42 days, lockout threshold 5 for 30 minutes). Accounts in this lab are created and removed constantly, so a strict policy would mean constant lockouts and password resets while testing. This is a conscious tradeoff for the lab, not an oversight: in production, admin accounts should be stricter, roughly 14 characters with a lockout threshold of 3 for 60 minutes, and the IT-Admin-PSO is the object that would carry that.
- **HQ-CLIENT must be started from GNS3, not powered on directly in VMware.** Powered on directly, GNS3 cannot attach the VM's adapter to the lab vmnet, so the link stays down and the VM picks up an address from the VMware NAT network instead of the lab DHCP scope.
- **Duplex mismatch between HQ-SW1 e0/0 and HQ-R1 f0/0.** HQ-R1 f0/0 runs `duplex half` in the saved config while the switch side negotiates automatically; the link still passes traffic, but it logs a warning and costs performance. The fix is `duplex auto` on the router interface.
- **HTTP administrative access is enabled on the FortiGate.** Acceptable for an isolated lab; on anything real, admin access should be HTTPS and SSH only.
- **No NTP anywhere.** The FortiGate shows "time is out of sync", and the router clocks are not synchronized either, so the timestamps in the HSRP failover console log are not reliable.
- FortiGate-VM trial license limits the number of interfaces and policies, which is why the design terminates everything on two ports.
- The remaining lab stages are **in progress** and will be added to this repo.

## Environment

GNS3 2.2.61 on Windows with a GNS3 VM, Cisco IOSv 15.2 routers, an IOSvL2 switch, FortiGate-VM 7.0.5, a Windows Server VM (DC1), and VPCS end hosts.

# Jobsite Trailer Network Lab

A small construction-trailer network built in Cisco Packet Tracer. Staff, guests and shared devices sit on separate VLANs. Guests can get online, but they can't reach anything internal.

**What it covers:** VLANs, 802.1Q trunking, inter-VLAN routing (router-on-a-stick), DHCP, DNS, extended ACLs, and troubleshooting.

> This is a simulated lab, not a production network. The "internet" is a loopback address (8.8.8.8) on the router.

## Network design

```mermaid
graph TD
    NET["Simulated internet<br/>Loopback0: 8.8.8.8"] --- R["TRAILER-RTR<br/>Cisco 2911"]
    R ---|"802.1Q trunk<br/>VLANs 10, 20, 30"| S["TRAILER-SW1<br/>Cisco 2960"]
    S ---|VLAN 10| PC["PC0 (staff)<br/>192.168.10.21"]
    S ---|VLAN 20| L["Laptop0 (guest)<br/>DHCP"]
    S ---|VLAN 30| SV["Server0 (DNS)<br/>192.168.30.10"]
    S ---|VLAN 30| P["Printer0<br/>192.168.30.11"]
```

| VLAN | Name | Subnet | Gateway | Addressing |
|---|---|---|---|---|
| 10 | STAFF | 192.168.10.0/24 | 192.168.10.1 | DHCP, starting at .21 |
| 20 | GUEST | 192.168.20.0/24 | 192.168.20.1 | DHCP, starting at .21 |
| 30 | DEVICES | 192.168.30.0/24 | 192.168.30.1 | Static |

| Switch port | Use |
|---|---|
| Fa0/1-10 | Staff |
| Fa0/11-20 | Guest |
| Fa0/21-24 | Server and printer |
| Gig0/1 | Trunk to router |
| Gig0/2 | Staff (PC0) |

Full configs: [switch](configs/switch-TRAILER-SW1.txt) | [router](configs/router-TRAILER-RTR.txt)

## Build

### 1. Cable the devices

The router link is red here because router interfaces are shut down by default.

![Topology before the router is configured](screenshots/01-topology-before-router-config.png)

### 2. Configure the switch

I created the three VLANs, assigned the access ports, and set Gig0/1 as a trunk that carries only VLANs 10, 20 and 30.

```
interface g0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
```

![Switch configuration saved](screenshots/02-switch-config-saved.png)

### 3. Configure the router

One physical link carries all three VLANs. Each subinterface is the default gateway for one VLAN.

```
interface g0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
```

![Router interfaces up](screenshots/06-router-interfaces-up.png)

### 4. Add DHCP and DNS

The router hands out addresses for staff and guests. The first 20 addresses in each subnet are reserved. Server0 runs DNS with an A record for `jobsite.local`.

PC0 received 192.168.10.21 with the correct gateway and DNS server:

![PC0 DHCP lease](screenshots/07-pc0-dhcp-lease.png)

### 5. Test from the staff PC

PC0 reached its gateway, the simulated internet, and the printer on another VLAN. It also resolved `jobsite.local`. The first ping to the printer and the first DNS query timed out, then succeeded.

![Staff connectivity tests](screenshots/08-staff-tests.png)

## Securing the guest network

**Before:** the guest laptop could reach the printer.

![Guest reaches the printer before the ACL](screenshots/09-guest-before-acl.png)

**Change:** I applied an ACL inbound on the guest subinterface. Rules are read top to bottom and the first match wins, so DNS has to be allowed before the server's subnet is denied.

```
ip access-list extended GUEST-IN
 permit udp any host 192.168.30.10 eq domain
 deny ip any 192.168.10.0 0.0.0.255
 deny ip any 192.168.30.0 0.0.0.255
 permit ip any any
interface g0/0.20
 ip access-group GUEST-IN in
```

![ACL applied on the router](screenshots/10-acl-applied.png)

**After:** guests are blocked from internal devices but keep internet and DNS.

![Guest tests after the ACL](screenshots/11-guest-after-acl.png)

| Test | Before ACL | After ACL |
|---|---|---|
| Guest to printer (192.168.30.11) | Allowed | **Blocked** |
| Guest to staff PC (192.168.10.21) | Not tested | **Blocked** |
| Guest to 8.8.8.8 | Not tested | Allowed |
| Guest DNS lookup | Not tested | Allowed |
| Staff to printer | Allowed | Allowed |

Staff access to the printer still worked after the change:

![Staff still reaches the printer](screenshots/13-staff-still-works.png)

## Troubleshooting

### A green link on the wrong VLAN

PC0 had a green link light, but `show ip interface brief` showed that Fa0/1, its planned port, was down. Gig0/2 was up instead.

![Port check shows Gig0/2 up and Fa0/1 down](screenshots/03-port-check-finds-wrong-port.png)

PC0 was plugged into Gig0/2, which was still in the default VLAN 1:

![Gig0/2 in VLAN 1](screenshots/04-gig0-2-in-vlan-1.png)

I moved the port to VLAN 10 and confirmed it with `show vlan brief`:

![Gig0/2 now in STAFF](screenshots/05-vlans-after-fix.png)

**Takeaway:** a link light only proves there is a connection. It doesn't prove the port is on the right VLAN.

### An ACL rule with no matches

After my first round of tests, the hit counts showed that line 20, the rule protecting the staff VLAN, had no matches. I had pinged the wrong address, so that rule hadn't been tested.

![ACL hit counts](screenshots/14-acl-hit-counts.png)

I ran the test again against the staff PC and confirmed it was blocked:

![Guest blocked from staff PC](screenshots/12-guest-blocked-from-staff.png)

**Takeaway:** check hit counts to confirm that each rule was actually tested.

## Rebuild it yourself

1. Place a 2911, a 2960, a PC, a laptop, a server and a printer in Packet Tracer.
2. Cable them using the port table above.
3. Paste in the [switch](configs/switch-TRAILER-SW1.txt) and [router](configs/router-TRAILER-RTR.txt) configs.
4. Set the server to 192.168.30.10 and the printer to 192.168.30.11, both with a /24 mask and gateway 192.168.30.1.
5. On the server, turn on DNS and add an A record: `jobsite.local` to `192.168.30.10`.
6. Set the PC and laptop to DHCP, then run the tests.

## Next steps

- Match each part of this design to the Cisco Meraki dashboard.
- Add staff and guest Wi-Fi.
- Practice more break/fix scenarios, such as a VLAN missing from the trunk.

---

Built by Jermell Riddick

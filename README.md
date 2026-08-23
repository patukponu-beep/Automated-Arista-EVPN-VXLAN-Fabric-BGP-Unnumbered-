# Arista EVPN-VXLAN with BGP Unnumbered — Ansible Automation

This repo automates a leaf-spine EVPN-VXLAN fabric (3 leaves, 2 spines, 1 NetScaler load balancer, 1 edge router) end-to-end with Ansible — no manual CLI configuration.

## Topology

![Topology diagram](Topology.png)

It's the automated evolution of an earlier, manually-configured version of this same topology:
👉 **[arista-evpn-vxlan-netscaler](https://github.com/patukponu-beep/arista-evpn-vxlan-netscaler)** — the original manual build, using traditional numbered IPv4 underlay links.

If you want to see every individual command and design decision explained, read that repo's README first. This one focuses on what changed and why.

---

## What's the same

The overall fabric design, VLAN/VNI mapping, VRF structure, EVPN route-target scheme, and NetScaler load-balancing setup are unchanged from the manual project. If you understand that topology, you already understand this one.

## What's different

| | Manual project (baseline) | This repo (automated) |
|---|---|---|
| **Provisioning** | Manual CLI, one device at a time | Ansible playbooks + Jinja2 templates, fabric-wide |
| **Underlay routing** | Numbered IPv4 BGP (`/30` per link) | **BGP unnumbered** — IPv6 link-local (`fe80::`) peering |
| **IPv4 subnet usage on links** | One `/30` per physical link | **Zero** — no IPv4 addressing on underlay interfaces at all |
| **Service border leaf** | `Leaf5` — `5.5.5.5/32` | `Leaf3` — `3.3.3.3/32` |
| **Spine1 loopback** | `3.3.3.3/32` | `4.4.4.4/32` |
| **Spine2 loopback** | `4.4.4.4/32` | `5.5.5.5/32` |
| **Leaf1 / Leaf2 loopbacks** | `1.1.1.1` / `2.2.2.2` | Unchanged |

Naming/addressing shifted because this project started as a 3-node Ansible proof-of-concept (leaf1, leaf2, spine1) before the border leaf, second spine, and NetScaler were folded in, so the numbering grew organically rather than being remapped to match the manual project's scheme exactly.

---

## BGP unnumbered vs. numbered BGP in EVPN-VXLAN: what actually changes

If you're adapting a numbered-underlay EVPN-VXLAN build to unnumbered, these are the config points that matter, several of them aren't obvious from the docs and cost real debugging time to find.

**1. Underlay interfaces carry no IPv4 address at all.**
```
interface Ethernet1
   no switchport
   ipv6 enable
```
No `/30`, no subnet planning per link. `ipv6 enable` auto-generates a link-local address from the interface MAC.

**2. Peering is dynamic, per-interface — not per-IP.**
```
router bgp 65001
   neighbor interface Et1-2 peer-group UNDERLAY_PEERS remote-as 65000
```
BGP discovers the neighbor via IPv6 ND on that interface rather than a configured peer address.

**3. IPv4 routes still need to ride over the IPv6 session — this requires explicit RFC 5549 config.**
```
address-family ipv4
   neighbor UNDERLAY_PEERS activate
   neighbor UNDERLAY_PEERS next-hop address-family ipv6 originate
```
Without this, BGP will establish and exchange nothing useful for an IPv4 underlay.

**4. `ipv6 unicast-routing` is not enough on its own.**
This is the one that will burn the most time if missed: enabling `ipv6 unicast-routing` globally makes the box IPv6-routing-capable, but doesn't mean the underlay interfaces are actually forwarding IPv4-over-IPv6-next-hop traffic. You also need IPv6 routing explicitly enabled *on the interfaces themselves* participating in the unnumbered underlay. Without it: BGP sessions establish fine, routes populate the RIB correctly, IPv6 neighbor discovery resolves cleanly — and transit IPv4 traffic still silently fails to forward, with no errors, discards, or log messages pointing at the cause. Every other layer looks completely healthy, which makes this specific gap unusually hard to diagnose from symptoms alone. This is done by the `ip routing ipv6 interfaces`  command on the global configuration mode.

**5. Loopbacks are still numbered normally.**
Only the *underlay point-to-point links* go unnumbered. Loopbacks (used for VTEP source, router-id, EVPN overlay peering) keep standard IPv4 `/32` addressing — the overlay BGP session still rides over `ebgp-multihop` between loopbacks exactly as in a numbered design.

---

## NetScaler IP (Management IP) Configuring

Just like how SSH must be configured on all routers and switches, you'll need to configure your NSIP on Netscaler. For example:
- Apply the NSIP and Subnet Mask:
```bash
set ns config -ipaddress 192.168.22.200 -netmask 255.255.255.0
```
- Add the Management Gateway (You might not need this)
```bash
add route 192.168.22.100 255.255.255.0 192.168.22.1
```
NB: This is a static route to your specific ansible device. Using a default route here might lead to issues/clashes once your Netscaler configuration has been pushed.

- Save your Changes and Reload:
```bash
save ns config
```


## Repo structure

- `inventory/` — group_vars (per-vendor, per-role) and host_vars (per-device)
- `playbooks/` — one playbook per functional role (edge router, leaf fabric, service border leaf, NetScaler, spines)
- `templates/` — Jinja2 templates per vendor/platform, split by config domain (interfaces, underlay, overlay, VXLAN L2/L3)

## Running it

- Dry Run(Test)
```bash
ansible-playbook playbooks/leaf_fabric_config.yml --check --diff --ask-vault-pass
```
- Push Configuration
```bash
ansible-playbook playbooks/leaf_fabric_config.yml --diff --ask-vault-pass
```
(Repeat per playbook, or chain them as needed for your deployment order.)


## Future Enhancements

- Add a firewall or NGFW between the EdgeRouter and frontend VLAN.
- Add HTTPS, certificates, TLS termination, and HTTP-to-HTTPS redirect.
- Add persistence and content switching policies.
- Adopting an Infrastructure as Data model using Arista AVD to eliminate custom configuration templates.


## 📧 Contact

- **Author**: Patrick Ukponu
- Network Engineer
- **LinkedIn**: https://www.linkedin.com/in/patrick-u-78a001176/
- **Email**: pat.ukponu@gmail.com
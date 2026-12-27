# Secure Office VLAN Network

A small office network in Cisco Packet Tracer. One Cisco 1841 router serves four departments, each in its own VLAN and /27 subnet, and only the management VLAN can log in to the router remotely.

![Network topology](images/topology.png)

## Addressing plan

`200.100.100.0/24` is split into eight /27 subnets with 30 usable hosts each. Four are in use and four are spare.

| VLAN | Department | Subnet | Gateway | PC address | Router port |
|---|---|---|---|---|---|
| 50 | Management | 200.100.100.32/27 | 200.100.100.33 | PC0: 200.100.100.50 | Fa0/0/0 |
| 60 | Accounts | 200.100.100.64/27 | 200.100.100.65 | PC1: 200.100.100.70 | Fa0/0/1 |
| 70 | Sales | 200.100.100.96/27 | 200.100.100.97 | PC2: 200.100.100.110 | Fa0/0/2 |
| 80 | Guest | 200.100.100.128/27 | 200.100.100.129 | PC3: 200.100.100.140 | Fa0/0/3 |

## Security

- **Remote access:** SSH version 2 only, with Telnet off. An access list allows logins from the management VLAN and refuses the rest.
- **Passwords:** 10-character minimum, hashed enable and admin secrets, and a 120-second block after three failed logins within 60 seconds.
- **Switch ports:** port security with sticky MAC learning. Unused router interfaces are shut down.
- **Sessions:** login banner and a 10-minute idle timeout.

## Test results

**All four VLANs are up with the planned gateways**

![VLAN and interface status](images/vlan-status.png)

**Management can reach the other three VLANs.** The first ping of each set times out while ARP resolves the address.

![Pings between VLANs](images/inter-vlan-ping.png)

**SSH works from the management VLAN**

![SSH login accepted](images/ssh-allowed.png)

**SSH is refused from the guest VLAN**

![SSH login refused](images/ssh-refused.png)

## Limitations

- The VLANs can still reach each other. The access list protects router logins, not traffic between departments.
- The RSA key is 1024-bit. Use 2048-bit or more on real equipment.
- `200.100.100.0/24` is a public range used only inside this simulation. A real office would use private addresses.

## Rebuild it

1. In Packet Tracer, add an HWIC-4ESW module to an 1841 router and connect PC0 to PC3 to Fa0/0/0 to Fa0/0/3.
2. Enter the commands in [router-config.txt](router-config.txt), replacing the password placeholders.
3. Give each PC its address from the table, with mask `255.255.255.224` and its VLAN gateway.

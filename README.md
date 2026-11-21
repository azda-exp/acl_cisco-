#** Cisco ACL Lab (Packet Tracer)

## Overview

This is a simple Cisco Access Control List (ACL) lab created in Packet Tracer.

The goal of this project is to learn how Standard ACLs work by blocking traffic from a specific host while allowing all other devices to communicate normally.

## Network Topology

```text
PC0 --------\
             Switch ---- Router
PC1 --------/
```

### IP Addressing

| Device        | IP Address   |
| ------------- | ------------ |
| PC0           | 192.168.1.10 |
| PC1           | 192.168.1.20 |
| Router G0/0/0 | 192.168.1.1  |

Subnet Mask:

```text
255.255.255.0
```

Default Gateway:

```text
192.168.1.1
```

## Objective

Block traffic from:

```text
192.168.1.10
```

Allow all other hosts to access the router.

## ACL Configuration

```cisco
access-list 10 deny host 192.168.1.10
access-list 10 permit any
```

Apply the ACL inbound on the router interface:

```cisco
interface GigabitEthernet0/0/0
ip access-group 10 in
```

## Verification

Display configured ACLs:

```cisco
show access-lists
```

Check interface ACL assignment:

```cisco
show ip interface g0/0/0
```

Expected result:

```text
Inbound access list is 10
```

## Key Concepts Learned

* Standard ACLs
* Access-list numbering
* Permit and deny statements
* Implicit `deny any`
* Applying ACLs to interfaces
* Inbound vs Outbound filtering
* Basic Packet Tracer troubleshooting

## Notes

Cisco ACLs are processed from top to bottom.

Once a packet matches a rule, the router stops checking the remaining entries.

Every ACL ends with an invisible:

```cisco
deny any
```

For this reason, a permit statement is usually required after specific deny rules.

## Author

EHSAN

Created as part of a Cisco Networking and CCNA learning journey.

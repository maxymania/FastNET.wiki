# HG/ZG
HG/ZG stands for HostGuard/ZoneGuard.


## NIC config file
NIC config rules are expressed in the following form:

[I|O|IO] _remote-ip_ _local-ip_ _protoc_ _remote-port_ _local-port_ [_flags_] ::: _action_

IP addresses must be specified as a list of:
* IPv4 or IPv6 addresses.
* CIDR network blocks.

Ports must be specified as a list of numbers between 1 and 65535.

Flags must be specified as a list of:
* TCP flags (TCP only)

Empty lists (IP-addresses and Ports) will match everything (wildcard).

```
I [ 192.168.100.14/24 ] [] tcp [] [80] [] ::: PASS
O [ 192.168.100.14/24 ] [] tcp [] [80] [] ::: PASS
IO [ 192.168.100.14/24 ] [] tcp [] [80] [] ::: PASS
```

## Host config file

Host config rules are expressed in the following form:

IN [tcp|udp] _remote-ip_ _local-port_ _host-nic_ ::: _action_

```
IN tcp [] [80] [] ::: ACCEPT
IN tcp [] [80] [ ni1000ecg_a ] ::: REJECT
IN tcp [8.72.11.0/24] [80] [] ::: TARPIT
IN tcp [8.72.11.2] [80] [] ::: REJECT
```

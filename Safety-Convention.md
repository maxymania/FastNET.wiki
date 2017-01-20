### Problem

Network stacks built on the ODP API ([like OFP](https://github.com/OpenFastPath/ofp/blob/master/src/ofp_pkt_processing.c#L285)) usually do this:
```c
fnet_ip_header_t *ip;

ip = odp_packet_l3_ptr(pkt,NULL);
if(ip==NULL) return NETPP_DROP;
```
However this bears the risk of having the Network header in non-contiguous memory, potentially resulting in flaws, errors and memory corruption.

### Solution

To solve this problem, FastNET introduces it's own API for getting the headers.

```c
#include <net/safe_packet.h>

fnet_ip_header_t *ip;

ip = fastnet_safe_l3(pkt, sizeof(fnet_ip_header_t) );
if(ip==NULL) return NETPP_DROP;
```

### Description

The `fastnet_safe_*` Checks the size to ensure, enough memory is available. Instead of the `uint32_t *len` parameter, which lets the programmer obtain the remaining length of the segment, it takes a `uint32_t req` parameter, that specifies the minimum size required. If not enough space is available, the function returns a NULL pointer.

### API

#### fastnet_safe_offset

```void* fastnet_safe_offset(odp_packet_t pkt,uint32_t offset,uint32_t req);```

Replaces:

```void* odp_packet_offset(odp_packet_t pkt, uint32_t offset, uint32_t *len, odp_packet_seg_t *seg);```

#### fastnet_safe_l2

```void* fastnet_safe_l2(odp_packet_t pkt,uint32_t req);```

Replaces:

```void* odp_packet_l2_ptr(odp_packet_t pkt, uint32_t *len);```

#### fastnet_safe_l3

```void* fastnet_safe_l3(odp_packet_t pkt,uint32_t req);```

Replaces:

```void* odp_packet_l3_ptr(odp_packet_t pkt, uint32_t *len);```

#### fastnet_safe_l4

```void* fastnet_safe_l4(odp_packet_t pkt,uint32_t req);```

Replaces:

```void* odp_packet_l4_ptr(odp_packet_t pkt, uint32_t *len);```

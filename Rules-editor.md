### Rules editor

simplewall have feature to create your own custom rules to control system network requests.

#### Supported syntax formats:
- IP addresses `192.168.0.1; 192.168.0.1;`
- IP addresses with port `192.168.0.1:80; 192.168.0.1:80;`
- IP ranges `192.168.0.1-192.168.0.255; 192.168.0.1-192.168.0.255;`
- IP with [prefix lengths (CIDR)](#classless-inter-domain-routing-cidr) `192.168.0.1/16; 192.168.0.1/24;`
- Hosts `www.microsoft.com; www.google.com;`
- Hosts with ports `www.microsoft.com:443; www.google.com:443;`
- Ports `21; 80; 443;`
- Ports ranges `20-21; 49152-65534;`

#### Classless Inter-Domain Routing (CIDR):
> CIDR is principally a bitwise, prefix-based standard for the representation of IP addresses and their routing properties. It facilitates routing by allowing blocks of addresses to be grouped into single routing table entries. These groups, commonly called CIDR blocks, share an initial sequence of bits in the binary representation of their IP addresses. IPv4 CIDR blocks are identified using a syntax similar to that of IPv4 addresses: a dotted-decimal address, followed by a slash, then a number from 0 to 32, i.e., a.b.c.d/n. The dotted decimal portion is the IPv4 address. The number following the slash is the prefix length, the number of shared initial bits, counting from the most-significant bit of the address. When emphasizing only the size of a network, the address portion of the notation is usually omitted. Thus, a /20 block is a CIDR block with an unspecified 20-bit prefix.


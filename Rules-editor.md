simplewall have feature to create your own rules and apply it for all network requests (global rules) or for specified apps (special rules).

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
[Classless Inter-Domain Routing (en)](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing)

#### IPv4 CIDR blocks:
|Address format|Mask|
|---|---|
|a.b.c.d/32|255.255.255.255|
|a.b.c.d/31|255.255.255.254|
|a.b.c.d/30|255.255.255.252|
|a.b.c.d/29|255.255.255.248|
|a.b.c.d/28|255.255.255.240|
|a.b.c.d/27|255.255.255.224|
|a.b.c.d/26|255.255.255.192|
|a.b.c.d/25|255.255.255.128|
|a.b.c.0/24|255.255.255.0|
|a.b.c.0/23|255.255.254.0|
|a.b.c.0/22|255.255.252.0|
|a.b.c.0/21|255.255.248.0|
|a.b.c.0/20|255.255.240.0|
|a.b.c.0/19|255.255.224.0|
|a.b.c.0/18|255.255.192.0|
|a.b.c.0/17|255.255.128.0|
|a.b.0.0/16|255.255.0.0|
|a.b.0.0/15|255.254.0.0|
|a.b.0.0/14|255.252.0.0|
|a.b.0.0/13|255.248.0.0|
|a.b.0.0/12|255.240.0.0|
|a.b.0.0/11|255.224.0.0|
|a.b.0.0/10|255.192.0.0|
|a.b.0.0/9|255.128.0.0|
|a.0.0.0/8|255.0.0.0|
|a.0.0.0/7|254.0.0.0|
|a.0.0.0/6|252.0.0.0|
|a.0.0.0/5|248.0.0.0|
|a.0.0.0/4|240.0.0.0|
|a.0.0.0/3|224.0.0.0|
|a.0.0.0/2|192.0.0.0|
|a.0.0.0/1|128.0.0.0|
|0.0.0.0/0|0.0.0.0|

#### IPv6 CIDR blocks:
`2001:0db8:0123:4567:89ab:cdef:1234:5678` <br>
`|||| |||| |||| |||| |||| |||| |||| ||||` <br>
`|||| |||| |||| |||| |||| |||| |||| |||128	Single end-points and loopback` <br>
`|||| |||| |||| |||| |||| |||| |||| |||127	Point-to-point links (inter-router)` <br>
`|||| |||| |||| |||| |||| |||| |||| ||124` <br>
`|||| |||| |||| |||| |||| |||| |||| |120` <br>
`|||| |||| |||| |||| |||| |||| |||| 116` <br>
`|||| |||| |||| |||| |||| |||| |||112` <br>
`|||| |||| |||| |||| |||| |||| ||108` <br>
`|||| |||| |||| |||| |||| |||| |104` <br>
`|||| |||| |||| |||| |||| |||| 100` <br>
`|||| |||| |||| |||| |||| |||96` <br>
`|||| |||| |||| |||| |||| ||92` <br>
`|||| |||| |||| |||| |||| |88` <br>
`|||| |||| |||| |||| |||| 84` <br>
`|||| |||| |||| |||| |||80` <br>
`|||| |||| |||| |||| ||76` <br>
`|||| |||| |||| |||| |72` <br>
`|||| |||| |||| |||| 68` <br>
`|||| |||| |||| |||64	Single LAN (default prefix size for SLAAC)` <br>
`|||| |||| |||| ||60	Some (very limited) 6rd deployments (/60 = 16 /64)` <br>
`|||| |||| |||| |56	Minimal end sites assignment[12] (e.g. Home network) (/56 = 256 /64)` <br>
`|||| |||| |||| 52	(/52 = 4096 /64)` <br>
`|||| |||| |||48	Typical assignment for larger sites (/48 = 65536 /64) - Many ISP also do for residential` <br>
`|||| |||| ||44` <br>
`|||| |||| |40` <br>
`|||| |||| 36	possible future Local Internet registry extra-small allocations` <br>
`|||| |||32	Local Internet registry minimum allocations` <br>
`|||| ||28	Local Internet registry medium allocations` <br>
`|||| |24	Local Internet registry large allocations` <br>
`|||| 20	Local Internet registry extra large allocations` <br>
`|||16` <br>
`||12	Regional Internet Registry allocations from IANA[15]` <br>
`|8` <br>
`4` <br>
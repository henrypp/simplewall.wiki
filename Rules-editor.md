### Rules editor

simplewall have feature to create your own custom rules to control system network requests.

#### Supported syntax formats:
- IP addresses `192.168.0.1; 192.168.0.1;`
- IP addresses with port `192.168.0.1:80; 192.168.0.1:80;`
- IP ranges `192.168.0.1-192.168.0.255; 192.168.0.1-192.168.0.255;`
- IP with prefix lengths (CIDR) `192.168.0.1/16; 192.168.0.1/24;`
- Hosts `www.microsoft.com; www.google.com;`
- Hosts with ports `www.microsoft.com:443; www.google.com:443;`
- Ports `21; 80; 443;`
- Ports ranges `20-21; 49152-65534`
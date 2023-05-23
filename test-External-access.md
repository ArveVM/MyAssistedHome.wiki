# Option#1: VPN

Configured on UDMP, access through key and username/pwd


# Option#2: DuckDNS++ 

### for HA

- Configured ducdns-domain
- Open UDMP firewall for 433, point to NGNIX-reverse proxy IP/docker
- Ngnix-reverse-proxy configured to forward traffic from duckdns-domain to HA IP/port
  - including ssl-sertificate from LetsEncrypt


###  DuckDNS++ for HA-test2

- use ducdns-domain (no config for sub-domain in duckdns
- use the previously configured "UDMP firewall for 433, point to NGNIX-reverse proxy IP/docker"
- Ngnix-reverse-proxy configured forward traffic from duckdns-domain to HA-test2 IP/port if trafic is from sub-domain
  - including ssl-sertificate from LetsEncrypt for sub-domain
- In HA, make sure HTTP-integration is configred with trusted_proxies with internal range + ngnix (if on docker network)
http:
  use_x_forwarded_for: true
  trusted_proxies:
    - 192.168.2.0/24  
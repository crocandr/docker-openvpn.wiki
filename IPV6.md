# How to enable and use IPv6 with OpenVPN

## Info

  - https://community.openvpn.net/openvpn/wiki/IPv6

## Example configuration

You have a **server** with IPv4 and IPv6 addresses.
Example:
  - 165.227.160.228/20
  - 2a03:b0c0:3:d0::d34:8001/64

The **clients** have IPv4 public address only, because they use mobile internet or oldest ISP, etc...

Calculate a smaller IPv6 subnet for clients. (http://www.gestioip.net/cgi-bin/subnet_calculator.cgi)
Example: `2a03:b0c0:3:d0::1111:1/112`
This subnet has 65536 addresses only :)

And add these line to the server.conf:
```
server-ipv6 2a03:b0c0:3:d0::1111:1/112
push "route-ipv6 ::/0" # route all traffic through the tunnel
```

and add this firewall rule to the server:
```
ip6tables -t nat -A POSTROUTING -s 2a03:b0c0:3:d0::1111:0/112 -j MASQUERADE
```
Yeah, I know, this is a little bit weird, but works :)

Generate a client cert, connect to the server and check your IPv6 connectivity. :)
Check a "what is my IP" page on the client with VPN connection. If You see the server's IPv6 public IP (2a03:b0c0:3:d0::d34:8001) on that page, the configuration works :)

Good Luck!
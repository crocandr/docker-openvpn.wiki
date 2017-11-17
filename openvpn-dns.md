# OpenVPN DNS

## Windows

## Linux

https://askubuntu.com/questions/359299/dns-issues-on-ubuntu-12-04-with-openvpn

Install the openvpn client:
```
sudo apt-get install openvpn
```

Open for editing the openvpn's profile file (example: `myprofile.ovpn`):
```
sudo vi myprofile.ovpn
```

add these lines at the end of the ovpn vpn profile:
```
script-security 2
up /etc/openvpn/update-resolv-conf
down /etc/openvpn/update-resolv-conf
```

These lines will update the resolv.conf file of your Linux at every connection/disconnection.
You can use your company's DNS server if your VPN server send DNS server infos for your client. 
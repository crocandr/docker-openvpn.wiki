# OpenVPN DNS

## Windows

On Windows 10, the "Smart Multi-Homed Name Resolution" occurs some problems often on the OpenVPN clients.
How to disable this feature?

Maybe the easiest with a registry file.
Run this file and restart the computer.

`disable-smart-dns.reg`:
```
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient]
"DisableSmartNameResolution"=dword:00000001
```

... and/or enable this option in the ovpn config file:
```
block-outside-dns
```

Other informations:
  - https://www.bestvpn.com/privacy-news/warning-windows-10-vpn-users-big-risk-dns-leak/
  - https://medium.com/@ValdikSS/beware-of-windows-10-dns-resolver-and-dns-leaks-5bc5bfb4e3f1
  - https://arador.com/fix-openvpn-block-outside-dns-problems-windows-10/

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
# DNS server behind the OpenVPN tunnel

If you use your own company DNS server for VPN clients and the Windows 10 clients doesn't work fine, you should read this note for the solution.

## Info

More infos:
  - https://www.bestvpn.com/warning-windows-10-vpn-users-big-risk-dns-leak/
  - https://medium.com/@ValdikSS/beware-of-windows-10-dns-resolver-and-dns-leaks-5bc5bfb4e3f1

## OpenVPN Server

Your OpenVPN server configured like this. Example:

`server.conf`:
```
...
push "dhcp-option DNS 192.168.10.254"
push "dhcp-option DNS 192.168.50.254"
push "dhcp-option DNS 8.8.8.8"
...
```

## Client

If your clients that run Windows 10 get the DNS server IPs from the OpenVPN server, but doesn't work the DNS resolution fine, the problem is "Smart Multi-Homed Name Resolution".

This Windows 10 feature is default enabled and ask every DNS server and use the data from the fastest reply, from the (fastest) DNS server.
This is very annoying.

You should disable this feature. You have more solution for this.

  - use `block-outside-dns` option in the client config file
  - disable the Smart Multi-Homed Name Resolution in windows with Group Policy (gpedit.msc) or with regedit

### Config file

Check your client's config file for the block-outside-dns line. If you do not find, add it. If you find it activate it (delete the hashmark sign).

```
# win10 smart dns fix
# all dns query goest through the vpn tunnel to your company's DNS server
block-outside-dns
```

### Windows10 config

Faster way is a reg file:

`disable-smart-mhome-dns.reg`:
```
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient]
"DisableSmartNameResolution"=dword:00000001
```

Create this file, and double-click on it.

That's it.


Reconnect the Windows 10 client and enjoy the DNS resolution.

Good Luck!
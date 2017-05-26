# Fix IP for some VPN clients

Official info: https://openvpn.net/index.php/open-source/documentation/howto.html#policy

You can use same (default) subnet or different.

Example:

|Type|Subnet|
|---|---|
| Dynamic Subnet | 10.88.1.0 |
| Fix Subnet | 10.88.2.0 |

*The very important rule!* You have to define every IP for any client with these IP pairs (/30 CIDR):
```
[  1,  2] [  5,  6] [  9, 10] [ 13, 14] [ 17, 18]
[ 21, 22] [ 25, 26] [ 29, 30] [ 33, 34] [ 37, 38]
[ 41, 42] [ 45, 46] [ 49, 50] [ 53, 54] [ 57, 58]
[ 61, 62] [ 65, 66] [ 69, 70] [ 73, 74] [ 77, 78]
[ 81, 82] [ 85, 86] [ 89, 90] [ 93, 94] [ 97, 98]
[101,102] [105,106] [109,110] [113,114] [117,118]
[121,122] [125,126] [129,130] [133,134] [137,138]
[141,142] [145,146] [149,150] [153,154] [157,158]
[161,162] [165,166] [169,170] [173,174] [177,178]
[181,182] [185,186] [189,190] [193,194] [197,198]
[201,202] [205,206] [209,210] [213,214] [217,218]
[221,222] [225,226] [229,230] [233,234] [237,238]
[241,242] [245,246] [249,250] [253,254]
```

## Server config

Add/modify some lines in your OpenVPN config.

`config/server.conf`:
```
...
server 10.88.0.0 255.255.255.0 # only one server line!
...
# one push line for every subnet
push "route 10.88.1.0 255.255.255.0"
push "route 10.88.2.0 255.255.255.0"
...
client-config-dir ccd
route 10.88.1.0 255.255.255.0
route 10.88.2.0 255.255.255.0
...
;duplicate-cn # turn off - highly recommended
...
```

Restart the vpn server container to apply the new config:
```
docker restart openvpn
# OR
docker-compose restart openvpn
```

Create ccd folder for config files of fixed clients.

```
mkdir config/ccd
```

Create config file for fixed clients.
The name of the config file is same as (cert) name of the client.

`config/ccd/user1`:
```
ifconfig-push 10.88.2.9 10.88.2.10
```

`config/ccd/user2`:
```
ifconfig-push 10.88.2.13 10.88.2.14
```



That's it!
Good Luck!
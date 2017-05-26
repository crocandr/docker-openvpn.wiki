## RADIUS

  - https://wiki.freeradius.org/guide/Basic-configuration-HOWTO
  - https://www.wikidsystems.com/support/how-to/how-to-configure-pam-radius-in-ubuntu/
  - https://vorkbaard.nl/setup-openvpn-with-google-authenticator-on-ubuntu-12-04-lts-server/

### Containers

#### Docker-compose

`docker-compose.yml`:
```
version: '3'

services:
  radius:
    image: "tpdock/freeradius"
    environment:
      RADIUS_CLIENTS: "secret@127.0.0.1,secret@172.17.0.0/16"
      RADIUS_LISTEN_IP: "*"
    volumes:
      - './radius/users:/etc/freeradius/users'
    ports:
      - "1812:1812/udp"
      - "1813:1813/udp"

  openvpn:
    image: "croc/openvpn"
    environment:
      RADIUS_SERVER: "127.0.0.1"
      RADIUS_SECRET: "secret"
    volumes:
      - './config:/etc/openvpn'
    privileged: true
    network_mode: "host"
    tty: true
    command: "/opt/start.sh"
```

Run: `docker-compose up -d`

#### Manual

Radius:
```
docker run -tid --name freeradius -e RADIUS_LISTEN_IP=* -v /srv/ovpn/radius/users:/etc/freeradius/users -e RADIUS_CLIENTS=secret@127.0.0.1,secret@172.17.0.0/16 -p 1812:1812/udp -p 1813:1813/udp tpdock/freeradius
```

Openvpn:
```
docker run -tid --privileged --name=openvpn --net=host -v /srv/ovpn/config:/etc/openvpn -e RADIUS_SERVER=127.0.0.1 -e RADIUS_SECRET=secret croc/openvpn /opt/start.sh
```

### Config

#### Radius server

`/etc/freeradius/users`:
```
user1  Cleartext-Password := "user1"

user2  Cleartext-Password := "user2"
```

**Restart the freeradius container after every change of the users file!**

Otherwise the error is something similar:
```
ERROR: No authenticate method (Auth-Type) found for the request: Rejecting the user
```

#### OpenVPN client

`client.ovpn`:

```
...
auth-user-pass
...
```

#### OpenVPN Server

Test for radius auth:
```
# echo "User-Name=user1,User-Password=user1" | radclient 127.0.0.1 auth secret -s -x
Sending Access-Request of id 226 to 127.0.0.1 port 1812
        User-Name = "user1"
        User-Password = "user1"
rad_recv: Access-Accept packet from host 127.0.0.1 port 1812, id=226, length=20

           Total approved auths:  1
             Total denied auths:  0
               Total lost auths:  0
```

If you see `Access-Accept` and `Total approved auths:  1` the radius works fine and the user can login :)


`/etc/pam_radius_auth.conf`:
```
127.0.0.1       secret             1
#other-server    other-secret       3
127.0.0.1  secret      3
```

**User/Pass login**

`/etc/pam.d/openvpn`:
```
account required pam_radius_auth.so
auth required pam_radius_auth.so
#auth    required                        pam_google_authenticator.so secret=/etc/openvpn/user-secrets/${USER}/.google_authenticator
```

**Google Authenticator login**

Create user home folder for google authenticator file.
```
mkdir -p /etc/openvpn/vpn-users/user1
```

Generate authenticator secret file:
```
google-authenticator -q -t -f -d -w 17 -r 2 -R 15 -s /etc/openvpn/vpn-users/user1/.google_authenticator
```

Only Authenticator code as password:

`/etc/pam.d/openvpn`:
```
account required pam_radius_auth.so
#auth required pam_radius_auth.so
auth required pam_google_authenticator.so user=root secret=/etc/openvpn/vpn-users/${USER}/.google_authenticator
```

Authenticator and User password as password:

`/etc/pam.d/openvpn`:
```
account required pam_radius_auth.so
auth requisite pam_google_authenticator.so user=root secret=/etc/openvpn/vpn-users/${USER}/.google_authenticator forward_pass
auth required pam_radius_auth.so use_first_pass
```

The `.google_authenticator` is accessible only by `root` user with `400` permission (read only).

Example:
```
# ls -hal /etc/openvpn/vpn-users/ -R
/etc/openvpn/vpn-users/:
total 12K
drwxr-xr-x 3 root root 4.0K May 24 14:05 .
drwxr-xr-x 4 root root 4.0K May 25 07:02 ..
drwx------ 2 root root 4.0K May 25 06:57 user1

/etc/openvpn/vpn-users/user1:
total 12K
drwx------ 2 root root 4.0K May 25 06:57 .
drwxr-xr-x 3 root root 4.0K May 24 14:05 ..
-r-------- 1 root root  143 May 25 06:57 .google_authenticator
```

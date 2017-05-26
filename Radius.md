# OpenVPN with Radius

  - use radis server as user authentication source
  - openvpn uses Google Authentication code with the user's password as user password

## Prerequisite

Use `/srv/openvpn` folder as store on your docker host. So You have to create, because You have to configure radius user "database" first.

Create the folder:
```
mkdir /srv/openvpn
```

Create some radius user for openvpn.
Example:

`/srv/openvpn/radius/users`:
```
user1  Cleartext-Password := "user1"

user2  Cleartext-Password := "user2"
```

## Start the stack

Start with docker-compose, because this mode is faster and easier.

Create the `/srv/openvpn/docker-compose.yml` file with this content:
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

and start the stack with this command:
```
docker-compose up -d
```

## Configuration

### Server

#### Radius auth

You should check `config/pam_openvpn` for right configuration:

```
# user and password and google authenticator key as password
account required pam_radius_auth.so
auth requisite pam_google_authenticator.so user=root secret=/etc/openvpn/vpn-users/${USER}/.google_authenticator forward_pass
auth required pam_radius_auth.so use_first_pass
```

#### OpenVPN

You should modify `config/server.conf` for right configuration.

Example:
```
...
server 10.8.0.0 255.255.255.0
...
push "route 192.168.0.0 255.255.255.0"
...
push "dhcp-option DNS 192.168.0.239"
...
client-to-client
...
crl-verify crl.pem
...
```

You have to apply the server config with openvpn container restart.

```
docker-compose restart
```

### Client

You have to enable password authentication option in your client template file.

`config/easy-rsa/templates/client.conf`:
```
...
# User-Password pair authentication
# with or without Google Authenticator
auth-user-pass
...
```

## Usage

If you have enabled the `crl-verify` option, you have to revoke a user cert:

```
docker-compose exec openvpn /opt/generate-newclient-cert.sh fakeuser
docker-compose exec openvpn /opt/revoke-client-cert.sh fakeuser
```

Generate a vpn user:
```
docker-compose exec openvpn mkdir -p /etc/openvpn/vpn-users/user1
docker-compose exec openvpn google-authenticator -q -t -f -d -w 17 -r 2 -R 15 -s /etc/openvpn/vpn-users/user1/.google_authenticator
docker-compose exec openvpn /opt/generate-newclient-cert.sh user1
```

Client setup:

  - Use all-in-one config file with OpenVPN client, example: `config/easy-rsa/keys/user1-conf.ovpn`
  - Install Google Authenticator APP, example: https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2
  - Setup the Google Authenticator from the secret file. Use code as "provided key" from the first line (`cat config/vpn-users/user1/.google_authenticator | head -n1`) with Time-based config.

Client auth example:
  - Username: `user1`
  - Password: `user1293281` - password of user and the code from the Google Authenticator APP
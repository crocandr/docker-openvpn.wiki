# OpenVPN Authentication Sources

Base container is `croc/openvpn` ( https://hub.docker.com/r/croc/openvpn/ )

## User and Password authentication

  - https://networklessons.com/uncategorized/openvpn-server-usernamepassword-authentication/

### Prerequisite

The user and password pair for the openvpn user(s) have to available on the openvpn server.

Simple unix user:

```
useradd -g users -s /bin/false -m user1
echo -e "MySecretPass\nMySecretPass" | passwd user1
```

But, I think it works lot of authentication method with PAM module. Example: radius, ldap, SQL, etc..

### Config

`server.conf`:

```
#client-cert-not-required
plugin /usr/lib/openvpn/openvpn-plugin-auth-pam.so login
```

The `client-cert-not-required` is optional:
  - if the `client-cert-not-required` is activated, the client doesn't need client cert, only the user/password pair (less secure)
  - if the `client-cert-not-required` is **not activated**, the client need a client cert and user/password pair (more secure)

`client.ovpn`:

```
...
auth-user-pass
...
```

## Google Authentication

  - https://www.howtogeek.com/121650/how-to-secure-ssh-with-rgoogle-authenticators-two-factor-authentication/

### Prerequisite

  - NTP - the time sync is very important, so You should install an ntp client on your VPN server (or on your docker host)
  - `libpam-google-authenticator` package
  - ...and a unix user for every VPN account

Simple unix user creation:

```
useradd -g users -s /bin/false -m user1
echo -e "MySecretPass\nMySecretPass" | passwd user1
```

But, I think it works lot of authentication method with PAM module. Example: radius, ldap, SQL, etc..

### PAM config

Create a pam module for openvpn (copy a basic module):

```
cp -f /etc/pam.d/common-account /etc/pam.d/openvpn
```

Modify new modul for openvpn:
`/etc/pam.d/openvpn`:
```
...
auth    required                        pam_google_authenticator.so
...
```

... and change your openvpn server's config to use this auth module.
`server.conf`:
```
...
plugin /usr/lib/openvpn/openvpn-plugin-auth-pam.so openvpn
...
```

### Google Authenticatior config

Generate Google Authenticator file for every user:

```
su user1 -s /bin/bash -c "google-authenticator -q -t -f -d -w 17 -r 2 -R 15"
```
This command generates the a good config for authenticator, and saves the config into the folder of the user.

Example:

`cat /home/user1/.google_authenticator`:
```
......N2IHWUKFDV
"RATE_LIMIT 2 15
" WINDOW_SIZE 17
" DISALLOW_REUSE
" TOTP_AUTH
...22621
...25322
...32680
...64900
...33916
```

  - first line: this is the they for your Google Authentication App
  - codes at the end of the file: this is the backup codes if the authenticator doesn't work temporary, because the network is down, etc..

Add the openvpn user's key to your Google Authenticator app:
  - big red `+` - add/new
  - choose `Enter a provided key`
  - Give an account name, example `openvpn`
  - Enter the key: `......N2IHWUKFDV`
  - Use it :)

### Usage

  - restart your openvpn container
  - use the Google Authenticator's one-time code as the password of your openvpn user

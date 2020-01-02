# How To Check Some OpenVPN Errors

Your clients can't connect if these errors appear.

## CRL expiration check

system.run command for zabbix or monit or something:
```
for CT_ID in $( docker ps -a | grep -i openvpn | awk '{ print $1 }' ); do docker logs --tail=50 $CT_ID | grep -i "error=CRL has expired" | wc -l; done
```

How to solve it?
  - generate a new client cert, example: `docker-compose exec openvpn /opt/generate-newclient-cert.sh tempuser11`
  - revoke the cert, example: `docker-compose exec openvpn /opt/revoke-client-cert.sh tempuser11`
  - optional: restart the OpenVPN container, example: `docker-compose restart`

## Decrypt error check


system.run command for zabbix or monit or something:
```
for CT_ID in $( docker ps -a | grep -i openvpn | awk '{ print $1 }' ); do docker logs --tail=50 $CT_ID | grep -i "Authenticate/Decrypt packet error: packet HMAC authentication failed" | wc -l; done
```

How to solve it?
  - restart the OpenVPN container, example: `docker-compose restart`
# VPN Key expiration notification

How to list old keys?
```
docker exec -ti openvpn /opt/list-old-keys.sh
```

Example output:
```
 12 day(s) left user1-conf.ovpn
 0 day(s) left user2-conf.ovpn
 -1 day(s) left user3-conf.ovpn
 -9 day(s) left user4-conf.ovpn
```

How to send a notification email?
```
docker exec -ti OpenVPN /opt/mail.rb -x 192.168.10.254 -t mymail@mycompany.com -s "VPN key notification" -f noreply-system@mycompany.com -m "Your VPN key will be expired in 2 days."
```


How to combine?

  1. method:
```
MAIL_SERVER="192.168.10.254"
MAIL_SUBJECT="VPN key expiry notification"
MAIL_FROM="noreply-system@mycompany.com"

for oldkeyline in $( docker exec -ti openvpn /opt/list-old-keys.sh )
do
  tm=$( echo "$oldkeyline" | awk '{ print $1,$2,$3 }' )
  name=$( echo "$oldkeyline" | awk '{ print $4 }' | cut -f1 -d'-' )
  echo -e "Hi $name! \n You vpn key valid for: $tm \n Please renew your vpn key before it expires. \n https://vpn.mycompany.com/renew \n Admin Team" > /tmp/mail.txt
  docker exec -ti openvpn /opt/mail.rb -x $MAIL_SERVER -t $name@mycompany.com -s "$MAIL_SUBJECT" -f "$MAIL_FROM" -m /tmp/mail.txt
done
```
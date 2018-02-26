# Key expiry notification

How to notify the VPN users before their keys will be expired?

This example sends an email to the user before the VPN key will be expired.
The user will get an email several times depends how many times run the `list-old-keys.sh`. (I recommend, run every weekend, maybe this is the most optimal.)
How knows this script the user's email address? This is a very good question. :) The recommended way is, the key name is an alias to the user email address/username. (example: bigjohn -> bigjohn@mycompany.com, bjohn -> bjohn@mycompany.com)

Sorry, I don't have time and skill to make a key manager web page. :(

Example:
```
#!/bin/bash

CHECK_SCRIPT="/opt/list-old-keys.sh"

CONTAINER="$( docker-compose -f /srv/docker-vpn/docker-compose.yml images | grep -i openvpn | awk '{ print $1 }' )"

# run the key report
docker exec -ti $CONTAINER $CHECK_SCRIPT | tee /srv/docker-vpn/openvpn/config/easy-rsa/keys/key-expire-list.txt

# collect the reported keys and send a notice to users
if [ $( wc -l /srv/docker-vpn/openvpn/config/easy-rsa/keys/key-expire-list.txt | cut -f1 -d' ' ) -eq 0 ]
then
  echo "Not found expiring certs."
  exit 0
else
  for key in $( grep -i "day(s)" /srv/docker-vpn/openvpn/config/easy-rsa/keys/key-expire-list.txt | cut -f4 -d' ' | sed s@.crt@@g | grep -iv vpnserver )
  do
    # clear formatting
    key2=$( tr -dc '[[:print:]]' <<< "$key" )
    echo "sending notice message to $key2@yourdomain.com ..."
    docker exec $CONTAINER /opt/mail.rb --server 192.168.10.254 --mailto slezsaka@yourdomain.com --subject "TEST - VPN key expiry notice - $key2" --from system-noreply@yourdomain.com --message "Your VPN key will be expired soon. Do not forget to renew on https://vpnmanagement.yoursite.com site. Have a nice day!"
  done
  exit 1
fi
```

The latest OpenVPN container contains a `mail.rb` ruby script. This script can send mail with basic configuration like above.
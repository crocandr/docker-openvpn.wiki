# PiVPN

PiVPN (https://pivpn.dev/) is a good solution if you wouldn't like to use docker.


## Install
```
curl -L install.pivpn.dev | bash
```

## Usage

  - edit `/etc/openvpn/server.conf` file if you would like to change vpn network or other parameters
  - add/remove/modify "iptables" rules for NAT or something
  - use `pivpn add nopass --name user1 --days 365` to create cert for a user
  - use `pivpn revoke user1` to revoke a cert

## Cert validity check

You can check the cert validity with `pivpn list` command, like `pivpn list | grep -i user1`.

But if you would like to send a mail notification to a user before the cert is expired, you can use this script for the report:
```
DEF_ALERT_DAYS_BEFORE=60

[ ! -z $1 ] && { ALERT_DAYS_BEFORE=$1; } || { ALERT_DAYS_BEFORE=$DEF_ALERT_DAYS_BEFORE; }

#
# notfiy user function

function notify_user () {
  echo "Notify the user..."
  # do something here:
  #  call an URL
  #  send a mail
  #  or something similar...  
}


#
# the script

for CERT_NAME in $( pivpn list | grep -i valid | grep -iv note | grep -iv "ip-" | sort -n | awk '{ print $3 }' )
do
  #echo "checking $CERT_NAME"
  END_DATE=$( /etc/openvpn/easy-rsa/easyrsa show-cert $CERT_NAME | grep -i 'not after' | cut -f2- -d':' )
  for DAY in $( seq 1 $ALERT_DAYS_BEFORE )
  do
    if [ $(date +"%Y%m%d" ) -eq $( date +"%Y%m%d" -d "$END_DATE - $DAY days" ) ]
	then
	  echo "$CERT_NAME -- $DAY days left before expiry"
	  notify_user $CERT_NAME
	fi
  done
done
```  
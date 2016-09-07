Configure your mikrotik, in this example the internal "secure" network is 192.168.0.0./24

# Configure Mikrotik device

## Enable API

`/ip service enable [find name=api]`

`/ip service set address=192.168.0.0/24 [find name=api]`

Create firewall rule that block all traffic from ip address in address-list fail2ban

`/ip firewall filter add action=drop chain=forward comment="Fail2ban" src-address-list=fail2ban`
`/ip firewall filter add action=drop chain=input comment="Fail2ban" src-address-list=fail2ban`

## Create API group

`/user group add name=API policy=read,write,api,!local,!telnet,!ssh,!ftp,!reboot,!policy,!test,!winbox,!password,!web,!sniff,!sensitive,!romon`

## Create user 

`/user add address=192.168.0.0/24 group=API name=apiuser password=VERYSECUREPASSWORD`

# Install dependencies

## For Ubuntu/Debian

`apt-get install python3-pip`

`pip3 install tikapy argparse`

# Install and configure fail2ban script

`cd /tmp/`

`git clone https://github.com/pincioc/fail2ban_mikrotik.git`

Create  /etc/fail2ban/script folder and save the fail2ban_mikrotik.py script into

`mkdir /etc/fail2ban/script`

`mv /tmp/fail2ban_mikrotik/fail2ban_mikrotik.py /etc/fail2ban/script`

`chmod +x /etc/fail2ban/script/fail2ban_mikrotik.py`

Save action file mtk.conf into /etc/fail2ban/action.d/ folder

`mv /tmp/fail2ban_mikrotik/mtk.conf /etc/fail2ban/action.d/`

Change MIKROTIKIP and VERYSECUREPASSWORD value in the mtk.conf file

Add the action mtk in the jail section  

`action = mtk[list=fail2ban, time="7d 01:00:00"]`


That's all folks
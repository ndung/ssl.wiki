`yum install epel-release`

`yum install httpd mod_ssl`

for CentOS 7:
`yum install python-certbot-apache`

for CentOS 6:
`wget https://dl.eff.org/certbot-auto`

`systemctl start httpd`

for CentOS 7: `sudo certbot --apache -d example.com`

for CentOS 6: `./certbot-auto --apache -d example.com`

in firewalld:

`sudo firewall-cmd --add-service=http`

`sudo firewall-cmd --add-service=https`

`sudo firewall-cmd --runtime-to-permanent`

in iptables:

`sudo iptables -I INPUT -p tcp -m tcp --dport 80 -j ACCEPT`

`sudo iptables -I INPUT -p tcp -m tcp --dport 443 -j ACCEPT`

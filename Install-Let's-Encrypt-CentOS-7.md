`yum install epel-release`

`yum install httpd mod_ssl python-certbot-apache`

`systemctl start httpd`

in firewalld:

`sudo firewall-cmd --add-service=http`

`sudo firewall-cmd --add-service=https`

`sudo firewall-cmd --runtime-to-permanent`

in iptables:

`sudo iptables -I INPUT -p tcp -m tcp --dport 80 -j ACCEPT`

`sudo iptables -I INPUT -p tcp -m tcp --dport 443 -j ACCEPT`

`sudo certbot --apache -d example.com`
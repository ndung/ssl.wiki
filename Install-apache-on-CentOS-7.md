## Install apache on CentOS 7
`yum install httpd`

within the /etc/httpd/conf.d directory, create vhost.conf:

    <VirtualHost *:80>
        ServerAdmin webmaster@example.com
        ServerName example.com
        ServerAlias www.example.com
        DocumentRoot /var/www/html/
        ErrorLog /var/log/httpd/example.com/logs/error.log
        CustomLog /var/log/httpd/example.com/logs/access.log combined
    </VirtualHost>


`systemctl enable httpd.service`

`systemctl restart httpd.service`

`firewall-cmd --add-service=http --permanent && sudo firewall-cmd --add-service=https --permanent`

`systemctl restart firewalld`
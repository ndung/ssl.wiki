`yum install httpd-devel apr apr-devel apr-util apr-util-devel gcc gcc-c++ make autoconf libtool`

`wget http://www.us.apache.org/dist/tomcat/tomcat-connectors/jk/tomcat-connectors-1.2.43-src.tar.gz`

`tar -xvzf tomcat-connectors-1.2.43-src.tar.gz`

`cd tomcat-connectors-1.2.43-src/native`

`./configure --with-apxs=/usr/sbin/apxs` or `./configure --with-apxs=/usr/sbin/apxs --enable-api-compatibility` or `./configure --with-apxs=/usr/bin/apxs`

`make`

`libtool --finish /usr/lib64/httpd/modules`

`make install`

within the /etc/httpd/conf.d directory, create mod_jk.conf:
 
    LoadModule jk_module "/etc/httpd/modules/mod_jk.so"
    JkWorkersFile /etc/httpd/conf/workers.properties
    JkShmFile     /var/run/httpd/mod_jk.shm
    JkLogFile     /var/log/httpd/mod_jk.log
    JkLogLevel    info
    JkLogStampFormat "[%a %b %d %H:%M:%S %Y] 

`mkdir -p /var/run/mod_jk`

`chown apache:apache /var/run/mod_jk`

within the /etc/httpd/conf directory, create workers.properties:

    workers.apache_log=/var/log/httpd
    worker.list=app1Worker
    worker.stat1.type=status 
    worker.app1Worker.type=ajp13
    worker.app1Worker.host=localhost
    worker.app1Worker.port=8009

within the /etc/httpd/conf.d directory, edit vhost.conf:

    <VirtualHost *:80>
        ServerAdmin webmaster@example.com
        ServerName example.com
        Redirect / https://example.com/
    </VirtualHost>
    
    NameVirtualHost *:443
    <VirtualHost *:443>
        ServerAdmin webmaster@example.com
        ServerName example.com
        ServerAlias example.com
        JkMount /* app1Worker
        ErrorLog /var/log/httpd/example.com-ssl_error_log
        CustomLog /var/log/httpd/example.com-ssl_access_log common
        SSLEngine on
        SSLCertificateFile /etc/letsencrypt/live/example.com/cert.pem
        SSLCertificateKeyFile /etc/letsencrypt/live/example.com/privkey.pem
        SSLCertificateChainFile /etc/letsencrypt/live/example.com/chain.pem
        SSLProtocol All -SSLv2 -SSLv3
        SSLHonorCipherOrder on
        SSLCipherSuite SSLCipherSuite "EECDH+ECDSA+AESGCM EECDH+aRSA+AESGCM EECDH+ECDSA+SHA384 EECDH+ECDSA+SHA256 EECDH+aRSA+SHA384 EECDH+aRSA+SHA256 EECDH+aRSA+RC4 EECDH EDH+aRSA !RC4 !aNULL !eNULL !LOW !3DES !MD5 !EXP !PSK !SRP !DSS"
    </VirtualHost>

`sudo firewall-cmd --zone=public --permanent --add-port=8009/tcp`

`setenforce 0`

`systemctl restart httpd.service`
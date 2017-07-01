Uygulamaya gelen isteklerin Apache Web Server ile karşılanıp, proxy aracılığıyla Apache Tomcat Server'lara dağıtılabilmesi için aşağıdaki işlemler yapılmalıdır.

### 1. Apache Web Server Kurulumu

   Çalıştırılması gereken komutlar :
- `apt-get update`
- `apt-get install apache2`
- `a2enmod proxy_ajp proxy_balancer`
- `htpasswd -cb /etc/apache2/.htpasswd admin password`
Apache Web Server'a ait konfigürasyon dosyasında gereken
değişiklikleri yapmak için herhangi bir text editör ile
görüntüleyin. Örnek :
- `nano /etc/apache2/httpd.conf`

Aşağıdaki kodu kopyalayıp yapıştırın
```
ServerName localhost

<VirtualHost *:80>
#  ServerName 146.185.66.27
#  Redirect permanent / https://store.imonacloud.com/
RewriteEngine On
# This will enable the Rewrite capabilities

RewriteCond %{HTTPS} !=on
# This checks to make sure the connection is not already HTTPS

RewriteRule ^/?(.*) https://%{SERVER_NAME}/$1 [R,L]
</VirtualHost>

<VirtualHost *:443>
        <Location /balancer-manager>
                SetHandler balancer-manager
                AuthType Basic
                AuthName "Balancer Manager"
                AuthUserFile "/etc/apache2/.htpasswd"
                Require valid-user
        </Location>

        <Proxy balancer://imonaCluster>
                BalancerMember ajp://146.185.66.31:8011 route=imona1 loadfactor=1
                BalancerMember ajp://146.185.66.61:8012 route=imona2 loadfactor=1

                ProxySet lbmethod=bybusyness
                ProxySet stickysession=JSESSIONID


                Order Deny,Allow
                Deny from none
                Allow from all
        </Proxy>

        ProxyPass /balancer-manager !
        ProxyPass / balancer://imonaCluster/
        ProxyPassReverse / balancer://imonaCluster/
        ProxyPreserveHost on

        SSLEngine on
        SSLCertificateFile /etc/apache2/ssl/public.crt
        SSLCertificateKeyFile /etc/apache2/ssl/private.key
        SSLCACertificateFile /etc/apache2/ssl/intermediate.crt
</VirtualHost>
```

- **tomcat_ip** : eklenen tomcat server'ın kurulduğu makinanın ip adresi
- **tomcat_ajp_port** : tomcat server ile web server'ın ajp protokolü ile haberleşeceği port adresi. Her eklenen makina için port farklı olmalıdır. Birer birer artırılması tavsiye olunur
- **tomcat_name** : tomcat server'ın `conf/server.xml` dosyasında belirlenen isim. Isimlendirmenin `imona[i]` şeklinde yapılması tavsiye edilir. "i" değişkeni her makina için bir artırılmalıdır.
- SSL sertifikası yüklenecekse `SSLEngine on` ve sonrasında, `SSLCertificateFile`, `SSLCertificateKeyFile`, `SSLCACertificateFile` tanımlamalarının yapılması ve gerekli dosyaların doğru dizinlerinin verilmesi gerekmektedir. Gerekli dosyalar projenin altında `/imona-persistent/src/main/resources/apache-conf-ssl-files` dizininde bulunabilir. SSL ayarlaması yaptıktan sonra eğer private key için bir şire tanımlanmış ise (imona platformu için imona9602 olarak tanımlanmıştır) Apache Web Server her başlatılırken bu şifre sorulacaktır.
- `Control+X` tuşu ile çıkış yapın.
- `service apache2 restart`

### 2. Apache Tomcat Kurulumu

- `cd /home/`
- `wget http://ftp.itu.edu.tr/Mirror/Apache/tomcat/tomcat-7/v7.0.29/bin/apache-tomcat-7.0.29.tar.gz`
- `tar -xvf apache-tomcat-7.0.29.tar.gz`
- `mv apache-tomcat-7.0.29 /usr/local/share/tomcat`
- `rm /usr/local/share/tomcat/bin/*.bat`
- `nano /usr/local/share/tomcat/conf/tomcat-users.xml`
```
<role rolename="manager-gui" />
<user username="admin" password="password" roles="manager-gui"/>
```
- `nano /usr/local/tomcat7/conf/server.xml`  

Aşağıdaki satırları bulup değiştirin:
```
<!-- Define an AJP 1.3 Connector on port 8009 -->
<Connector port="8009" protocol="AJP/1.3" redirectPort="8443" />
```
->
```
<!-- Define an AJP 1.3 Connector on port 8009 -->
<Connector port="tomcat_ajp_port" protocol="AJP/1.3" redirectPort="8443" />
```
ve
```
<!-- You should set jvmRoute to support load-balancing via AJP ie : <Engine name="Catalina" defaultHost="localhost" jvmRoute="jvm1"> -->
<Engine name="Catalina" defaultHost="localhost">
```
->
```
<!-- You should set jvmRoute to support load-balancing via AJP ie : <Engine name="Catalina" defaultHost="localhost" jvmRoute="jvm1"> -->
<Engine name="Catalina" defaultHost="localhost" jvmRoute="tomcat_name">
```

Apache Tomcat Server'ı başlatmak ve durdurmak için gereken komutlar :

- `/usr/local/share/tomcat/bin/startup.sh`
- `/usr/local/share/tomcat/bin/shutdown.sh`


Apache Web Server'ı başlatmak ve durdurmak için gereken komutlar :

- `service apache2 stop`
- `service apache2 start`
- `service apache2 restart`
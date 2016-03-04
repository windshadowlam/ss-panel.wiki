### Step 0 Clean install Centos 6, Network setup, and connected to internet

connect to your server
```
ssh root@your.server
```
### Step 1 Install [Vestacp Panel](https://vestacp.com/#install) 

```
curl -O http://vestacp.com/pub/vst-install.sh
bash vst-install.sh --nginx no --apache yes --phpfpm no --vsftpd yes --proftpd no --exim yes --dovecot yes --spamassassin yes --clamav yes --named yes --iptables yes --fail2ban yes --mysql yes --postgresql no --remi yes --quota yes --hostname ctrl2.acgapp.moe --email email@your.domain --password y0uRP@5SD0@rD
```

Press y to start install

### Step 2 Update the PHP Version to 5.5 above
```
rpm -Uvh https://dl.fedoraproject.org/pub/epel/epel-release-latest-6.noarch.rpm
rpm -Uvh https://mirror.webtatic.com/yum/el6/latest.rpm
yum install -y yum-plugin-replace
yum replace php-common --replace-with=php55w-common
yum install -y php55w php55w-opcache
```

### Step 3 Install addition components

```
yum install -y nano wget screen git
wget http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm
yum -y install redis
service  redis  start
chkconfig redis on
``` 

### Step 4 Clone the [ACGSS Panel](https://github.com/windshadowlam/ss-panel)
```
git clone https://github.com/windshadowlam/ss-panel
```

### Step 5 Change root Dir of the web
```
nano /home/admin/conf/web/httpd.conf
```

add /public after DocumentRoot, So:

```
DocumentRoot /home/admin/web/your.domain.tld/public_html/public
```

### Step 6： Follow the [Install guide Step 1](https://github.com/windshadowlam/ss-panel/blob/master/README.md#step-1)
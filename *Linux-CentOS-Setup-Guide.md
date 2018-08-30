* [change ssh port](https://sg.godaddy.com/zh/help/linux-ssh-7306)

```
CentOS 7
wget -O /etc/yum.repos.d/CentOS-Base.repo http://mirrors.aliyun.com/repo/Centos-7.repo
之后运行yum makecache生成缓存
```

```
vi /etc/ssh/sshd_config
---
Port 
ClientAliveInterval 30
ClientAliveCountMax 86400
---
service sshd restart
```

* [Update CentOS](https://www.centos.org/docs/5/html/yum/sn-updating-your-system.html)

```
rpm --query centos-release
yum update
rpm --query centos-release
```
* [Install JDK](https://www.digitalocean.com/community/tutorials/how-to-install-java-on-centos-and-fedora#install-oracle-java-8)

```
cd ~
wget --no-cookies --no-check-certificate --header "Cookie: gpw_e24=http%3A%2F%2Fwww.oracle.com%2F; oraclelicense=accept-securebackup-cookie" "http://download.oracle.com/otn-pub/java/jdk/8u181-b13/96a7b8442fe848ef90c96a2fad6ed6d1/jdk-8u181-linux-x64.rpm"
yum localinstall jdk-8u181-linux-x64.rpm
echo "export JAVA_HOME=/usr/java/default" > /etc/profile.d/java.sh
```
* [Install Maven]()

```
cd ~
wget http://apache.mirrors.tds.net/maven/maven-3/3.5.4/binaries/apache-maven-3.5.4-bin.tar.gz
tar -zxvf apache-maven-3.5.4-bin.tar.gz -C /opt/
mv /opt/apache-maven-3.5.4/ /opt/maven
vi /etc/profile.d/maven.sh
---
export M2_HOME=/opt/maven
export M2=$M2_HOME/bin
PATH=$M2:$PATH
```
* [Install Nginx]()

```
yum install nginx
service nginx start
```
* [Git]()

```
yum install git
```
* [Install Jenkins](https://www.vultr.com/docs/how-to-install-jenkins-on-centos-7)

```
wget -O /etc/yum.repos.d/jenkins.repo http://pkg.jenkins-ci.org/redhat-stable/jenkins.repo
rpm --import http://pkg.jenkins-ci.org/redhat-stable/jenkins-ci.org.key
yum install jenkins
/etc/sysconfig/jenkins add JENKINS_ARGS="--prefix=/jenkins" -- 如果需要配置web path
config jenkins from web, "Configure System" -> "Jenkins Location" -- 如果需要配置web path
---
visudo # change wheel to NOPASS
usermod -aG wheel jenkins # add jenkins to group wheel 
---
service jenkins start
```

config jenkins
no password clone
```
su -s /bin/bash - jenkins # change to jenkins
ssh-keygen -r rsa 
# 添加pub key到git 服务器上
git clone git@xxx.com:xxx/xxx.git # 测试

```

* [Install Mysql](https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-centos-7)

```
wget https://dev.mysql.com/get/mysql57-community-release-el7-11.noarch.rpm

中文乱码解决 - 修改mysql配置文件/etc/my.cnf。

[mysqld]
character-set-server=utf8 
[client]
default-character-set=utf8 
[mysql]
default-character-set=utf8
-

uninstall plugin validate_password;
create database xxx;
create user xxx;
grant all on xxx.* to 'xxx'@'%' identified by 'xxx'; -- run in command line

```
* [Install MariaDB](https://www.digitalocean.com/community/tutorials/how-to-install-mariadb-on-centos-7)

```
yum install mariadb-server
GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY 'password';
```
* [server]

```
mkdir /app
chmod 777 /app

mkdir /appdev
chmod 777 /appdev

#add app-shell jenkins job
adduser stickfit
vi /etc/passwd # change stickfit to nologin
```
* [Hugo](https://gohugo.io/getting-started/quick-start/)

```
wget -O /etc/yum.repos.d/daftaupe-hugo-epel-7.repo https://copr.fedorainfracloud.org/coprs/daftaupe/hugo/repo/epel-7/daftaupe-hugo-epel-7.repo
yum install hugo
nohup hugo server --port=1313 --baseUrl=panxinyang.cn --appendPort=false --buildDrafts &
```

* docker

```
yum install docker

service docker start
chkconfig docker on

vi /etc/docker/daemon.json
{
  "registry-mirrors": ["https://dhq9bx4f.mirror.aliyuncs.com"]
}

systemctl daemon-reload
systemctl restart docker
```

* nexus docker

```
# 把central maven 从public里剔除
```
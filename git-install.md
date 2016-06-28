git install
---

・lib
```
yum -y install curl-devel expat-devel gettext-devel openssl-devel zlib-devel
```
・install
```
cd /usr/local/src
wget https://github.com/git/git/archive/master.tar.gz
tar zxvf master.tar.gz
cd master
make configure
./configure --prefix=/usr
make all
make install
```
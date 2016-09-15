# install
※centos7前提  
***BIOSの設定で、仮想化機能をEnableにしておく事***
```
yum install -y http://rdo.fedorapeople.org/rdo-release.rpm
```
```
yum install -y openstack-packstack
```
※Pythonのバージョンが足りない場合
```
yum install -y libtool 
curl -O https://www.python.org/ftp/python/2.7.6/Python-2.7.6.tgz
tar zxf Python-2.7.6.tgz
cd Python-2.7.6
./configure
make && make altinstall
mv /usr/bin/python /usr/bin/python.old
cp /usr/local/src/Python-2.7.6/python /usr/bin/python

vi /usr/bin/yum
#!/usr/bin/python2.6

```

conf作成
```
packstack --gen-answer-file=answer.conf
```
```
vi answer.conf
※IPアドレスがホスト機の物であれば特に変更無し
```
```
packstack --answer-file=answer.conf
```

※インストールが完了したら下のようなメッセージ  
```
Additional information:
 * Time synchronization installation was skipped. Please note that unsynchronized time on server instances might be problem for some OpenStack components.
 * Warning: NetworkManager is active on 10.10.17.157. OpenStack networking currently does not work on systems that have the Network Manager service enabled.
 * File /root/keystonerc_admin has been created on OpenStack client host 10.10.17.157. To use the command line tools you need to source the file.
 * To access the OpenStack Dashboard browse to http://10.10.17.157/dashboard .
Please, find your login credentials stored in the keystonerc_admin in your home directory.
 * To use Nagios, browse to http://10.10.17.157/nagios username: nagiosadmin, password: e140084e7a344f1a
 * Because of the kernel update the host 10.10.17.157 requires reboot.
 * The installation log file is available at: /var/tmp/packstack/20160223-204907-Yap2bY/openstack-setup.log
 * The generated manifests are available at: /var/tmp/packstack/20160223-204907-Yap2bY/manifests

```
ダッシュボード  
```
http://10.10.17.157/dashboard/
user:admin
pass:/root/keystonerc_admin
```

ネットワークの設定
```
※eth０に当たるネットワーク
vi /etc/sysconfig/network-scripts/enp5s0
NAME=enp5s0
UUID=2d0256fc-ce99-476f-bef4-43ae1c5d9e08
DEVICE=enp5s0
TYPE=OVSPort
DEVICETYPE=ovs
OVS_BRIDGE=br-ex
ONBOOT=yes

※openstack用ブリッジネットワーク
vi /etc/sysconfig/network-scripts/ifcfg-br-ex
DEVICE=br-ex
DEVICETYPE=ovs
TYPE=OVSBridge
BOOTPROTO=static
IPADDR=10.10.17.157
NETMASK=255.255.255.0
GATEWAY=10.10.17.1
DNS=192.168.1.1
ONBOOT=yes
NM_CONTROLLED=no


```

エンコード対応  
```
vi /usr/lib64/python2.7/site-packages/sitecustomize.py

import sys
sys.setdefaultencoding('utf-8')

```

centos6イメージ
```
http://cloud.centos.org/centos/6/images/CentOS-6-x86_64-GenericCloud-1601.qcow2c
```

```
PrivateNetworkを付けて延々とOSが起動しないかもしれない
```

```
DNSサーバーはネットワーク設定時に追加する。(Private/Public両方を推奨)
```

# 配下ノードを増やす  

親ノードで下記を実施
```
vi /usr/local/src/answer.conf

# List the servers on which to install the Compute service.
CONFIG_COMPUTE_HOSTS=10.10.17.157,10.10.17.160


packstack --answer-file=/usr/local/src/answer.conf

```
子ノードで下記を実施後、再起動  
```
vi /etc/nova/nova.conf
libvirt_type=qemu
```

下記エラーとなった場合は、ネットワーク設定がデフォルトとかぶっている為な可能性が大なので
別の名前で作り直し。
```
ERROR : Error appeared during Puppet run: 10.10.17.157_provision_demo.pp
Error: did not get expected message on subnet creation, got
You will find full trace in log /var/tmp/packstack/20160224-220753-HkeeVT/manifests/10.10.17.157_provision_demo.pp.log
Please check log file /var/tmp/packstack/20160224-220753-HkeeVT/openstack-setup.log for more information
Additional information:
 * Time synchronization installation was skipped. Please note that unsynchronized time on server instances might be problem for some OpenStack components.
 * Warning: NetworkManager is active on 10.10.17.157, 10.10.17.160. OpenStack networking currently does not work on systems that have the Network Manager service enabled.
 * File /root/keystonerc_admin has been created on OpenStack client host 10.10.17.157. To use the command line tools you need to source the file.
 * To access the OpenStack Dashboard browse to http://10.10.17.157/dashboard .
Please, find your login credentials stored in the keystonerc_admin in your home directory.
 * To use Nagios, browse to http://10.10.17.157/nagios username: nagiosadmin, password: fe63143d72d24e99
[root@openstack src]# less /var/tmp/packstack/20160224-220753-HkeeVT/manifests/10.10.17.157_provision_demo.pp.log
```

CLIで操作する際は、下記コマンドを使用

```
export /root/keystonerc_admin
```

cinderのボリューム設定
```
vi /usr/local/src/answer.conf
CONFIG_CINDER_VOLUMES_SIZE=20G
```

イメージの作成(rootユーザーでのログインや、ディスクパーティションの拡張など)
```
基本的には、openstackクラウドインテグレーションの2.5章を見ればOK
kvmが動作する環境で下記を実施
yum install -y qemu-kvm libvirt virt-manager virt-install libguestfs-tools

git clone https://github.com/josug-book1-materials/mkimages.git
cd mkimages/
sh 02_create-centos6-image.sh
virsh console centos6
vi centos6-ks.cfg
sed -i -e 's/^ssh_pwauth:   0$/ssh_pwauth:   1/' /etc/cloud/cloud.cfg
nameserver 192.168.1.1
sh 03_modify-qcow2.sh
作成されたイメージをopenstackに転送
```
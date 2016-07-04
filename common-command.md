tar
---
圧縮
```
tar zcvf /tmp/log.tar.gz /var/www/log
```
解凍
```
tar zxvf /tmp/log.tar.gz
```
ユーザー権限関係
---
```
usermod -aG usr group
```
DB関係
---
export
```
/usr/bin/mysqldump -udev -p aaa > ./0717_backup
--no-data
```
import
```
mysql -uroot -p aaa< backup.dump
```
ユーザー作成
```
grant all privileges on *.* to mtos@localhost identified by 'mtos' with grant option;
```
```
・mysql5.7.7限定 jsonの取り扱い
SELECT jsn_extract(remarks, '$.lv') FROM test;
・DATE_FORMAT
-- %Y：年（4桁） %m：月（0埋め） %d：日（0埋め）
SELECT DATE_FORMAT('20100101', '%Y%m%d') -- 2010/01/01
-- %y：年（2桁） %c：月（0埋めなし） %e：日（0埋めなし）
SELECT DATE_FORMAT('20100101', '%y/%c/%e') -- 10/1/1
-- %H：時間（0埋めの24時間） %i：分 %S：秒
SELECT DATE_FORMAT('2010-01-01 23:01:01', '%H:%i:%S') -- 23:01:01
SELECT DATE_FORMAT('2010-01-01 01:01:01', '%H:%i:%S') -- 01:01:01
-- %k：時間（0埋めなしの24時間） %s：秒
SELECT DATE_FORMAT('2010-01-01 23:01:01', '%k:%i:%s') -- 23:01:01
SELECT DATE_FORMAT('2010-01-01 01:01:01', '%k:%i:%s') -- 1:01:01
-- %h：時間（0埋めの12時間）
SELECT DATE_FORMAT('2010-01-01 23:01:01', '%h:%i:%S') -- 11:01:01
SELECT DATE_FORMAT('2010-01-01 01:01:01', '%h:%i:%S') -- 01:01:01
マニュアルを見る限り、分と秒は0埋めなしのフォーマットが出来ないようです。
```

svn
---
export
```
/usr/local/svn/bin/svnadmin dump /var/svn/repo/ > /var/tmp/test.dump
```
import
```
mkdir /var/svn/repo/
svnadmin create /var/svn/repo/
svnadmin load /var/svn/repo/ < /tmp/test.dump
```

tcpdump
---
```
# -i に eth0 とか指定したり any で全部
# -n で逆引きしない
# あとは適当に and と or で色々指定
tcpdump -i eth0 -n port 80 and icmp and not vrrp
```
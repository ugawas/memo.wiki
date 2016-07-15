bundleからインストールしたディレクトリ内で実行する事を想定。

ココがすごく参考になる！
```
http://knife-zero.github.io/20_getting_started-ja/
```

##### 対象へのchef導入
---
```
bundle knife-zero exec bootstrap 192.168.33.10
```

#### 雛形作成
---
```
bundle exec knife solo init .
```
##### cookbook作成
---
```
bundle knife cookbook create test -o cookbooks
```

##### 対象へのsshコマンド実行
---
```
bundle knife ssh "host:*" hostname -a knife-zero.host

複数の場合(パス入力があるとオプションでパスワードを入力しないと上手くいかない)
bundle exec knife ssh "name:*" "hostname" -a knife_zero.host -x root -P vagrant
```
##### 対象へのプロビジョニング
---
-Wはdry run
```
bundle exec knife zero apply "name:cheflocal" -W -r @cookbooks/msalocal/recipes/default.rb  -a knife_zero.host
とか
bundle exec knife zero bootstarp 192.168.33.10 -W -r msalocal:default
※レシピを直接指定できるからこれが妥当か・・？
bundle exec knife zero bootstrap 192.168.33.10  -W -r msalocal --overwrite
bundle exec knife zero bootstrap 192.168.33.11 -P vagrant -r msalocal --overwrite

vagrantはeth0が10.0.0.25になっているため、ohaiからipがとって来れないが、knife_zeroを使用していれば以下のパラメーターで取得できる。
bundle exec knife ssh "name:*" "ifconfig" -a knife_zero.host -P vagrant
```
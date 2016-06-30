ohaiに登録されているAtt ipaddressはeth0を見ているため
vagrant間で使用すると、10.10.*が登録されてしまう。

knife-zeroの最新であれば、knife-zero.hostを-aオプションで使用できる。

```
bundle exec knife ssh 'name:*' -a knife_zero.host
```

参考サイト
```
http://blog.chopschips.net/blog/2015/08/25/vagrant-knife-zero-best-practice/#Attributeのタイプ
```

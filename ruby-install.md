#### ruby install
---
```
yum -y groupinstall "Development Tools"
yum -y install git openssl-devel readline-devel zlib-devel
```
```
cd /root
```
```
ruby_install(){
  RUBY_VER=$1
  git clone git://github.com/sstephenson/rbenv.git .rbenv
  echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile
  echo 'eval "$(rbenv init -)"' >> ~/.bash_profile
  git clone git://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
  source ~/.bash_profile
  rbenv install -l #view ruby versions
  CONFIGURE_OPTS="--disable-install-rdoc"  rbenv install ${RUBY_VER}
  rbenv versions
  rbenv global ${RUBY_VER}
  gem install bundle
}
```
```
ruby_install 2.2.5
```

#### rails install

```

```
```
vi Gemfile
```
```
source "https://rubygems.org"

gem 'chef'
gem 'knife-solo'

```
```
bundle install --path vendor/bundle
```

#### 参考サイト様
---
```
http://qiita.com/Esfahan/items/1a497fe75405561ef433
```
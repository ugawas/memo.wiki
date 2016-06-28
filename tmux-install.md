・bashrcの設定
　※tmuxに関わらず行う。
```
vi .bashrc
export TERM=xterm-256color
上は微妙。puttyであれば下をterminaltypeに設定
xterm-256color
```
・各サーバーへ、可能であれば以下のライブラリをインストール
```
yum install ncurses-term
```

・libevent
```
wget https://github.com/libevent/libevent/releases/download/release-2.0.22-stable/libevent-2.0.22-stable.tar.gz
tar zxvf libevent-2.0.22-stable.tar.gz
cd libevent-2.0.22-stable
./configure
make
make install
```
・tmux
```
yum install ncurses-devel 
```
```
echo "/usr/local/lib" > /etc/ld.so.conf.d/libevent.conf
ldconfig
```
```
ln -s /usr/local/lib/libevent-2.0.so.5 /usr/lib64/libevent-2.0.so.5
```
```
git clone https://github.com/tmux/tmux.git
cd tmux
sh autogen.sh
./configure
make
make install
```
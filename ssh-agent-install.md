# start
eval `ssh-agent`

# add
ssh-add 

# kill
ssh-agent -k

# 接続先で使いまわす場合
ssh -A
su -p
sudo -E
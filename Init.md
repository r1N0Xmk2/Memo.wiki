## Install shadowsocks
https://github.com/shadowsocks/shadowsocks/wiki/Shadowsocks-%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E
```bash
apt-get install python-pip
pip install shadowsocks
sslocal -c ~/tradesparq/memo/efmoe.json
https://github.com/shadowsocks/shadowsocks/wiki/Using-Shadowsocks-with-Command-Line-Tools
```

## shadowsocks docker 
```

myss:
  image: vimagick/shadowsocks-libev
  command: ss-local -s [ss-ip] -p [ss-port] -b 0.0.0.0 -l 2080 -k [pw] -m [encryption]
  ports:
    - "2080:2080"
  restart: always
```
##Install Github
```
sudo apt-get install git
```

##Set root password
```
 sudo passwd
```

##oh-my-zsh
```
sudo apt-get install zsh
sh -c "$(curl -fsSL https://raw.github.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"
```
##oh-my-fish
```
sudo apt-add-repository ppa:fish-shell/release-2
sudo apt-get update
sudo apt-get install fish

curl -L https://github.com/oh-my-fish/oh-my-fish/raw/master/bin/install | fish
chsh -s `which fish`
```
### set fish export
edit `~/.config/fish/config.fish`
```
# so our brew install override the commands from the system
set PATH /usr/local/bin $PATH

# colon separated list of places were one might find go source code or installed packages
# first path is used for package installation
set -x GOPATH $HOME/Development/go

# So we can run go commands and go programs we have compiled ourselves
set -x PATH $PATH /usr/local/go/bin $GOPATH/bin
```

##install docker
```
https://docs.docker.com/installation/ubuntulinux/
sudo usermod -aG docker r1n0
```
##install redis
```
http://redis.io/topics/quickstart
```
##capslock to ctrl
```
setxkbmap -layout us -option ctrl:nocaps
```
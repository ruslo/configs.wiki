### ZSH

#### Ubuntu Linux

```bash
[gitenv]> sudo apt-get -y install zsh
[gitenv]> git submodule update --init ./oh-my-zsh # init submodule
[gitenv]> (cd oh-my-zsh/ && git checkout master && git pull) # update to latest version
[gitenv]> chsh --shell /bin/zsh
# Logout/login now!
```

#### OS X

```bash
[gitenv]> chsh -s /bin/zsh
```
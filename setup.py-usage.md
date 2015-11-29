### ZSH

#### Ubuntu Linux

```bash
> sudo apt-get -y install zsh
```

#### Cygwin
* http://superuser.com/a/919879/252568

### ZSH config

```bash
[gitenv]> git submodule update --init ./oh-my-zsh ./configs # init submodules
[gitenv]> (cd oh-my-zsh/ && git checkout master && git pull) # update to latest version
[gitenv]> (cd configs/ && git checkout master && git pull) # update to latest version
[gitenv]> ./configs/setup.py --gitenv-root "`pwd`"
[gitenv]> chsh -s /bin/zsh
# Logout/login now!
# Just openning new console may not be enough
[gitenv]> echo $SHELL
/bin/zsh
```
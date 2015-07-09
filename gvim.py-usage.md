# Starting windows version of gvim from cygwin
* Check program files path on cygwin:
```bash
> echo ${PROGRAMFILES}
C:\Program Files (x86)
```
* Check cygwin can detect `cmd.exe`:
```bash
> which cmd
/cygdrive/c/Windows/system32/cmd
```
* Install native windows gvim version from http://www.vim.org/ to `${PROGRAMFILES}\Vim`. In this example: `C:\Program Files (x86)\Vim`.
* Note that windows gvim use `%HOME%\_vimrc` (and `%HOME%\_vsvimrc` for [vsvim](http://visualstudiogallery.msdn.microsoft.com/59ca71b3-a4a3-46ca-8fe1-0e90e3f79329)). Update `HOME` variable in `Control Panel -> System -> Advanced system settings -> Environment Variables...` to use cygwin configs.
* Try it:
```bash
> echo "aaa" > a.txt
> echo "bbb" > b.txt
> gvim.py -d a.txt b.txt
```

# Gvim Mac OS X integration
* Download [macvim](https://github.com/b4winckler/macvim/releases) ([old link](https://github.com/b4winckler/macvim/downloads))
* Install `MacVim.app` to one of the following locations (or specify `VIM_APP_DIR` environment variable, like [mvim script](https://github.com/b4winckler/macvim/blob/master/src/MacVim/mvim)):
 * ~/Applications
 * ~/Applications/vim
 * /Applications
 * /Applications/vim
 * /Applications/Utilities
 * /Applications/Utilities/vim
* Try it:
```bash
> touch x
> gvim.py x
```
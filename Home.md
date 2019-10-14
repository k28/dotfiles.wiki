# Windowsへの導入方法

1. create  symlink on gitbash
```
ln dotfiles/.vimrc _vimrc
ln dotfiles/.gvimrc _gvimrc
ln -s dotfiles/.vim .vim
```

2. update submodule
```
cd dotfiles
git submodule init
git submodule update
```

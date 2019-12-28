# Dotfiles Setup Guide

Config files are placed in bare Git repository. This eliminates the need of tooling, symlinks or other special configuration. Config file structure is preserved exactly as it is originally on the system.

## New repository from scratch

For initial initialization, we need to create the repository and configure a few minor things:

Create new bare Git repository
```sh
git init --bare $HOME/.cfg
```

Add an alias Git command to access our new repository and configure it to use home directory as a working tree. The command below pipes the output to `.zshrc` but feel free to adjust for your prefered shell.
```sh
echo "alias config='/usr/bin/git --git-dir=$HOME/.cfg/ --work-tree=$HOME'" >> $HOME/.zshrc
```

Configure our new repo to now show *untracked* files in status. This is useful as our entire home directory is our working tree and we probably don't want to see every single file we have as an untracked one.
```sh
config config --local status.showUntrackedFiles no
```

Afterwards adding configuration to the repository is trivial.
```sh
config status
config add .vimrc
config commit -m "Add vimrc"
config add .bashrc
config commit -m "Add bashrc"
config push
```
## Install on a new system

We'll need to create our alias again:
```sh
alias config='/usr/bin/git --git-dir=$HOME/.cfg/ --work-tree=$HOME'
```

We'll also add `.gitignore` file that will indicate that we should ignore the repo itself.
```sh
echo ".cfg" >> .gitignore
```

Then we should clone the repo itself.
```sh
git clone --bare <repo-url> $HOME/.cfg
```

We need to configure the repo to not show untracked files.
```sh
config config --local status.showUntrackedFiles no
```

And then it's a matter of working with standard Git though we'll do it through our `config` alias.
```sh
config checkout
config status
config add .vimrc
config commit -m "Add vimrc"
```

Inspiration: https://www.atlassian.com/git/tutorials/dotfiles

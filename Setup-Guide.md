> [!WARNING]  
> This wiki is presuming you cloned this dotfile repository in `$HOME/projects`

## Symbolic links

1. .bash_aliases

`ln -s $HOME/projects/dotfiles/.bash_aliases ~/.bash_aliases`

2. .ideavimrc

`ln -s $HOME/projects/dotfiles/android_studio/.ideavimrc ~/.ideavimrc`

3. .gitconfig

`ln -s $HOME/projects/dotfiles/git/.gitconfig ~/.gitconfig`

## APT programs

```
sudo apt install git curl build-essential cmake clangd eslint flameshot gcc jq ninja-build autojump btop flameshot gh eza xclip tldr net-tools dirmngr gpg gawk
```

#### autojump

Faster way to navigate through filesystem

[Oficial Documentation](https://github.com/wting/autojump)

#### btop

Improved htop to monitore computer usage

#### flameshot 

Tool to take screenshots. Very similar to lightshot

#### gh

Github cli tool
[Oficial Documentation](https://cli.github.com/)


## Snap Programs

`sudo snap install diff-so-fancy firefox postman spotify vlc utorrent wps-office`


## Docker

[Oficial Documentation](https://docs.docker.com/engine/install/ubuntu/)

1. Set up Docker's apt repository.

```
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```
2. Install the Docker packages.

`sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`


### [Manage Docker as a non-root user](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user)

1. Create the docker group

`sudo groupadd docker`

2. Add your user to the docker group

`sudo usermod -aG docker $USER`

3. Log out and log back in so that your group membership is re-evaluated or run the following command to activate the changes to groups

`newgrp docker`

4. Verify that you can run docker commands without sudo

`docker ps`


## ASDF

[Oficial Documentation](https://asdf-vm.com/guide/getting-started.html)

### How to install
1. Install dependencies
`sudo apt install curl git dirmngr gpg gawk`

2. Install repository
`git clone https://github.com/asdf-vm/asdf.git ~/.asdf --branch v0.15.0`

3. Add asdf to path

Add the following lines to `~/.bashrc`

```{bash}
. "$HOME/.asdf/asdf.sh"
. "$HOME/.asdf/completions/asdf.bash"
```

### How to use

1. Add a plugin

`asdf plugin add flutter`

2. Update the plugin version

`asdf plugin update --all`
 
3. Install the wanted version

`asdf install flutter 3.22.3`

4. Set local or global version

```{bash}
asdf local flutter 3.22.3    # Set version only the current directory
asdf global flutter 3.22.3   # Set version globally
```

## Neovim

[Oficial Documentation](https://neovim.io/)

### How to install

1. Create symbolic link to `dotfiles/nvim`

`ln -s $HOME/projects/dotfiles/nvim .config/nvim`

2. Install via snap

`sudo snap install nvim`

3. Install VimPlug

[Oficial Documentation](https://github.com/junegunn/vim-plug)

```
sh -c 'curl -fLo "${XDG_DATA_HOME:-$HOME/.local/share}"/nvim/site/autoload/plug.vim --create-dirs \
       https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim'
```

## TMUX

[Oficial Documentation](https://github.com/tmux/tmux/wiki)

1. Install via snap

`sudo snap install tmux`

2. Create symbolic link to `dotfiles/tmux/.tmux.conf`

`ln -s $HOME/projects/dotfiles/tmux/.tmux.conf .tmux.conf`

3. Install Tmux Plugin Manager (TPM)

`git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm`

## fzf

[Oficial Documentation](https://junegunn.github.io/fzf/)

1. Install via git clone

```
git clone --depth 1 https://github.com/junegunn/fzf.git ~/.fzf
~/.fzf/install
```
> [!IMPORTANT]  
> While running the install script, confirm options to update config file, implement autocomplete and commands to enable `ctrl+r` for example

## Ghostty Terminal

[Oficial Documentation](https://ghostty.org/docs)

1. Install zig 0.13

```
asdf plugin add zig
asdf install zig 0.13.0
asdf global zig 0.13.0
```

2. Install dependencies

`sudo apt install libgtk-4-dev libadwaita-1-dev`

3. Clone github repository

```
git clone https://github.com/ghostty-org/ghostty $HOME/.ghostty
cd $HOME/.ghostty
```

4. Install Ghostty system wide 

`sudo zig build -p /usr -Doptimize=ReleaseFast`

> [!IMPORTANT]  
> Is necessary to install system wide to ensure it's possible to access through icon entry point too

5. Add symbolic link to config file

`ln -s $HOME/projects/dotfiles/ghostty/config $HOME/.config/ghostty/config`







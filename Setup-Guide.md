## ASDF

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

### How to use asdf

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




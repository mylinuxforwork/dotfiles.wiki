You can switch between bash and zsh with the ML4W Welcome App.

![image](https://github.com/user-attachments/assets/d93e2803-d14e-47af-9ea2-f6b958eaed2d)

## Customize the .zshrc

The .zshrc is loading the files from folder ~/.config/zshrc in the following order:

* 00-init
* 10-aliases
* 20-customization
* 30-autostart

You can inject a custom file into the loading order. If you want to inject a file after 20-customization, create a file 25-my-additions.

If you want to overwrite a shipped file, copy the file into the subfolder custom. That means if you want to add more plugins from oh-my-posh, copy the file 20-customization into the folder custom with the same file name and make your adjustments.

Your customization is protected from ML4W Updates.

### oh-my-zsh

The zsh configuration is based on oh-my-zsh to manage plugins and oh-my-posh to setup the promt. The following plugins are installed:

```
plugins=(
    git
    sudo
    web-search
    archlinux
    zsh-autosuggestions
    zsh-syntax-highlighting
    fast-syntax-highlighting
    copyfile
    copybuffer
    dirhistory
)
```
### FZF

The keybinding for FZF key is CTRL + R for fuzzy history finder

### oh-my-posh

The promt is based on oh-my-posh and the awesome configuration of the minimal but powerful zen promt by Dreams of Autonomy (https://youtu.be/9U8LCjuQzdc?si=wky5QoR16C26ErR3)

If you want to create your own custom theme save your configuration in ~/.config/ohmyposh and link it like

```
# -----------------------------------------------------
# oh-my-posh promt
# -----------------------------------------------------
# Custom Theme
eval "$(oh-my-posh init zsh --config $HOME/.config/ohmyposh/zen.toml)"
```

You can use any oh-my-posh compatible theme by activating the following line:

```
# Shipped Theme
eval "$(oh-my-posh init zsh --config /usr/share/oh-my-posh/themes/agnoster.omp.json)"
```

### Starship

To use the starship promt instead of oh-my-posh please activate the following line and disable oh-my-posh

```
# -----------------------------------------------------
# Starship promt
# -----------------------------------------------------
eval "$(starship init zsh)"
```
## Customize the .bashrc

The .bashrc is loading the files from folder ~/.config/bashrc in the following order:

* 00-init
* 10-aliases
* 20-customization
* 30-autostart

You can inject a custom file into the loading order. If you want to inject a file after 20-customization, create a file 25-my-additions.

If you want to overwrite a shipped file, copy the file into the subfolder custom. 

Your customization is protected from ML4W Updates.

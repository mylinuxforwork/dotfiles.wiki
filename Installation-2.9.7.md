# Installation

The version 2.9.7 supports Arch and Fedora based distributions. 

> PLEASE NOTE: The version 2.9.7 is still in BETA. Errors can occur. Please report your issues in https://github.com/mylinuxforwork/dotfiles/issues

## Arch Linux (based)
```
bash <(curl -s https://raw.githubusercontent.com/mylinuxforwork/dotfiles/main/setup-arch.sh)
```

## Fedoro Linux (based)
```
bash <(curl -s https://raw.githubusercontent.com/mylinuxforwork/dotfiles/main/setup-fedora.sh)
```

## Dependencies
The installation script will try to install all required packages for you. If something is not working in the configuration, please check that the following packages are installed.
- Hyprland 0.45.1 or higher (https://github.com/hyprwm/Hyprland)
- AGS 2.0.1 or higher (https://github.com/aylur/ags)

## Installation in a KVM Virtual machine
Please note that the installation in a virtual machine can fail do to a bug in Hyprland Aquamarine. Please follow the issue here:

- https://github.com/hyprwm/aquamarine/issues/109
- https://github.com/hyprwm/aquamarine/issues/110



# Installation Log

The installer will create an installation log file in .ml4w-hyprland/log 
Please share this file in case of issues with the installer script.


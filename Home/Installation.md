![screenshot_01062024_140710](uploads/69c4b9363536f5e5199e5d0eefe58143/screenshot_01062024_140710.png)

## Before you start

**PLEASE BACKUP YOUR EXISTING .config FOLDER WITH YOUR DOTFILES BEFORE STARTING THE SCRIPTS FOR INITIAL INSTALLTION.**

The installation script will create a backups from configurations of your .config folder that will be overwritten from the installation procedure and previous ML4W Dotfiles installation.

If possible, please create a snapshot of your current system if snapper or Timeshift is installed and available.

## Installation (Recommended)

The easiest way is to use the setup.sh script. The script will download all files from GitHub and start the installation.

Just copy/enter the following command into your terminal.

```
bash <(curl -s https://raw.githubusercontent.com/mylinuxforwork/dotfiles/main/setup.sh)
```

The script will ask you to decide between the latest main release (tested) or the rolling release (including the latest commits).

## Installation with GIT

Alternatively you can install with GIT (not recommended).

You can install the dotfiles by cloning the latest version (rolling release):

```
# 1.) Change into your Downloads folder (create the folder if not available)
cd ~/Downloads

# 2.) Clone the dotfiles repository into the Downloads folder
git clone --depth=1 https://github.com/mylinuxforwork/dotfiles.git

# 3.) Change into the dotfiles folder
cd dotfiles

# 4.) Start the installation
./install.sh

```
## Wallpaper with hyprpaper and Pywal (swww optional supported)

Included is a pywal configuration that changes the color scheme based on a randomly selected wallpaper. With the key binding <kbd>SUPER</kbd> + <kbd>SHIFT</kbd> + <kbd>W</kbd> you can change the wallpaper stored in the folder ~/wallpaper/. 

> Please make sure I don't have a space in the file name. Pywal will then not be able to generate the color scheme.

<kbd>SUPER</kbd> + <kbd>CTRL</kbd> + <kbd>W</kbd> opens waypaper with thumbnails of installed wallpapers in ~/wallpaper/ for your individual selection. 

![image](uploads/9bd2b0f8abe330c4d49cd4866e112c65/image.png)

In waypaper you can select a wallpaper from any folder of your system.

The default wallpaper engine is hyprpaper. But you can optionally install swww manually and switch in the ML4W Dotfiles Settings app from hyprpaper to swww.
Open the ML4W Dotfiles Settings app and select the tab system. At the top you can find the Wallpaper Engine Selector.

> PLEASE NOTE: A logout and login is required to activate the new wallpaper application.

The hyprpaper engine uses a template stored in dotfiles/.settings/hyprpaper.tpl You can add additional configurations there. The WALLPAPER placeholder will be replaced with the current wallpaper.

## Wallpaper Automation

You can activate an automated wallpaper change with the key binding <kbd>SUPER</kbd> + <kbd>ALT</kbd> + <kbd>W</kbd>. The automated wallpaper process can be stopped with the same key binindg.

The delay time in seconds between the wallpaper change (default 60 seconds) can be set in ~/.config/ml4w/settings/wallpaper-automation.sh

## Wallpaper Effects

You can enable wallpaper effects to completely change the visualization of your selected wallpaper. Right click on the wallpaper icon in waybar will open a menu to select the wallpaper effect.

[![Screenshot](uploads/c44be34b943a84577b7e25498c1ad49d/screenshot-wallpaper-effects.png)](uploads/c44be34b943a84577b7e25498c1ad49d/screenshot-wallpaper-effects.png)

You can add you own effects in the folder /dotfiles/hypr/effects/wallpaper

You can execute multiple magick commands. $wallpaper is the selected wallpaper, $used_wallpaper the executed wallpaper.

```
magick $wallpaper -negate $used_wallpaper
magick $used_wallpaper -brightness-contrast -20% $used_wallpaper
```

## Wallpaper Cache

Generated versions of a wallpaper will be cached in the folder ~/.cache/ml4w-wallpaper-generated

This will speed up the switch between wallpapers if cached files exist. 

> The Wallpaper cache is activated by default. Please note that the generated images will result in used disk space. Please monitor your disk space on smaller hard drives.

You can disable the cache in the ML4W Settings App.

You can clear the cache in the ML4W Settings App or with 

```
~/.config/hypr/scripts/wallpaper.sh clearcache
```

You can regenerate the version of the current wallpaper with

```
~/.config/hypr/scripts/wallpaper.sh regenerate
```

## Wallpaper for sddm

You can set the current used wallpaper as background image for the display manager sddm by using the shown function in the ML4W Welcome App:

![sddm-wallpaper](uploads/775aa25a814cf9863cb930c1edb673c2/sddm-wallpaper.png)
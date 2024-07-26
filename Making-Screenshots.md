The ML4W Dotfiles are shipped with grimblast. You can open the screenshot menu with SUPER + PRINT

Please follow the screenshot wizzard.

![image](https://github.com/user-attachments/assets/9086246c-0ae3-40d1-a633-10855ae0b043)

## Change the screenshot directory

By default screenshots will be stored in the $HOME/Pictures directory. 

To change the screenshot directory please open the file ~/.config/user-dirs.dirs and add the variable XDG_SCREENSHOTS_DIR at the end:

```
XDG_DESKTOP_DIR="$HOME/Desktop"
XDG_DOWNLOAD_DIR="$HOME/Downloads"
XDG_TEMPLATES_DIR="$HOME/Templates"
XDG_PUBLICSHARE_DIR="$HOME/Public"
XDG_DOCUMENTS_DIR="$HOME/Documents"
XDG_MUSIC_DIR="$HOME/Music"
XDG_PICTURES_DIR="$HOME/Pictures"
XDG_VIDEOS_DIR="$HOME/Videos"
XDG_SCREENSHOTS_DIR="$HOME/Pictures/screenshots"
```

## Screenshot Editor

If you select edit as the last option the created screenshot will be opened in Pinta. Pinta allows basic imaging editing tasks.

![image](https://github.com/user-attachments/assets/a7817a5d-8da4-46a8-8fdf-c0ce708c6fe0)

You can change the screenshot editor in the ML4W Settings App:

![image](https://github.com/user-attachments/assets/1ebaf295-fdc0-4748-a308-507c656c7f51)

For example if you want to use swappy enter `spappy -f`. If you want to use gimp enter `gimp`
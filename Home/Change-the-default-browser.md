The default browser with 2.9.2.1 is Firefox. But you can use any browser as your default browser.

As an example, let's install brave.

`yay -S brave-bin`

Then open the ML4W Dotfiles Settings app with SUPER+CTRL+S, open the waybar tab, scroll down and change the browser to brave.

![image](uploads/295bafb6bb9ed427e59ffe400850d167/image.png)

Then execute the following command in a terminal:

`xdg-settings set default-web-browser brave.desktop`

To change the Waybar quicklink for the browser follow the instructions here https://gitlab.com/stephan-raabe/dotfiles/-/wikis/home/Waybar#define-your-quicklinks
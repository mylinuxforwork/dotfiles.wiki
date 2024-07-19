Qtile X11 works fine in a KVM virtual machine. The Hyprland performance is low but it's enough for testing new features.

In virt-manager please make sure that 3D acceleration is enabled in Video Virtio and the Listen type is set to None in Display Spice.

To improve the mouse support on Hyprland in the VM, open the Hyprland settings with <kbd>SUPER</kbd> + <kbd>CTRL</kbd> + <kbd>S</kbd> and select in Environments the variation kvm.conf

If you're running the ML4W Dotfiles as a host, you can pass the SUPER key to the VM with <kbd>SUPER</kbd> +  <kbd>P</kbd>


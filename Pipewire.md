Attempting to replace pulseaudio crap with pipewire.


`pacman -S pipewire-media-session pipewire-alsa pipewire-pulse`

`systemctl --user enable --now pipewire pipewire.socket pipewire-pulse pipewire-media-session`
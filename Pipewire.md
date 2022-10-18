Attempting to replace pulseaudio crap with pipewire.


Debian Bullseye


## raspi-config
1. Console auto-login
2. Disable wait-for-network
3. Read-only mode (when ready): https://learn.adafruit.com/read-only-raspberry-pi



## Serial console over BT
https://blog.habets.se/2022/02/SSH-over-Bluetooth-cleanly.html
https://hacks.mozilla.org/2017/02/headless-raspberry-pi-configuration-over-bluetooth/




## Pacman

### BT
`apt install bluez-tools`

`pacman -S pipewire-media-session pipewire-alsa pipewire-pulse`

`systemctl --user enable --now pipewire pipewire.socket pipewire-pulse pipewire-media-session`
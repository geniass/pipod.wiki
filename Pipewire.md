Attempting to replace pulseaudio crap with pipewire.


Debian Bullseye


## raspi-config
1. Console auto-login
2. Disable wait-for-network
3. Read-only mode (when ready): https://learn.adafruit.com/read-only-raspberry-pi


## Fast start
```
systemctl disable dphys-swapfile.service
systemctl disable apt-daily.service
systemctl disable apt-daily.timer
systemctl disable nfs-client.target
systemctl disable remote-fs.target
systemctl disable apt-daily-upgrade.timer
systemctl disable nfs-config.service
systemctl disable keyboard-setup
systemctl disable modemmanager


# only if the BT serial console is working
systemctl disable wpa_supplicant
systemctl disable systemd-timesyncd
```


## Serial console over BT
https://blog.habets.se/2022/02/SSH-over-Bluetooth-cleanly.html

https://github.com/ThomasHabets/bthelper

```
sudo apt install autoconf automake autotools-dev libtool
```

## BT Autoconnect
https://github.com/jrouleau/bluetooth-autoconnect

https://github.com/ThomasHabets/bthelper

## ipod kernel module
```
apt install raspberrypi-kernel-headers

...

make
sudo cp *.ko /lib/modules/$(uname -r)
sudo depmod
```


## Pacman

### BT
`apt install bluez-tools`


### Raspbian Pipewire
https://www.collabora.com/news-and-blog/blog/2022/09/02/using-a-raspberry-pi-as-a-bluetooth-speaker-with-pipewire-wireplumber/


https://wiki.archlinux.org/title/PipeWire#Bluetooth_devices

Still doesn't use wireplumber by default as of Debian 11.
```
apt install libspa-0.2-bluetooth pipewire pipewire-audio-client-libraries
```

Look at `/usr/share/wireplumber/bluetooth.lua.d/50-bluez-config.lua` to see how to set default a2dp sample rate to 44100


https://wiki.archlinux.org/title/PipeWire#Sound_does_not_automatically_switch_when_connecting_a_new_device

### Arch Pipewire
`pacman -S pipewire-media-session pipewire-alsa pipewire-pulse`

`systemctl --user enable --now pipewire pipewire.socket pipewire-pulse pipewire-media-session`
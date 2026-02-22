## 1. Instalar pacotes principais

```
sudo pacman -S lightdm lightdm-gtk-greeter polybar i3 xorg-server xorg-xev xorg-xinit xterm kitty thunar thunar-volman gvfs ttf-dejavu ttf-liberation noto-fonts ttf-font-awesome mpd mpc rofi papirus-icon-theme dunst feh pacman-contrib pulseaudio ncmpcpp xdg-utils pipewire-pulse evince brightnessctl polkit-gnome usbutils gajim remmina
```

## 2. Habilitar serviços

```
sudo systemctl enable lightdm
systemctl --user enable mpd
systemctl --user start mpd
```

## 3. Fontes adicionais

```
sudo pacman -S ttf-inconsolata ttf-ubuntu-font-family ttf-fira-code noto-fonts-emoji
```

## 4. Personalização do terminal

```
yay -S ufetch-git
```

## 5. Pastas de usuário

```
sudo pacman -S xdg-user-dirs
xdg-user-dirs-update
```

## 6. Temas GTK e Qt

```
sudo pacman -S lxappearance qt5ct papirus-icon-theme
```

- No `~/.profile:`

```
cp dotfiles/.profile .
```

## 7. VirtualBox (kernel LTS)

```
sudo pacman -S virtualbox virtualbox-host-dkms linux-lts-headers
```

## 8. Pacman “come‑come”

Edite `/etc/pacman.conf` e adicione:

```
ILoveCandy
```

## 11. Touchpad

```
sudo pacman -S xf86-input-libinput
```

Crie: `/etc/X11/xorg.conf.d/40-libinput.conf`:

```
Section "InputClass"
    Identifier "touchpad"
    MatchIsTouchpad "on"
    Driver "libinput"
    Option "Tapping" "on"
    Option "ClickMethod" "buttonareas"
    Option "MiddleEmulation" "on"
EndSection
```
### 1. Verifique se o pacote está instalado

```
sudo pacman -S gnome-keyring
```

### 2. Ative o serviço na sessão 

```
systemctl --user enable gnome-keyring-daemon.service
systemctl --user start gnome-keyring-daemon.service
```

### 3. Confirme se o daemon está rodando

```
ps aux | grep keyring
``` 
- Deve aparecer algo como `gnome-keyring-daemon`.
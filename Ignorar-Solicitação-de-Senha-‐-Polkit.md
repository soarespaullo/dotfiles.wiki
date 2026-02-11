Para obter algo semelhante à opção `sudo NOPASSWD` e ser autorizado exclusivamente com base na identidade do `usuário/grupo` , você pode criar regras personalizadas em /etc/polkit-1/rules.d/. Isso permite que você substitua a autenticação por senha apenas para ações específicas ou globalmente.


### Para listar ações específicas

```
# ls /usr/share/polkit-1/actions/ | grep lightdm
```

### Crie o seguinte arquivo como root:

```
# vim /etc/polkit-1/rules.d/50-no-password.rules
```

```
/* Permite que membros do grupo wheel executem sem senha */
polkit.addRule(function(action, subject) {
    if ((action.id == "com.ubuntu.pkexec.lightdm-gtk-greeter-settings" ||
         action.id == "org.gnome.gparted") &&
        subject.isInGroup("wheel")) {
        return polkit.Result.YES;
    }
});

```

### Obervação

- Você pode colocar vários || (ou) dentro da mesma condição para liberar mais de um programa.

- Arquivo deve estar em /etc/polkit-1/rules.d/, dono root:root, permissão 644.

### Reinicie o polkit ou a sessão para aplicar:

```
# systemctl restart polkit
```

### Descomentar a linha do grupo wheel em /etc/sudoers

```
# sed -i 's/^# %wheel ALL=(ALL:ALL) ALL/%wheel ALL=(ALL:ALL) ALL/' /etc/sudoers
```

### Adicionar um usuário existente ao grupo wheel:
```
# usermod -aG wheel nome_do_usuario
```

### Verificando:

```
groups nome_do_usuario
```
- Você deve ver `wheel` listado.


## O Polkit GUI

### 1. Instalar o polkit‑gnome

No Arch Linux:

```
sudo pacman -S polkit-gnome
```

Isso instala o binário:

```
/usr/lib/polkit-gnome/polkit-gnome-authentication-agent-1
```

### 2. Configurar no i3

```
Edite o arquivo ~/.config/i3/config e adicione:
```

```
# Polkit Agente Autenticação 
exec --no-startup-id /usr/lib/polkit-gnome/polkit-gnome-authentication-agent-1 &
```

### 3. Reiniciar sessão

- Saia e entre novamente no i3, ou reinicie o sistema.

- Agora, quando uma ação exigir permissão (ex.: montar pendrive pelo Thunar), o prompt de senha aparecerá corretamente.
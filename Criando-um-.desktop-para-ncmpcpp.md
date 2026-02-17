### 1. Como root, crie o arquivo no diretório de aplicações:

```
sudo vim /usr/share/applications/ncmpcpp.desktop
```

### 2. Estrutura básica do arquivo

- Um `.desktop` precisa ter o cabeçalho **[Desktop Entry]** e alguns campos obrigatórios:

```
[Desktop Entry]
Name=Ncmpcpp
GenericName=Music Player Client
Comment=Powerful ncurses-based client for MPD (Music Player Daemon)
Exec=kitty -e ncmpcpp
Icon=audio-x-generic
Terminal=false
Type=Application
Categories=Audio;Music;Player;
Keywords=music;mpd;player;terminal;ncurses;
StartupNotify=false
```

### 3. O que cada campo faz;

 - Name → Nome exibido no menu (ncmpcpp).

 - `GenericName` → Nome genérico (ex.: “Music Player Client”).

 - `Comment` → Descrição que aparece em alguns menus/lançadores.

 - `Exec` → Comando que será executado (aqui usando kitty -e ncmpcpp).

 - `Icon` → Ícone usado (pode ser genérico ou um ícone customizado).

 - `Categories` → Classificação para menus (Audio, Music, Player).

 - `Keywords` → Palavras-chave para facilitar busca no rofi.

 - `StartupNotify` → Define se o sistema deve mostrar notificação de inicialização (não necessário para terminal apps).


### Resultado

 - No **rofi -show drun**, o ncmpcpp aparece com ícone, nome e descrição.


### Escolher e trocar ícone em `.desktop`

### 1. Explorar ícones no tema

- Use o comando `find` para procurar ícones relacionados no tema que você usa **(ex.: Papirus-Dark)**

```
find /usr/share/icons/Papirus-Dark -name "*audio*"
```
### 2. Substituir no arquivo `.desktop`

```
sudo vim /usr/share/applications/ncmpcpp.desktop
```
- Localize a linha:

```
Icon=audio-x-generic
```
- Troque por um caminho absoluto para o ícone desejado, por exemplo:

```
Icon=/usr/share/icons/Papirus-Dark/16x16/devices/audio-card.svg
```
### 3. Atualizar cache

```
sudo update-desktop-database /usr/share/applications
```
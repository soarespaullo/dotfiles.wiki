No i3, é possível definir regras para que determinados aplicativos abram sempre em modo flutuante, com tamanho e posição ajustados.  
Isso é feito usando o parâmetro `for_window` no arquivo de configuração (`~/.config/i3/config`).

### Descobrindo a classe da janela

#### 1. Abra o aplicativo desejado (ex.: `nvidia-settings`).

#### 2. No terminal, rode:

```
xprop | grep WM_CLASS
```
- Clique na janela do aplicativo.
- A saída mostrará algo como:

```
WM_CLASS(STRING) = "nvidia-settings", "Nvidia-settings"
```
- O valor `"Nvidia-settings"` é a classe que você deve usar.

### Adicionando a regra

No seu ~/.config/i3/config, insira:

```
for_window [class="Nvidia-settings"] floating enable, resize set 1080 720, move position center
```

O que essa regra faz

- `floating enable` → abre a janela em modo flutuante.
- `resize set 1080 720` → define largura e altura fixas.
- `move position center` → centraliza a janela na tela.

Assim, sempre que você abrir o `nvidia-settings`, ele aparecerá centralizado, com tamanho definido e em modo flutuante.

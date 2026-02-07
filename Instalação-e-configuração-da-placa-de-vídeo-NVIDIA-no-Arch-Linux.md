### Pacotes necessários

Instale os pacotes principais com:

```
sudo pacman -S nvidia-prime nvidia-utils nvidia-settings nvidia-open-dkms
```
- `nvidia-prime` → utilitário para alternar entre GPU integrada e dedicada (útil em notebooks híbridos).

- `nvidia-utils` → bibliotecas e ferramentas essenciais para o driver NVIDIA.

- `nvidia-settings` → painel gráfico para ajustar configurações da GPU.

- `nvidia-open-dkms` → versão open-source do driver NVIDIA, integrada via DKMS (recompila automaticamente em atualizações de kernel).

## Configuração básica

##### 1. Verifique se o módulo foi carregado:
```
lsmod | grep nvidia
```
##### 2. Teste a GPU:

```
nvidia-smi
```
- Deve mostrar informações da placa, versão do driver e processos ativos.

##### 3. Configuração gráfica:

```
nvidia-settings
```



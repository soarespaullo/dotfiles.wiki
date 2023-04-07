### Instalação Arch Linux LUKS   LVM GPT UEFI
Criando um USB inicializável usando o comando (dd):

```
# dd bs=4M if='/lugar_onde_esta_seu_iso'of='/lugar_para_o_qual_copiar' status=progress && sync
```

Limpando HD/SSD

```
# shred -vfz -n 5 /dev/sda
```

```
# dd if=/dev/zero of=/dev/sda bs=512 count=1
```

Se quiser cortar todo o seu SSD de uma vez, por exemplo, para uma nova instalação.

```
# blkdiscard /dev/sdX
```

Verifique o modo de inicialização: (UEFI)

```
# ls /sys/firmware/efi/efivars
```

Atualizar o relógio do sistema

```
# timedatectl set-ntp true
```

```
# localectl list-keymaps | grep br
```

```
# loadkeys br-abnt2
```

```
# vim /etc/locale.gen
```

```
/ pt_BR
```

```
# locale-gen
```

```
# export LANG=pt_BR.UTF-8
```

Particionamento de HD/SSD com CFDISK

```
cfdisk /dev/sda -> GPT
512M boot Sistema  EFI
79GB tipo Linux LVM
salvar e sair
```

```
# fdisk -l 
```
```
/dev/sda2 que vamos usar.
```

Carregar o Módulo do kernel

```
# modprobe dm-crypt
```

Para testes de Banchmark

```
# cryptsetup benchmark
```

```
# cryptsetup -y -v luksFormat -c aes-xts-plain64 -s 512 /dev/sda2
``` 

```
# cryptsetup luksOpen /dev/sda2 linux
```

```
# ls /dev/mapper
```

```
# pvcreate /dev/mapper/linux
```

```
# vgcreate linux /dev/mapper/linux
```

```
# lvcreate -L 3G linux -n swap
```

```
# lvcreate -L 30G linux -n root
```

```
# lvcreate -l 100%FREE linux -n home
```

Formatando as partições ROOT e HOME.

```
/dev/mapper/linux-root
/dev/mapper/linux-home
```

```
# mkfs.ext4 -L ROOT /dev/mapper/linux-root
```
```
# mkfs.ext4 -L HOME /dev/mapper/linux-home
```

BOOT UEFI
```
# mkfs.vfat -F32 -n BOOT /dev/sda1
```

SWAP

```
# mkswap -L SWAP /dev/mapper/linux-swap
```
```
# swapon /dev/mapper/linux-swap
```


Montagem das partições

```
# mount /dev/mapper/linux-root /mnt
```

```
# mkdir /mnt/home
```

```
# mount /dev/mapper/linux-home /mnt/home
```

Criando Partição de Backup

```
# mkdir -p /mnt/media/Backup
```

```
# mount /dev/sddX /mnt/media/Backup
```

```
# mkdir /mnt/boot
```

```
# mount /dev/sda1 /mnt/boot
```

```
# lsblk /dev/sda
```

Escolha o espelho de Download mais próximo!

```
# pacman -S pacman-contrib
```

```
# cp /etc/pacman.d/mirrorlist /etc/pacman.d/mirrorlist.bkp
```

```
# sed -i 's/^#Server/Server/' /etc/pacman.d/mirrorlist.bkp
```

```
# rankmirrors -n 6 /etc/pacman.d/mirrorlist.bkp > /etc/pacman.d/mirrorlist
```

Instalando e configurando o Arch Linux

```
# pacstrap -i /mnt base base-devel linux-lts linux-firmware vim dhcpcd lvm2 bash-completion ntfs-3g networkmanager sudo git wget terminus-font ttf-dejavu ttf-liberation noto-fonts
```

Para ver o uso do dispositivo

```
# du -sh /mnt
```

Criando /etc/fstab

```
# genfstab -U /mnt >> /mnt/etc/fstab
```

```
# cat /mnt/etc/fstab
```

Para usar /tmp como ramdisk, edite /mnt/etc/fstab e adicione:

```
# echo 'tmpfs /tmp tmpfs defaults,noatime,mode=1777 0 0' >> /mnt/etc/fstab
```

Entrando no sistema instalado

```
arch-chroot /mnt
```

Habilitando rede cabeada durante o boot

```
# systemctl enable NetwokManager.service
```

Configurando layout do teclado

```
echo KEYMAP=br-abnt2 > /etc/vconsole.conf
```

Informando o idioma padrão para o sistema

```
# vim /etc/locale.gen
```

Descomentar

```
/ pt_BR
```

```
# locale-gen
```

```
# echo LANG=pt_BR.UTF-8 > /etc/locale.conf
```

```
# export LANG=pt_BR.UTF-8
```

Configurando localidade

```
# timedatectl list-timezones | grep America | less
```

```
# ln -sf /usr/share/zoneinfo/America/Recife /etc/localtime
```

```
# hwclock --systohc --utc
```

Configurando Hostname

```
# echo arch > /etc/hostname
```

Em seguida, edite /etc/hosts para se parecer com isto:

```
127.0.0.1	localhost
::1		localhost
127.0.0.1	arch.localdomain arch
```

Criando um usuário padrão

```
# useradd -m -g users -G log,sys,wheel,rfkill,dbus,video,audio,storage,lp,power -s /bin/bash k4k4rot0
```

Criando uma senha para usuário padrão

```
# passwd k4k4rot0
```

Criando uma senha para usuário root

```
# passwd
```

Configurando o /etc/mkinitcpio.conf

```
# vim /etc/mkinitcpio.conf
```
```
ADICIONE: keymap encrypt lvm2
```

```
HOOKS=“base udev autodetect keymap encrypt lvm2 modconf block filesystems keyboard fsck“
```

```
# mkinitcpio -p linux-lts
```

Instalando o GRUB no sistema

```
# pacman -S grub-efi-x86_64 efibootmgr os-prober intel-ucode
```

Configurando o GRUB

```
# vim /etc/default/grub
```

Agora deixe a variável **GRUB_CMDLINE_LINUX=”“** da seguinte forma:

```
GRUB_CMDLINE_LINUX="cryptdevice=/dev/sda2:linux:allow-discards root=/dev/mapper/linux-root"
```

```
GRUB_ENABLE_CRYPTODISK=y
```

Instalando o GRUB no HD/SSD

```
# grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB --recheck
```

Gerando as configurações

```
# grub-mkconfig -o /boot/grub/grub.cfg
```

Reiniciando o sistema

```
# exit
```

```
# umount -R /mnt
```

```
# swapoff /dev/mapper/linux-swap
```

```
# reboot
```

# Sistema de Arquivo FAT12 #

## Requisito ##

* Sistema Operacional: Linux (estou usando Ubuntu 11.10)


## Como criar um arquivo de imagem de disquete em branco ##

* Para criar uma imagem de disquete 3'1/2 1.44MB (1474560 bytes):
```
printf '\\0%.0s' {1..1474560} > dsk.img  -> cria um arquivo em branco com 1474560 bytes
mkfs.msdos dsk.img  -> formata como FAT12 e pronto ! Ai esta o nosso arquivo de imagem em branco.

head -c 512 dsk.img  -> da para ver o setor 0 de boot
```

* Para montar:
```
mkdir /media/teste
sudo mount -t vfat -o loop dsk.img /media/teste/
```


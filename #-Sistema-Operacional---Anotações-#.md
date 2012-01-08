# Sistema Operacional - Anotações #

## Requisitos

* Sistema Operacional: GNU/Linux (estou usando Ubuntu 11.10)


## Criando boot com programa simples pelo pendrive ##

### Preparando o pendrive ###
* Coloque o pendrive vazio e use **dmesg** para saber em qual device (sdb, etct) foi criado;
* Utilizar o **fdisk** para recriar a particao:
```
fdisk    
p -> listar todas particoes    
d -> excluir (exclua todas particoes)    
n -> criar uma nova particao    
a -> marcar a nova particao como "bootavel", tem que estar com um "*" no campo tBoot    
t -> alterar o sistema de arquivo. Usei "b" W95 FAT32    
w -> salvar alteracoes e sair do fdisk    
```

* Supondo que device foi criado como sdb, vamos agora formatar o pendrive:
```
umount /dev/sdb -> antes de formatar, precisa desmontar ???    
sudo mkfs.vfat /dev/sdb1 -> formata o pendrive (sdb1 = pendrive da particao 1 que acabamos de criar)     
```


### Escrevendo o código em Assembly a ser executado no boot ###
```
bits 16
org 7c00h

    jmp inicio
      
    texto db "S I S T E M A   O P E R A C I O N A L   T E S T E "
    textoLen equ ($-texto)
      
inicio:

    mov ax, cs
    mov ds, ax
    
    mov ax, 0b800h
    mov es, ax     

    mov si, texto
    xor di, di
    mov cx, textoLen  
    cld
    rep movsb
    
    jmp $     
```

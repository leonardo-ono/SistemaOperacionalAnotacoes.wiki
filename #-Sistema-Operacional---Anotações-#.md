# Sistema Operacional - Anotações #

## Requisitos

* Sistema Operacional: GNU/Linux (estou usando Ubuntu 11.10)


## Criando boot pelo pendrive ##
* Coloque o pendrive vazio e use **dmesg** para saber em qual device (sdb, etct) foi criado;
* Utilizar o **fdisk** para recriar a particao:
````
    fdisk    
    p -> listar todas particoes    
    d -> excluir (exclua todas particoes)    
    n -> criar uma nova particao    
    a -> marcar a nova particao como "bootavel", tem que estar com um "*" no campo tBoot    
    t -> alterar o sistema de arquivo. Usei "b" W95 FAT32    
    w -> salvar alteracoes e sair do fdisk    
````

* Supondo que device foi criado como sdb, vamos agora formatar o pendrive:
````
    umount /dev/sdb -> antes de formatar, precisa desmontar ???    
    sudo mkfs.vfat /dev/sdb1 -> formata o pendrive (sdb1 = pendrive da particao 1 que acabamos de criar)     
````


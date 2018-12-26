# Boot #

## Requisitos

* Sistema Operacional: GNU/Linux (estou usando Ubuntu 11.10)


## Criando boot com programa simples pelo pendrive ##


### Preparando o pendrive ###

* Coloque o pendrive vazio e use **dmesg** para saber em qual device (sdb, etct) foi criado;
* Utilizar o **fdisk** para excluir todas partições:
```
fdisk    
p -> listar todas particoes    
d -> excluir (exclua todas particoes)    
w -> salvar alteracoes e sair do fdisk    
```


### Escrevendo o código em Assembly a ser executado no boot ###

* Utilizando um editor de texto, digitar o codigo abaixo e salvar como **boot.asm**:
```
bits 16
org 7c00h

    jmp inicio
	nop				; Pad out before disk description

OEMLabel		db "XXXXXXXX"	; Disk label
BytesPerSector		dw 512		; Bytes per sector
SectorsPerCluster	db 1		; Sectors per cluster
ReservedForBoot		dw 1		; Reserved sectors for boot record
NumberOfFats		db 2		; Number of copies of the FAT
RootDirEntries		dw 224		; Number of entries in root dir
					; (224 * 32 = 7168 = 14 sectors to read)
LogicalSectors		dw 2880		; Number of logical sectors
MediumByte		db 0F0h		; Medium descriptor byte
SectorsPerFat		dw 9		; Sectors per FAT
SectorsPerTrack		dw 18		; Sectors per track (36/cylinder)
Sides			dw 2		; Number of sides/heads
HiddenSectors		dd 0		; Number of hidden sectors
LargeSectors		dd 0		; Number of LBA sectors
DriveNo			dw 0		; Drive No: 0
Signature		db 41		; Drive signature: 41 for floppy
VolumeID		dd 00000000h	; Volume ID: any number
VolumeLabel		db "TESTEOS    "; Volume Label: any 11 chars
FileSystem		db "FAT12   "	; File system type: don't change!
                           
    texto db "- - - > S I S T E M A   O P E R A C I O N A L   T E S T E "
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

	times 510-($-$$) db 0	; Pad remainder of boot sector with zeros
	dw 0AA55h		; Boot signature (DO NOT CHANGE!)
```

* compilar com:
```
nasm -f bin -o boot.bin boot.asm
```

* salvar no pendrive com:
```
sudo dd conv=notrunc if=boot.bin of=/dev/sdb
```

* Agora, basta reiniciar o computador e fazer o boot pelo pendrive.


## Outra forma alternativa ##

* Basta montar o codigo fonte abaixo para o arquivo boot.dsk e já pode dar um boot por exemplo diretamente no VirtualBox.
```
   org 7c00h

   jmp start

msg db "My first OS !", 0

start:
   mov bx, 0

next:
   mov ah, 0eh
   mov al, [cs:bx+msg]

   cmp al, 0
   jz fim

   int 10h
   inc bx
   jmp next

fim:
   mov ah, 4ch
   int 21h

times 1048576-($-$$) db 0

```

* Outro exemplo:
```
   org 7c00h

   jmp start

msg db "M y   f i r s t   O S   ! "

start:

   mov ax, cs
   mov ds, ax
   mov ax, 0b800h
   mov es, ax
   mov si, msg
   mov di, 0
   mov cx, 26

   rep movsb

   jmp $

times 512-($-$$) db 0

```


## Dúvidas ## 

* Na mídia de original de floppy, a BIOS carrega o setor 0 e inicia a execução independente de ter o cabeçalho ?
* Em outras mídias (CD e PENDRIVE), se não tiver o cabeçalho do FAT12 no setor de boot, não inicializa ?


## Referencias ##

* http://mikeos.berlios.de/write-your-own-os.html
* http://support.microsoft.com/kb/q140418/
* http://en.wikipedia.org/wiki/File_Allocation_Table
* http://www.returninfinity.com/docs/BareMetal%20OS%20-%20Build%20and%20Install.html
* http://www.osdever.net/tutorials/view/mixing-assembly-c
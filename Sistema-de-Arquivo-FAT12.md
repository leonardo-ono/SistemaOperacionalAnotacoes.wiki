# Sistema de Arquivo FAT12 #

## Tecnologias utilizadas ##

* Sistema Operacional: Linux (estou usando Ubuntu 11.10)
* Linguagens de programação: Assembly, Java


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


## Media Type Descriptor ##
* Encontrei nesse site: http://www.win.tue.nl/~aeb/linux/fs/fat/fat-1.html
```
The ancient media descriptor type codes are:

For 8" floppies:
fc, fd, fe - Various interesting formats

For 5.25" floppies:
Value  DOS version  Capacity  sides  tracks  sectors/track
ff     1.1           320 KB    2      40      8
fe     1.0           160 KB    1      40      8
fd     2.0           360 KB    2      40      9
fc     2.0           180 KB    1      40      9
fb                   640 KB    2      80      8
fa                   320 KB    1      80      8
f9     3.0          1200 KB    2      80     15

For 3.5" floppies:
Value  DOS version  Capacity  sides  tracks  sectors/track
fb                   640 KB    2      80      8
fa                   320 KB    1      80      8
f9     3.2           720 KB    2      80      9
f0     3.3          1440 KB    2      80     18
f0                  2880 KB    2      80     36
```


## Exemplo em Java para acessar FAT12 ##
```
package teste;

import java.io.RandomAccessFile;
import java.util.ArrayList;
import java.util.List;

/**
 * Implementacao de teste para FAT12.
 * 
 * Referencia utilizada: 
 * http://www.eit.lth.se/fileadmin/eit/courses/eit015/FAT12Description.pdf
 * 
 * @author Leonardo Ono (ono.leo@gmail.com)
 * @since 09/01/2012 10:52
 */
public class Fat12Test {

    private static final int BYTES_PER_SECTOR = 512;
    
    private String currentDirectoryName = "/";
    private int currentDirectoryCluster = 0;
    
    private String fat12ImageFile;
    private RandomAccessFile raf;
    private int[] dados = new int[BYTES_PER_SECTOR];

    public class Directory {
        public String name = "";
        public String extension = "";
        public boolean isSubdirectory;
        public boolean isArchive;
        public int initialCluster;
    }
    
    public Fat12Test(String fat12ImageFile) {
        this.fat12ImageFile = fat12ImageFile;
    }

    public String getCurrentDirectoryName() {
        return currentDirectoryName;
    }

    // === private functions ===================================================
    
    private void readSector(int setor) throws Exception {
        raf = new RandomAccessFile(fat12ImageFile, "r");
        raf.seek(setor * BYTES_PER_SECTOR);
        for (int i = 0; i < BYTES_PER_SECTOR; i++) {
            dados[i] = raf.read();
        }
        raf.close();
    }
    
    private List<Directory> getDirectoriesFromSector(int sector) 
            throws Exception {
                
        List<Directory> directories = new ArrayList<Directory>();
        readSector(sector);
        for (int i = 0; i < BYTES_PER_SECTOR; i += 32) {
            Directory directory = new Directory();
            for (int n = 0; n < 8; n++) {
                directory.name += (char) dados[i + n];
                if (n < 3) directory.extension += (char) dados[i + n + 8];
            }
            directory.isArchive = ((dados[i + 11] & 32) == 32);
            directory.isSubdirectory = ((dados[i + 11] & 16) == 16);
            directory.initialCluster = dados[i + 26];
            if ((directory.isArchive || directory.isSubdirectory) 
                    && dados[i] != 215) {
                        
                        directories.add(directory);
            }         
        }
        return directories;
    }

    // === public functions ====================================================
    
    public List<Directory> dir() throws Exception {
        List<Directory> directories = null;
        if (currentDirectoryCluster == 0) {
            // 19 = root directory sector
            directories = getDirectoriesFromSector(19); 
        }
        else {
            int logicalCluster = 33 + currentDirectoryCluster - 2;
            directories = getDirectoriesFromSector(logicalCluster); 
        }
        return directories;
    }
    
    
    public void cd(Directory subdirectory) {
        if (!subdirectory.isSubdirectory) throw new RuntimeException(
                subdirectory.name + " is not subdirectory !");
        
        currentDirectoryCluster = subdirectory.initialCluster;
        String separator = "/";
        if (currentDirectoryName.length() == 1) separator = "";
        currentDirectoryName += separator + subdirectory.name;
    }

    // === main ================================================================
    
    public static void main(String[] args) throws Exception {
        Fat12Test fat12 = new Fat12Test("/home/leo/Downloads/dsk.img");
        List<Directory> directories = null;
                
        directories = fat12.dir();
        System.out.println("=== Listando: " + fat12.getCurrentDirectoryName());
        listDirectories(directories);
        
        fat12.cd(directories.get(1));
        directories = fat12.dir();
        System.out.println("=== Listando: " + fat12.getCurrentDirectoryName());
        listDirectories(directories);
    }
    
    private static void listDirectories(List<Directory> directories) {
        for (Directory directory : directories) {
            System.out.println(directory.name.trim() 
                    + (directory.isSubdirectory ? "" : "."
                    + directory.extension)
                    + (directory.isSubdirectory ? " (DIR)" : " ") 
                    + " Initial cluster: " + directory.initialCluster);
        }
    }

}
```


## Código de exemplo em Assembly x86 para ler um setor do disquete ##
```
; Leonardo Ono 09/01/2011 16:16
; Gerar arquivo .COM
;
; Exemplo para ler um setor de um disquete
; com 1 cluster/setor de 512 bytes
;
; Compilado com NASM

	bits 16
	org 100h

start:
	jmp ler

	data resb 512 ; Area reservada de 512 bytes
ler:
	mov ah, 02h ; numero da funcao: ler setor
	mov al, 01h ; numero de setores a ler
	
	mov bx, data ; endereco para onde os dados lidos serao copiados
	mov cx, 1 ; ch=0 cilindro 0 / cl=1 setor 0 / cl=2 setor 1 ...
	mov dx, 0 ; dh=0 head 0 / dl=0 drive a:
	int 13h
	
	mov ah, 4ch ; retorna ao DOS
	int 21h
```


## Convertendo LBA para CHS ##

* Veja a situação: você sabe, por exemplo, que o setor root directory começa no setor lógico 19. Mas afinal, como eu sei o setor, trilha e cabeça do disquete em que essa informação se encontra ? Para isso, consulte primeiro: [[http://en.wikipedia.org/wiki/Logical_block_addressing]];

* Codigo fonte em Assembly para conversao de LBA para CHS:
```
; Teste de rotina que converte LBA para CHS 
; do disquete FAT12 fazendo a leitura do setor logico 19
; para a memoria RAM.
;
; Exemplo de como funciona a conversao: 
;
; LBA (setor logico) = 1024
;
;    convertendo para CHS fica:
;
;    C=1024/(18*2)=28
;    H=(1024/18)%2 = 0
;    S=(1024%18)+1=16+1=17
;
; Referencia: en.wikipedia.org/wiki/Logical_block_addressing
;
; Autor: Leonardo Ono
;  Data: 09/01/2011 23:55

bits 16
org 100h
    jmp inicio

    dados resb 512

inicio:
    mov cx, 19	    ; cx = LBA    
    
    mov ax, cx      ; ax = 1024
    mov dl, 18      ; dl = 18d
    div dl          ; al = 1024 (ax) / 18 (dl) = 56
    inc ah          ; ah = 16 + 1 -> setor
    push ax
    
    mov ah, 0       ; ax = 56
    mov dl, 2   
    div dl          ; al = 56 (ax) / 2 (dl) = 28 -> cilindro
                    ; ah = 0 -> cabeca (head)     

    mov ch, al      ; ch -> numero do cilindro
    mov al, 1       ; al -> qtde de setores a ler
    pop bx
    mov cl, bh      ; cl -> numero do setor
    mov dh, ah      ; dh -> numero da cabeca (head)
    mov dl, 0       ; dl -> 0 = floppy A:
    mov ah, 02h     ; no. funcao: read disk sector into memory
    mov bx, cs
    mov es, bx
    mov bx, dados   ; joga os dados em es:bx
    int 13h
    
    int 20h

```

## Exemplo de um programa DOS .COM que lista todos arquivos do diretorio raiz ##
```
org 100h

start:

   mov bx, data1
   mov ax, cs
   mov es, ax
   mov ah, 02h ; no funcao
   mov al, 9 ; numero de setores a ler
   mov ch, 0 ; cilinder
   mov cl, 2 ; sector
   mov dh, 1 ; head
   mov dl, 0 ; 0=drive A
   int 13h

   mov bx, 0
   mov si, 0

nextFile:
   mov dl, 0
   mov cx, 11

   mov al,[data1+si+11]
   cmp al,0fh
   jz preparaParaProximoArquivo2
   jmp short next

preparaParaProximoArquivo2:
   add si, 11
   jmp short preparaParaProximoArquivo

next:
   mov ah, 0eh
   mov al, [data1+si]

   cmp dl, 1
   jz naoVerificaPrimeiroChar
   mov dl, 1
   cmp al,0
   jz fim

naoVerificaPrimeiroChar:

   int 10h
   inc si

   cmp cl, 4
   jnz cont

   mov ah, 0eh
   mov al, ' '
   int 10h

cont:
   loop next

   mov ah, 0eh
   mov al, 10
   int 10h

preparaParaProximoArquivo:

   inc bx
   cmp bx, 128
   jz fim

   add si,21
   jmp nextFile

fim:
   mov ah, 4ch
   int 21h

; --- aqui vao os dados do arquivo
data1:

```


## Referências ##

* http://www.win.tue.nl/~aeb/linux/fs/fat/fat-1.html
* http://www.eit.lth.se/fileadmin/eit/courses/eit015/FAT12Description.pdf
* http://en.wikipedia.org/wiki/Logical_block_addressing
* http://wwwusers.rdc.puc-rio.br/rmano/device.html
* http://www.hardware.com.br/livros/hardware-manual/trilhas-setores-cilindros.html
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


## Referências ##

* [[http://www.eit.lth.se/fileadmin/eit/courses/eit015/FAT12Description.pdf]]

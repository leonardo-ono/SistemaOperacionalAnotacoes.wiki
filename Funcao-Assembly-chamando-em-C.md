# Funcao Assembly chamando em C #

## Ferramentas utilizadas ##
* Sistema operacional GNU/Linux
* Nasm
* GCC 


## Código fonte exemplo ##
* Criando funcao **somar** em Assembly. Arquivo **somar.asm**
```
	bits 32

global	somar

somar:
	mov ebx, esp
	mov eax, [ebx+4]
	mov ecx, [ebx+8]
	add eax, ecx
	ret
```

* Chamando em C, arquivo **teste.c**
```
#include <stdio.h>

extern int somar(int a, int b);

void main() {
	printf("soma teste: %d\n", somar(5, 12));
}
```

* Compilar com:
```
nasm -f elf somar.asm -o somar.o
gcc -o teste.bin teste.c somar.o
./teste.bin
```


## Referências ##
* http://courses.engr.illinois.edu/ece390/books/labmanual/c-prog-mixing.html

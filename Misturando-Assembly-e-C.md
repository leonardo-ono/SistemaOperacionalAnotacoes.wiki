# Misturando Assembly e C #

## Ferramentas utilizadas ##
* Sistema operacional GNU/Linux
* Nasm
* GCC 


## Função em Assembly, chamando em C ##

* Criando funcao **somar** em Assembly. Arquivo **somar.asm**
```
	bits 32

global	_somar

_somar:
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


## Função C, chamando em Assembly ##
* Funcao somar em C, arquivo **somar.c**
```
int somar(int a, int b) {
	return a + b;
}
```

* Chamando em Assembly, arquivo **teste.asm**
```
	bits 32

	global main

	extern somar
	extern printf

	texto	db "soma de 5 + 3 = %d", 0h

main:
	mov	eax, 5
	mov	ebx, 3
	push	eax
	push	ebx
	call	somar
	add	esp, 8

	mov	ebx, texto
	push	eax
	push	ebx
	call	printf
	add	esp, 8

	ret
```

* Compilar com:
```
gcc -c somar.c -o somar.o
nasm -f elf teste.asm -o teste.o
gcc -o teste.bin teste.o somar.o
./teste.bin
```


## Referências ##
* http://www.dreamincode.net/forums/topic/232120-calling-assembly-routines-from-c/
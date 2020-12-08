# Unreal Mode #

## Introdução ##
* Permite acessar 4gb em modo real
* O mais fácil é o código continuar acessando apenas 64kb através do CS e o dados permite acessar 4gb através do por exemplo DS + EAX
* Basta entrar no modo protegido e depois retornar para o modo real 


## Código ##
```
	cpu 386
	org 100h
	
start:   
	xor ax, ax       	   ; make it zero
	mov ds, ax             ; DS=0

	cli                    ; no interrupts
	push ds                ; save real mode

	mov ax, cs
	mov ds, ax
	lgdt [gdtinfo]         ; load gdt register

	mov  eax, cr0          ; switch to pmode by
	or al,1                ; set pmode bit
	mov  cr0, eax

	jmp $+2                ; tell 386/486 to not crash

	mov  bx, 0x08          ; select descriptor 1
	mov  ds, bx            ; 8h = 1000b

	and al,0xFE            ; back to realmode
	mov  cr0, eax          ; by toggling bit again

	pop ds                 ; get back old segment
	sti

	mov bx, 0x0f01         ; attrib/char of smiley
	mov eax, 0x0b8000      ; note 32 bit offset
	mov word [ds:eax], bx

	jmp start_program                



; --- program starts here
start_program:

	mov ah, 0eh
	mov al, 41h
	int 10h
	
	mov ebx, 02fffffh
	mov dword [ds:ebx], 414243h ; writing value at memory location 3145727
	
	mov cx, [ds:ebx]	
	
	mov ebx, 0b80a0h
	mov [ds:ebx], cx
	
	mov ax, 4c00h
	int 21h
	
 gdtinfo:
   dw gdt_end - gdt - 1   ;last byte in table
   dd gdt                 ;start of table
 
gdt         dd 0,0        ; entry 0 is always unused
flatdesc    db 0xff, 0xff, 0, 0, 0, 10010010b, 11001111b, 0
gdt_end:
```


## Dúvidas ##
* Toda a região da memória acima de 1mb é livre para o uso ? Ou algumas partes são reservadas (por exemplo, para memory mapping) ? R: https://stackoverflow.com/questions/32807155/accessing-4gb-ram-in-real-mode e https://wiki.osdev.org/Detecting_Memory_(x86)#BIOS_Function:_INT_0x15.2C_EAX_.3D_0xE820

* Por que este modo não foi o padrão ao invés do DOS extenders ? R: https://wiki.ultimacodex.com/wiki/Voodoo_Memory_Manager
* Em unreal mode, ao setar o DS para qualquer valor, há lugares que falam que isso irá retornar para o real mode (https://stackoverflow.com/questions/40223669/changing-to-unreal-mode-processor-crash) mas nos testes que eu fiz, isso não acontenceu. Por garantia, tem ate exemplos em que usam o FS e GS no lugar de DS.


## Referências ##
* https://wiki.osdev.org/Unreal_Mode
* http://www.os2museum.com/wp/a-brief-history-of-unreal-mode/
* https://ftp.sunet.se/mirror/archive/ftp.sunet.se/pub/simtelnet/msdos/asmutl/unreal10.zip
* https://vetusware.com/download/Assembly%20Language%20Programming%20for%20the%20Intel%2080XXX%20Family%201/?id=15869
* https://en.wikipedia.org/wiki/X86-64#Operating_modes
* https://en.wikipedia.org/wiki/Unreal_mode

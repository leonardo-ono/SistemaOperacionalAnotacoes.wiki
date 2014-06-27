# Interrupcoes #

* [[http://en.wikipedia.org/wiki/BIOS_interrupt_call]]
* [[http://asm.inightmare.org/Changing%20Interrupt%20Vector%20Table.pdf]]~

* http://en.wikibooks.org/wiki/X86_Assembly/Advanced_Interrupts

When interrupts occur in real mode, the FLAGS register is pushed onto the stack, followed by CS, then IP. The iret instruction restores CS:IP and FLAGS, allowing the interrupted program to continue unaffected. For hardware interrupts, all other registers (including the general-purpose registers) must be explicitly preserved (e.g. if an interrupt routine makes use of AX, it should push AX when it begins and pop AX when it ends). It is good practice for software interrupts to preserve all registers except those containing return values. More importantly, any registers that are modified must be documented.

* [[http://retired.beyondlogic.org/interrupts/interupt.htm#1]]


## Sobreescrevendo int 16h (teclado) ##

```
   org 100h

   cli
      mov ax, 0
      mov es, ax

      mov ax,[es:16h*4]
      mov [cs:offsetAnt], ax
      mov ax,[es:16h*4+2]
      mov [cs:segmentAnt], ax

      mov word [es:16h*4], meuInt
      mov word [es:16h*4+2], cs
   sti

   mov ah, 31h ; termina mas fica residente
   int 21h


meuInt:
   jmp start

offsetAnt dw 0
segmentAnt dw 0

start:
   pusha

   mov ax,0b800h
   mov ds,ax
   mov bx,0
denovo:
   in al, 60h
   mov [ds:bx], al
   inc bx
   cmp bx, 80*25
   jnz denovo

   popa

   jmp far [cs:offsetAnt] ; 020ch:09c4h


```


## Prototipo de multithreading ## 
```
   org 100h

   cli
      mov ax, 0
      mov es, ax
      mov ax, [es:16h*4]
      mov word [cs:offs_ant], ax
      mov ax, [es:16h*4+2]
      mov word [cs:segm_ant], ax

      mov word [es:16h*4], myfunc
      mov word [es:16h*4+2], cs
   sti
   
   mov dx, fim
   int 27h


myfunc:
   pusha
   mov al, [cs:msg]
   mov bx, 0b800h
   mov ds, bx
   mov [0], al
   mov [1], al
   inc byte [cs:msg]

   ;iret
   and al, 1
   cmp al, 1
   jz runThreadA

	   mov ah, 0eh
	   mov al, 'B'
	   int 10h
   

   jmp cont_exec
runThreadA:

	   mov ah, 0eh
	   mov al, 'A'
	   int 10h

cont_exec:
   popa

   jmp far [cs:offs_ant]

offs_ant dw 0
segm_ant dw 0
msg      db 41

threads  dw threadA, threadB


threadA:
   mov ah, 0eh
   mov al, 'C'
   int 10h
   jmp threadA


threadB:
   mov ah, 0eh
   mov al, 'D'
   int 10h
   jmp threadB

fim:

```


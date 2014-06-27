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

* Interrupcao 8h na hora de retornar com IRET precisa resetar o controlador de interrupcoes 8259A
```
   org 100h

jmp start

offsetAnt dw 0
segmentAnt dw 0

chave db 0

vlr db 0
handleInt:
   pusha
   mov ax, 0b800h
   mov es, ax
   mov bx, 0
   mov al, [cs:vlr]
   mov byte [es:bx], al
   mov byte [es:bx+1], al
   inc byte [cs:vlr]
   popa

; --- somente na primeira vez direciona a rotina para "outra"
   cmp [cs:chave], byte 0
   jnz continua
   mov [cs:chave], byte 1

   mov ah, 0eh
   mov al, '1'

   int 10h

   add sp, 6
   push word 512
   push cs
   push word outra

   mov ax, 020h ; http://www.intel-assembler.it/portale/5/high-precision-timer-clock/source-code-fast-timer-8259-c-asm.asp
   mov dx, 020h ; When it is not calling the DOS handler, this routine must reset the 8259A interrupt controller before returning. Read more: http://www.intel-assembler.it/portale/5/high-precision-timer-clock/source-code-fast-timer-8259-c-asm.asp#ixzz35reOAqyB
   out dx, ax

   iret

;   jmp far [cs:offsetAnt]


continua:
   mov ah, 0eh
   mov al, '2'
   int 10h

   mov ax, 020h ; http://www.intel-assembler.it/portale/5/high-precision-timer-clock/source-code-fast-timer-8259-c-asm.asp
   mov dx, 020h ; When it is not calling the DOS handler, this routine must reset * the 8259A interrupt controller before returning. Read more: http://www.intel-assembler.it/portale/5/high-precision-timer-clock/source-code-fast-timer-8259-c-asm.asp#ixzz35reOAqyB
   out dx, ax

   iret

;   jmp far [cs:offsetAnt]


start:

   cli
      mov ax, 0
      mov es, ax
      mov ax, [es:08h*4]   
      mov [cs:offsetAnt], ax
      mov ax, [es:08h*4+2]   
      mov [cs:segmentAnt], ax

      mov [es:08h*4], word handleInt
      mov [es:08h*4+2], cs
   sti

denovo:


   mov ah, 0eh
;   mov al, 41h
   int 10h

   mov ah, 0
   int 16h

   jmp denovo
 


outra:
   mov ax, 0b800h
   mov es, ax
   mov bx, 2
   mov al, [cs:vlr]
   mov byte [es:bx], al
   mov byte [es:bx+1], al
   inc byte [cs:vlr]

   jmp outra

```
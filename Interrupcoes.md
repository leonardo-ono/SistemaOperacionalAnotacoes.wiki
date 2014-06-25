# Interrupcoes #

* [[http://en.wikipedia.org/wiki/BIOS_interrupt_call]]
* [[http://asm.inightmare.org/Changing%20Interrupt%20Vector%20Table.pdf]]~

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


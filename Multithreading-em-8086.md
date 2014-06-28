# Multithreading em 8086 #

Exemplo de codigo em assembly 8086 que roda duas rotinas simultaneamente:

```
   org 100h

jmp start

offsetAnt dw 0
segmentAnt dw 0


ip1      dw outra1
segment1 dw 0
flags1   dw 512

ip2      dw outra2
segment2 dw 0
flags2   dw 512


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

   add sp, 6
   push word [cs:flags1]
   push word [cs:segment1]
   push word [cs:ip1]
   ;iret 

   jmp continua3

continua:

   cmp [cs:chave], byte 1
   jnz continua2

   ;push ax
   ;mov ah, 0eh
   ;mov al, 'A'
   ;int 10h
   ;pop ax

   mov [cs:chave], byte 2
   push ax
   push bp
   mov bp, sp
   mov ax, [ss:bp+4]
   mov word [cs:ip1], ax
   mov ax, [ss:bp+6]
   mov word [cs:segment1], ax
   mov ax, [ss:bp+8]
   mov word [cs:flags1], ax
   pop bp
   pop ax
   add sp, 6
   push word [cs:flags2]
   push word [cs:segment2]
   push word [cs:ip2]
;   iret

   jmp continua3

continua2:

   cmp [cs:chave], byte 2
   jnz continua3

   ;push ax
   ;mov ah, 0eh
   ;mov al, 'B'
   ;int 10h
   ;pop ax

   mov [cs:chave], byte 1
   push ax
   push bp
   mov bp, sp
   mov ax, [ss:bp+4]
   mov word [cs:ip2], ax
   mov ax, [ss:bp+6]
   mov word [cs:segment2], ax
   mov ax, [ss:bp+8]
   mov word [cs:flags2], ax
   pop bp
   pop ax
   add sp, 6
   push word [cs:flags1]
   push word [cs:segment1]
   push word [cs:ip1]
;   iret

   jmp continua3


continua3:

   jmp far [cs:offsetAnt]

numInt EQU 8h

start:
   mov word [cs:segment1], cs
   mov word [cs:segment2], cs

   cli
      mov ax, 0
      mov es, ax
      mov ax, [es:numInt*4]   
      mov [cs:offsetAnt], ax
      mov ax, [es:numInt*4+2]   
      mov [cs:segmentAnt], ax

      mov [es:numInt*4], word handleInt
      mov [es:numInt*4+2], cs
   sti

denovo:


   mov ah, 0eh
   mov al, 'I'
   int 10h

   mov ah, 0
   int 16h

   jmp denovo
 


outra1:
   mov ax, 0b800h
   mov es, ax
   mov bx, 2
   mov al, [cs:vlr]
   ;in al, 60h
   mov byte [es:bx], al
   mov byte [es:bx+1], al
   inc byte [cs:vlr]
   jmp outra1



outra2:
   mov ax, 0b800h
   mov es, ax
   mov bx, 4
   mov al, [cs:vlr]
   ;in al, 60h
   mov byte [es:bx], al
   mov byte [es:bx+1], al
   inc byte [cs:vlr]
   jmp outra2

```

para rodar numa maquina de verdade:
```
org 07c00h

jmp start

offsetAnt dw 0
segmentAnt dw 0


ip1      dw outra1
segment1 dw 0
flags1   dw 512

ip2      dw outra2
segment2 dw 0
flags2   dw 512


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

   add sp, 6
   push word [cs:flags1]
   push word [cs:segment1]
   push word [cs:ip1]

   push ax
   mov al, 020h ; http://www.intel-assembler.it/portale/5/high-precision-timer-clock/source-code-fast-timer-8259-c-asm.asp
   out 020h, al
   pop ax
   iret 

   jmp continua3

continua:

   cmp [cs:chave], byte 1
   jnz continua2

   ;push ax
   ;mov ah, 0eh
   ;mov al, 'A'
   ;int 10h
   ;pop ax

   mov [cs:chave], byte 2
   push ax
   push bp
   mov bp, sp
   mov ax, [ss:bp+4]
   mov word [cs:ip1], ax
   mov ax, [ss:bp+6]
   mov word [cs:segment1], ax
   mov ax, [ss:bp+8]
   mov word [cs:flags1], ax
   pop bp
   pop ax
   add sp, 6
   push word [cs:flags2]
   push word [cs:segment2]
   push word [cs:ip2]

   push ax
   mov al, 020h ; http://www.intel-assembler.it/portale/5/high-precision-timer-clock/source-code-fast-timer-8259-c-asm.asp
   out 020h, al
   pop ax
   iret 

   jmp continua3

continua2:

   cmp [cs:chave], byte 2
   jnz continua3

   ;push ax
   ;mov ah, 0eh
   ;mov al, 'B'
   ;int 10h
   ;pop ax

   mov [cs:chave], byte 1
   push ax
   push bp
   mov bp, sp
   mov ax, [ss:bp+4]
   mov word [cs:ip2], ax
   mov ax, [ss:bp+6]
   mov word [cs:segment2], ax
   mov ax, [ss:bp+8]
   mov word [cs:flags2], ax
   pop bp
   pop ax
   add sp, 6
   push word [cs:flags1]
   push word [cs:segment1]
   push word [cs:ip1]

   push ax
   mov al, 020h ; http://www.intel-assembler.it/portale/5/high-precision-timer-clock/source-code-fast-timer-8259-c-asm.asp
   out 020h, al
   pop ax
   iret 

   jmp continua3


continua3:

   jmp far [cs:offsetAnt]

numInt EQU 8h

start:
   mov word [cs:segment1], cs
   mov word [cs:segment2], cs

   cli
      mov ax, 0
      mov es, ax
      mov ax, [es:numInt*4]   
      mov [cs:offsetAnt], ax
      mov ax, [es:numInt*4+2]   
      mov [cs:segmentAnt], ax

      mov [es:numInt*4], word handleInt
      mov [es:numInt*4+2], cs
   sti

denovo:


   mov ah, 0eh
   mov al, 'I'
   int 10h

   mov ah, 0
   int 16h

   jmp denovo



outra1:
   mov ax, 0b800h
   mov es, ax
   mov bx, 2
   mov al, [cs:vlr]
   ;in al, 60h
   mov byte [es:bx], al
   mov byte [es:bx+1], al
   inc byte [cs:vlr]
   jmp outra1



outra2:
   mov ax, 0b800h
   mov es, ax
   mov bx, 4
   mov al, [cs:vlr]
   ;in al, 60h
   mov byte [es:bx], al
   mov byte [es:bx+1], al
   inc byte [cs:vlr]
   jmp outra2

```


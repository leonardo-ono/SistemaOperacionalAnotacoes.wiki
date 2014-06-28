# Timer #

* [[http://stackoverflow.com/questions/21159413/x86-assembler-interrupt-9-code]] EOI
* [[http://www.intel-assembler.it/portale/5/high-precision-timer-clock/source-code-fast-timer-8259-c-asm.asp]]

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
   cli
        mov     al,36h                   ;control byte
        out     43h,al
        mov     al, 01h ;low (10000/ratio)    ;LSB of divisor
        out     40h,al
        mov     al, 00h ; high (10000/ratio)   ;MSB of divisor 10000/4=2500= 09 c4h
        out     40h,al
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


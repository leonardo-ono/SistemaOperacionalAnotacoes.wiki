# Mostra o valor do registrador AX em formato decimal #

```
  ; org 100h

start:
   mov ax, 14532
   call printIntStrAX

   mov ah, 4ch
   int 21h



printIntStrAX:
   ; pusha
   mov cx, 0
   mov bx, 10
next:
   mov dx, 0
   div bx
   push dx
   inc cx
   cmp ax, 9
   jg next
   push ax
   inc cx
print:
   mov ah,0eh
   pop dx
   mov al, dl
   add al, 48
   int 10h
   loop print
   ; popa
   ret
```
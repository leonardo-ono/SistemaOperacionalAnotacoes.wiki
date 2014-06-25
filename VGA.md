# VGA #

## Referencias ##

* [[http://www.wagemakers.be/english/doc/vga]]
* [[http://www.scs.stanford.edu/nyu/04fa/lab/hardware/vgadoc/VGABIOS.TXT]]
* [[http://www.monstersoft.com/tutorial1/VESA_intro.html]]
* [[http://www.monstersoft.com/tutorial1/VESA_pixel.html]]
* [[https://docs.google.com/document/d/1NodTBBJCTeich5L5ra-05fNQkZ2PT1G6NTBYjGXmO3w/preview]] put pixel in svga
* [[https://docs.google.com/document/d/1NodTBBJCTeich5L5ra-05fNQkZ2PT1G6NTBYjGXmO3w/preview]]


## Exemplo ##
```
;   mov ah,0
;   mov al,12h
;   int 10h

   mov ax, 4f02h
   mov bx, 101h
   int 10h
  
   mov ax,0a000h
   mov es,ax

   mov dl, 0
pintatela:
   push dx

	        mov     dx,3dah
	WaitNotVSync:                               ;wait to be out of vertical sync
	        in      al,dx
	        and     al,08h
	        jnz     WaitNotVSync
	WaitVSync:                                  ;wait until vertical sync begins
	        in      al,dx
	        and     al,08h
	        jz      WaitVSync
   pop dx
   inc dl
   mov cx,0
next:
   mov bx,cx
   mov [es:bx], BYTE 0AAH

   inc cx
   cmp cx,64000
   jnz next

   mov ah,0
   int 16h

   cmp al,41h
   jnz pintatela

fim:
   mov ah,0
   mov al,3
   int 10

   int 20h


```


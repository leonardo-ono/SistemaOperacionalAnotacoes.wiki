# IDT / IRQ #


## Introdução ##
* Código exemplo que entra no modo protegido 32 bits
* Remapeia as interrupções 0-15 para 32-47. **Obs.:** sem o remapeamento, o IRQ0 (tickcount) vai estar setado para interrupção número 8 e teclado, interrupção número 9. Com o remapeamento, IRQ0 (tickcount) vai para interrupcao número 32 e teclado, interrupção número 33.
* Exibe na tela (em forma de caracteres) as interrupções que estao sendo chamadas no momento. Dá para ver o tickcount e o scancode quando alguma tecla é pressionada;


## Ferramentas utilizadas ##
* SO: GNU/Linux
* Nasm / Assembly
* Make
* QEMU / Bochs / Virtual Box / Maquina real (funcionou em todos)
* Java (só para ajudar)


## Código fonte exemplo em Assembly ##
* **boot.asm**
```
; === BOOT LOADER ===

	org	7c00h
	bits	16
inicio:
	; --- Le 1 setor do disco e grava na posicao [kernel] ---
	mov	ax, cs
	mov	es, ax
	mov	ah, 2	; numero da funcao
	mov	al, 20	; numero de setores a ler
	mov	dh, 0	; cabeca
	mov	dl, 0	; driver
	mov	ch, 0	; track/cylinder
	mov	cl, 2	; setor para ler
	mov	bx, kernel ; local para gravar
	int	13h

	jmp	kernel

	times 510-($-$$) db 0
	dw	0AA55h		; assinatura de reconhecimento de boot	

kernel:
```

* **kernel.asm**
```
; === KERNEL ===
	bits	16
	org	7e00h
	%include "idt.inc"
	%include "gdt.inc"

inicio:
	mov	ax, cs
	mov	ds, ax

	cli
	lgdt	[toc]
	lidt	[idt]

	mov	eax, cr0
	or	eax, 1
	mov	cr0, eax ; muda para o modo protegido

	jmp	8h:inicio32bits ; jmp far para carregar o CS adequadamente e entrar em 32 bits

inicio32bits:
	bits	32
	mov	ax, 10h
	mov	ds, ax
	mov	es, ax
	mov	fs, ax
	mov	gs, ax
	mov	ss, ax
	mov	sp, 0ffffh ; seta a pilha num endereço "qualquer"

; ===================================================
remap_irqs:
	mov	al, 11h
	out	020h, al
	out	0a0h, al

	mov	al, 20h
	out	021h, al
	mov	al, 28h
	out	0a1h, al

	mov	al, 04h
	out	021h, al
	mov	al, 02h
	out	0a1h, al

	mov	al, 01h
	out	021h, al
	out	0a1h, al

	mov	al, 0h
	out	021h, al
	out	0a1h, al
; ===================================================

	sti
repete:
	; in	al, 60h	
	mov	byte [fs:0b8000h], 41h
	mov	byte [gs:0b8001h], 41h
	jmp	repete


	times (512*20)-($-$$) db 0
```

* **gdt.inc**
```
	bits	16

	jmp	fim_gdt
; =======================================
; GDT
; =======================================
gdt_data:
	dd 	0 			; null descriptor--just fill 8 bytes with zero
	dd 	0 
 
; code descriptor:			; code descriptor. Right after null descriptor
	dw 	0FFFFh 			; limit low
	dw 	0 			; base low
	db 	0 			; base middle
	db 	10011010b 		; access
	db 	11001111b 		; granularity
	db 	0 			; base high
 
; data descriptor:			; data descriptor
	dw 	0FFFFh 			; limit low (Same as code)
	dw 	0 			; base low
	db 	0 			; base middle
	db 	10010010b 		; access
	db 	11001111b 		; granularity
	db 	0			; base high
end_of_gdt:
; =======================================
; TOC
; =======================================
toc:	dw	end_of_gdt - gdt_data - 1
	dd	gdt_data

fim_gdt:
	nop
```

* **idt.inc**
```
	bits	16
	org	7e00h

	jmp	fim_idt
; =======================================
; IDT
; =======================================
idt_data:

irq_0:
        dw         ((7e00h+handle_irq_0-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_0-$$) & 0FFFF0000h)>>16)  ; high

irq_1:
        dw         ((7e00h+handle_irq_1-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_1-$$) & 0FFFF0000h)>>16)  ; high

irq_2:
        dw         ((7e00h+handle_irq_2-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_2-$$) & 0FFFF0000h)>>16)  ; high

irq_3:
        dw         ((7e00h+handle_irq_3-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_3-$$) & 0FFFF0000h)>>16)  ; high

irq_4:
        dw         ((7e00h+handle_irq_4-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_4-$$) & 0FFFF0000h)>>16)  ; high

irq_5:
        dw         ((7e00h+handle_irq_5-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_5-$$) & 0FFFF0000h)>>16)  ; high

irq_6:
        dw         ((7e00h+handle_irq_6-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_6-$$) & 0FFFF0000h)>>16)  ; high

irq_7:
        dw         ((7e00h+handle_irq_7-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_7-$$) & 0FFFF0000h)>>16)  ; high

irq_8:
        dw         ((7e00h+handle_irq_8-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_8-$$) & 0FFFF0000h)>>16)  ; high

irq_9:
        dw         ((7e00h+handle_irq_9-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_9-$$) & 0FFFF0000h)>>16)  ; high

irq_10:
        dw         ((7e00h+handle_irq_10-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_10-$$) & 0FFFF0000h)>>16)  ; high

irq_11:
        dw         ((7e00h+handle_irq_11-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_11-$$) & 0FFFF0000h)>>16)  ; high

irq_12:
        dw         ((7e00h+handle_irq_12-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_12-$$) & 0FFFF0000h)>>16)  ; high

irq_13:
        dw         ((7e00h+handle_irq_13-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_13-$$) & 0FFFF0000h)>>16)  ; high

irq_14:
        dw         ((7e00h+handle_irq_14-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_14-$$) & 0FFFF0000h)>>16)  ; high

irq_15:
        dw         ((7e00h+handle_irq_15-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_15-$$) & 0FFFF0000h)>>16)  ; high

irq_16:
        dw         ((7e00h+handle_irq_16-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_16-$$) & 0FFFF0000h)>>16)  ; high

irq_17:
        dw         ((7e00h+handle_irq_17-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_17-$$) & 0FFFF0000h)>>16)  ; high

irq_18:
        dw         ((7e00h+handle_irq_18-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_18-$$) & 0FFFF0000h)>>16)  ; high

irq_19:
        dw         ((7e00h+handle_irq_19-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_19-$$) & 0FFFF0000h)>>16)  ; high

irq_20:
        dw         ((7e00h+handle_irq_20-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_20-$$) & 0FFFF0000h)>>16)  ; high

irq_21:
        dw         ((7e00h+handle_irq_21-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_21-$$) & 0FFFF0000h)>>16)  ; high

irq_22:
        dw         ((7e00h+handle_irq_22-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_22-$$) & 0FFFF0000h)>>16)  ; high

irq_23:
        dw         ((7e00h+handle_irq_23-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_23-$$) & 0FFFF0000h)>>16)  ; high

irq_24:
        dw         ((7e00h+handle_irq_24-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_24-$$) & 0FFFF0000h)>>16)  ; high

irq_25:
        dw         ((7e00h+handle_irq_25-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_25-$$) & 0FFFF0000h)>>16)  ; high

irq_26:
        dw         ((7e00h+handle_irq_26-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_26-$$) & 0FFFF0000h)>>16)  ; high

irq_27:
        dw         ((7e00h+handle_irq_27-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_27-$$) & 0FFFF0000h)>>16)  ; high

irq_28:
        dw         ((7e00h+handle_irq_28-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_28-$$) & 0FFFF0000h)>>16)  ; high

irq_29:
        dw         ((7e00h+handle_irq_29-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_29-$$) & 0FFFF0000h)>>16)  ; high

irq_30:
        dw         ((7e00h+handle_irq_30-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_30-$$) & 0FFFF0000h)>>16)  ; high

irq_31:
        dw         ((7e00h+handle_irq_31-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_31-$$) & 0FFFF0000h)>>16)  ; high

irq_32:
        dw         ((7e00h+handle_irq_32-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_32-$$) & 0FFFF0000h)>>16)  ; high

irq_33:
        dw         ((7e00h+handle_irq_33-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_33-$$) & 0FFFF0000h)>>16)  ; high

irq_34:
        dw         ((7e00h+handle_irq_34-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_34-$$) & 0FFFF0000h)>>16)  ; high

irq_35:
        dw         ((7e00h+handle_irq_35-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_35-$$) & 0FFFF0000h)>>16)  ; high

irq_36:
        dw         ((7e00h+handle_irq_36-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_36-$$) & 0FFFF0000h)>>16)  ; high

irq_37:
        dw         ((7e00h+handle_irq_37-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_37-$$) & 0FFFF0000h)>>16)  ; high

irq_38:
        dw         ((7e00h+handle_irq_38-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_38-$$) & 0FFFF0000h)>>16)  ; high

irq_39:
        dw         ((7e00h+handle_irq_39-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_39-$$) & 0FFFF0000h)>>16)  ; high

irq_40:
        dw         ((7e00h+handle_irq_40-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_40-$$) & 0FFFF0000h)>>16)  ; high

irq_41:
        dw         ((7e00h+handle_irq_41-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_41-$$) & 0FFFF0000h)>>16)  ; high

irq_42:
        dw         ((7e00h+handle_irq_42-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_42-$$) & 0FFFF0000h)>>16)  ; high

irq_43:
        dw         ((7e00h+handle_irq_43-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_43-$$) & 0FFFF0000h)>>16)  ; high

irq_44:
        dw         ((7e00h+handle_irq_44-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_44-$$) & 0FFFF0000h)>>16)  ; high

irq_45:
        dw         ((7e00h+handle_irq_45-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_45-$$) & 0FFFF0000h)>>16)  ; high

irq_46:
        dw         ((7e00h+handle_irq_46-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_46-$$) & 0FFFF0000h)>>16)  ; high

irq_47:
        dw         ((7e00h+handle_irq_47-$$)) & 0FFFFh ; low
        dw         08h                         ; code selector
        db         0                         ; reserved
        db         10001110b                 ; flags
        dw         (((7e00h+handle_irq_47-$$) & 0FFFF0000h)>>16)  ; high

end_of_idt:
; =======================================
; idt pointer
; =======================================
idt:	dw	end_of_idt - idt_data - 1
	dd	idt_data


; =======================================
; irq handlers
; =======================================
	bits	32

handle_irq_0:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B8000h], 41h
        mov        byte [0B8001h], 41h
        iret        

handle_irq_1:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B8002h], 41h
        mov        byte [0B8003h], 41h
        iret        

handle_irq_2:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B8004h], 41h
        mov        byte [0B8005h], 41h
        iret        

handle_irq_3:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B8006h], 41h
        mov        byte [0B8007h], 41h
        iret        

handle_irq_4:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B8008h], 41h
        mov        byte [0B8009h], 41h
        iret        

handle_irq_5:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B800Ah], 41h
        mov        byte [0B800Bh], 41h
        iret        

handle_irq_6:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B800Ch], 41h
        mov        byte [0B800Dh], 41h
        iret        

handle_irq_7:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B800Eh], 41h
        mov        byte [0B800Fh], 41h
        iret        

handle_irq_8:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B8010h], 41h
        mov        byte [0B8011h], 41h
        iret        

handle_irq_9:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B8012h], 41h
        mov        byte [0B8013h], 41h
        iret        

handle_irq_10:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B8014h], 41h
        mov        byte [0B8015h], 41h
        iret        

handle_irq_11:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B8016h], 41h
        mov        byte [0B8017h], 41h
        iret        

handle_irq_12:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B8018h], 41h
        mov        byte [0B8019h], 41h
        iret        

handle_irq_13:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B801Ah], 41h
        mov        byte [0B801Bh], 41h
        iret        

handle_irq_14:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B801Ch], 41h
        mov        byte [0B801Dh], 41h
        iret        

handle_irq_15:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B801Eh], 41h
        mov        byte [0B801Fh], 41h
        iret        

handle_irq_16:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B8020h], 41h
        mov        byte [0B8021h], 41h
        iret        

handle_irq_17:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B8022h], 41h
        mov        byte [0B8023h], 41h
        iret        

handle_irq_18:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B8024h], 41h
        mov        byte [0B8025h], 41h
        iret        

handle_irq_19:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B8026h], 41h
        mov        byte [0B8027h], 41h
        iret        

handle_irq_20:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B8028h], 41h
        mov        byte [0B8029h], 41h
        iret        

handle_irq_21:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B802Ah], 41h
        mov        byte [0B802Bh], 41h
        iret        

handle_irq_22:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B802Ch], 41h
        mov        byte [0B802Dh], 41h
        iret        

handle_irq_23:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B802Eh], 41h
        mov        byte [0B802Fh], 41h
        iret        

handle_irq_24:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B8030h], 41h
        mov        byte [0B8031h], 41h
        iret        

handle_irq_25:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B8032h], 41h
        mov        byte [0B8033h], 41h
        iret        

handle_irq_26:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B8034h], 41h
        mov        byte [0B8035h], 41h
        iret        

handle_irq_27:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B8036h], 41h
        mov        byte [0B8037h], 41h
        iret        

handle_irq_28:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B8038h], 41h
        mov        byte [0B8039h], 41h
        iret        

handle_irq_29:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B803Ah], 41h
        mov        byte [0B803Bh], 41h
        iret        

handle_irq_30:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B803Ch], 41h
        mov        byte [0B803Dh], 41h
        iret        

handle_irq_31:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B803Eh], 41h
        mov        byte [0B803Fh], 41h
        iret        

handle_irq_32:
	jmp	short	irq_32_start

	tmp	dw 0

irq_32_start:
        mov        ax, 10h
        mov        ds, ax

	inc	word [tmp]
        mov	ax, [tmp]

        mov        byte [0B8040h], al
        mov        byte [0B8041h], 41h
	
	mov	al, 20h
	out	20h, al

        iret        

handle_irq_33:
        mov        ax, 10h
        mov        ds, ax

	in	al, 60h
        mov        byte [0B8042h], al
        mov        byte [0B8043h], 41h
	
	mov	al, 20h
	out	20h, al

        iret        

handle_irq_34:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B8044h], 41h
        mov        byte [0B8045h], 41h

	mov	al, 20h
	out	20h, al

        iret        

handle_irq_35:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B8046h], 41h
        mov        byte [0B8047h], 41h
        iret        

handle_irq_36:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B8048h], 41h
        mov        byte [0B8049h], 41h
        iret        

handle_irq_37:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B804Ah], 41h
        mov        byte [0B804Bh], 41h
        iret        

handle_irq_38:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B804Ch], 41h
        mov        byte [0B804Dh], 41h
        iret        

handle_irq_39:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B804Eh], 41h
        mov        byte [0B804Fh], 41h
        iret        

handle_irq_40:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B8050h], 41h
        mov        byte [0B8051h], 41h
        iret        

handle_irq_41:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B8052h], 41h
        mov        byte [0B8053h], 41h
        iret        

handle_irq_42:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B8054h], 41h
        mov        byte [0B8055h], 41h
        iret        

handle_irq_43:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B8056h], 41h
        mov        byte [0B8057h], 41h
        iret        

handle_irq_44:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B8058h], 41h
        mov        byte [0B8059h], 41h
        iret        

handle_irq_45:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B805Ah], 41h
        mov        byte [0B805Bh], 41h
        iret        

handle_irq_46:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B805Ch], 41h
        mov        byte [0B805Dh], 41h
        iret        

handle_irq_47:
        mov        ax, 10h
        mov        ds, ax
        mov        byte [0B805Eh], 41h
        mov        byte [0B805Fh], 41h
        iret        

; ===================================================

fim_idt:
	nop
```

* **makefile**
```
all: exec

exec: imagem
	qemu -fda floppy.img

imagem: montar
	cat boot.bin kernel.bin > floppy.img

montar: clear
	nasm -f bin boot.asm -o boot.bin
	nasm -f bin kernel.asm -o kernel.bin

clear:
	rm *.bin -f
	rm *.img -f
```

* Código fonte em java auxiliar para gerar idt.inc:
```
/**
 *
 * @author leo
 */
public class Teste {
    
    public static void main(String[] args) {
            a();
    }
    
    private static void b() {
        for (int i=0; i<48; i++) {
            System.out.println("irq_" + i + ":");
            System.out.println("	dw 	((7e00h+handle_irq_" + i + "-$$)) & 0FFFFh ; low");
            System.out.println("	dw 	08h 			; code selector");
            System.out.println("	db 	0 			; reserved");
            System.out.println("	db 	10001110b 		; flags");
            System.out.println("	dw 	(((7e00h+handle_irq_" + i + "-$$) & 0FFFF0000h)>>16)  ; high");
            System.out.println("");
        }
    }
    
    private static void a() {
        for (int i=0; i<48; i++) {
            
            int ender = Integer.parseInt("b8000", 16);
            int ender2 = Integer.parseInt("b8000", 16);
            
            ender = ender + (i * 2);
            ender2 = ender2 + (i * 2 + 1);
            
            String hex = "000000" + Integer.toHexString(ender).toUpperCase();
            hex = hex.substring(hex.length()-6, hex.length());
            hex = hex + "h";
            
            String hex2 = "000000" + Integer.toHexString(ender2).toUpperCase();
            hex2 = hex2.substring(hex2.length()-6, hex2.length());
            hex2 = hex2 + "h";
            
            System.out.println("handle_irq_" + i + ":");
            System.out.println("	mov	ax, 10h");
            System.out.println("	mov	ds, ax");
            System.out.println("	mov	byte [" + hex + "], 41h");
            System.out.println("	mov	byte [" + hex2 + "], 41h");
            System.out.println("	iret        ");
            System.out.println("");
        }
    }

}
```

## Referências ##
* http://www.osdever.net/tutorials/view/programming-the-pic
* http://www.planet-source-code.com/vb/scripts/ShowCode.asp?txtCodeId=6718&lngWId=3
* http://www.osdevbrasil.net/tutorial/bkerndev/Docs/irqs.htm
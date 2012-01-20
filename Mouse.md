# Mouse #


## PS/2 AUX ##
* Mostrar como manipular o mouse diretamente fazendo uma comunicação direta com hardware, ou seja, sem utilizar INT 33H;
* Le dados do mouse PS/2 (funcionou no Virtual Box, QEMU, e no computador real);
* Boot pelo USB so funcionou em placas mais recentes;
* Mouse USB não funcionou;


## Codigo Fonte em Assembly ##
* Funcionou :o) ... Mostra um cursor na tela que se movimenta conforme o mouse:
```
	org 7c00h

	jmp	short inicio

	nop				; Pad out before disk description

	OEMLabel		db "XXXXXXXX"	; Disk label
	BytesPerSector		dw 512		; Bytes per sector
	SectorsPerCluster	db 1		; Sectors per cluster
	ReservedForBoot		dw 1		; Reserved sectors for boot record
	NumberOfFats		db 2		; Number of copies of the FAT
	RootDirEntries		dw 224		; Number of entries in root dir
					; (224 * 32 = 7168 = 14 sectors to read)
	LogicalSectors		dw 2880		; Number of logical sectors
	MediumByte		db 0F0h		; Medium descriptor byte
	SectorsPerFat		dw 9		; Sectors per FAT
	SectorsPerTrack		dw 18		; Sectors per track (36/cylinder)
	Sides			dw 2		; Number of sides/heads
	HiddenSectors		dd 0		; Number of hidden sectors
	LargeSectors		dd 0		; Number of LBA sectors
	DriveNo			dw 0		; Drive No: 0
	Signature		db 41		; Drive signature: 41 for floppy
	VolumeID		dd 00000000h	; Volume ID: any number
	VolumeLabel		db "TESTEOS    "; Volume Label: any 11 chars
	FileSystem		db "FAT12   "	; File system type: don't change!

	mouse_byte		db 0
	x_mov			db 0
	y_mov			db 0

	x			db 0
	y			db 0
	x_ant			db 0
	y_ant			db 0

inicio:	mov	ax, cs
	mov	ds, ax
	mov	es, ax

; ------------------------------- habilita o mouse / se deu certo imprime letra C
	mov	ah, 0f4h
	call	send_command_to_mouse ; habilita o mouse ps/2

	call	receive_return_from_mouse
	cmp	al, 0fah ; byte recebido foi um ACK (0FAh) ?
	jz	mouse_hab_com_sucesso
	jmp	hab_mouse_cont

mouse_hab_com_sucesso:
	mov	al, 43h ; LETRA C
	call	print_char

hab_mouse_cont:

; ------------------------------- 

denovo:

; ------------------------------- 
	mov	ah, 0ebh
	call	send_command_to_mouse ; ler dados da posicao/botoes do mouse

	call	receive_return_from_mouse
	cmp	al, 0fah ; byte recebido foi um ACK (0FAh) ?
	jz	ack_recebido
	jmp	fim_ler_mouse

ack_recebido:


; -------------------- obtem a posicao/botoes do mouse e atualiza o cursor na tela
posicao_mouse:

	call	receive_return_from_mouse
	mov	byte [cs:mouse_byte], al

	mov	cl, 0
	mov	ch, 0
	add	al, 41h
	mov	dl, al
	call	print_char_at_xy ; exibe a situacao dos botoes do mouse

	call	receive_return_from_mouse
	mov	byte [cs:x_mov], al

	mov	cl, [cs:x]
	mov	byte [cs:x_ant], cl
	add	cl, al
	mov	byte [cs:x], cl

	call	receive_return_from_mouse
	mov	byte [cs:y_mov], al

	mov	cl, [cs:y]
	mov	byte [cs:y_ant], cl
	sub	cl, al
	mov	byte [cs:y], cl

	; --- verifica se a posicao do cursor alterou
	;     se sim, atualiza o cursor do mouse na tela

	mov	al, [cs:x_mov]
	cmp	al, 0
	jnz	atualiza_cursor

	mov	al, [cs:y_mov]
	cmp	al, 0
	jnz	atualiza_cursor

	jmp	short fim_ler_mouse

atualiza_cursor:

	; desenha o cursor do mouse na tela
	mov	cl, [cs:x_ant]
	mov	ch, [cs:y_ant]
	mov	dl, ' '
	call	print_char_at_xy 

	mov	cl, [cs:x]
	mov	ch, [cs:y]
	mov	al, 'X'
	mov	dl, al
	call	print_char_at_xy 

fim_ler_mouse:
	jmp	denovo


; --------------------------------------- wait to send
; out para porta 60h ou 64h precisa aguardar bit 1 (2) ficar 0
wait_to_send:
	in	al, 64h
	and	al, 2
	cmp	al, 0
	jnz	wait_to_send
	ret

; --------------------------------------- wait for read
; ler da porta 60h so pode se o bit 0 estiver setado
wait_for_read:
	in	al, 64h
	and	al, 00100001b ; bit 5 origem pelo mouse / bit 0 significa que tem um byte disponivel
	cmp	al, 00100001b
	jnz	wait_for_read
	ret
	
; --------------------------------------- send command byte to mouse port 60h
; AH = BYTE TO SEND
send_command_to_mouse:
	call	wait_to_send
	mov	al, 0d4h
	out	64h, al
	call	wait_to_send
	mov	al, ah
	out	60h, al
	ret

; --------------------------------------- receive return from mouse / port 60h
; AL = BYTE RECEIVED
receive_return_from_mouse:
	call	wait_for_read
	in	al, 60h
	ret


; --------------------------------------- imprime um char na tela
; AL = BYTE TO PRINT
print_char:
	mov	ah, 0eh
	int	10h
	ret

; --------------------------------------- imprime um char na tela na pos x y
; cl = x
; ch = y
; dl = char
print_char_at_xy:
	pusha
	push	dx
	mov	ax, 0b800h
	mov	ds, ax

	mov	ah, 0
	mov	al, ch
	mov	dx, 160
	mul	dx

	mov	ch, 0
	shl	cx, 1

	add	ax, cx
	mov	bx, ax

	pop	dx
	mov	byte [bx], dl
	mov	byte [bx+1], 07h

	popa
	ret

; -------------------------------------------------------- FIM
	times	510-($-$$) db 0h
	dw	0AA55h
```


## Referências ##
*http://wiki.osdev.org/Mouse_Input


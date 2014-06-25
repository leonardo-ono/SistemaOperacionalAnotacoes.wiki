# Modo Protegido #

## Codigo de exemplo ##

* Finalmente consegui fazer o computador mudar do modo real para **modo protegido** :o) !
```
	bits	16
	org 	7c00h

	jmp short inicioa
	nop

	; =========================================================== OEM BLOCK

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

inicioa:
	jmp inicio

	; =========================================================== OEM BLOCK

	texto 		db "Meu Sistema Operacional ! Preparando para entrar no modo protegido ... ", 00h
	antes 		db "antes ok ", 00h
	depois 		db "depois ok ", 00h
	modoprotegido	db "entrou no modo protegido ", 00h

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

inicio:
	mov	ax, cs
	mov 	ds, ax

	mov	si, texto
	call	puts16

	mov 	ah, 0
	int 	16h

	cli
	lgdt 	[toc]

	mov 	eax, cr0
	or	eax, 1
	mov	cr0, eax ; entrando no modo protegido !

	jmp	08h:pm
bits 32
pm:

	mov	bx, 10h
	mov	ds, bx

	mov	byte [0b8000h], 41h
	mov	byte [0b8001h], 41h
	mov	byte [0b8002h], 41h
	mov	byte [0b8003h], 41h
	mov	byte [0b8004h], 41h
	mov	byte [0b8005h], 41h

	jmp pm

%include "stdio.inc"

	times 	510-($-$$) db 0h
	dw	0AA55h
```

stdio.inc (só funciona no modo real)
```
	bits 16

puts16:
	pusha
.loop:
	lodsb
	or	al, al
	jz	puts16done
	mov	ah, 0eh
	int	10h
	jmp	.loop
	popa
puts16done:
	popa
	ret
```

## Referências ##

* http://www.brokenthorn.com/Resources/OSDev8.html <-- esse aqui eh que funcionou para mim
* http://prodebug.sourceforge.net/pmtut.html
* http://www.monstersoft.com/tutorial1/PM_intro.html

	
The entire memory map of 6502ctrl is occupied by ram. 
This means all 64KB memory is available for CPU to use, that include vectors($FFFA-$FFFF), zero page($00xx), and stack area($01xx).
On the other hand, *no input/output device is mapped* in the memory of CPU. 
Therefore, all of the I/O should be requested via Direct Memory Access (DMA).

The following figure explains how 'WAI' instruction on W65C02 is used to DMA.

<img src="https://github.com/kuwatay/6502ctrl/raw/main/DMA-request.png" alt="DMA" width="500"/>

## DMA CALL Procedure

1. Place DMARQ address just before WAI instruction
1. DMARQ memory chunk should include the following parameters;
    - DMA Number (byte)
    - DMA Command (byte)
    - DMA Request block address (word) (will be used in future inplementation)
    - DMA data  (byte)
1. Jump to WAI instruction
1. DMA is carried out by supervisor, and the result will be stored in DMARQ area
1. After the DMA, PC will be the next statement of WAI

> Please make sure *interrupt (IRQ) is disabled*.
>  Use *'SEI'* instruction beforehand,

## Example to put char to console
```asm
DMA_SIO = 1

DMA_RESET = 1	
DMA_READ = 2
DMA_WRITE = 3	
DMA_STATUS = 4

	;; putc
putc:	sta dmach
	bra putc1
	.word dmarq
putc1:	wai
	rts

dmarq:
	.byte DMA_SIO 		; dmano
	.byte DMA_WRITE		; write
	.word $ffff		; dma request block address (unused for SIO)
dmach:
	.byte 0			; dma data byte
```

## Example to get char from console 
```asm
DMA_SIO = 1

DMA_RESET = 1	
DMA_READ = 2
DMA_WRITE = 3	
DMA_STATUS = 4

	;; getc
	.word dmarq
getc:	wai
	lda dmach
	rts

dmarq:
	.byte DMA_SIO 		; dmano
	.byte DMA_READ		; read
	.word $ffff		; dma request block address (unused for SIO)
dmach:
	.byte 0			; dma data byte
```
## More examples

More examples are found in the following folder
https://github.com/kuwatay/6502ctrl/tree/main/examples

### hello
print simple message

https://github.com/kuwatay/6502ctrl/tree/main/examples/hello

### echo
echo back program

https://github.com/kuwatay/6502ctrl/tree/main/examples/echo

### wozmon
Apple 1 monitor by steve wozniak

https://github.com/kuwatay/6502ctrl/tree/main/examples/wozmon

### Universal Monitor
Universal monitor by Electrelic, found at https://electrelic.com/electrelic/node/1317

https://github.com/kuwatay/6502ctrl/tree/main/examples/unimon

(requires The Macroassembler AS ar http://john.ccac.rwth-aachen.de:8000/as/）

### OSI (Microsoft) BASIC
Microsoft Basic for 6502 micro computer, found at http://searle.x10host.com/6502/Simple6502.html

https://github.com/kuwatay/6502ctrl/tree/main/examples/osi_basic

(requires ca65 assembler which included in cc65 toolchain https://github.com/cc65/cc65)

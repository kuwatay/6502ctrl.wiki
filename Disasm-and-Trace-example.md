Trace and disasmble

## enable watch
```
6502ctrl:/>watch opfetch
6502ctrl:/>watch bus
6502ctrl:/>watch
watch status:
	memrd	disabled
	memwr	disabled
	opfetch	0000-ffff
	bus	0000-ffff
	dma	disabled
```
## clear memory $200-$300 and load 'loop.bin'
```
6502ctrl:/>fill 200 300 0
6502ctrl:/>loadbin 200 loop.bin
```
## disasm $200
```
6502ctrl:/>disasm 200
00200 4c 00 02    L..  JMP $0200
00203 00          .    BRK
00204 00          .    BRK
00205 00          .    BRK
00206 00          .    BRK
00207 00          .    BRK
00208 00          .    BRK
00209 00          .    BRK
0020a 00          .    BRK
0020b 00          .    BRK
0020c 00          .    BRK
0020d 00          .    BRK
0020e 00          .    BRK
0020f 00          .    BRK
```
## trace program from $200
```
6502ctrl:/>reset 200
6502ctrl:/>s 10
	fffc 00      PH-H rd    /vp      rdy         /rame          <- fetch reset vector
	fffd 02      PH-H rd    /vp      rdy         /rame          <- fetch reset vector
00200 4c 00 02    L..  JMP $0200
	0200 4c L    PH-H rd        sync rdy         /rame          <- fetch opcode (sync)     
	0201 00      PH-H rd             rdy         /rame          <- fetch operand          
	0202 02      PH-H rd             rdy         /rame          <- fetch operand         
00200 4c 00 02    L..  JMP $0200
	0200 4c L    PH-H rd        sync rdy         /rame          
	0201 00      PH-H rd             rdy         /rame          
	0202 02      PH-H rd             rdy         /rame          
00200 4c 00 02    L..  JMP $0200
	0200 4c L    PH-H rd        sync rdy         /rame          
	0201 00      PH-H rd             rdy         /rame   
``` 
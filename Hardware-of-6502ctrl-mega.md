# 6502ctrl-mega Hardware Note

6502ctrl-mega is the simplest implementation. Almost all of the pins of w65c02 is directory connected to Arduino mega ports.
As Arduino mega has enough pins, no I/O expander is used.

Please refer the following schematic for pin assignment.

## Schematic

<a href="https://github.com/kuwatay/6502ctrl/raw/main/hardware/rev2b/w65c02ctrl-mega2b-schematic.png">
<img src="https://github.com/kuwatay/6502ctrl/raw/main/hardware/rev2b/w65c02ctrl-mega2b-schematic.png" alt="schematic" width="700"/>
</a>

## PCB

<a href="https://github.com/kuwatay/6502ctrl/raw/main/hardware/rev2/6502ctrl-mega2-pcbimage.png">
<img src="https://github.com/kuwatay/6502ctrl/raw/main/hardware/rev2/6502ctrl-mega2-pcbimage.png" alt="PCB" width="700"/>
</a>

## BOM

|Reference	 |Quantity	 |Value|
|--------|--------|--------|
|C1 C2 C3 	|3	|100nF Ceramic Cap|
|D1 	|1	|LED 3mm|
|J1 	|1	|1x2 Pin Header *note 1|
|P1 	|1	|2x18 Pin Header|
|P2 -P4,P6,P7	|5	|1x8 Pin Header|
|P5 	|1	|1x10 Pin Header|
|R1 R2 R3 R4 	|4	|3.3k 1/6W register|
|R5 	|1	|10k 1/6W register|
|R6 	|1	|1k 1/6W register|
|SW1 	|1	|Tactile Switch|
|U1 	|1	|W65C02 with 40pin socket|
|U2 	|1	|128MB RAM such as HD628128 with 32pin socket|
|U3 	|1	|74HC00 with 14pin socket|
|U4 	|1	|MicroCardAdapter [ali express link](https://ja.aliexpress.com/item/2038555689.html?spm=a2g0s.9042311.0.0.27424c4dvlJG7j) *note 2|
|D2 	|1	|REV2 BOARD REQUIRE shotkey diode (example is 1SS106) |

NOTE1: A16 Jumper is not used in current implementation

NOTE2: MicroCardAdapter can be installed vertical ,without modification, or horizontal with pin re-arranged. 


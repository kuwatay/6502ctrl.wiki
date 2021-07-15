# DMA I/O request

No Input/Output device is connected to the W65C02 on 6502ctrl board. 

All of the I/O should be requested via Direct Memory Access (DMA).

The following figure explains how 'WAI' instruction on W65C02 is used to DMA.

<img src="https://github.com/kuwatay/6502ctrl/raw/main/DMA-request.png" alt="DMA" width="500"/>

- Place DMARQ address just before WAI instruction
- DMARQ memory should include the following
  - DMA Number
  - DMA Command
  - DMA Request block address (will be used in future inplementation)
  - DMA data

- Make sure interrupt (IRQ) is disabled 
  use 'SEI' instruction beforehand
- jump to WAI instruction
- DMA is carried out and the result will be stored in DMARQ area
- after the DMA, PC will be the next statement of WAI
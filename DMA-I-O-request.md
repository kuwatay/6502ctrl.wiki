# DMA I/O request

No Input/Output device is connected to the W65C02 on 6502ctrl board. 

All of the I/O should be requested via Direct Memory Access (DMA).

The following figure explains how 'WAI' instruction on W65C02 is used to DMA.

<img src="https://github.com/kuwatay/6502ctrl/raw/main/DMA-request.png" alt="DMA" width="500"/>

1. Place DMARQ address just before WAI instruction
1. DMARQ memory chunk should include the following parameters;
    - DMA Number (byte)
    - DMA Command (byte)
    - DMA Request block address (word) (will be used in future inplementation)
    - DMA data  (byte)
1. Jump to WAI instruction
1. DMA is carried out by supervisor, and the result will be stored in DMARQ area
1. After the DMA, PC will be the next statement of WAI

:::note warn
Make sure interrupt (IRQ) is disabled 
  use 'SEI' instruction beforehand
:::
# DMA I/O request

No Input/Output device is connected to the W65C02 on 6502ctrl board. 

All of the I/O should be requested via Direct Memory Access (DMA).

The following figure explains how 'WAI' instruction on W65C02 is used to DMA.

![](https://github.com/kuwatay/6502ctrl/DMA-request.png)
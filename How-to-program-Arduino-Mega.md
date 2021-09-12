## If you have build environment of AVR

% make install

## If you want to just write the firmware 

% avrdude -c wiring -p atmega2560 -D -P /dev/cu.usbserial-1410 -b 115200 -U flash:w:6502ctrl.hex
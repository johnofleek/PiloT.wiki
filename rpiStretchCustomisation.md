First tried from

[www.raspberrypi.org](https://www.raspberrypi.org/documentation/configuration/uart.md)

On the Raspberry pi3 with Stretch

### To Enable the serial port /dev/ttyS0 no console 
```
sudo raspi-config
Select option 5  - Interfacing options
   then option P6 - Serial
      and select No 
Exit raspi-config.
```

To talk to the serial port  
```
sudo minicom -b 115200 -o -D /dev/ttyS0
```


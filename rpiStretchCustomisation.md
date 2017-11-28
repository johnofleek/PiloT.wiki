__Configuration copied from__  
[www.raspberrypi.org](https://www.raspberrypi.org/documentation/configuration/uart.md)

On the Raspberry pi3 with Stretch

__To enable the serial port /dev/ttyS0 no console__  
```
sudo raspi-config
Select option 5  - Interfacing options
   then option P6 - Serial
      and select No 
Exit raspi-config.
```

__Talk to the serial port__  
  
```
sudo minicom -b 115200 -o -D /dev/ttyS0
```


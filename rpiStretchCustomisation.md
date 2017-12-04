__Configuration copied from__  
[www.raspberrypi.org](https://www.raspberrypi.org/documentation/configuration/uart.md)

### Raspberry pi3 with Stretch
The following instructions configure the Raspberry PI OS to enable ttyS0 so that it can communicate with the Pilots hardware UART via the 40 way connector. Note the restrictions on ttyS0 documented in the link above. Note that it is possible to configure the OS such that ttyACM0 is available there is a trade-off with the pi3 built in radio functionality 

__Check serial port is disabled__  
In stretch GUI  
```
Preferences > Raspberry Pi Configuration  

Interfaces - check box "Serial: Disabled"
```

__To enable the serial port /dev/ttyS0 no console__  
```
sudo raspi-config
Select option 5  - Interfacing options
   then option P6 - Serial
      Would you like login shell to be available over serial 
      <NO>
      Would you like the serial port hardware to be enabled 
      <YES> 
Exit raspi-config.
```

__Talk to the serial port__  
  
```
sudo minicom -b 115200 -o -D /dev/ttyS0
```

  
  
### Raspberry pi2 with Stretch
The following instructions configure the Raspberry PI OS to enable ttyAMA0 so that it can communicate with the Pilots hardware UART via the 40 way connector. 

__Check serial port is enabled__
In stretch GUI  
```
Preferences > Raspberry Pi Configuration  

Interfaces - check box "Serial: Enabled"
```

__To enable the serial port /dev/ttyAMA0 no console__  
```
sudo raspi-config
Select option 5  - Interfacing options
   then option P6 - Serial
      Would you like login shell to be available over serial 
      <NO>
      Would you like the serial port hardware to be enabled 
      <YES> 
Exit raspi-config.
```

__Talk to the serial port__  
  
```
sudo minicom -b 115200 -o -D /dev/ttyAMA0
```

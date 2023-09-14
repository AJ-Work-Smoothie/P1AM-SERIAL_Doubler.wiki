# Using two P1AM-Serial modules with the P1AM!

Sometimes you just need more serial ports! Between modbus, SCPI, ASCII, and the hundred other protocols that work via RS232, sometimes you just can't combine different protocols and need more physical ports. Fear no more, I've done all of the heavy lifting for you! I've designed a circuit board and modified the code for this library to enable to usage of another P1AM-Serial module expanding the amount of ports from 2 to 4!

The adapter board files are in this repository as "P1AM_SerialDoubler_Adapter". Within that zip, there are DXF board outlines, gerber files, and eagle files for the adapter PCB. You can also use these files as a proper outline to make your own custom board for the proto module. PCBs can be ordered very cheaply from places like JLCpcb or PCBWay for less than $20. Obviously through-hole pin headers couldn't be use as the pins connections needed to be rearranged for the secondary module. So "splayed leg" 2.54mm pitch pin headers were used instead. The "splayed leg" male pin headers are available for purchase from Digikey, manufacturer part # M20-8771042, Digikey part # 952-3263-ND. The female pin headers are just your normal headers with the pins splayed out manually with a pair of pliers. Make sure the female headers go on the side of the PCB with the text. It only takes a minute or two to do. 

### Circuit board assembly: 

![](https://github.com/AJ-Work-Smoothie/P1AM_4x_Serial/blob/e2e3d06caa49c2a322ea1f571bb7786ce0cdada3/img/front.png)
![](https://github.com/AJ-Work-Smoothie/P1AM_4x_Serial/blob/e2e3d06caa49c2a322ea1f571bb7786ce0cdada3/img/back.png)

The power pins are a bit longer than the rest, so use angle cutters to trim the shroud and the pins down to the same height as the other pins. 

![](https://github.com/AJ-Work-Smoothie/P1AM_4x_Serial/blob/e2e3d06caa49c2a322ea1f571bb7786ce0cdada3/img/shaves.png)

### All put together: 
I forgot to plug in the power module for the photo, but you get the idea. 
![](https://github.com/AJ-Work-Smoothie/P1AM_4x_Serial/blob/e2e3d06caa49c2a322ea1f571bb7786ce0cdada3/img/assy.png)

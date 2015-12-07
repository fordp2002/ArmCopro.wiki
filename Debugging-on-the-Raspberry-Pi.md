The Raspberry Pi is a great little computer but getting anything done by continually updating an SD in a host PC (Crash and Burn) will get you nowhere quick. I know this as this was my first few hours of getting a tool chain that worked and all the right files on the SD Card to make it do something was frustrating.

Well I have gone through all that and of course there is a better way.

A great way to debug a system is using JTAG or Serial Wire Debug. The Raspberry Pi can indeed be debugged this way through some of the pins on the GPIO header, but you need a JTAG interface and you need to reconfigure lots of pins on the GPIO header using an SD card to get started.

There is more information on JTAG debugging [here](http://sysprogs.com/VisualKernel/tutorials/raspberry/jtagsetup/).

There is a another alternative and that is [GDB remote debugging](https://en.wikipedia.org/wiki/Gdbserver) using a serial lead. We need a program running again on SD card called a GDB stub which is a [small program running](https://github.com/jamieiles/rpi-gdb/) on the Pi. We then connect to the two serial pins (and ground) using a 3.3V logic level serial interface. An USB to FTDI serial lead is an easy way to do this.

We can then send our code (elf file) to the Pi and run and debug it, without the need to touch the SD Card or the Pi.

[GDB](https://en.wikipedia.org/wiki/GNU_Debugger) is a command line debugger and yes you can get real work done with that. We tend to have very large screens these days and the command line does not make great use of that real estate. 

Over the years more visual ways to debug were created. The biggest open source IDE in the world is [Eclipse](https://eclipse.org/). It started as debugger for applications written in Java but has grown in all directions. It is a cross platform application written in Java. In the past it was very slow and poor for writing C and C++ programs. It is now very mature and capable. I will warn you however it has quite a quirky user interface and and steep learning curve but it is a very capable IDE.

The [GNU ARM Eclipse](http://gnuarmeclipse.github.io/) project provide some great plug-ins they are more focused on Micro-controllers but with a few tweaks to the options can be made to make code for the Raspberry Pi.

The Raspberry Pi is a great little computer but getting anything done by continually removing the SD Card and putting a binary on it and putting it in back in the Pi and hoping it is going to work will get you nowhere quick.

I know this as this was my first few hours of getting a tool chain that worked and all the right files on the SD Card to make it do something WILL be frustrating.

Well I have gone through all that and of course there is a better way.

A great way to debug an are is using JTAG or Serial Wire Debug. The Raspberry Pi can indeed be debugged this was through some of the pins on the GPIO header, but you need a JTAG interface and you need to reconfigure lots of pins on the GPIO header using an SD card to get started.

There is a simpler alternative and that is GDB remote debugging using a serial lead. We need a program running again on SD card called a GDB stub which is a small program running on the Pi. We then connect to the two serial pins (and ground) using a 3.3V logic level serial interface. An USB to FTDI serial lead is an easy way to do this.

We then need to get a GDB Stub such as [this](https://github.com/jamieiles/rpi-gdb/).

We build that using our toolchain and put it on a SD Card boot the Pi with it connect the cable and then from a PC run GDB and from there we can send our code (elf file) to the Pi and run and debug it.

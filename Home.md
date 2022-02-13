# Black Magic Probe - MSP430 Edition

The Black Magic Probe/MSP430 Edition is a conceptually based  on the 
Black Magic Probe used for ARM. It is a modern, in-application 
debugging tool for embedded MSP430 microprocessors, as a alternative 
to the TI MSP-FET. It allows you see what is going on 'inside' an 
application running on an Texas Instruments MSP430 microprocessor 
while it executes. It is able to control and examine the state of 
the target microprocessor using a JTAG or Spy-Bi-Wire (SBW) port 
and on-chip debug logic provided by the microprocessor. The probe 
connects to a host computer using a standard USB interface. The 
user is able to control exactly what happens using the GNU source 
level debugging software, GDB.

> This project is not related to the ARM edition. It source code 
> is a complete different approach, even programming language.
> Also MSP430 uses a partial JTAG implementation. The name was 
> kept because of the concept behind the tool: Open source and
> hardware and GDB as the debugging software.


# Features

- Targets MSP430 microprocessor and variants, covering all released 
families.
- Connects to the target processor using the JTAG or Spy-Bi-Wire Debug (SWD) interface.
- Provides full debugging functionality, including: flash memory 
breakpoints, memory and register examination, flash memory 
programming, etc.
- Interface to the host computer is a standard USB CDC ACM device 
(virtual serial port), which does not require special drivers on 
Linux or OS X (TBD).
- Implements the GDB extended remote debugging protocol for seamless 
integration with the GNU debugger and other GNU development tools.
- Implements USB DFU class for easy firmware upgrade as updates 
become available (TBD).
- Works with Windows, Linux and Mac environments.
- Embeds a database containing almost 500 family devices, with 
programming parameters, such as memory addresses and flash timing 
for a seamless compatibility.


# The Black Magic Probe MSP430 Edition allows you to

- Load your application into the target Flash memory or RAM.
- Single step through your program.
- Run your program in real-time and halt on demand.
- Examine and modify CPU registers and memory.
- Obtain a call stack backtrace.
- Set up to 8 hardware assisted breakpoints (depends on device).


# Supported Targets


# Getting Hardware


# Other Hardware to run the BMP debugger



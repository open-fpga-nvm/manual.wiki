# Hardware Set up
The whole scheme has been evolved with following apparatus:

1.FPGA Development Boards: Nexys-3 
1.Daughter Board
1.PC, Accessories and connectors	

The Nexys3 is a ready-to-use digital circuit development platform based on the Xilinx Spartan-6 LX16 FPGA.  In addition it also have relevant peripherals including 32Mbytes Phase Change nonvolatile memory, a 10/100 Ethernet PHY, 16Mbytes of Cellular RAM, USB-UART, USB host port for mice and keyboards, and high-speed expansion connector, 4-digit seven-segment display, 100MHz CMOS oscillator, Adept USB port, power jacks and so on; but only bolded ones are used in our particular case. Nexys-3 board was exploited in order to design the distinct memory controller for the purpose to extract the device characteristic in an optimized efficient way. For more information on nexys3 please visit: http://www.digilentinc.com/Data/Products/NEXYS3/
A General purpose Computer with keyboard, mouse and monitor is used for user application to serve the purpose of both configuring FPGA and for providing the test instruction for the memory device under test and also collecting all the DUT characteristic data to save into it. A total customized host application has been build into it so that the programmable directed data can be collected depending on the DUT type and test category.
Customized Daughter board has been designed depending on the memory type so that it can be accordingly connected to the memory controller, built in Spartan-6 FPGA through nexys-3 development board’s high-speed expansion connector. 

# FPGA and Daughter board
1. [FPGA: Nexys3](Set up FPGA)
1. Daughter board
    * [PCB](PCB Design)
    * Memory Slot
    * Etc. : Header, Connectors

# Experiment
1. Button A = reset
1. Button B = pause

# Serial communication
    * MRAM
    * TLC-NAND
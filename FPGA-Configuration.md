#FPGA

##NVM Controller 
_FPGA Based Hardware Prototype: NVM Controller ! ! !_

Our specific goal is to design a NVM controller with FPGA. In this section we will briefly describe the board we have used, the FPGA with we are implementing this and detail on NVM-controller itself. But first we explain how we come to a point to select FPGA and board.

##NVM Controller required Property:

**System Requirement**: Determined by board and FPGA

1. One single Controller that may control all (at least): MRAM, TLC-Nand, PCM etc.
1. Number of I/O control signals
1. Vcc range
1. Oscillator range
1. Variable system clock requirement
1. May provide the Maximum current consumption for each NVM
1. Separate Vdd and Vddq requirement:
1. I/O speed
1. I/O Current density
1. I/O static-shock protection requirement
1. Flexible Debug Facility

**Controller Design Requirement**: Depends only on FPGA

1. Number of gates need to design this kind of controller
1. Number of SRAM
1. Number of Register
1. Clock management availability


#Deal with FPGA
Before Start with our NVM Controller Design, we will look back into short FPGA basic.

In this part, we will learn to deal with FPGA. This part is for newcomer in FPGA-field. You may like to skip this part if you are previously experienced.

###Pre-requisite
- Digital Design
- Hardware Description Language

###Basic Blocks

###FPGA-Synthesis-able Code

###Generic Synthesis Step

#Spartan6

###Features

###Specific Synthesis steps


 
#FPGA Development Board : Nexys-3

The Nexys3 is a ready-to-use digital circuit development platform based on the Xilinx Spartan-6 LX16 FPGA.  In addition it also have relevant peripherals including 32Mbytes Phase Change nonvolatile memory, a 10/100 Ethernet PHY, 16Mbytes of Cellular RAM, **USB-UART**, USB host port for mice and keyboards, and **high-speed expansion connector**, **4-digit seven-segment display**, **100MHz CMOS oscillator**, **Adept USB port**, power jacks and so on; but only bolded ones are used in our particular case. Nexys-3 board was exploited in order to design the distinct memory controller for the purpose to extract the device characteristic in an optimized efficient way. For more information on nexys3 please visit: http://www.digilentinc.com/Data/Products/NEXYS3/
A General purpose Computer with keyboard, mouse and monitor is used for user application to serve the purpose of both configuring FPGA and for providing the test instruction for the memory device under test and also collecting all the DUT characteristic data to save into it. A total customized host application has been build into it so that the programmable directed data can be collected depending on the DUT type and test category.
Customized Daughter board has been designed depending on the memory type so that it can be accordingly connected to the memory controller, built in Spartan-6 FPGA through nexys-3 development board’s high-speed expansion connector. 

1. [Manual](http://www.digilentinc.com/Data/Products/NEXYS3/Nexys3_rm_V2.pdf)
1. [Schematic](http://www.digilentinc.com/Data/Products/NEXYS3/NEXYS3_sch.pdf)
2. Configuration with verilog.

#NVM Controller Design

###Design Object

###Function

###Black Box

###Basic Blocks

###Exploiting Nexys-3: Spartan-6

- UART
- Clocking
- Communication
- Data Storage
- Spartan-6 --> Nexys-3 I/O Assignment 
- Configuration


#MRAM Controller
 
###Memory Map

###Instruction Set

###Time Control Signal

###Operation Mode

#TLC-Nand Controller
 
###Memory Map

###Instruction Set

###Time Control Signal

###Operation Mode


#Helpful Tools and Tutorials


**Download**

1. [Install Window-7]()
1. [Install Modelsim]()
1. [Install ISE]()
1. Verilog files
  -  [MRAM]()
  -  [TLC_Nand]()

**Tutorials**

1. [FPGA Basic]()
1. [SPARTAN-6]()
1. [Nexys-3]()
1. [Verilog]()
1. [NVM Controller]()
1. [Memory Hierarchy in Comp-Arch]()
1. [NVM]() 

#Table of contents
* Home
* [Scheme Structure](Structure)
 - [FPGA Based NVM Controller](FPGA Configuration)
 - [NVM Daughter Board in PCB](PCB Design)
 - [Software Development for Application Host](Parse Writing) 
* [Hardware Setup](Setup)
 - [Apparatus](Setup)
 - [Scheme](Structure)
 - [Prerequisite](Setup)
 - [Step by Step Set up](Setup)
 - [Test Procedure](NVM Test Result)
* [NVM Test and Result](NVM Test Result) 
* [Tutorial](Tutorial)
* [Resources](Resources)
* [Appendix](Appendix)
* [Contact](Contact)
* [Disclaimer](Disclaimer)
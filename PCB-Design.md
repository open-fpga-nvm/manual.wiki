#NVM Daughter Board
Custom Printed Circuit Daughter Board for proper connection with memory controller!

This short guidance will direct you from selection to layout your own PCB for the NVM you need to connect to your memory controller  in no time. If you are using
  
i. Nexys-3 FPGA development board for your memory controller and its VHDCI expansion for connecting your NVM and 
ii. the same NVM like ours: [MRAM-MR2A16A](www.everspin.com/getdatasheet/MR2A16A), TLC-NandFlash-MT29F64G08EBAA
 
you may directly use our gerber files, and the components for PCB order and assembly. And when you do so, it is assumed that you have clear understanding about the purpose and type of each I/O, PCB Layout, components etc. Either-way steps and procedures are common.  

##Demonstration
This demonstration is for the beginners; you may like to skip this part and directly i) download PCB layout tool ii) design your PCB iii) make gerber file iv) order PCB v) select components vi) Assemble it. Da Da..... the whole process should not take more than a week, and for experts this is actually less than a day job to finish..... 

For beginners like me I got to go through following questions, procedures, steps and have learnt from my own mistake.
1. **Why we need PCB:** Well our purpose is simply to connect the NVM 

## Tools and Tutorials
1. [Install PCB Artist](http://www.4pcb.com/free-pcb-layout-software/?gclid=COGniuG9j8UCFQopaQodQUgAnw)
1. [Helpful PCB tutorial](http://server.ibfriedrich.com/wiki/ibfwikien/images/d/da/PCB_Layout_Tutorial_e.pdf)
1. Component search: [Digikey](http://www.digikey.com/), [Amazon](http://www.amazon.com/), [Micron-distributors](http://www.micron.com/support/how-to-buy/authorized-distributors), [Everspin-distributors](http://www.everspin.com/sales#tab_dis-na)
1. Calculators
    * [Trace Width](http://www.4pcb.com/trace-width-calculator.html)
    * [Unit Converters](http://www.4pcb.com/metric-converter.html)
    * [Other](http://daycounter.com/Calculators/)

## Daughter Board Design
1. Daughter Board Component Layout
    * MRAM-DIP-Socket
    * TLC-Nand-DIP-Socket
    * PCM-DIP-Socket
    * VHDCI Connectors
    * SATA Connectors
1. Gerber Files
    * MRAM
    * TLC-Nand
    * PCM

## Pin Connection
1. Memory I/O
    * MRAM
    * TLC-Nand
    * PCM
1. VHDCI Expansion in Nexys3 for Spartan-6

### Memory : Spartan6 connection
* MRAM
* TLC-Nand
* PCM


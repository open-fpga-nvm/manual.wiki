#Open-NVM: 

In recent years, multiple non-volatile memory (NVM) technologies have demonstrated great potential in resolving the critical challenges of modern memory systems, namely density, latency, and power. Since these state-of-the-art NVMs offer high storage capacity and reasonable performance with low power, extensive research is being carried out to fit in the NVMs into the different layers of the existing memory hierarchy. 

Even though existing publicly available studies have explored theoretical potential of the NVMs and offered unprecedented insight into new memory management of NVM systems, for most part, they provide data generated
from overly simplified analytic models or from simulation based studies that have not yet been verified for real devices. Accurate characterization of real device samples is essential for understanding the true potential of the emerging non-volatile memories (NVMs), and identifying their optimal placement in the memory hierarchy. Though NVM products are now available from different manufacturers, lack of appropriate NVM controller
and evaluation platform in the public domain is the main challenge in extracting empirical data from these emerging NVM technologies.

To address this challenge, we have developed **Open-NVM** - _an opensourced Field-Programmable Gate Array (FPGA) based NVM evaluation and characterization platform equipped with an efficient, highly configurable NVM controller_. Our OpenNVM can cope with diversified memory transactions and cover a variety of evaluation workloads without any FPGA logic block updates. In our design, while evaluation scripts are managed by a host, all the NVM-related transactions are handled by our FPGA-based NVM controller connected to the hardware circuit board that accommodates different types of NVM product and our custom-made power measurement board. 

This open scheme has been developed to generate exhaustive, empirical data of emerging non-volatile memory in a configured, programmable FPGA based hardware prototype in order to serve the area in research on memories especially non-volatile type. This memory-characterizing platform is able to provide the prescribed archive to extract the intrinsic **parameters** of various Nonvolatile memories; Such as:
* Latency
* Power Consumption
* Retention time
* Non-Volatility
* Endurance


##Overview
Open-FPGA-NVM is a FPGA based hardware prototype as a NVM controller, designed to serve the purpose to collect Empirical Data of new generation memory chip such as Everspin’s MRAM, Numonyx PCM, Micron’s Nand-Flash and so on. This wiki is for a complete navigated guidance, from set up to data-collection. This precedent work is developing under Computer Architecture Memory system LAB (CAMELAB) of Dr. Jung at University of Texas at Dallas to establish a comprehensive scheme to test, characterize and evaluate the emerging memory technologies, which will serve in anticipated research to build model as well as system in order to leverage the advantages of different memory technologies for particular or universal application.



     

## Key Features: 
* MRAM, PCM and Nand-flash-TLC Characterization
* Option to test access speed, non-volatility, standby or active power, retention time and endurance.
1. Synchronous, single, burst or chunk DUT access with adjustable read or write latency @ 500MHz clock speed.
1. Able to Process 40 high speed I/O control to the DUT
1. 2nS precision in timing measurement
1. 10 mW on 1ms time elapse precision in power measurement
1. Full access to Memory-DUT, 100% place and pattern checkable 
1. Auto characteristic plot extraction according to user’s instruction
1. Hardware Prototype: Configurable controller design in Verilog HDL, easily reconfigurable for system level analysis or mimic any issues
1. Auto Latency detection
1. Auto power measurement
1. Operable in two practical modes: 

  1. User interactive mode 
  1.  Speed-test Mode 

 
This wiki is full step by step tour, so that one can easily mimic this to build their own FPGA scheme, as a memory-controller either to characterize NVM or build any new NVM-system. This will also help in directing many FPGA based IC test and building any FPGA based prototype.

If you feel that **Open-FPGA-NVM** is supportive to your own work, please refer our [NVM-FPGA]() paper. 
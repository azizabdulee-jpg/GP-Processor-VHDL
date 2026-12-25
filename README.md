[![Back to Top](backontop.gif)](index.html)

# General-Purpose Processor Design

**(ESD Book Chapter 3, Figure 3.15)**

As indicated in the previous part, an Application Specific Integrated Circuit (ASIC) is specified with behavior descriptions which are presented in the form of particular algorithm or flowchart. A general purpose processor, on the other hand, is specified completely by its *instruction set* (IS). A sequence of instructions is required for the computation of a mathematical expression or any other similar computational task. To illustrate the whole procedure, a simple *Pseudo-Microprocessor* model is used which contains seven instructions (ESD book figure 3.7). The RT level design method from previous examples is used again to construct this microprocessor. The CPU will *fetch*, *decode*, and *execute* each instruction in order to get the final result.

For test purposes, a short program (sequential instructions) is loaded into the memory. After execution, this program will obtain 10 Fibonacci Numbers, and store the results into specific memory address. The design was implemented using Active-HDL and Synopsys Design Compiler. (Please note that `PC.vhd` needs a little modification to get correct synthesis result. Just a practice for the reader.)

## Design Files

| **Top Level Structural Code** | **Design Hierarchy** | **Test Bench of CPU Design** |
| :---: | :---: | :---: |
| [microprocessor.vhd](microprocessor.vhd) | [cpuhierarchy.jpg](cpuhierarchy.jpg) | [TB_mp.vhd](TB_mp.vhd) |
| **Control Unit** | **Block Diagram** | **Data Path** |
| [ctrl_unit.vhd](ctrl_unit.vhd) | [cpublock.jpg](cpublock.jpg) | [datapath.vhd](datapath.vhd) |
| [controller.vhd](controller.vhd) [PC.vhd](PC.vhd)<br>[IR.vhd](IR.vhd) [bigmux.vhd](bigmux.vhd) | **Memory**<br>[memory.vhd](memory.vhd) | [smallmux.vhd](smallmux.vhd) [reg_file.vhd](reg_file.vhd)<br>[alu.vhd](alu.vhd) [obuf.vhd](obuf.vhd) |

## Synopsys Synthesis Script Files

* [cpusyn.scr](cpusyn.scr)
* [syn_ctrl_unit.inc](syn_ctrl_unit.inc), [syn_PC.inc](syn_PC.inc), [syn_IR.inc](syn_IR.inc), [syn_datapath.inc](syn_datapath.inc), [syn_reg_file.inc](syn_reg_file.inc)
* [syn_alu.inc](syn_alu.inc), [syn_memory.inc](syn_memory.inc)
* [syn_controller.inc](syn_controller.inc), [syn_obuf.inc](syn_obuf.inc), [syn_bigmux.inc](syn_bigmux.inc), [syn_smallmux.inc](syn_smallmux.inc)

## Simulation

| **Behavior Simulation Script File** | **Simulation Waveform** | **Gate-Level Simulation Script File** |
| :---: | :---: | :---: |
| [cpusim.scr](cpusim.scr) | [cpusim1.jpg](cpusim1.jpg) [cpusim2.jpg](cpusim2.jpg) | [cpugatesim.scr](cpugatesim.scr) |

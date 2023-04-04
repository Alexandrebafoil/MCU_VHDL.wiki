([source file](https://github.com/Alexandrebafoil/MCU_VHDL/blob/main/MCU_VHDL.srcs/sources_1/new/bram.vhd))\
([simulation file](https://github.com/Alexandrebafoil/MCU_VHDL/blob/main/MCU_VHDL.srcs/sim_1/new/bram_tb.vhd))\
([test file](https://github.com/Alexandrebafoil/MCU_VHDL/blob/main/MCU_VHDL.srcs/sources_1/new/test_bram.vhd))

The FPGA we are using _(Xilinx spartan 7)_ has embedded **Block RAM** that we are going to use (at least on a first time) as the ram of our MCU.

The Bram component is implementing the use of this bram and the connection to the data bus.

It has 5 inputs :
* `clk`                        => The system clock
* `rst`                        => A reset signal (That will just set the data_bus connection to high impedance)
* `read_enable`                => A signal that must be set to 1 to trigger a ram reading at the `address_in` address
* `write_enable`               => A signal that must be set to 1 to trigger a ram writing at the `address_in` address
* `address_in` (8 bits bus)    => The address that is going to be read or written

and 1 input output :
* `data_bus` (18 bits bus)     => The data bus from which the data to write is going to be read or to which the data to read is going to be written\
(TODO)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;^^ yeah I know I'm gonna change that

You can use the simulation file or the test file as exemples on how to use the module.\

**/!\\**  Take care that the module needs **2 clock cycles** to write or read data after `read_enable` or `write_enable` has been activated so you must not read `data_bus` before nor release the `read_enable`/`write_enable` signal nor write something else than `'Z'` (high impedance) to `data_bus`

**The simulation:**\
![image](https://user-images.githubusercontent.com/58341994/229884652-52a6fc01-8cce-40cb-9a3d-75f3d9792be9.png)\
(You can see the delays between *_enable and the actual data read/write)

**The implemented design:**\
![image](https://user-images.githubusercontent.com/58341994/229887292-07c5138f-20c7-44ac-b5bd-778f727ad24a.png)\
(You can see here the bram placement)
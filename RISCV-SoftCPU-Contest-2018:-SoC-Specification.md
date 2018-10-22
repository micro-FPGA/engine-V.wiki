Engine-V SoC description for the configuration designed to pass the rules for RISCV SoftCPU Contest 2018.

Any other SoC designs that are designed to this specification can use the compiled RISCV binaries compiled for engine-V without modifications. Those binaries will soon be available. They will include

1. RV32I tests (all 55)
2. Dhrystone
3. Zephyr/Philosophers
4. Zephyr/Synchronization
5. Zephyr/Hello World (does not need interrupts)

RV32I Compliance Test pass/fail result can be indicated by single LED connected to Program Counter bit 11. Compliance test signatures can be extracted from verilator testbench (they are "wrapped" in RAM)

Specification for the **Contest SoC 2018**
* RV32I
* RAM 32K
* Reset vector at 0x0
* UART and Machine timer located at addresses defined in this file (may change !)

https://github.com/micro-FPGA/zephyr/blob/v1.13-branch/arch/riscv32/soc/riscv-privilege/ev/soc.h

UART is simple write a byte to memory type of peripheral compatible to simulator and verilator

https://github.com/micro-FPGA/zephyr/blob/v1.13-branch/drivers/serial/uart_ev.c

It should be possible to pass the contest rules by using the binaries from engine-V only without the need to compile any C code for the RISCV at all.



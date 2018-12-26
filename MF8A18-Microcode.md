MF8A18: MicroFPGA 8 bit engine rev A year 2018

| Instr | Comment |
|-------|--|
| ADD   |  |
| ADC   |  |
| SUB   |  |
| SBC   |  |
| SBCI  |  |
| AND   |  |
| ANDI  |  |
| OR    |  |
| ORI   |  |
| XOR   |  |
| ROR   |  |
| RRL   |  |
| JMP   |  |
| SKP0  |  |
| SKP1  |  |
| BEQ   |  |
| BNE   |  |
| BLT   |  |
| BGE   |  |
| STORE |  |
| LOAD  |  |
| IN    |  |
| OUT   |  |

Emulated instructrions

| Instr | Emulated as |
|-------|--|
| Compare | SUB from temp |
| ROL | ADD |

## Optimization Xilinx LUT6

| Optimization step | LUT | Slice | CARRY4 | Comment |
|-------|--|--|--|--|
| Initial | 187 | 52 | ? | |
| PC unit | 181 | 55 | 6 | PC Unit from 25/10 to 10/2 |



### PC unit optimization
PC unit should use 10 LUT5, 3 x CARRY4 and 10 FF and fit to 2 Slices, but it did show 25 LUT and 5 slice initially. First attempt to optimize PC unit did reduce its own resources but overall design used more LUT and more Slices then before optimization. Forcing PC unit to 2 Slices and 10 LUT5 did yield overall LUT decrease from 187 to 181 but had more slices used than initial design. One potential possible optimization found: the PC unit as re-designed used only 4 inputs of the LUT5, so one input was free in all 10 LUT and as "keep hierarchy" was set the logic from higher level was not able to merge into the LUT inside PC unit.

Note: 6 CARRY 4 are used because one extra CARRY4 is used as route through for the addsub unit, Xilinx optimization does not use transparent latches as route through. This CARRY4 could be optimized away also with manual ALU/addsub.


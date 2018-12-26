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

| Optimization step | LUT | Slice | Comment |
|-------|--|--|--|
| Initial | 187 | 52 | |
| PC Unit | 181 | 55 | PC Unit from 25/10 to 10/2 |






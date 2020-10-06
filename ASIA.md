# ASIA

ASIA, short for **A**rchEvo **S**tandard **I**nstruction Set **A**rchitecture, is an [evolvable ISA](https://github.com/architectdrone/ArchEvo2/wiki/Evolvable-ISA) created for the original ArchEvo. It is inspired by TIERRA.

## Features

### Register Switching

ASIA introduces the "register-switch" method of fault tolerance. In this system, there are two types of instructions: COPs (Cell Operations) and ROPs (Register Operations). Any opcode can be interpreted as either a COP or a ROP (for example, the opcode 0b0000 can be interpreted as the ROP Increment, or the COP Reproduce). If the instruction, when interpreted as a ROP, would write to a register it does not have write access to, it is interpreted as a COP. Otherwise, it is interpreted as a ROP. Therefore, the system cannot fault due to invalid write permissions - it is simply impossible. Additionally, every possible sequence of bits can be interpreted as a meaningful action.

### IPLOC

ASIA introduces the IPLOC standard for encoding directional offsets. IPLOC, short for **I**nvestigation **P**ointer **LOC**ation, stores one of eight possible directions in an eight bit register, in a system similar to 1 hot encoding.

```
            I..
1xxxxxxx -> .X.
            ...

            .I.
01xxxxxx -> .X.
            ...

            ..I
001xxxxx -> .X.
            ...

            ...
0001xxxx -> IX.
            ...

            ...
00001xxx -> .XI
            ...

            ...
000001xx -> .X.
            I..

            ...
0000001x -> .X.
            .I.

            ...
00000001 -> .X.
            ..I
```

All 0s corresponds to a (0,0) offset.

### Virtual Registers

All cells in ArchEvo have eight registers. ASIA allows cells to look at the registers inside of other cells using virtual registers. Virtual registers are a reference to a specific register in another cell. The specific cell that is being looked at is defined by IPLOC. they are referenced by putting a "1" in front of the binary code for a register. (Conversely, physical registers are referenced by putting a "0" in front) Since there are eight registers in all cells, each register can be referenced by 3 bits, and so the physical and virtual registers can be referenced in 4 bits.

For example, 0b0000 is the current cell's energy, while 0b1000 is the other cell's energy.

### Buildable Conditionals

ASIA borrows the concept of buildable conditionals from TIERRA. There are two types of NOP instructions: NOP_A and NOP_B. After a jump instruction, the internal CPU looks for a series of these NOP_A and NOP_B instructions. If there is no group of these, the JMP is ignored. If there is, the CPU will scan for the closest match in the code to the group.

Take the following code for example (The carot is the current state of the instruction pointer)
```
INC A
> JMP
NOP_A
NOP_B
INC C
INC D
NOP_A
NOP_B
INC A
```
Since there is a group of NOPs after the jump, the instruction pointer will jump to the closest match. So, in the next cycle, it will be here:
```
INC A
JMP
NOP_A
NOP_B
INC C
INC D
NOP_A
NOP_B
> INC A
```
A few subtleties:
* Groups that may potentially be jumped to are chosen based off of their percent similarity to the original group. 
   * Groups are only evaluated for the length of the original group. (A and AB have a 100% similarity)
   * If the checked group is shorter than the original group, every missing NP is counted against the similarity (AB and A have a 50% similarity)
   * Groups are evaluated in the order of appearance. No check is done if a substring of the group has a better match. (AB and BAB have a 0% similarity)
* If there are no groups with a similarity >0%, we go to the first group found.
* If there are no other groups, execution resumes after the end of the original group.

## Instructions

Instructions are composed of 1 opcode and 2 registers. Each opcode is 3 bits long, and each register is 4 bits long, so the overall length of a single instruction is 11 bits. The below is a depiction of the bits in an instruction. "O" is an opcode bit, "1" is R1, and "2" is R2.

```
OOO22221111
```

In a COP, R1 is the register that is changed by an instruction. Therefore, this register controls whether the instruction is a ROP or a COP. The translation between opcodes and what they do is listed in the table below.
|     | ROP                                       | COP                     |
|-----|-------------------------------------------|-------------------------|
| 000 | R1+=1 (INC)                               | Reproduce (DIV)         |
| 001 | R1-=1 (DEC)                               | Jump (JMP)              |
| 010 | R1<<1 (SLL)                               | Jump if R2 = 0xFF (JPC) |
| 011 | R1>>1 (SRL)                               | Move (MOV)              |
| 100 | R2 -> R1 (MOV)                            | unassigned (IGN)        |
| 101 | R1 = 0xFF if R1 < R2 else R1 = 0x00 (SLT) | NOP A (NPA)             |
| 110 | R1 = 0xFF if R1 > R2 else R1 = 0x00 (SGT) | NOP B (NPB)             |
| 111 | R1 = 0xFF if R1 = R2 else R1 = 0x00 (SET) | Attack (ATK)            |

## Registers

The only special register is IPLOC, which is register 7. This encodes the directional offset that the cell is "looking at" (see the "IPLOC" section of this article). 
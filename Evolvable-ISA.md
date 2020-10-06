An evolvable ISA is an ISA (Instruction Set Architecture) that is specifically engineered to be allow programs written in it to be evolvable. By evolvable, we mean able to remain functioning when bits of a program's code are flipped randomly. The idea is that a small change in the program's code (it's genotype) should result in a similarly small change in the program's output (it's phenotype). 

By contrast, actual, real world ISAs are generally not tolerant to random bit-flips, for the following reasons:
* Lack of fault-tolerance. Real world programs will often run into faults when a bit flips, due to, for example,
    * Invalid or malformed instructions
    * Insufficient R/W Permissions
* Jump problems. Instructions like JMP in real ISAs require a label. If this label doesn't exist, the program will fail to run.

I didn't invent this concept. I learned of it from [Adam Ierymenko's Nanopond](https://github.com/adamierymenko/nanopond) and [TIERRA](https://en.wikipedia.org/wiki/Tierra_(computer_simulation))
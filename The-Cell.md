Cells in ArchEvo are a very simple data structure. They are composed of:
* Eight registers. 
    * The first register, 0, stores the amount of energy available to the cell.
    * The classic naming scheme from ArchEvo1 is:
        * 0 - Energy
        * 1 - Logo
        * 2 - Guess
        * 3 - A
        * 4 - B
        * 5 - C
        * 6 - D
        * 7 - IPLOC (From ASIA)
* A Genome
    * There is no required length of a genome, but all genomes should be the same length.
    * Each genome should have the number of bits required for the ISA it is using.
* An Instruction Pointer

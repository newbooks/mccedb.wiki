# Welcome to the mccedb wiki!

## Features:

Database serves as 
1. archive of a MCCE pKa calculation or a pKa value deposit of a protein
2. mfe analysis on MCCE calculated pKas to residue level.

Development notes:
* Searchable items named by keywords. Keywords are protein names, pdb id, residue, pka range, source, etc.
* Representative structures based on bioassemblie will be calculated in first stage.
* All structures will be calculated and cycled in the final stage continuously.
* Database index is updated daily by scanning the calculated directories.
* The data structure accommodates experimental pKa values.
* Allow and same protein calculated at different conditions.
* Hybrid presentation - calculation view <-> residue view 
* A calculation can be expanded to a MFE analysis
* Search supports search key (pKa, PDB, method etc) and operator (=, <, > etc) and value.
* Refine options on left panel after initial search.
* Web interface should not have write permission on database backend.



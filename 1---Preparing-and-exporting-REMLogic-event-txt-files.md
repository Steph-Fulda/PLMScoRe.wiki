#Preparing and exporting REMLogic event txt files

The program takes the information about scored events such as leg movements, sleep, arousals, and respiratory events as input and produces a set of descriptive information including various indices about periodic leg movements (PLM) according to the new WASM 2016 rules. At the moment the only input format implemented are REMLogic event files. In the following we will describe how to prepare and export these files.

##Scoring of REMLogic recordings
####Sleep
The program assumes that sleep has been scored based on the current AASM standards, i.e. each epoch is scored as _wake_, _N1_, _N2_, _N3_, or _REM_. 
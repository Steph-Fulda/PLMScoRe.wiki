* Is this program free?
* I want to use PLMScore for a research project, how can I cite it?
* I found a bug, what should I do?
* [What could possibly go wrong?](#wcpgw)
* I cannot get PLMScore to work, what could be possible reasons?
* I do not have REMLogic, can I use the program anyway?
* How can I get information XYZ that is not part of the standard output?
* Do I really, really have to score LM during wake?
* What about other PLMS scoring rules (WASM/IRLSSG 2006, AASM 2016 etc.)?
* How do I know that updates are available for PLMScoRe?

..coming soon

## <a name="wcpgw"></a>What could possibly go wrong?
###WCPGW Batch processing
###<a name="wcpgw_bp_1></a>Changing file specifications

When processing a large number of files in one go, it is important to be sure that the specifications are all the same. This means that:  
* the leg channel names are exactly the same  
* all sleep/wake annotation names are the same
* all arousal and respiratory event names that have been used are listed in the respective RLs parts
* the start/lights off and stop/lights on names that have been used are listed in the respective RLs parts
What happens when this is not the case? The worst-case-scenario is not that output is not correct, but that the output is not correct and you do not realize it! If you have choosen the annotation names from "all annotations" and you did not add a new event category in REMLogic (which is unlikely but possible) than you will be ok concerning the annotations. The possibility that the leg channel names are different is also not likely if you always used the same recording set-up, but a definite possibility if you work with files from different labs.
It is therefore a good idea, to check the output of all recordings for suspicious results: for example, if there are no leg movements identified, or if all leg movements are only in one leg channel and not the other.


















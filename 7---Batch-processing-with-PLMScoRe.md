_Batch processing_ refers to the automatic and sequential processing of more than one data set. For example, to run the PLMScoRe program on all records collected for the same study with the same specifications, ideally one after the other without the need without further need for input. 
Batch processing is very efficient and quick in R and given that the processed data tables are small (compared to other data sets), there are no anticipated problems in processing 100s or 1000s of records in one go. 

Setting up a batch processing routine, the task are: 
* [identify the REMLogic txt files to be processed](#a1)
* [load an adequate RLs object](#a2)
* [set up the batch processing routine in R](#a3)
* [eventually decide on specific output you want to save in separate tables](#a4)
* [let the scripted batch processing routine run](#a5).  

For now, let's assume you want to process all files from the same study, all with identical specifications. That means, the names of the leg channels are exactly the same, as are the names of the sleep/wake stages. In addition, all possible arousal names and respiratory event names that have been used in the study are part of the respective sub-lists of the RLs object. The best way to assure that this is the case, is to manually and interactively edit the RLs object by starting the 'startPLMScoRe' routine with the first txt file of the study. If you then choose the option "all annotations" (and not "scored annotation") you make sure that you select all possible annotations in the respective categories. At the end of the interactive phase, opt to save the RLs object (e.g. as "Study_x_RLs.RData").
see [what could possibly go wrong (WCPGW)](https://github.com/Steph-Fulda/PLMScoRe/wiki/8-FAQ/#wcpgw_bp_1)

<a name="a1"></a>**Locating of REMLogic txt files**  
<a name="a2"></a>
<a name="a3"></a>
<a name="a4"></a>
<a name="a5"></a>

..coming soon

### input RLs
### silent=1
### fn = specified
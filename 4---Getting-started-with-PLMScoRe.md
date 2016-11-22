#Using PLMScoRe for the first time

##Loading PLMScoRe

The first thing to do is to make the *PLMScoRe* package available in R. I assume that you have installed R and possibly RStudio and also installed the PLMScoRe package as described in the prerequisites. 

To do so you have to "source" the ___PLMScoRe.R___ file. Assuming you have downloaded and saved the *PLMScoRe.R* file to your computer and opened R or RStudio, just type
```{r, eval=FALSE}
source(file.choose())
```
and navigate to the PLMScoRe.R file. Select and open it.
Next in R type
```{r, eval=FALSE}
startPLMScoRe()
```
Better still, to have the output available after running the script, type
```{r, eval=FALSE}
plmresults<-startPLMScoRe()
```
<span style="color:blue">`Please select REMLogic event file...`</span>


will appear in the R console and a file open dialog will pop up. Select your REMLogic event txt file.

<span style="color:blue">`Do you want to load an existing REMLogic specification file? (y/n)`</span>

For now type *n*. When using PLMScoRe for the first time, it will ask a lot of information about your specific specifications. At the end of the long list of questions you will have the option to save these specifications in a separate file. That means, the next time you could just load this REMLogic specification file. The next question popping up:

<span style="color:blue">`How many data columns do you have?`</span>  
<span style="color:red">`Put in number:`</span>

Type the number of columns your txt file has (and hit *return*). That is the only information you __absolutely have to find out before starting__ (just open the txt file in any text editor, stroll down to the event table, and count the number of columns). As explained above, you need at least 4 columns denoting start times, duration of events, name of the events, and channel information. Theoretically, you could also export a file with one or two additional columns, denoting sleep stage and position. 

Next, the column names found in your txt file will be displayed on the screen and you will be asked to provide information on which column denotes which information. (I know, it seems pretty obvious from the column names, but there might be versions in other languages than English or there might be differences from one country to another, so just to be sure...).  
This is an example what you may see on your console:

    1 - Sleep Stage
    2 - Position
    3 - Time [hh:mm:ss.xxx]
    4 - Event
    5 - Duration[s]
    6 - Location
    These are you column names.
    
<span style="color:blue">`What is the column with the start times?`</span>  
<span style="color:red">`Put in number:`</span>

Enter the respective numbers here and for the next questions:

<span style="color:blue">`What is the column with the duration information?`</span>  
<span style="color:red">`Put in number:`</span>  
<span style="color:blue">`What is the column with the event names?`</span>  
<span style="color:red">`Put in number:`</span>  
<span style="color:blue">`What is the column with the channel information?`</span>  
<span style="color:red">`Put in number:`</span>  
<span style="color:blue">`If you have a column with sleep stages for each event,...`</span>    
<span style="color:red">`Put in number:`</span> 

This last question asks if you have (like I do) exported also a fifth column with the sleep stage information for each event. If you have, enter the number, if not, just press enter.

<span style="color:blue">`This is an example of the time format in this file:`</span>
<span style="color:blue">`[1] "2013-04-11T20:00:01.000000"`</span>
<span style="color:red">`Does this format correspond to the standard format YYYY-MM-DDTHH:MM:SS.ssss ?`</span>
<span style="color:red">`(y/n):`</span>

Obviously, knowing the specific time format is crucial. Without that, the program will not run. Comparing a few versions from different labs it seems that this specific time format is used universally. Let's hope that is indeed so. If you confirm this (with y), the program will actually make a quick test to see if that works with the available data. If it doesn't, it will ask you to put in your correct time format. In that case, please consult the R manual for help on how specify the time format [here](http://stat.ethz.ch/R-manual/R-devel/library/base/html/as.Date.html).

By now, you have specified all the information needed to know how to read in the txt file. Next you will be asked to what is the information contained in the txt file. As before, the program will give you a list with options, based on what it found in your file and asks you to put in the relevant information. For example:

	1 - EEG-C4-M1
	2 - EEG-F3-M2
	3 - EEG-O1-M2
	4 - EEG-O2-M1
	5 - EMG.Tibialis-Leg.Left
	6 - EMG.Tibialis-Leg.Right
	7 - Pos.Discreet
	8 - Pulse.Averaged-Probe
	9 - Resp.Flow-Cannula.Nasal
	10 - Resp.Movement-Inductive.Abdomen
	11 - Resp.Movement-Inductive.Thorax
	12 - Resp.Phase-Inductive
	13 - Resp.RMI-Inductive
	14 - SpO2.Averaged-Probe
	These are the available channels.

<span style="color:blue">`Please select LEFT leg channel.`</span>  
<span style="color:red">`Put in number:`</span>  
<span style="color:blue">`Please select RIGHT leg channel.`</span>  
<span style="color:red">`Put in number:`</span>  

Next, you will see a list of all events that have been scored on your respective leg channels and you will be asked to identify all events that denote leg movement events.

>"It might be tempting to select the entry __PLM__ but in my experience REMLogic uses *PLM* to denote the PLM *series* and not single leg movement events. If you are unsure, whether this is also the case in your program, I suggest opening the recording and checking what got named *PLM*, if it is the series it will show a long event spanning over 4 or more leg movements."


Please select LEFT leg channel.
Put in number:   5

Please select RIGHT leg channel.
Put in number:   6
	1 - PLM
	2 - PLM-LM
	3 - PLM-RRLM
*** 'PLM' often or always denote the PLM series and NOT single LM,
 consider carefully if you want choose it!
LEFT Leg: Please select all events that denote single LM: 
 *** If there is more than one, please separate with commas (eg. 1,2,3)
Put in number(s):   2,3
	1 - PLM
	2 - PLM-LM
	3 - PLM-RRLM
*** 'PLM' often or always denote the PLM series and NOT single LM,
 consider carefully if you want choose it!
RIGHT Leg: Please select all events that denote single LM: 
 *** If there is more than one, please separate with commas (eg. 1,2,3)
Put in number(s):   2,3
Do you want to select additional LM events from the list of all annotations?
(y/n)   n
Do you have sleep scorings? (y/n)   y
	1 - N/A
	2 - SLEEP-REM
	3 - SLEEP-S0
	4 - SLEEP-S1
	5 - SLEEP-S2
	6 - SLEEP-S3
These are your sleep annotations:
Which event denotes WAKE?
Put in number(s):   3
Which event denotes sleep stage N1?
Put in number(s):   4
Which event denotes sleep stage N2?
Put in number(s):   5
Which event denotes sleep stage N3?
Put in number(s):   6
Which event denotes sleep stage REM?
Put in number(s):   2
Do you want to select (additional) sleep stage annotations? (y/n)   n
Are there arousal events? (y/n)   y
*** [1] 'all annotations' refers to the complete list of annotations
         given in the header of the REMLogic event file.
    [2] 'scored annotations' refer to annotations used in this particular 
         scoring session, and found in the events column of the REMLogic event file.
Do you want to select annotations from
 [1] all annotations or
 [2] scored anotations?
Put in number:   2
	1 - APNEA-CENTRAL
	2 - APNEA-MIXED
	3 - APNEA-OBSTRUCTIVE
	4 - AROUSAL
	5 - AROUSAL-APNEA
	6 - AROUSAL-HYPOPNEA
	7 - AROUSAL-PLM
	8 - AROUSAL-RESP
	9 - DESAT
	10 - HYPOPNEA
	11 - LIGHTS-OFF
	12 - LIGHTS-ON
	13 - PLM
	14 - PLM-LM
	15 - PLM-RRLM
	16 - POSITION-LEFT
	17 - POSITION-PRONE
	18 - POSITION-RIGHT
	19 - POSITION-SUPINE
	20 - POSITION-UNKNOWN
	21 - RESP-BREATH-I
	22 - RESP-MOVEMENT-PARADOXICAL
	23 - RESP-MOVEMENT-STOP
	24 - RESP-RMI
	25 - SIGNAL-ARTIFACT
	26 - SLEEP-REM
	27 - SLEEP-S0
	28 - SLEEP-S1
	29 - SLEEP-S2
	30 - SLEEP-S3
*** If there is more than one, please separate with commas (eg. 1,2,3)
Which events are arousal events?   
Put in number(s):   4,5,6,7,8
Do you want to select further events from all annotations?(y/n)    n
Are there respiratory events? (y/n)   y
*** [1] 'all annotations' refers to the complete list of annotations
         given in the header of the REMLogic event file.
    [2] 'scored annotations' refer to annotations used in this particular 
         scoring session, and found in the events column of the REMLogic event file.
Do you want to select annotations from
 [1] all annotations or
 [2] scored anotations?
Put in number:   2
	1 - APNEA-CENTRAL
	2 - APNEA-MIXED
	3 - APNEA-OBSTRUCTIVE
	4 - AROUSAL
	5 - AROUSAL-APNEA
	6 - AROUSAL-HYPOPNEA
	7 - AROUSAL-PLM
	8 - AROUSAL-RESP
	9 - DESAT
	10 - HYPOPNEA
	11 - LIGHTS-OFF
	12 - LIGHTS-ON
	13 - PLM
	14 - PLM-LM
	15 - PLM-RRLM
	16 - POSITION-LEFT
	17 - POSITION-PRONE
	18 - POSITION-RIGHT
	19 - POSITION-SUPINE
	20 - POSITION-UNKNOWN
	21 - RESP-BREATH-I
	22 - RESP-MOVEMENT-PARADOXICAL
	23 - RESP-MOVEMENT-STOP
	24 - RESP-RMI
	25 - SIGNAL-ARTIFACT
	26 - SLEEP-REM
	27 - SLEEP-S0
	28 - SLEEP-S1
	29 - SLEEP-S2
	30 - SLEEP-S3
*** If there is more than one, please separate with commas (eg. 1,2,3)
Which events are respiratory events?   
Put in number(s):   1,2,3
Do you want to select further events from all annotations?(y/n)    y
	1 - -10 - 100
	2 - -15 - 100
	3 - -5 - 100
	4 - 0
	5 - 1
	6 - 10 - 100
	7 - 100
	8 - 15 - 100
	9 - 15 VS -10 STIM 100
	10 - 2
	11 - 20 -100
	12 - 3
	13 - 4
	14 - 44
	15 - 5
	16 - 5 - 100
	17 - 6
	18 - 7
	19 - 8
	20 - 9
	21 - A1
	22 - A2
	23 - A3
	24 - ACTIVITY-MOVE
	25 - ADE1
	26 - ADE2
	27 - ADE3
	28 - ADE4
	29 - ADE5
	30 - AM
	31 - ANALYSIS-START
	32 - ANALYSIS-STOP
	33 - ANIMAL-DS
	34 - ANIMAL-MT
	35 - ANIMAL-PS
	36 - ANIMAL-SWS1
	37 - ANIMAL-SWS2
	38 - ANIMAL-UNSPECIFIED
	39 - ANIMAL-WAKE
	40 - ANIMAL-WAKE-ACTIVE
	41 - ANIMALINFO
	42 - APNEA
	43 - APNEA-CENTRAL
	44 - APNEA-MIXED
	45 - APNEA-OBSTRUCTIVE
	46 - AROUSAL
	47 - AROUSAL-APNEA
	48 - AROUSAL-DESAT
	49 - AROUSAL-HYPOPNEA
	50 - AROUSAL-LM
	51 - AROUSAL-PLM
	52 - AROUSAL-RERA
	53 - AROUSAL-RESP
	54 - AROUSAL-SNORE
	55 - AROUSAL-SPONT
	56 - AS-APNEA
	57 - AS-BREATH
	58 - AS-HYPOPNEA
	59 - AS-SETTINGS
	60 - AUDIO-DICTATION
	61 - AUTONOMIC
	62 - AUTONOMIC-DESAT
	63 - AUTONOMIC-LM
	64 - AUTONOMIC-RESP
	65 - AUTONOMIC-RESPDESAT
	66 - AUTONOMIC-SPONT
	67 - AV-CLIP
	68 - AV-MARK-IN
	69 - AV-MARK-OUT
	70 - Arm movement
	71 - Attivazione TA dx
	72 - Attivazione TA sx
	73 - Attivazione aa sup dx
	74 - Attivazione aa sup sx
	75 - B1
	76 - B2
	77 - BASELINE-ANIMAL-DS
	78 - BASELINE-ANIMAL-PS
	79 - BASELINE-ANIMAL-SWS1
	80 - BASELINE-ANIMAL-SWS2
	81 - BASELINE-ANIMAL-WAKE
	82 - BASELINE-ANIMAL-WAKE-ACTIVE
	83 - BATTERY_CRITICAL
	84 - BATTERY_LOW
	85 - BIOCAL-EYES-BLINK
	86 - BIOCAL-EYES-CLOSED
	87 - BIOCAL-EYES-OPEN
	88 - BIOCAL-FLOW-DEEP
	89 - BIOCAL-FLOW-HOLD
	90 - BIOCAL-FLOW-NASAL
	91 - BIOCAL-FLOW-NORMAL
	92 - BIOCAL-FLOW-ORAL
	93 - BIOCAL-LOOK-DOWN
	94 - BIOCAL-LOOK-LEFT
	95 - BIOCAL-LOOK-RIGHT
	96 - BIOCAL-LOOK-UP
	97 - BIOCAL-SNORE-LOUD
	98 - BIOCAL-SNORE-MODERATE
	99 - BIOCAL-SNORE-SOFT
	100 - BIOCAL-TEETH-GRIND
	101 - BIOCAL-TOES-LEFT-DOWN
	102 - BIOCAL-TOES-RIGHT-DOWN
	103 - BUTTON
	104 - BUTTON-BU
	105 - Baisse PWA
	106 - C
	107 - CAP-A1
	108 - CAP-A2
	109 - CAP-A3
	110 - CAP-B
	111 - CAP-NCAP
	112 - CSR
	113 - DESAT
	114 - DEVICE-CALIBRATION-OFF
	115 - DEVICE-CALIBRATION-ON
	116 - DEVICE-CONNECT
	117 - DEVICE-CONNECT-BU
	118 - DEVICE-CONNECT-PU
	119 - DEVICE-DISCONNECT
	120 - DEVICE-DISCONNECT-BU
	121 - DEVICE-DISCONNECT-PU
	122 - DISK_FULL
	123 - DISPLAY-CHANGE-RECORDING
	124 - DISPLAY-CHANGE-SCORING
	125 - EEG-EYES-CLOSED
	126 - EEG-EYES-OPEN
	127 - EEG-HYPERVENTILATION-START
	128 - EEG-HYPERVENTILATION-STOP
	129 - EEG-MOVING
	130 - EEG-PHOTICSIMULATION-START
	131 - EEG-PHOTICSIMULATION-STOP
	132 - EEG-POSTHYPERVENTILATION-START
	133 - EEG-POSTHYPERVENTILATION-STOP
	134 - EEG-SWALLOW
	135 - EEG-TALKING
	136 - EKG-AFIBRILLATION
	137 - EKG-ARRHYTHMIA
	138 - EKG-ASYTOLE
	139 - EKG-BRADYCARDIA
	140 - EKG-NCTACHYCARDIA
	141 - EKG-STACHYCARDIA
	142 - EKG-TACHYCARDIA
	143 - EKG-WCTACHYCARDIA
	144 - EMG-ALMA
	145 - EMG-EFM
	146 - EMG-HFT
	147 - EMG-PhasicBrux
	148 - EMG-PhasicRBD
	149 - EMG-RMD
	150 - EMG-TonicBrux
	151 - EMG-TonicRBD
	152 - EPILEPSY-SPIKES
	153 - EQUIPMENT-AUTORESUME
	154 - EQUIPMENT-INTERRUPT
	155 - EQUIPMENT-NOSTORAGE
	156 - EQUIPMENT-OUTOFSTORAGE
	157 - EXPORT-START
	158 - EXPORT-STOP
	159 - Event
	160 - Event T0 EEG
	161 - Event T0 movement
	162 - FLOWGENERATOR-APAP
	163 - FLOWGENERATOR-ASV
	164 - FLOWGENERATOR-CPAP
	165 - FLOWGENERATOR-OPTIMAL-START
	166 - FLOWGENERATOR-OPTIMAL-STOP
	167 - FLOWGENERATOR-START
	168 - FLOWGENERATOR-STOP
	169 - FLOWGENERATOR-VAUTO
	170 - FLOWGENERATOR-VPAP
	171 - GF
	172 - HEARTRATE-INCREASE
	173 - HYPOPNEA
	174 - HYPOPNEA-CENTRAL
	175 - HYPOPNEA-MIXED
	176 - HYPOPNEA-OBSTRUCTIVE
	177 - Hypopnea central
	178 - IMPEDANCE-ERROR
	179 - IMPEDANCE-FAILED
	180 - IMPEDANCE-PASSED
	181 - IMPEDANCE-REFERENCE
	182 - IMPEDANCE-START
	183 - INJECTION
	184 - Insp
	185 - LIGHTS-OFF
	186 - LIGHTS-ON
	187 - Left leg movement
	188 - MACHINECAL-INVALID
	189 - MACHINECAL-VALID
	190 - MCAP-A1
	191 - MCAP-A2
	192 - MCAP-A3
	193 - Mov oculari per REM
	194 - NM
	195 - OXYGEN-FLOW
	196 - Occhi aperti
	197 - Occhi chiusi
	198 - PEDIATRIC-RESP-BASELINE
	199 - PEDSLEEP-AS
	200 - PEDSLEEP-IS
	201 - PEDSLEEP-QS
	202 - PEDSLEEP-W
	203 - PHOTIC-FLASH
	204 - PHOTIC-SEQUENCE-START
	205 - PLM
	206 - PLM-LM
	207 - PLM-RRLM
	208 - POSITION-LEFT
	209 - POSITION-PRONE
	210 - POSITION-RIGHT
	211 - POSITION-SUPINE
	212 - POSITION-UNKNOWN
	213 - POSITION-UPRIGHT
	214 - POWER-LOSS
	215 - PRINT-START
	216 - PRINT-STOP
	217 - PWA
	218 - RESERVED-SELECTION
	219 - RESP-BREATH-APNEIC
	220 - RESP-BREATH-CHEYNESTOKES
	221 - RESP-BREATH-CRESC
	222 - RESP-BREATH-CSCYCLE
	223 - RESP-BREATH-DECRESC
	224 - RESP-BREATH-E
	225 - RESP-BREATH-FL
	226 - RESP-BREATH-HYPERPNEIC
	227 - RESP-BREATH-HYPOVENTILATION
	228 - RESP-BREATH-I
	229 - RESP-BREATH-PERIODICBREATHING
	230 - RESP-BREATH-SIGH
	231 - RESP-FLI
	232 - RESP-MOVEMENT-PARADOXICAL
	233 - RESP-MOVEMENT-STOP
	234 - RESP-RERA
	235 - RESP-RMI
	236 - ROOMAIR-START
	237 - ROOMAIR-STOP
	238 - RR
	239 - RRCount
	240 - Ra
	241 - Respira con la bocca
	242 - Right Leg Movement
	243 - S1a
	244 - S2a
	245 - S3a
	246 - S4a
	247 - SAMPLE PERIOD
	248 - SENSOR-ALARM
	249 - SIGNAL-ARTIFACT
	250 - SIGNAL-ARTIFACT-ALL
	251 - SIGNAL-BASELINE
	252 - SIGNAL-IMPEDANCE
	253 - SIGNAL-QUALITY-LOW
	254 - SLEEP-KCOMPLEX
	255 - SLEEP-LM
	256 - SLEEP-MT
	257 - SLEEP-N
	258 - SLEEP-PLM
	259 - SLEEP-REM
	260 - SLEEP-RM
	261 - SLEEP-S0
	262 - SLEEP-S1
	263 - SLEEP-S2
	264 - SLEEP-S3
	265 - SLEEP-S4
	266 - SLEEP-SM
	267 - SLEEP-SPINDLE
	268 - SLEEP-SPINDLE-BLOCK
	269 - SLEEP-SPINDLE-SYNC
	270 - SLEEP-TNREM
	271 - SLEEP-TREM
	272 - SLEEP-UNSCORED
	273 - SNORE
	274 - SNORE-SINGLE
	275 - STICKYNOTE
	276 - STIM 100
	277 - Sample
	278 - Sample NREM
	279 - Sample REM
	280 - Simula masticazione
	281 - Simula russamento
	282 - Stim
	283 - TEXT
	284 - Trattiene il repiro
	285 - UARS
	286 - VIDEO-CUT
	287 - VIDEO-CUT-START
	288 - VIDEO-CUT-STOP
	289 - VIDEO-START
	290 - VIDEO-SYNC
	291 - WAKE_ART
	292 - Wa
	293 - a
	294 - bizarre
	295 - bruxism
	296 - c
	297 - d
	298 - début
	299 - fab
	300 - gp
	301 - grosse fuit
	302 - h
	303 - hypopnée sur PWA
	304 - injection
	305 - j
	306 - n
	307 - p
	308 - pression 0- 100
	309 - r
	310 - s
	311 - sample
	312 - ss
	313 - t
	314 - w
	315 - ÄDE2
	316 - ÄDE3
*** If there is more than one, please separate with commas (eg. 1,2,3)
Which events are respiratory events?   
Put in number(s):   42,43,44,45,173,174,175,176
Are there events denoting start/stop or lights off/lights on? (y/n)   y
*** [1] 'all annotations' refers to the complete list of annotations
         given in the header of the REMLogic event file.
    [2] 'scored annotations' refer to annotations used in this particular 
         scoring session, and found in the events column of the REMLogic event file.
Do you want to select annotations from
 [1] all annotations or
 [2] scored anotations?
Put in number:   2
	1 - APNEA-CENTRAL
	2 - APNEA-MIXED
	3 - APNEA-OBSTRUCTIVE
	4 - AROUSAL
	5 - AROUSAL-APNEA
	6 - AROUSAL-HYPOPNEA
	7 - AROUSAL-PLM
	8 - AROUSAL-RESP
	9 - DESAT
	10 - HYPOPNEA
	11 - LIGHTS-OFF
	12 - LIGHTS-ON
	13 - PLM
	14 - PLM-LM
	15 - PLM-RRLM
	16 - POSITION-LEFT
	17 - POSITION-PRONE
	18 - POSITION-RIGHT
	19 - POSITION-SUPINE
	20 - POSITION-UNKNOWN
	21 - RESP-BREATH-I
	22 - RESP-MOVEMENT-PARADOXICAL
	23 - RESP-MOVEMENT-STOP
	24 - RESP-RMI
	25 - SIGNAL-ARTIFACT
	26 - SLEEP-REM
	27 - SLEEP-S0
	28 - SLEEP-S1
	29 - SLEEP-S2
	30 - SLEEP-S3
*** If there is more than one, please separate with commas (eg. 1,2,3)
Which events denote 'start' / 'Lights off'?   
Put in number(s):   11
Which events denote 'stop' / 'Lights on'?   
Put in number(s):   12
Do you want to select further events from all annotations?(y/n)    n
Which set of PLMS rules do you want to chose?
Currently, only the newest WASM (IRLSSG/EURLSSG) 2016 rules are implemented.

There are two different criteria for respiratory event related LM:
			[1] - 2s to +10.25 s (recommended)
			[2] - 0.5 s to +0.5 s
Please choose one:   1
What kind of output would you like to have? (multiple outputs possible)
	[1] screen
				[2] txt files
				[3] pdf
Please input number(s):   1
THESE ARE YOUR SPECIFICATIONS:

Global:Legs:
	 Left leg channel name :  EMG.Tibialis-Leg.Left 
	 Right leg channel name :  EMG.Tibialis-Leg.Right 
	 Left leg LM event names :  
		PLM-LM
		PLM-RRLM
	 Right leg LM event names :  
		PLM-LM
		PLM-RRLM
Sleep:
	 Sleep scored :  1 
	 Wake annotation name(s) :  SLEEP-S0 
	 N1 annotation name(s) :  SLEEP-S1 
	 N2 annotation name(s) :  SLEEP-S2 
	 N3 annotation name(s) :  SLEEP-S3 
	 REM annotation name(s) :  SLEEP-REM 
Arousal:
	 Arousals scored :  1 
	 Arousal event names :  
		AROUSAL
		AROUSAL-APNEA
		AROUSAL-HYPOPNEA
		AROUSAL-PLM
		AROUSAL-RESP
Respiration:
	 Respiratory events scored :  1 
	 Respiratory event names :  
		APNEA
		APNEA-CENTRAL
		APNEA-MIXED
		APNEA-OBSTRUCTIVE
		HYPOPNEA
		HYPOPNEA-CENTRAL
		HYPOPNEA-MIXED
		HYPOPNEA-OBSTRUCTIVE
Start/Stop events:
	 Start/Stop events present :  1 
	 Start/Lights off event name :  LIGHTS-OFF 
	 Stop/Lights on event name :  LIGHTS-ON 
REMLogic text file specifications:
	 Time format :  %Y-%m-%dT%H:%M:%OS 
	 Number of columns :  6 
	 Start time column number :  3 
	 Event column number :  4 
	 Duration column number :  5 
	 Channel location column number :  6 
	 Sleep stage column number (if present) :  1 

Local:
	REMLogic event txt file: F:\HypnoLaus RRLM\ScoringSF\1074-Events-SF.txt
	PLMS scoring rules: WASM20016
	Respiratory event related LM: -2.0 s to + 10.25 s (recommended)
	 Output option(s) :  screen 
Do you want to change any of the specifications?(y/n)   n
Everything seems to be ok
Do you want to save the specification file?(y/n)   n
THANK YOU, that seems to be all.

Running final check...

BASIC INFO:

	Registration started: 	2013-04-11 21:11:01
	Registration stopped: 	2013-04-12 07:34:50
	Time in bed:		10:23:49.534
	Total sleep time:	08:13:60.000

	No. left LMA events:	699
	No. right LMA events:	912

	No. arousal events:	239
	No. respiratory events:	248

PLMScoRing started...

	Left LMA events < 0.5 s (will be removed):  31
	Right LMA events < 0.5 s (will be removed):  38
	Monolateral nonCLM events (> 10 s): 37
	Bilateral LM created: 288	[265 CLM, 23 nonCLM]
	Number of respiratory CLM: 171
	

```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = TRUE)
```
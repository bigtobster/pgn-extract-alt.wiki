##Machine Correlation Functionality##
A common method of cheating in Chess is to deceitfully use a strong Chess engine as a decision making aid. This module helps someone identify games where this may have occurred. This module is intended as an **aid** to help people detect cheating. A strong correlation is not conclusive evidence but merely an indication.

PGN-Extract-Alt is packaged with Stockfish 7 which is an open-source, strong UCI-compliant chess engine. The full usage specification for Stockfish
 can be found here: http://download.shredderchess.com/div/uci.zip. PGN-Extract-Alt calculates the degree of machine correlation by comparing the 
 quality of a player's move against the quality of the engine's move. The engine will always try to find the strongest move it can.

####Syntax

```bash
evaluate-machine-correlation [--Depth <Positive_Integer>] [--Wait <Positive_Integer>] [--Force <true/false>]
```

####Options
 
The Machine Correlation functionality is parameterised by 3 values:
 
 * **Depth** - The number of moves ahead that the engine will assess. Higher values produce stronger play from the engine but are more computationally intensive. The default is 13 which is moderately intensive. Very strong players will find an engine playing at depth 20 challenging.

 * **Wait** - The amount of time the machine should sleep whilst waiting for the engine to calculate. Increase for higher depths. Note that this value is adjusted over time so don't fret over it. The default of 20 is usually fine except for high depths (> 18) or low depths (< 5).

* **Force** - Whether to overwrite any existing evaluations. The default value is false.

##Static Configurations
 
The engine is configured as follows:

* MultiPV = 1
* Ponder = False
* Threads = 4
* Hash Size = 1024 Mb
	
These settings are not parameterised but are easily reconfigurable from the UCIEngine class in the uciEngine package.

####Output

The score is appended to the player's name in the output. **The closer the score is to 0, the greater the correlation is with engine use.**

####Performance

Note that this functionality is very computationally intensive - even on modest depths and on strong hardware. Also note that the depth and wait parameters should increase proportionally to the skill of the player being assessed. Running this functionality on more than a dozen or so games will take many hours on desktop-grade hardware.
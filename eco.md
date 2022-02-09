## How it is used with the scripts
ECO used here is for chess game classification, based on the initial plies of the game, i.e. 1 - ~30 plies. Actually it is just a zipped csv file with column names at first line, and all fields quoted with " (double quotes):


| index | eco | group | subgroup | variant | pgn | san | fen | mv |
|--|--|--|--|--|--|--|--|--|
| ... | ... | ... | ... | ... | ... | ... | ... |
|23|A00|Flank openings|Mieses Opening|?|1. d3 e5|e5|rnbqkbnr/pppp1ppp/8/4p3/8/3P4/PPP1PPPP/RNBQKBNR w KQkq - 0 2|1.  ... e5|
| ... | ... | ... | ... | ... | ... | ... | ... |
|688|C00|Open Games and the French Defense|French defense|?|1. e4 e6|e6|rnbqkbnr/pppp1ppp/4p3/8/4P3/8/PPPP1PPP/RNBQKBNR w KQkq - 0 2|1.  ... e6|
| ... | ... | ... | ... | ... | ... | ... | ... |
|2013|E99|Indian Defenses|King's Indian|Orthodox, Aronin-Taimanov, Benko attack|1. d4 Nf6 2. c4 g6 ... 10. f3 f5 11. g4|g4|r1bq1rk1/pppnn1bp/3p2p1/3Ppp2/2P1P1P1/2N2P2/PP2B2P/R1BQNRK1 b - - 0 11|11. g4 ... |

## other eco classifications
There are several others, not only with 2.000 but ~12.000 lines, or with mutiple languages. A good eco list is given at [Wikipedia ECO](https://en.wikipedia.org/wiki/List_of_chess_openings). [SCID](http://scid.sourceforge.net/) is a free opening explorer and more!

## Some historical aspects
Originally mens' work on eco has been started [1497](https://en.wikipedia.org/wiki/Chess_theory#Opening_theory) or [1974-1979](https://en.wikipedia.org/wiki/Encyclopaedia_of_Chess_Openings).

From ancient aspects the eco can be seen as: both oponents aggreed starting positions, with that the oponents will start their game, see [Wikipedia Tabija (ger.only)](https://de.wikipedia.org/wiki/Tabija) or [The Arabic origin of the chess term “Tabiya”](https://arabic-for-nerds.com/knights-tour-ancient-arab-chess-puzzle/).

## Eco is chess knowledge
I like to compare the openings classification, that have been compiled by chess master during decades, providing us now the risks and oportunities of chosen plies on our way to the middle game, with the endgame tables bases, knowing each move with 3, 4, 5, 6, 7 figures on the board in each combination on its way to the mate. It is documented chess knowledge, you may put in tables - and more and more the middlegame is the decision maker about the winning strategy. 

## The vision - next versions
The classification used here is planned to be changed later by
- storing as xlsx file, so it can be viewed by your prefered office application (Microsoft Office 365, [LibreOffice](https://www.libreoffice.org/), [Apache OpenOffice](https://www.openoffice.org/))
- just the eco, 
- one title text (but evtl. in some different languages), 
- the eco code's pgn, 
- the last ply's fen (for the diagram), and 
- the last played ply (as a note below the diagram).
  
## How we use
The pgn it taken as the index, in alphabetically revered order it is checked against the game's pgn (both pgns are normalized, i.e. '1. e4 e6' NOT '1.e2 e6') a match will give the eco classification.

## the `eco.py`

The `eco.py` provide structures and functions about eco stuff of chess
- `eco_df` : a pandas DataFrame that holds all the eco data
- `eco_test_data_dict` : a python dictionary, just for tests, with an eco code and its pgn
- `normalize_pgn_string(pgn:str) -> str` : that return a normalized pgn string, e.g. '1.g4 d5 2.Bg2 c6' will be normalized to '1. g4 d5 2. Bg2 c6'
- `get_eco_data_for(eco=None, pgn=None) -> dict` : that return the ECO data for the given ECO and PGN, even if ECO is wrong or missing
- `main()` : just some test for the eco.py

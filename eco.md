# Eco classification

ECO used here is for chess game classification, based on the opening phase of the game, i.e. its initial, <40 plies (<20 full moves B+W). Actually it is just a zipped csv file with column names at first line, and all fields quoted with " (double quotes):

```
"index","eco","group","subgroup","variant","pgn","san","fen","mv"
"0","A00","Flank openings","Polish (Sokolsky) opening","?","1. b4","b4","rnbqkbnr/pppppppp/8/8/1P6/8/P1PPPPPP/RNBQKBNR b KQkq - 0 1","1. b4 ... "
"1","A00","Flank openings","Polish","Tuebingen Variation ","1. b4 Nh6","Nh6","rnbqkb1r/pppppppp/7n/8/1P6/8/P1PPPPPP/RNBQKBNR w KQkq - 1 2","1.  ... Nh6"
"2","A00","Flank openings","Polish","Outflank Variation ","1. b4 c6","c6","rnbqkbnr/pp1ppppp/2p5/8/1P6/8/P1PPPPPP/RNBQKBNR w KQkq - 0 2","1.  ... c6"
...
"2012","E99","Indian Defenses","King's Indian","Orthodox, Aronin-Taimanov, Main line","1. d4 Nf6 2. c4 g6 3. Nc3 Bg7 4. e4 d6 5. Nf3 O-O 6. Be2 e5 7. O-O Nc6 8. d5 Ne7 9. Ne1 Nd7 10. f3 f5","f5","r1bq1rk1/pppnn1bp/3p2p1/3Ppp2/2P1P3/2N2P2/PP2B1PP/R1BQNRK1 w - - 0 11","10.  ... f5"
"2013","E99","Indian Defenses","King's Indian","Orthodox, Aronin-Taimanov, Benko attack","1. d4 Nf6 2. c4 g6 3. Nc3 Bg7 4. e4 d6 5. Nf3 O-O 6. Be2 e5 7. O-O Nc6 8. d5 Ne7 9. Ne1 Nd7 10. f3 f5 11. g4","g4","r1bq1rk1/pppnn1bp/3p2p1/3Ppp2/2P1P1P1/2N2P2/PP2B2P/R1BQNRK1 b - - 0 11","11. g4 ... "

```
The game's pgn is checked against the eco's pgn, and gives back the eco code, title and a small diagram (from the fen) after the last ply.

## Other eco classifications
There are several others, not only with 2.000 but  >12.000 lines, or with mutiple languages. A good eco list is given at [Wikipedia ECO](https://en.wikipedia.org/wiki/List_of_chess_openings). There are GUI Openings Explorers like [SCID](http://scid.sourceforge.net/), which is a chess database!

## A historical aspect
The analysis on chess openings has been started about [1497](https://en.wikipedia.org/wiki/Chess_theory#Opening_theory) or [1974-1979](https://en.wikipedia.org/wiki/Encyclopaedia_of_Chess_Openings). In ancient times the eco ancestor, *Tabija*, has be used as both oponents aggreed starting positions, with that the oponents will start their game, see [Wikipedia Tabija (german)](https://de.wikipedia.org/wiki/Tabija) or [The Arabic origin of the chess term “Tabiya”](https://arabic-for-nerds.com/knights-tour-ancient-arab-chess-puzzle/).

## Eco is chess knowledge
I like to compare the openings classification with the [endgame table bases](https://syzygy-tables.info/), knowing each move with 3, 4, 5, 6, 7 figures on the board in each combination on its way to the mate.

The openings have been compiled by chess master during decades, providing us now the risks and oportunities of chosen plies on our way to the middle game.  

Both is documented chess knowledge, you may put in tables - and more and more the middlegame is the decision maker about the winner or winning strategy. 

## `eco.py` in a nutshell

The `eco.py` provide structures and functions about the eco portion of a game used for generating a chess document.

to be used with
> `import eco`

| structure / function| functionality |
|---|---|
| `eco.ECO_DF` | a pandas DataFrame that holds all the eco data as it was read from `eco.zip` file |
| `eco.ECO_TEST_DATA_DICT` | a python dictionary, just for tests, with an eco code and its pgn |
| `eco.normalize_pgn_string(pgn: str) -> str` | return a normalized pgn string, e.g. '1.g4 d5 2.Bg2 c6' will be normalized to '1. g4 d5 2. Bg2 c6'; it is a facade for `chess.pgn.read_game(io.StringIO(pgn))` and `game.board().variation_san(game.mainline_moves())` |
| `eco.get_eco_data_for(eco=None, pgn=None) -> dict` | return the eco data for the given eco and pgn, even if eco is wrong or missing. The pgn ist mandatory, without a game's pgn not eco classification can be given. |
| `eco.main()` | testing some `eco.py` functions for the document generation thread. |

It imports modules

```python
import io
import sys
import os
import os.path

import chess.pgn
import pandas as pd
```

## How we use
The pgn it taken as the index, in alphabetically revered order it is checked against the game's pgn (both pgns are normalized, i.e. '1. e4 e6' NOT '1.e2 e6'). A match between the game's pgn and the eco pgns will give the eco classification for the game.

## Small or Big and English or German
You may chose from different sizes and languages of eco classification; see folder `ECO/`
- `eco_en_2k_with_fen.csv`: 2.000 eco classes in English
- `eco_en_10k_with_fen.csv`: 10.000 eco classes in English (default)
- `eco_de_10k_with_fen.csv`: 10.000 eco classes in German

Just copy the `csv` file to the working directory and rename it to `eco.csv`

## Some nice examples
At subfolder `ECO/with_diagrams/` we have
- `eco_en_2k_with_fen_last_diagram.xlsx`, and
- `eco_en_2k_all_diagrams.xlsx`


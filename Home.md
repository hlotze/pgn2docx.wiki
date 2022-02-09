## About
Rediscovering playing chess during Corona lock down, I am missing printouts or pdf [booklets](https://helpx.adobe.com/acrobat/kb/print-booklets-acrobat-reader.html) of my chess games - so the work with these scripts began and the repo gets alive.

With [`python-chess`](https://python-chess.readthedocs.io/en/latest/), the analysis of pgn files became straightforward, and svg rendering of graphs works fine. 

This reminds me about my old chess books' diagrams, I recognize the True Type Fonts for chess, that provide high quality, high contrast plots in B/W, allowing even smaller diagrams on a printed A4 page, and will be usfull in office programs for manual annotations (Microsoft Office 365, [LibreOffice](https://www.libreoffice.org/), [Apache OpenOffice](https://www.openoffice.org/)) or transfered to pdf format, for handwritten annotiations at iPad with GoodNotes, Xodo or PDF Expert.

Next the mapping of Chess fonts to its code became a task, initially realized by functions of the [`chessbord.py`](chessboard.md).

There are several Chess TTFs (e.g. see [enpassant.dk](http://www.enpassant.dk/chess/fonteng.htm)). Four fonts have been chosen *Chess Condal*, *Chess Kingdom*, *Chess Leipzig* and *Chess Merida* that have a common mapping. Those TTF needs to be installed on your machine, if you like to view the docx digrams with your office app, otherwise you will see garbage text. The mapping for these four TTF is provided with the scripts; the folder `TTF/` gives you that TTFs.

Generation of docx documents is done by [python-openxml](https://github.com/python-openxml/python-docx) / [python-docx](https://python-docx.readthedocs.io/en/latest/). 

`DOCX/` gives some examples of generated docx and its pdfs.

[[images/chess_diagram.png|alt='chess diagram with TTF Chess Condal']]

## The input - your pgn file(s)


[[images/printout060.png|alt='chess docx printout']]

## The output - a docx document
A docx is structured with
- a header at each page, with five elements of the *seven tag roaster*
  1. games date
  2. site
  3. white player
  4. black player
  5. result

- tags 1-4 are used for the docx file name; e.g.: "*2001-01-11_Troll Masters_Gausdal NOR_( Sorensen,H - Carlsen,Magnus ).docx*". If that file name exists, the file will be stored with a increasing running number: *file_name-1.docx*

- at its upper half the first page of the docx, just gives the complete game's [pgn (portable game notation)](https://en.wikipedia.org/wiki/Portable_Game_Notation) as read from the your pgn file, and 
- at its lower half, the [eco classification](https://en.wikipedia.org/wiki/Encyclopaedia_of_Chess_Openings); if you have such a [eco classification](eco.md) file (see: eco.xlsx at the git repository). If you do not give that eco.xslx when starting the scipt, a docx without the game's [eco classification](eco.md) will be generated.
- and several pages the with board diagrams of the game, one diagram for each ply (half move). White moves - left side, Black moves - right side; just a table with two columns. Below each diagram the ply is noted in [minimal san (standard algebraic notation)](https://en.wikipedia.org/wiki/Chess_notation) not in figurine. Minimal san e.g.: 1. e4 and not 1. e2e4 (which is long san).
- a footer: just with the page number of that game's docx: "Page 1 of 6".

## The processing - how it works

## Installation and usage
1. actually not a package to install, just download the master branch
2. install the TTF at your system, see [README.md](https://github.com/hlotze/pgn2docx/blob/master/README.md)
3. check the *requirements.txt* from the master of the repo against your venv - you need at least *chess*, *docx*
4. put a *my_file.pgn* at directory PGN/, and
5. run the *run_pgn2docx.py*, e.g. with 

    > python ./run_pgn2docx.py 

    you can terminate the job always with the ctrl+c


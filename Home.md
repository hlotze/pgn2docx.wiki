Rediscovering playing chess during Corona lock down, I am missing printouts or pdf [booklets](https://helpx.adobe.com/acrobat/kb/print-booklets-acrobat-reader.html) of my chess games at [lichess.org](https://lichess.org/) - with this the work on these scripts started.

[[images/printout060.png|alt='chess docx printout']](images/printout.png)


Getting familiar with [`python-chess`](https://python-chess.readthedocs.io/en/latest/), the analysis of pgn files became straightforward, and svg rendering of graphs works fine. Having in mind the chess books' diagrams, I recognize the True Type Fonts for chess, that provide high quality, high contrast plots in B/W, allowig even smaller diagrams on a printed A4 page - and can be used in office programs for manual annotations (Microsoft Office 365, [LibreOffice](https://www.libreoffice.org/), [Apache OpenOffice](https://www.openoffice.org/)).

Mapping of Chess fonts to its code became a task, initially realized by functions of the the `chessbord.py`; e.g. directly taking a [`chess.Board`](https://python-chess.readthedocs.io/en/latest/) to a TTF Chess string with `chessboard.board2ttf(board: chess.Board) -> str`.

[[images/chess_diagram.png|alt='chess diagram with TTF Chess Condal']]

There are several Chess TTFs (e.g. see [enpassant.dk](http://www.enpassant.dk/chess/fonteng.htm)). Four fonts have been chosen *Chess Condal*, *Chess Kingdom*, *Chess Leipzig* and *Chess Merida* that have a common mapping. Those TTF needs to be installed on your machine, if you like to view the docx digrams with your office app, otherwise you will see garbage text. 

The mapping for these four TTF is provided with the scripts; the folder `TTF/` list give you that TTF.

Generation of docx documents is done by [python-openxml](https://github.com/python-openxml/python-docx) / [python-docx](https://python-docx.readthedocs.io/en/latest/).

`DOCX/` gives some examples of generated docx and its pdfs.


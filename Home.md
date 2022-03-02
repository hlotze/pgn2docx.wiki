# pgn2docx

... provides some Python scripts that generates from chess pgn files the docx files, to be used with your prefered office application.

## About
Rediscovering playing chess during Corona lock down, I am missing printouts or pdf [booklets](https://helpx.adobe.com/acrobat/kb/print-booklets-acrobat-reader.html) of my chess games - so the work with these scripts began and the repo gets alive.

With [`python-chess`](https://python-chess.readthedocs.io/en/latest/), the analysis of pgn files became straightforward, and svg rendering of graphs works fine. 

This reminds me about my old chess books' diagrams, I recognize the True Type Fonts for chess, that provide high quality, high contrast plots in B/W, allowing even smaller diagrams on a printed A4 page, and will be usfull in office programs for manual annotations (Microsoft Office 365, [LibreOffice](https://www.libreoffice.org/), [Apache OpenOffice](https://www.openoffice.org/)) or transfered to pdf format, for handwritten annotiations at iPad with GoodNotes, Xodo or PDF Expert.

Next the mapping of Chess fonts to its code became a task, initially realized by functions of the [`chessbord.py`](https://github.com/hlotze/pgn2docx/wiki/chessboard).

There are several Chess TTFs (e.g. see [enpassant.dk](http://www.enpassant.dk/chess/fonteng.htm)). Four fonts have been chosen *Chess Condal*, *Chess Kingdom*, *Chess Leipzig* and *Chess Merida* that have a common mapping. Those TTF needs to be installed on your machine, if you like to view the docx digrams with your office app, otherwise you will see garbage text. The mapping for these four TTF is provided with the scripts; the folder `TTF/` gives you that TTFs for your installation; for deatils see [TTF page](https://github.com/hlotze/pgn2docx/wiki/ttf).

Generation of docx documents is done by [python-openxml](https://github.com/python-openxml/python-docx) / [python-docx](https://python-docx.readthedocs.io/en/latest/). 

The folder `DOCX/` gives some examples of generated docx and its pdfs.

## The input - your pgn file(s)
Your pgn file, that you want some docx from, shall be stored at folder `PGN/` it is structured and has lots, somtimes thousands, of those games' data in it (details at [Wikipedia PGN](https://en.wikipedia.org/wiki/Portable_Game_Notation)):

```
[Event "F/S Return Match"]
[Site "Belgrade, Serbia JUG"]
[Date "1992.11.04"]
[Round "29"]
[White "Fischer, Robert J."]
[Black "Spassky, Boris V."]
[Result "1/2-1/2"]

1. e4 e5 2. Nf3 Nc6 3. Bb5 a6 {This opening is called the Ruy Lopez.}
4. Ba4 Nf6 5. O-O Be7 6. Re1 b5 7. Bb3 d6 8. c3 O-O 9. h3 Nb8 10. d4 Nbd7
11. c4 c6 12. cxb5 axb5 13. Nc3 Bb7 14. Bg5 b4 15. Nb1 h6 16. Bh4 c5 17. dxe5
Nxe4 18. Bxe7 Qxe7 19. exd6 Qf6 20. Nbd2 Nxd6 21. Nc4 Nxc4 22. Bxc4 Nb6
23. Ne5 Rae8 24. Bxf7+ Rxf7 25. Nxf7 Rxe1+ 26. Qxe1 Kxf7 27. Qe3 Qg5 28. Qxg5
hxg5 29. b3 Ke6 30. a3 Kd6 31. axb4 cxb4 32. Ra5 Nd5 33. f3 Bc8 34. Kf2 Bf5
35. Ra7 g6 36. Ra6+ Kc5 37. Ke1 Nf4 38. g3 Nxh3 39. Kd2 Kb5 40. Rd6 Kc5 41. Ra6
Nf2 42. g4 Bd3 43. Re6 1/2-1/2
```
From your own games at [lichess.org](https://lichess.org/) you can get the pgn of your finished games at your *profile* and the download button (the very right one): 

[[images/lichess_download.png|alt='lichess download button']]

Other sources for pgn files are:

- [pgnmentor](https://www.pgnmentor.com/files.html)
- [The week in chess](https://theweekinchess.com/a-year-of-pgn-game-files), the very right column of the table give the download link to the pgn file of the event
- and lots of other, just google them

In most cases you will get zipped files, the scripts will only process unzipped pgn files; *\<your_pgn_file\>.pgn*.

## The output - a docx document

[[images/screen.png|alt='chess docx printout']]

The docx files are stored at folder `DOCX/`. Each game of a pgn file will get its own docx file.

Tags 1-4 of the *seven tag roaster* are used for the docx file name; e.g.: "**2001-01-11_Troll Masters_Gausdal NOR_( Sorensen,H - Carlsen,Magnus ).docx**". If that file name exists, the file will be stored with a increasing running number: *\<file_name\>**-1**.docx*

A docx is structured with
- a header at each page, with five elements of the *seven tag roaster*
  1. games date
  2. site
  3. white player
  4. black player
  5. result

- first page's upper half gives the complete game's [pgn (portable game notation)](https://en.wikipedia.org/wiki/Portable_Game_Notation) as read from the your pgn file, and 
- first page's lower half will mention the [eco classification](https://en.wikipedia.org/wiki/Encyclopaedia_of_Chess_Openings); if you have such an [eco classification]([eco.md](https://github.com/hlotze/pgn2docx/wiki/eco)) file (see: `eco.zip` at the git repository, it is a zipped `eco.csv`). If you do not give that eco.zip when starting the script, a docx without the game's [eco classification]([eco.md](https://github.com/hlotze/pgn2docx/wiki/eco)) will be generated.
- finally several pages the with board diagrams of the game, one diagram for each ply (half move). White moves - left side, Black moves - right side; just a table with two columns. Below each diagram the ply is noted in [minimal san (standard algebraic notation)](https://en.wikipedia.org/wiki/Chess_notation) not in figurine. Minimal san e.g.: 1. e4 and not 1. e2e4 (which is long san).
- a footer: just with the page number of that game's docx: "Page 1 of 6".

## Print as PDF
If you like to view that games on your tablet or phone.

### Linux, Ubuntu, Mac
All generated docx-files are stored at `DOCX/`, you can use the LibreOffice Writer in offline mode. Go to that directory at you console and
```
lowriter --headless --convert-to pdf *.docx 
```
now you got a pdf-file for each docx-file. To collect them into one pdf file, use gs (ghostscript)
```
gs -dBATCH -dNOPAUSE -q -sDEVICE=pdfwrite -dAutoRotatePages=/None -sOutputFile=finished.pdf  file1.pdf file2.pdf 
```
If you like some bookmarks, e.g. one for each game, you can find a hint on how to do at [https://www.physics.drexel.edu/~wking/unfolding-disasters-old/posts/PDF_bookmarks_with_Ghostscript/](https://www.physics.drexel.edu/~wking/unfolding-disasters-old/posts/PDF_bookmarks_with_Ghostscript/)

### Windows
User Office 365 (or LibreOffice Writer) in "offline" mode by:

1.) Have setup a PDF-printer as your default printer.

2.) Manually mark all docx-files in the `DOCX/` that you want to print as PDP. right-click and select `Print` (Windows 11: `Show more options` --> `Print`).

## The processing - how it works

| function | functionality |
|---|---|
| run_pgn2docx.py :: `main` starts by calling |
| 1. `get_pgnfile_names_from_dir(pgn_dir='PGN/', ext='.pgn') -> list` |lists all pgn file from the directory `PGN/`|
| 1.1. `pgn.get_games_from_pgnfile(file_name: str) -> pd.DataFrame` | gets all pgn games from a pgn file |
| 1.1.1 `eco.get_eco_data_for(eco=None, pgn=None) -> dict` | gets the eco classification for a game. Sometimes you have an eco classification, which can be verified here, but significant for the eco classification, as used here, is the game's pgn - its inital plies (half moves) classifies it; for details and historical aspects see [ECO page](https://github.com/hlotze/pgn2docx/wiki/eco).|
| 1.1.2 `pgn.gen_document_from_game(game_dict: dict, eco_dict: dict, ttf_font_name='Chess Merida') -> Document` | generates the docx data structure |
| 1.1.3 `pgn.store_document(doc: Document, file_name: str) -> dict` | gets the docx structure, stores it and verifies that it is saved; the file name will printed |

Each script (*chessboard.py*, *eco.py*, *pgn.py*) have its own *main* function that processses some minor tests, to ensure its major functionality.

Its details are given at:
- [chessboard.py](https://github.com/hlotze/pgn2docx/wiki/chessboard)
- [eco.py](https://github.com/hlotze/pgn2docx/wiki/eco)
- [pgn.py](https://github.com/hlotze/pgn2docx/wiki/pgn)

Unittests are given with *test_chessboard.py*, *test_eco.py*, *test_pgn.py*.

## Installation and usage
1. actually no package to install, just download the master branch
2. install the TTF at your system, see [README.md](https://github.com/hlotze/pgn2docx/blob/master/README.md)
3. check the *requirements.txt* from the master of the repo against your venv - you need at least *chess*, *docx* - you may take a look about [my enviroment description](env.md)
4. put a *\<your_pgn_file.pgn\>* at directory `PGN/`, and
5. run the *run_pgn2docx.py*, e.g. with 

    > python ./run_pgn2docx.py 

    Usually pgn files have multiple games (thousands) listed, best to start initially with a smaller pgn file; see examples in `PGN/` folder.

    One docx generation takes ~1 sec.

    You can terminate the job always with the Ctrl+c.


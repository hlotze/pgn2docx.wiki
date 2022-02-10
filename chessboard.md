# The `chessborad.py`

... supplies the need of mapping B/W pieces and B/W squares to a TTF code and managing a [`chess.Board`](https://python-chess.readthedocs.io/en/latest/) to a TTF Chess string which can be given to the Document.

## `chessboard.py` in a nutshell
It imports these modules
```python
import chess
import numpy as np
```

to be used with

> `import chessboard as cb`

### main thread functions
| function | funtionality |
|---|---|
| `cb.board2ttf(board: chess.Board) -> str` | called with `chess.Board(fen)`, i.e. called with its [fen (Forsyth–Edwards Notation)](https://en.wikipedia.org/wiki/Forsyth%E2%80%93Edwards_Notation), it returns the formated string that will be given to the Documents Paragraph, e.g. a Table's cell, as the Font.text, which will be formatted during the ***run*** (i.e. the load of the document) with its Font.size and Font.name (e.g. *Chess Merida*). |
| `cb.board2arr(board: chess.Board) -> np.ndarray` | return the chessboard ndarray from a *chess.board* |
| `cb.board2str(board: chess.Board) -> str` | return the chessboard string from a *chess.board* |
| `cb.board2ttf(board: chess.Board) -> str` | return the chessboard TTF from a *chess.board* |
| `cb.main()` | some tests for the `chessboard.py` |


### supporting structures and functions

| function | funtionality |
|---|---|
| `cb.TTF_DICT` | lists the TTF names vs. the font_file_names |
| `cb.FONT_DICT` | maps the 2-character tuple to the TTF character |
| `cb.START_WHITE_STR` | a constant that is the starting chess board from white persective, with the `cb.font_dict` it maps the 64 squares of the cess board an its 32 pieces in starting position, incl. the rank names at left border and file names at bottom border |
| `cb.str2arr(cb_str: str) -> np.ndarray` | return the chessboard string as ndarray (10,10) |
| `cb.arr2str(cb_arr: np.ndarray, sep=' ') -> str` | return the chessboard ndarray as string |
| `cb.arr_flip(cb_arr: np.ndarray) -> np.ndarray` | return the chessboard ndarray as flipped ndarray (10,10) |
| `cb.str_flip(cb_str: str) -> str` | return the chessboard string as flipped string |
| `cb.str_isflipped(cb1_str: str, cb2_str: str) -> bool` | return the comparism of 2 chessboards' strings, if the 2nd is identical  but flipped to the 1st |
| `cb.arr_isflipped(cb1_arr: np.ndarray, cb2_arr: np.ndarray) -> bool` | return the comparism of 2 chessboards' ndarrays, if the 2nd is identical but flipped to the 1st |
| `cb.isflipped(cb1, cb2) -> bool` | return the comparism of 2 chessboards' strings or ndarrays, if the 2nd is identical but flipped to the 1st |
| `cb.str2ttf(cb_str: str) -> str` | return the chessbord string as TTF string |
| `cb.arr2ttf(cb_arr: np.ndarray) -> str` | return the chessbord np.ndarray as TTF string |
| `cb.START_BLACK_STR` | a constant that is the starting chess board from Black view as string |
| `cb.START_WHITE_ARR` | a constant that is the starting chess board from white view as np.ndarray |
| `cb.START_BLACK_ARR` | a constant that is the starting chess board from black view as np.ndarray |
| `cb.EMPTY_WHITE_ARR` | a constant that has the empty (no pieces) chess board incl. its borders with ranks and files form white view, as ndarray |
| `cb.EMPTY_BLACK_ARR` | a constant that has the empty (no pieces) chess board incl. its borders with ranks and files form black view, as ndarray |
| `cb.EMPTY_WHITE_STR` | a constant that has the empty (no pieces) chess board incl. its borders with ranks and files form white view, as string |
| `cb.EMPTY_BLACK_STR` |  a constant that has the empty (no pieces) chess board incl. its borders with ranks and files form black view, as string |

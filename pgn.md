# The `pgn.py`

... provides functions for pgn management, and the final docx generation.

## `pgn.py` in a nutshell
It imports these modules
```python
import io
import os
import os.path
import re
#import sys


import warnings

import chess
import chess.pgn
import numpy as np
import pandas as pd

from docx import Document
from docx.enum.text import WD_LINE_SPACING, WD_PARAGRAPH_ALIGNMENT
from docx.oxml import OxmlElement, ns
from docx.shared import Inches, Mm, Pt

import chessboard as cb
import eco

warnings.simplefilter(action='ignore', category=FutureWarning)
```

to be used with

> `import pgn`

### main thread functions
| function | funtionality |
|---|---|
| `pgn.get_games_from_pgnfile(file_name: str) -> pd.DataFrame` | return a DataFrame with all games of the file_name, incl. headers and pgn game notation. |
| `pgn.prep_ttfboards_from_pgn(pgn_str: str) -> pd.DataFrame` | return at each row full move info: W & B SAN string and W & B TTF board string. It prepares the pgn data for the Document's Table row - so you have the data for the left-white cell and the right-black cell at ones. |
| `pgn.gen_document_from_game(game_dict: dict, eco_dict: dict, ttf_font_name='Chess Merida') -> Document` | return a docx.Document Din A4 with the chess diagrams for a given game_dict |
| `pgn.get_incremented_filename(filename: str) -> str` | a support function for finding a file name for storing, that return the given filename if exists with an increment |
| `pgn.store_document(doc: Document, file_name: str) -> dict` | a support function that return a dict{'done' : True, 'file_name' : \<file_name\>} after Document is stored at 'file_name' (incl. its '.ext'). |
| `pgn.main()` | provides some tests for the `pgn.py` |
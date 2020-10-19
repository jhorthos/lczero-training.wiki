**Method:** Openings in each book come from the Caissabase database of 5.4M human games. All unique PGN move sequences were extracted and counted for a given ply, then filtered to remove less common move sequences resulting in the same final position (FEN). The resulting openings were tested for imbalance with 100 nodes of a large Leela net that appears to be highly accurate in evaluating openings (net 65100 for now). All opening books appear in order of human popularity, with most popular first. Because the source is so broad, later entries in each book are very odd but you can readily edit them by hand to cut off wherever you want.

First set of books are raw, in the form of ```FEN; PGN moves; Q```. Anyone with a little programming or spreadsheet experience can turn those into books of your choice. 

**Approximate Q guide:** 
1. openings with abs(Q) 0.0 to 0.25 are balanced (roughly between -30 and 30 centipawns on the Stockfish scale)
2. openings with abs(Q) 0.25 to 0.4 are unbalanced
3. openings with abs(Q) and over 0.4 are very unbalanced
<a/>
Main lines of common openings are typically about Q 0.1 to 0.2.

***
**Raw books:**  
FEN; PGN moves; Q

* [4-ply book raw](https://storage.lczero.org/files/opening_books/book-ply4-unifen_Q.txt) 
* [6-ply book raw](https://storage.lczero.org/files/opening_books/book-ply6-unifen_Q.txt)  
* [8-ply book raw](https://storage.lczero.org/files/opening_books/book-ply8-unifen_Q.txt)  
* [10-ply book raw](https://storage.lczero.org/files/opening_books/book-ply10-unifen_Q.txt)
* [12-ply book raw](https://storage.lczero.org/files/opening_books/book-ply12-unifen_200k_Q.txt)  [truncated to 200k most common openings]  
  
* [14 pieces left raw](https://storage.lczero.org/files/opening_books/endbook-14-piece-unifen_Q.7z)
* [16 pieces left raw](https://storage.lczero.org/files/opening_books/endbook-16-piece-unifen_Q.7z)
***
**Tiered books:**  
Q ranges are absolute value (black or white advantage), standard 7 header PGN format with one added header that gives the Q value, which you can ignore if you wish.

* [4-ply book Q 0.0 to 0.25](https://storage.lczero.org/files/opening_books/book-ply4-unifen-Q-0.0-0.25.pgn)  [5,432 openings] 
* [4-ply book Q > 0.25](https://storage.lczero.org/files/opening_books/book-ply4-unifen-Q-0.40-1.0.pgn)  [1,393 openings] 
* [6-ply book Q 0.0 to 0.25](https://storage.lczero.org/files/opening_books/book-ply6-unifen-Q-0.0-0.25.pgn)  [27,772 openings]
* [6-ply book Q 0.25 to 0.40](https://storage.lczero.org/files/opening_books/book-ply6-unifen-Q-0.25-0.40.pgn) [4,485 openings] 
* [6-ply book Q > 0.40](https://storage.lczero.org/files/opening_books/book-ply6-unifen-Q-0.40-1.0.pgn)  [3,005 openings]
* [8-ply book Q 0.0 to 0.25](https://storage.lczero.org/files/opening_books/book-ply8-unifen-Q-0.0-0.25.pgn)  [82,713 openings]
* [8-ply book Q 0.25 to 0.40](https://storage.lczero.org/files/opening_books/book-ply8-unifen-Q-0.25-0.40.pgn)  [14,852 openings]
* [8-ply book Q > 0.40](https://storage.lczero.org/files/opening_books/book-ply8-unifen-Q-0.40-1.0.pgn)  [10,184 openings]
***
**Tiered endgame books:**
* [16 piece Q < 0.6](https://storage.lczero.org/files/opening_books/endgame-16-piece-book_Q-0.0-0.6.pgn.gz) [725,678 "openings"]


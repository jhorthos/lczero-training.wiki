coming soon - various ply openings split into categories by Leela Q value

Openings in each book come from the Caissabase database of 5.4M human games.  
All unique PGN move sequences were extracted for a given ply, then filtered to remove less common move sequences resulting in the same final position (FEN).
The resulting openings were tested for imbalance with 100 nodes of a large Leela net that appears to be highly accurate (net 65100 for now).
All opening books appear in order of human popularity, with most popular first.

First set of data is raw and in the form of ```FEN; pgn moves; Q```
Anyone with a little programming experience can turn those into books of your choice. 

Approximate Q guide: openings with abs(Q) 0.0 to 0.3 are balanced, 0.3 to 0.5 are unbalanced, and over 0.5 are very unbalanced.

* [4-ply book raw](https://storage.lczero.org/files/networks-contrib/openings/book-ply4-unifen_Q.txt)  


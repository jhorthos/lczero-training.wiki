Even with advanced large nets such as T60 and J92 nets, some small fraction of positional evaluations are inaccurate. This may contribute to misguided search in normal play.

To find such positions, I extract random positions from human games (lichess, Caissabase, ICCF) or from Leela training pgns. Each position is evaluated by Leela (1-node, no search) and by either SF12 (currently 1M nodes) or Leela (1k nodes). When the no search evaluation disagrees with the evaluation after search, the position is a candidate for value repair training.

The value repair training itself simply plays out a game from the value repair candidate position, using the book option for Leela self-play. Currently the training parameters are identical to T60 main run except temperature is 0 so as to make the game outcome (Z) be as accurate as possible.

Value repair self-play games are mixed with normal training games for network training. Currently I am using about 10% value repair games, though this can probably be increased.
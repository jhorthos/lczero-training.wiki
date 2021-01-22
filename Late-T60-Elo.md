lc0 1,500 nodes, SF12dev 600k nodes, full command below.   
All matches will go to 20k games, please don't over-interpret early results. 

```
   # PLAYER                :  RATING  ERROR   POINTS  PLAYED      W      L      D  D(%)
   1 lc0.net.67275         :     5.7    5.2   3293.0    6482   1231   1127   4124    64
   2 lc0.net.67300         :     3.8    7.1   1767.5    3497    687    649   2161    62
   3 lc0.net.67050         :     2.3    2.9  10066.0   20000   3773   3641  12586    63
   4 lc0.net.67250         :     2.1    3.0  10058.5   20000   3817   3700  12483    62
   5 stockfish_20121821    :     0.0   ----  54890.5  109979  20408  20606  68965    63
   6 lc0.net.67225         :    -0.2    2.9   9993.0   20000   3711   3725  12564    63
   7 lc0.net.66850         :    -0.4    3.0   9990.0   20000   3743   3763  12494    62
   8 lc0.net.66950         :    -2.8    3.0   9920.5   20000   3644   3803  12553    63
```


***

cutechess-cli command line:  -engine conf=Lc0.26.3 name=lc0.net.67250 nodes=1500 option.WeightsFile="C:/Lc0_nets/net67250" option.MinibatchSize=180 option.MovesLeftMaxEffect=0.2 option.MovesLeftSlope=0.004 option.MovesLeftThreshold=0.0 option.MovesLeftQuadraticFactor=0.0 option.MovesLeftScaledFactor=1.0 option.SyzygyPath="D:/tb" option.Backend="cuda-fp16" option.BackendOptions="gpu=0" -engine conf=SF12.7 name=stockfish_20121821 nodes=600000 option.Threads=4 option.Hash=512 option.SyzygyPath="D:/tb" -site Hephaestus -tb "D:/tb" -openings file=book-ply8-unifen-Q-0.0-0.4_shuff-10k.pgn order=sequential -repeat -draw movenumber=50 movecount=6 score=10 -resign movecount=5 score=500 twosided=true -each tc=inf 



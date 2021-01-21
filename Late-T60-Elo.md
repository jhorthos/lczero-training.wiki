lc0 1,500 nodes, SF12dev 600k nodes, full command below.   
All matches will go to 20k games, please don't over-interpret early results. 

```
   # PLAYER                :  RATING  ERROR   POINTS  PLAYED   (%)      W      L      D  D(%)  CFS(%)
   1 lc0.net.67275         :     4.6   13.8    465.0     918    51    174    162    582    63      64
   2 lc0.net.67250         :     2.1    2.9  10058.5   20000    50   3817   3700  12483    62      51
   3 lc0.net.67050         :     2.0    3.5   7846.5   15603    50   2923   2833   9847    63      88
   4 stockfish_20121821    :     0.0   ----  48247.5   96521    50  17986  18012  60523    63      56
   5 lc0.net.67225         :    -0.2    3.0   9993.0   20000    50   3711   3725  12564    63      52
   6 lc0.net.66850         :    -0.4    3.0   9990.0   20000    50   3743   3763  12494    62      87
   7 lc0.net.66950         :    -2.8    3.0   9920.5   20000    50   3644   3803  12553    63     ---
```


***

cutechess-cli command line:  -engine conf=Lc0.26.3 name=lc0.net.67250 nodes=1500 option.WeightsFile="C:/Lc0_nets/net67250" option.MinibatchSize=180 option.MovesLeftMaxEffect=0.2 option.MovesLeftSlope=0.004 option.MovesLeftThreshold=0.0 option.MovesLeftQuadraticFactor=0.0 option.MovesLeftScaledFactor=1.0 option.SyzygyPath="D:/tb" option.Backend="cuda-fp16" option.BackendOptions="gpu=0" -engine conf=SF12.7 name=stockfish_20121821 nodes=600000 option.Threads=4 option.Hash=512 option.SyzygyPath="D:/tb" -site Hephaestus -tb "D:/tb" -openings file=book-ply8-unifen-Q-0.0-0.4_shuff-10k.pgn order=sequential -repeat -draw movenumber=50 movecount=6 score=10 -resign movecount=5 score=500 twosided=true -each tc=inf 



lc0 1,500 nodes, SF12dev 600k nodes, full command below.   
All matches will go to 20k games, please don't over-interpret early results. 

```
   # PLAYER                :  RATING  ERROR   POINTS  PLAYED   (%)     W     L      D  D(%)  CFS(%)
   1 lc0.net.67250         :     1.9    3.5   7906.0   15729    50  3022  2939   9768    62      85
   2 stockfish_20121821    :     0.0   ----  18292.5   36645    50  6867  6927  22851    62      59
   3 lc0.net.66850         :    -0.4    3.1   9990.0   20000    50  3743  3763  12494    62      54
   4 lc0.net.66950         :    -1.2   13.6    456.5     916    50   162   165    589    64     ---
```


***

Cutechess-cli command line:  -engine conf=Lc0.26.3 name=lc0.net.67250 nodes=1500 option.WeightsFile="C:/Lc0_nets/net67250" option.MinibatchSize=180 option.MovesLeftMaxEffect=0.2 option.MovesLeftSlope=0.004 option.MovesLeftThreshold=0.0 option.MovesLeftQuadraticFactor=0.0 option.MovesLeftScaledFactor=1.0 option.SyzygyPath="D:/tb" option.Backend="cuda-fp16" option.BackendOptions="gpu=0" -engine conf=SF12.7 name=stockfish_20121821 nodes=600000 option.Threads=4 option.Hash=512 option.SyzygyPath="D:/tb" -site Hephaestus -tb "D:/tb" -openings file=book-ply8-unifen-Q-0.0-0.4_shuff-10k.pgn order=sequential -repeat -draw movenumber=50 movecount=6 score=10 -resign movecount=5 score=500 twosided=true -each tc=inf 



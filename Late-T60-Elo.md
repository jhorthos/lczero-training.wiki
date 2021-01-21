lc0 1,500 nodes, SF12dev 600k nodes, full command below.   
All matches will go to 20k games, please don't over-interpret early results. 

```
   # PLAYER                :  RATING  ERROR   POINTS  PLAYED   (%)      W      L      D  D(%)  CFS(%)
   1 lc0.net.67275         :     8.2    9.4    929.0    1816    51    349    307   1160    64      89
   2 lc0.net.67250         :     2.1    2.9  10058.5   20000    50   3817   3700  12483    62      54
   3 lc0.net.67050         :     1.8    3.1   8560.5   17033    50   3188   3100  10745    63      87
   4 stockfish_20121821    :     0.0   ----  49397.5   98849    50  18398  18452  61999    63      57
   5 lc0.net.67225         :    -0.2    3.0   9993.0   20000    50   3711   3725  12564    63      52
   6 lc0.net.66850         :    -0.4    3.1   9990.0   20000    50   3743   3763  12494    62      87
   7 lc0.net.66950         :    -2.8    3.0   9920.5   20000    50   3644   3803  12553    63     ---
```


***

cutechess-cli command line:  -engine conf=Lc0.26.3 name=lc0.net.67250 nodes=1500 option.WeightsFile="C:/Lc0_nets/net67250" option.MinibatchSize=180 option.MovesLeftMaxEffect=0.2 option.MovesLeftSlope=0.004 option.MovesLeftThreshold=0.0 option.MovesLeftQuadraticFactor=0.0 option.MovesLeftScaledFactor=1.0 option.SyzygyPath="D:/tb" option.Backend="cuda-fp16" option.BackendOptions="gpu=0" -engine conf=SF12.7 name=stockfish_20121821 nodes=600000 option.Threads=4 option.Hash=512 option.SyzygyPath="D:/tb" -site Hephaestus -tb "D:/tb" -openings file=book-ply8-unifen-Q-0.0-0.4_shuff-10k.pgn order=sequential -repeat -draw movenumber=50 movecount=6 score=10 -resign movecount=5 score=500 twosided=true -each tc=inf 



lc0 1,500 nodes, SF12dev 600k nodes, full command below.   
All matches will go to 20k games, please don't over-interpret early results. 

Coming soon: 67325 and more from before temp increase and I guess I should throw in J94-100 :-)

```
   # PLAYER                :  RATING  ERROR   POINTS  PLAYED      W      L      D  D(%)
   1 lc0.net.67275         :     3.7    3.0   9155.5   18123   3373   3185  11565    64
   2 lc0.net.67050         :     2.3    3.0  10066.0   20000   3773   3641  12586    63
   3 lc0.net.67250         :     2.1    3.1  10058.5   20000   3817   3700  12483    62
   4 lc0.net.67300         :     1.5    3.1   9577.5   19075   3605   3525  11945    63
   5 stockfish_20121821    :     0.0   ----  68437.0  137198  25342  25666  86190    63
   6 lc0.net.67225         :    -0.2    3.0   9993.0   20000   3711   3725  12564    63
   7 lc0.net.66850         :    -0.4    2.9   9990.0   20000   3743   3763  12494    62
   8 lc0.net.66950         :    -2.8    2.9   9920.5   20000   3644   3803  12553    63
```


***

cutechess-cli command line:  -engine conf=Lc0.26.3 name=lc0.net.67250 nodes=1500 option.WeightsFile="C:/Lc0_nets/net67250" option.MinibatchSize=180 option.MovesLeftMaxEffect=0.2 option.MovesLeftSlope=0.004 option.MovesLeftThreshold=0.0 option.MovesLeftQuadraticFactor=0.0 option.MovesLeftScaledFactor=1.0 option.SyzygyPath="D:/tb" option.Backend="cuda-fp16" option.BackendOptions="gpu=0" -engine conf=SF12.7 name=stockfish_20121821 nodes=600000 option.Threads=4 option.Hash=512 option.SyzygyPath="D:/tb" -site Hephaestus -tb "D:/tb" -openings file=book-ply8-unifen-Q-0.0-0.4_shuff-10k.pgn order=sequential -repeat -draw movenumber=50 movecount=6 score=10 -resign movecount=5 score=500 twosided=true -each tc=inf 



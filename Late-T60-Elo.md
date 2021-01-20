lc0 1,500 nodes, SF12dev 600k nodes, full command below.   
All matches will go to 20k games, please don't over-interpret early results. 

```
    # PLAYER                :  RATING  ERROR   POINTS  PLAYED   (%)      W      L      D  D(%)  CFS(%)
   1 lc0.net.67250         :     2.1    3.0  10058.5   20000    50   3817   3700  12483    62      63
   2 lc0.net.67225         :     1.0    5.6   2841.0    5666    50   1077   1061   3528    62      64
   3 stockfish_20121821    :     0.0   ----  30131.0   60339    50  11284  11361  37694    62      59
   4 lc0.net.66850         :    -0.4    3.0   9990.0   20000    50   3743   3763  12494    62      59
   5 lc0.net.66950         :    -0.9    3.6   7318.5   14673    50   2724   2760   9189    63     ---
```


***

cutechess-cli command line:  -engine conf=Lc0.26.3 name=lc0.net.67250 nodes=1500 option.WeightsFile="C:/Lc0_nets/net67250" option.MinibatchSize=180 option.MovesLeftMaxEffect=0.2 option.MovesLeftSlope=0.004 option.MovesLeftThreshold=0.0 option.MovesLeftQuadraticFactor=0.0 option.MovesLeftScaledFactor=1.0 option.SyzygyPath="D:/tb" option.Backend="cuda-fp16" option.BackendOptions="gpu=0" -engine conf=SF12.7 name=stockfish_20121821 nodes=600000 option.Threads=4 option.Hash=512 option.SyzygyPath="D:/tb" -site Hephaestus -tb "D:/tb" -openings file=book-ply8-unifen-Q-0.0-0.4_shuff-10k.pgn order=sequential -repeat -draw movenumber=50 movecount=6 score=10 -resign movecount=5 score=500 twosided=true -each tc=inf 



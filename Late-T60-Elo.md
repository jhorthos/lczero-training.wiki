lc0 1,500 nodes, SF12dev 600k nodes, full command below.   
All matches will go to 20k games, please don't over-interpret early results. 

Coming soon: 67325 and more from before temp increase and I guess I should throw in J94-100 :-)

Now sorted on net number
```
 PLAYER         RATING  ERROR   POINTS  PLAYED  W       L       D
 67325          3.5     3.0     9322.0  18460   3536    3352    11572
 67300          1.5     3.0     10043.5 20000   3789    3702    12509
 67275          4.2     3.0     10119.0 20000   3741    3503    12756
 67250          2.1     3.0     10058.5 20000   3817    3700    12483
 67225          -0.2    3.0     9993.0  20000   3711    3725    12564
 67050          2.3     3.0     10066.0 20000   3773    3641    12586
 66950          -2.8    3.0     9920.5  20000   3644    3803    12553
 66850          -0.4    3.0     9990.0  20000   3743    3763    12494
 66650          -4.3    3.4     7178.0  14531   2674    2849    9008
 SF_20121821    0.0     ----    86300.5 172991  32038   32428   108525
```


***

cutechess-cli command line:  -engine conf=Lc0.26.3 name=lc0.net.67250 nodes=1500 option.WeightsFile="C:/Lc0_nets/net67250" option.MinibatchSize=180 option.MovesLeftMaxEffect=0.2 option.MovesLeftSlope=0.004 option.MovesLeftThreshold=0.0 option.MovesLeftQuadraticFactor=0.0 option.MovesLeftScaledFactor=1.0 option.SyzygyPath="D:/tb" option.Backend="cuda-fp16" option.BackendOptions="gpu=0" -engine conf=SF12.7 name=stockfish_20121821 nodes=600000 option.Threads=4 option.Hash=512 option.SyzygyPath="D:/tb" -site Hephaestus -tb "D:/tb" -openings file=book-ply8-unifen-Q-0.0-0.4_shuff-10k.pgn order=sequential -repeat -draw movenumber=50 movecount=6 score=10 -resign movecount=5 score=500 twosided=true -each tc=inf 



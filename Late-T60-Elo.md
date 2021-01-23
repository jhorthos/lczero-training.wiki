lc0 1,500 nodes, SF12dev 600k nodes, full command below.   
All matches will go to 20k games, please don't over-interpret early results. 

Now sorted on net number with SF arbitrarily put at the bottom where it belongs :-)
```
   # PLAYER                :  RATING  ERROR   POINTS  PLAYED      W      L       D  D(%)
   2 lc0.net.67325         :     3.9    3.6   6551.0   12959   2472   2329    8158    63
   5 lc0.net.67300         :     1.5    2.9  10043.5   20000   3789   3702   12509    63
   1 lc0.net.67275         :     4.2    3.0  10119.0   20000   3741   3503   12756    64
   4 lc0.net.67250         :     2.1    2.9  10058.5   20000   3817   3700   12483    62
   7 lc0.net.67225         :    -0.2    2.8   9993.0   20000   3711   3725   12564    63
   3 lc0.net.67050         :     2.3    2.9  10066.0   20000   3773   3641   12586    63
   9 lc0.net.66950         :    -2.8    3.0   9920.5   20000   3644   3803   12553    63
   8 lc0.net.66850         :    -0.4    3.0   9990.0   20000   3743   3763   12494    62
  10 lc0.net.66650         :    -3.8    3.0   9893.5   20000   3704   3917   12379    62
   6 stockfish_20121821    :     0.0   ----  86324.0  172959  32083  32394  108482    63
```

```
"N","NAME",0,1,2,3,4,5,6,7,8,9
0,"        lc0.net.67275",,55.1,81.0,84.4,89.7,99.7,98.3,98.3,100.0,100.0
1,"        lc0.net.67325",44.9,,74.6,78.1,83.9,98.2,96.0,96.0,99.8,99.9
2,"        lc0.net.67050",19.0,25.4,,55.1,64.7,94.4,89.1,89.4,99.3,99.8
3,"        lc0.net.67250",15.6,21.9,44.9,,59.9,91.7,86.5,86.8,98.8,99.7
4,"        lc0.net.67300",10.3,16.1,35.3,40.1,,85.1,80.3,81.8,98.1,99.4
5,"   stockfish_20121821",0.3,1.8,5.6,8.3,14.9,,56.8,59.2,96.9,99.3
6,"        lc0.net.67225",1.7,4.0,10.9,13.5,19.7,43.2,,52.0,89.4,95.2
7,"        lc0.net.66850",1.7,4.0,10.6,13.2,18.2,40.8,48.0,,87.7,94.2
8,"        lc0.net.66950",0.0,0.2,0.7,1.2,1.9,3.1,10.6,12.3,,66.9
9,"        lc0.net.66650",0.0,0.1,0.2,0.3,0.6,0.7,4.8,5.8,33.1,
```

***

cutechess-cli command line:  -engine conf=Lc0.26.3 name=lc0.net.67250 nodes=1500 option.WeightsFile="C:/Lc0_nets/net67250" option.MinibatchSize=180 option.MovesLeftMaxEffect=0.2 option.MovesLeftSlope=0.004 option.MovesLeftThreshold=0.0 option.MovesLeftQuadraticFactor=0.0 option.MovesLeftScaledFactor=1.0 option.SyzygyPath="D:/tb" option.Backend="cuda-fp16" option.BackendOptions="gpu=0" -engine conf=SF12.7 name=stockfish_20121821 nodes=600000 option.Threads=4 option.Hash=512 option.SyzygyPath="D:/tb" -site Hephaestus -tb "D:/tb" -openings file=book-ply8-unifen-Q-0.0-0.4_shuff-10k.pgn order=sequential -repeat -draw movenumber=50 movecount=6 score=10 -resign movecount=5 score=500 twosided=true -each tc=inf 



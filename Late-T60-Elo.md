lc0 1,500 nodes, SF12dev 600k nodes, full command below.   
All matches will go to 20k games, please don't over-interpret early results. 

Now sorted on net number with SF arbitrarily put at the bottom where it belongs :-)
```
   # PLAYER                :  RATING  ERROR    POINTS  PLAYED      W      L       D  D(%)
   8 lc0.net.67350         :     1.2    3.4    7454.5   14858   2745   2694    9419    63
   1 lc0.net.67325         :     4.5    3.1   10127.0   20000   3790   3536   12674    63
   6 lc0.net.67300         :     1.5    3.0   10043.5   20000   3789   3702   12509    63
   2 lc0.net.67275         :     4.2    2.9   10119.0   20000   3741   3503   12756    64
   5 lc0.net.67250         :     2.1    2.9   10058.5   20000   3817   3700   12483    62
  10 lc0.net.67225         :    -0.2    3.0    9993.0   20000   3711   3725   12564    63
   4 lc0.net.67050         :     2.3    3.0   10066.0   20000   3773   3641   12586    63
  12 lc0.net.66950         :    -2.8    3.0    9920.5   20000   3644   3803   12553    63
  11 lc0.net.66850         :    -0.4    2.9    9990.0   20000   3743   3763   12494    62
   3 lc0.net.66800         :     2.5    3.8    6099.0   12112   2347   2261    7504    62
   7 lc0.net.66750         :     1.5    2.9   10041.5   20000   3771   3688   12541    63
  13 lc0.net.66650         :    -3.8    3.0    9893.5   20000   3704   3917   12379    62
   9 stockfish_20121821    :     0.0   ----  113164.0  226970  41933  42575  142462    63
```

```
"N","NAME",0,1,2,3,4,5,6,7,8,9
0,"        lc0.net.67325",,55.3,84.4,87.2,91.9,99.8,98.5,98.8,100.0,100.0
1,"        lc0.net.67275",44.7,,81.3,84.7,89.6,99.8,98.4,98.5,100.0,100.0
2,"        lc0.net.67050",15.6,18.7,,54.9,64.4,93.7,88.5,89.2,99.3,99.8
3,"        lc0.net.67250",12.8,15.3,45.1,,60.0,91.4,86.2,87.0,99.0,99.7
4,"        lc0.net.67300",8.1,10.4,35.6,40.0,,85.0,80.1,81.3,98.2,99.4
5,"   stockfish_20121821",0.2,0.2,6.3,8.6,15.0,,56.6,59.2,97.2,99.4
6,"        lc0.net.67225",1.5,1.6,11.5,13.8,19.9,43.4,,52.0,88.8,95.1
7,"        lc0.net.66850",1.2,1.5,10.8,13.0,18.7,40.8,48.0,,87.5,94.4
8,"        lc0.net.66950",0.0,0.0,0.7,1.0,1.8,2.8,11.2,12.5,,67.5
9,"        lc0.net.66650",0.0,0.0,0.2,0.3,0.6,0.6,4.9,5.6,32.5,
```

***

cutechess-cli command line:  -engine conf=Lc0.26.3 name=lc0.net.67250 nodes=1500 option.WeightsFile="C:/Lc0_nets/net67250" option.MinibatchSize=180 option.MovesLeftMaxEffect=0.2 option.MovesLeftSlope=0.004 option.MovesLeftThreshold=0.0 option.MovesLeftQuadraticFactor=0.0 option.MovesLeftScaledFactor=1.0 option.SyzygyPath="D:/tb" option.Backend="cuda-fp16" option.BackendOptions="gpu=0" -engine conf=SF12.7 name=stockfish_20121821 nodes=600000 option.Threads=4 option.Hash=512 option.SyzygyPath="D:/tb" -site Hephaestus -tb "D:/tb" -openings file=book-ply8-unifen-Q-0.0-0.4_shuff-10k.pgn order=sequential -repeat -draw movenumber=50 movecount=6 score=10 -resign movecount=5 score=500 twosided=true -each tc=inf 



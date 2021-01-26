lc0 1,500 nodes, SF12dev 600k nodes, full command below.   
All matches will go to 20k games, please don't over-interpret early results. 

Now sorted on net number with SF arbitrarily put at the bottom where it belongs :-)
```
   # PLAYER                :  RATING  ERROR    POINTS  PLAYED      W      L       D  D(%)
   3 lc0.net.67375         :     3.1    4.5    4354.5    8633   1652   1576    5405    63
   7 lc0.net.67350         :     1.7    3.0   10048.5   20000   3705   3608   12687    63
   1 lc0.net.67325         :     4.5    3.0   10127.0   20000   3790   3536   12674    63
   8 lc0.net.67300         :     1.5    2.9   10043.5   20000   3789   3702   12509    63
   2 lc0.net.67275         :     4.2    2.9   10119.0   20000   3741   3503   12756    64
   6 lc0.net.67250         :     2.1    2.9   10058.5   20000   3817   3700   12483    62
  11 lc0.net.67225         :    -0.2    3.0    9993.0   20000   3711   3725   12564    63
   4 lc0.net.67050         :     2.3    3.0   10066.0   20000   3773   3641   12586    63
  13 lc0.net.66950         :    -2.8    3.0    9920.5   20000   3644   3803   12553    63
  12 lc0.net.66850         :    -0.4    2.9    9990.0   20000   3743   3763   12494    62
   5 lc0.net.66800         :     2.2    3.0   10061.0   20000   3865   3743   12392    62
   9 lc0.net.66750         :     1.5    3.0   10041.5   20000   3771   3688   12541    63
  14 lc0.net.66650         :    -3.8    3.0    9893.5   20000   3704   3917   12379    62
  10 stockfish_20121821    :     0.0   ----  123916.5  248633  45905  46705  156023    63
```

```
"N","NAME",0,1,2,3,4,5,6,7,8,9,10,11,12
0,"        lc0.net.67325",,55.2,78.7,83.6,86.6,91.2,92.2,92.0,99.8,98.6,98.7,100.0,100.0
1,"        lc0.net.67275",44.8,,75.3,80.6,84.1,89.6,90.1,90.0,99.8,98.0,98.4,99.9,100.0
2,"        lc0.net.66800",21.3,24.7,,52.9,57.1,65.3,66.3,69.0,90.1,86.8,87.8,98.4,99.4
3,"        lc0.net.67050",16.4,19.4,47.1,,54.9,64.3,65.7,68.4,93.7,88.6,89.9,99.1,99.8
4,"        lc0.net.67250",13.4,15.9,42.9,45.1,,59.8,61.2,64.6,91.8,86.2,87.0,99.0,99.7
5,"        lc0.net.67300",8.8,10.4,34.7,35.7,40.2,,51.3,55.5,84.6,80.1,81.2,97.9,99.4
6,"        lc0.net.66750",7.8,9.9,33.7,34.3,38.8,48.7,,54.4,83.9,79.0,80.4,97.8,99.3
7,"        lc0.net.67350",8.0,10.0,31.0,31.6,35.4,44.5,45.6,,75.6,73.7,75.1,96.0,98.3
8,"   stockfish_20121821",0.2,0.2,9.9,6.3,8.2,15.4,16.1,24.4,,56.5,59.3,96.6,99.4
9,"        lc0.net.67225",1.4,2.0,13.2,11.4,13.8,19.9,21.0,26.3,43.5,,52.0,88.2,95.0
10,"        lc0.net.66850",1.3,1.6,12.2,10.1,13.0,18.8,19.6,24.9,40.7,48.0,,87.0,94.6
11,"        lc0.net.66950",0.0,0.1,1.6,0.9,1.0,2.1,2.2,4.0,3.4,11.8,13.0,,67.1
12,"        lc0.net.66650",0.0,0.0,0.6,0.2,0.3,0.6,0.7,1.7,0.6,5.0,5.4,32.9,
```

***

cutechess-cli command line:  -engine conf=Lc0.26.3 name=lc0.net.67250 nodes=1500 option.WeightsFile="C:/Lc0_nets/net67250" option.MinibatchSize=180 option.MovesLeftMaxEffect=0.2 option.MovesLeftSlope=0.004 option.MovesLeftThreshold=0.0 option.MovesLeftQuadraticFactor=0.0 option.MovesLeftScaledFactor=1.0 option.SyzygyPath="D:/tb" option.Backend="cuda-fp16" option.BackendOptions="gpu=0" -engine conf=SF12.7 name=stockfish_20121821 nodes=600000 option.Threads=4 option.Hash=512 option.SyzygyPath="D:/tb" -site Hephaestus -tb "D:/tb" -openings file=book-ply8-unifen-Q-0.0-0.4_shuff-10k.pgn order=sequential -repeat -draw movenumber=50 movecount=6 score=10 -resign movecount=5 score=500 twosided=true -each tc=inf 



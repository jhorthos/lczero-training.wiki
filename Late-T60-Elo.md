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
"N","NAME",0,1,2,3,4,5,6,7,8,9,10,11,12,13
0,"        lc0.net.67325",,55.2,69.2,84.2,86.0,87.3,90.3,92.0,91.5,99.9,98.8,98.8,100.0,100.0
1,"        lc0.net.67275",44.8,,65.4,80.9,82.7,84.9,88.0,90.4,90.2,99.8,98.3,98.7,100.0,100.0
2,"        lc0.net.67375",30.8,34.6,,61.0,63.6,64.8,69.7,72.3,72.9,91.5,88.9,90.0,98.5,99.3
3,"        lc0.net.67050",15.8,19.1,39.0,,53.2,55.1,61.3,64.4,65.4,93.7,88.8,89.9,99.2,99.8
4,"        lc0.net.66800",14.0,17.3,36.4,46.8,,51.6,58.1,61.5,62.5,92.0,87.2,88.4,99.0,99.7
5,"        lc0.net.67250",12.7,15.1,35.2,44.9,48.4,,56.6,59.9,61.2,92.0,86.4,88.3,98.9,99.7
6,"        lc0.net.67350",9.7,12.0,30.3,38.7,41.9,43.4,,53.3,54.6,87.1,82.1,84.1,98.3,99.5
7,"        lc0.net.67300",8.0,9.6,27.7,35.6,38.5,40.1,46.7,,51.3,85.0,80.2,81.4,97.8,99.4
8,"        lc0.net.66750",8.5,9.8,27.1,34.6,37.5,38.8,45.4,48.7,,83.2,78.2,80.5,97.7,99.2
9,"   stockfish_20121821",0.1,0.2,8.5,6.3,8.0,8.0,12.9,15.0,16.8,,56.5,59.6,96.7,99.3
10,"        lc0.net.67225",1.2,1.7,11.1,11.2,12.8,13.6,17.9,19.8,21.8,43.5,,52.0,88.3,95.1
11,"        lc0.net.66850",1.2,1.3,10.0,10.1,11.6,11.7,15.9,18.6,19.5,40.4,48.0,,87.7,94.6
12,"        lc0.net.66950",0.0,0.0,1.5,0.8,1.0,1.1,1.7,2.2,2.3,3.3,11.7,12.3,,67.0
13,"        lc0.net.66650",0.0,0.0,0.7,0.2,0.3,0.3,0.5,0.6,0.8,0.7,4.9,5.4,33.0,
```

***

cutechess-cli command line:  -engine conf=Lc0.26.3 name=lc0.net.67250 nodes=1500 option.WeightsFile="C:/Lc0_nets/net67250" option.MinibatchSize=180 option.MovesLeftMaxEffect=0.2 option.MovesLeftSlope=0.004 option.MovesLeftThreshold=0.0 option.MovesLeftQuadraticFactor=0.0 option.MovesLeftScaledFactor=1.0 option.SyzygyPath="D:/tb" option.Backend="cuda-fp16" option.BackendOptions="gpu=0" -engine conf=SF12.7 name=stockfish_20121821 nodes=600000 option.Threads=4 option.Hash=512 option.SyzygyPath="D:/tb" -site Hephaestus -tb "D:/tb" -openings file=book-ply8-unifen-Q-0.0-0.4_shuff-10k.pgn order=sequential -repeat -draw movenumber=50 movecount=6 score=10 -resign movecount=5 score=500 twosided=true -each tc=inf 



lc0 1,500 nodes, SF12dev 600k nodes, full command below.   
All matches will go to 20k games, please don't over-interpret early results.  
Paused for the time being, seemed to be a waste - will probably restart when value focus starts.  
Now sorted on net number with SF arbitrarily put at the bottom where it belongs :-)
```
   # PLAYER                :  RATING  ERROR    POINTS  PLAYED      W      L       D  D(%)
   4 lc0.net.67600         :     3.3    3.0   10094.5   20000   3819   3630   12551    63
   5 lc0.net.67550         :     3.3    2.9   10094.0   20000   3773   3585   12642    63
   6 lc0.net.67500         :     2.4    2.9   10067.0   20000   3789   3655   12556    63
   2 lc0.net.67450         :     4.4    2.9   10124.0   20000   3742   3494   12764    64
  19 lc0.net.67425         :    -1.4    2.9    9961.0   20000   3586   3664   12750    64
   7 lc0.net.67400         :     2.4    2.9   10066.5   20000   3743   3610   12647    63
  14 lc0.net.67375         :     0.5    3.0   10013.0   20000   3726   3700   12574    63
  11 lc0.net.67350         :     1.7    2.9   10048.5   20000   3705   3608   12687    63
   1 lc0.net.67325         :     4.5    3.0   10127.0   20000   3790   3536   12674    63
  12 lc0.net.67300         :     1.5    2.9   10043.5   20000   3789   3702   12509    63
   3 lc0.net.67275         :     4.2    2.9   10119.0   20000   3741   3503   12756    64
  10 lc0.net.67250         :     2.1    2.9   10058.5   20000   3817   3700   12483    62
  17 lc0.net.67225         :    -0.2    3.0    9993.0   20000   3711   3725   12564    63
   8 lc0.net.67050         :     2.3    3.0   10066.0   20000   3773   3641   12586    63
  20 lc0.net.66950         :    -2.8    3.0    9920.5   20000   3644   3803   12553    63
  18 lc0.net.66850         :    -0.4    2.9    9990.0   20000   3743   3763   12494    62
   9 lc0.net.66800         :     2.2    3.0   10061.0   20000   3865   3743   12392    62
  13 lc0.net.66750         :     1.5    3.0   10041.5   20000   3771   3688   12541    63
  15 lc0.net.66700         :     0.3    2.9   10009.0   20000   3778   3760   12462    62
  21 lc0.net.66650         :    -3.8    3.0    9893.5   20000   3704   3917   12379    62
  16 stockfish_20121821    :     0.0   ----  199209.0  400000  73427  75009  251564    63
```

```


```

***

cutechess-cli command line:  -engine conf=Lc0.26.3 name=lc0.net.67250 nodes=1500 option.WeightsFile="C:/Lc0_nets/net67250" option.MinibatchSize=180 option.MovesLeftMaxEffect=0.2 option.MovesLeftSlope=0.004 option.MovesLeftThreshold=0.0 option.MovesLeftQuadraticFactor=0.0 option.MovesLeftScaledFactor=1.0 option.SyzygyPath="D:/tb" option.Backend="cuda-fp16" option.BackendOptions="gpu=0" -engine conf=SF12.7 name=stockfish_20121821 nodes=600000 option.Threads=4 option.Hash=512 option.SyzygyPath="D:/tb" -site Hephaestus -tb "D:/tb" -openings file=book-ply8-unifen-Q-0.0-0.4_shuff-10k.pgn order=sequential -repeat -draw movenumber=50 movecount=6 score=10 -resign movecount=5 score=500 twosided=true -each tc=inf 



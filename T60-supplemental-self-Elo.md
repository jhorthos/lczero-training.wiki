Using a book with no temp and noise, but otherwise similar to the client self-Elo matches. Full cutechess-cli command below.  
Matches are all currently anchored by net 65280, with its Elo set at the client self-Elo value.  
So far not much different from main self-Elo. As data accumulates I will add a graph comparing them.  
**Next planned matches are 65210 and 65360**.
 
```
   # PLAYER           :  RATING  ERROR   POINTS  PLAYED   (%)     W     L      D  D(%)  CFS(%)
   5 lc0.net.65000    :    2984     13    427.0     863    49   134   143    586    68      50
   6 lc0.net.65100    :    2984      5   2969.0    6000    49   936   998   4066    68     ---
   4 lc0.net.65180    :    2986      5   2982.5    6000    50   968  1003   4029    67      59
   1 lc0.net.65230    :    2992      5   3034.0    6000    51   962   894   4144    69      53
   3 lc0.net.65280    :    2988   ----  10268.0   20515    50  3306  3285  13924    68      79
   2 lc0.net.65330    :    2992     10    834.5    1652    51   285   268   1099    67      77
```
.  
.   
```
E:\cutechess-cli\cutechess-cli -engine conf=Lc0.26.1 name=lc0.net.65280 nodes=800 option.WeightsFile="C:/Lc0_nets/net65280" option.FpuValue=0.3 option.FpuStrategyAtRoot="absolute" option.FpuValueAtRoot=1.0 option.CPuct=1.3 option.CPuctAtRoot=2.5 option.PolicyTemperature=1.4 option.MovesLeftMaxEffect=0.1 option.MovesLeftThreshold=0.0 option.MovesLeftSlope=0.0004 option.MovesLeftQuadraticFactor=1.0 option.MovesLeftConstantFactor=0.0 option.SyzygyPath="D:/tb" option.Backend="cudnn-fp16" option.BackendOptions="gpu=1" -engine conf=Lc0.26.1 name=lc0.net.65330 nodes=800 option.WeightsFile="C:/Lc0_nets/net65330" option.FpuValue=0.3 option.FpuStrategyAtRoot="absolute" option.FpuValueAtRoot=1.0 option.CPuct=1.3 option.CPuctAtRoot=2.5 option.PolicyTemperature=1.4 option.MovesLeftMaxEffect=0.1 option.MovesLeftThreshold=0.0 option.MovesLeftSlope=0.0004 option.MovesLeftQuadraticFactor=1.0 option.MovesLeftConstantFactor=0.0 option.SyzygyPath="D:/tb" option.Backend="cudnn-fp16" option.BackendOptions="gpu=1" -site Hephaestus -tb "D:/tb" -openings file=book-ply12-unifen-Q-0.1-0.5.pgn order=random -repeat -draw movenumber=40 movecount=5 score=10 -resign movecount=5 score=500 twosided=true -each tc=inf -concurrency 1 -games 2 -rounds 3000 -pgnout lc0_match.1A_Hephaestus.pgn 1> lc0_match.1A_Hephaestus.log
```


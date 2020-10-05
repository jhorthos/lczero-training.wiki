Using a book with no temp and noise, but otherwise similar to the client self-Elo matches. Full cutechess-cli command below.
 
 
.  
.   
```
E:\cutechess-cli\cutechess-cli -engine conf=Lc0.26.1 name=lc0.net.65280 nodes=800 option.WeightsFile="C:/Lc0_nets/net65280" option.FpuValue=0.3 option.FpuStrategyAtRoot="absolute" option.FpuValueAtRoot=1.0 option.CPuct=1.3 option.CPuctAtRoot=2.5 option.PolicyTemperature=1.4 option.MovesLeftMaxEffect=0.1 option.MovesLeftThreshold=0.0 option.MovesLeftSlope=0.0004 option.MovesLeftQuadraticFactor=1.0 option.MovesLeftConstantFactor=0.0 option.SyzygyPath="D:/tb" option.Backend="cudnn-fp16" option.BackendOptions="gpu=1" -engine conf=Lc0.26.1 name=lc0.net.65330 nodes=800 option.WeightsFile="C:/Lc0_nets/net65330" option.FpuValue=0.3 option.FpuStrategyAtRoot="absolute" option.FpuValueAtRoot=1.0 option.CPuct=1.3 option.CPuctAtRoot=2.5 option.PolicyTemperature=1.4 option.MovesLeftMaxEffect=0.1 option.MovesLeftThreshold=0.0 option.MovesLeftSlope=0.0004 option.MovesLeftQuadraticFactor=1.0 option.MovesLeftConstantFactor=0.0 option.SyzygyPath="D:/tb" option.Backend="cudnn-fp16" option.BackendOptions="gpu=1" -site Hephaestus -tb "D:/tb" -openings file=book-ply12-unifen-Q-0.1-0.5.pgn order=random -repeat -draw movenumber=40 movecount=5 score=10 -resign movecount=5 score=500 twosided=true -each tc=inf -concurrency 1 -games 2 -rounds 3000 -pgnout lc0_match.1A_Hephaestus.pgn 1> lc0_match.1A_Hephaestus.log
```


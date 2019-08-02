# Network Links 

_[my networks at first used the T# system as on the main training runs, but that got confusing so now they are all renamed J# and an index that typically corresponds to thousands of training steps. e.g. J7-10 would indicate my 7th training run at its 10,000th training step]_
***
**256x20b:** T40B.1 is a continuation of T40 training with experimental training conditions. Starting net is 42770. All T40 training games from LR 0.0007 on were combined into one huge training window (about 12M games) and trained with starting LR 0.002 gradually decreasing to 0.00005. The hypothesis is that normal training on progressive windows learns positions from later games better than earlier ones, and that the megawindow approach will learn evenly. This training discards the benefit of reinforcement enjoyed in the parent T40 run. I also converted to a WDL head and did my usual partial 7-man table base rescoring, so these are possible confounders for interpretation. Nets labeled T40B.1 to indicate branch 1 of T40 training. Pure zero (all training on T40 games).

T40B.1 TRAINING FINISHED net 106 is the last net
* [T40B.1-106](https://mega.nz/#!yd0hVIya!GA-pgV4aHxLhehJDPtmt16_jZy7NiNn7_a61T9kvJ5M)
* [T40B.1-102](https://mega.nz/#!fd9FWSCS!ifjsWCHJBM2QVT5J8W3eNhoc2miyuihjXQ_di_1xdVE)
* [T40B.1-98](https://mega.nz/#!rNkl3Cpb!XreoKrOBR1CLdx5c5jJB-w3II1mudr0fRHxDbjmxZEo)
* [T40B.1-94](https://mega.nz/#!2A83EYCA!oTlkHOyqKfyhr4s-mxf0RUywAIMJhTLG5l5NEm1pWmg)
* [T40B.1-86](https://mega.nz/#!qQ1hDYBL!Mf2yiKsYXnCXkth_j36ptjsK-gGg5xpqt9d5nr1Ie4A)
* [T40B.1-80](https://mega.nz/#!SQ8VlCpb!x_PeKjqbD_R9Tlm49GhjzszA0on-KlcPEHgaXh3g1oE)
* [T40B.1-60](https://mega.nz/#!3V9zgIhR!cOz2g7ykVk1BCDDI1r4hMeRj7dvrHqhgKD_nRVZE6L0)
* [T40B.1-56](https://mega.nz/#!TUsxUIpD!LwnQspHvtnKst24mnNRjD8mrvIjq4s5i7fpKu7Ao1Dk)
* [T40B.1-44](https://mega.nz/#!6c1H3KjB!GPt37FiHdTYhyKbYT1rsubo_BSrBc22HxUhyEZF_TLg)
* [T40B.1-40](https://mega.nz/#!bR1RFQSb!XsL1Y6Sr4TU4-Df9XR8Vr0zANqHhri3FMBzPwY-zOZ4)
* [T40B.1-36](https://mega.nz/#!LIsDTI5J!qODKDFkyriCzD-8Uq7GgKcLjxW2bAbdVrayG3MOy8e8)

T40B.2 will also use the megawindow approach of T40B.1 but will use a cosine annealing cyclical LR. Started training 2019-08-01. Nets from each low point in the cyclical LR will be posted, plus a final net weight-averaged over all of those nets (true SWA). The method and logic is close to that described in <https://towardsdatascience.com/https-medium-com-reina-wang-tw-stochastic-gradient-descent-with-restarts-5f511975163>, except that the peak LR at each cycle is gradually decreased.
***

**192x16b:** 192 filters, 16 blocks, SE (ratio 6), WDL value head, conv policy head, trained on T40 games
* [J20-460](https://mega.nz/#!rY10lagZ!PvXMqcuH65XrJVrugLJpKLL-A6gunyc2x8pFd0ATOz4)  - training complete
* [J20-450](https://mega.nz/#!OQs2jQDZ!2ic2oKmWqIhZ8FSIp8W3fJNyODjC-HgcBKsCpOkvtag)
* [J20-440](https://mega.nz/#!qddT2ATA!x35YNBm_4wUj7w9Cl5OidW4ZZuMO5-ibmVE17r4-Wj8)
* [J20-400](https://mega.nz/#!XIdRmCqa!XPSlo5xfMvvw2tVsoIPUITXxMXk3Cvp46QG2-gtNWto)
* [J20-380](https://mega.nz/#!iZtGGKQa!KJRCdiNHMsPGsN1tbW3xZx82y5inULUOntTewh5SBiI)
* [J20-340](https://mega.nz/#!6dlmGaYT!I2rL14xiGrGIA1KQMFXorlHaH3Y8JPo7AB6_IO9cS_U)
***
**320x24b:** 320 filters, 24 blocks, SE (ratio 10), WDL head head, conv policy head, trained on T40 games. Also known as the 'Terminator' series. 
* [J13-410](https://mega.nz/#!7R0EkYYA!vgvfuLVISACgMwdP3Kjdnn7XNo4Zva5ZJrqKh7gZUss)  - on 7-20-2019 up to date with T40 games
* [J13-400](https://mega.nz/#!LN0gTYKa!5QE34nFgjILP7ERV_-3JerCjRa-OxRuFnP1vcARPrHI)
* [J13-390](https://mega.nz/#!CNNUxKSZ!LgGl9eGnQpZggmbELh4CvY_tOFEM-nkMSb9gqs5Y7a4)
* [J13-380](https://mega.nz/#!WANXXS5Q!5frSjRz6tx-3eDmnKVVYVuf66j91IQ4JBC9HHnaoIOU)
* [J13-370](https://mega.nz/#!6ANVUITD!KSQrs7yE9s3TuE55k6E3RInZ6rEXwBgn_U38NtIH-KE)
* [J13-360](https://mega.nz/#!nYtygAgL!1k6WQcxRI_9H7kTVoE5Xx-_wkEjITSr7BWqWsuFpSPM)
* [J13-347](https://mega.nz/#!eMcliaIA!WKroTNZzHsx6VyR0tFlW4P7YjsMYrjggGluU8H3tn8E)
***
**256x16b:** 256 filters, 16 blocks, SE (ratio 8), WDL value head, conv policy head, trained on T40 games
(training on hold to favor other experiments)
* [J17-190](https://mega.nz/#!qMVRTA4J!oD0lvBojD02QtQRTSx_DvOus15r69BcZF9tfx4UfK0c) mid-training

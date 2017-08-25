## Experiments 2017/08/17
* Used Dataset - Dataset (Dataset1 + Dataset2)
* Used Features - Same features like in thesis. No change in computing of fetures. 
## Distribution data
### Training
* 80% of normal + 80% of malware
* 43404 connection 4 tuples (normal + malware)
### Testing
* 20% of normal + 20% of normal 
* 10852 connection 4 tuples (normal + malware)
### XGBoost
* CROSSVALIDATION
[ 0.989173    0.98387468  0.98594794  0.98502649  0.9831836   0.98571429
  0.98294931  0.9859447   0.98387097  0.98317585]
0.984886082261
* FINAL RESULTS
* false positive: 40
* true positive: 1488
* false negative: 100
* true negative: 9224
* library detection: 0.98709915223
* good detect: 10712 0.98709915223
* bad detect: 140 0.01290084777
* All connection: 10852

## Experiments 2017/08/25
All normal: 46387
is not valid 36266
All malwares: 8313
is not valid 218058

```r
> mu <- matrixStats::colMedians(X, rows=33:158, cols=1001:3000)
```
is much faster and more memory efficient than:
```r
> mu <- apply(X[33:158,1001:3000], MARGIN=2, FUN=median)
```

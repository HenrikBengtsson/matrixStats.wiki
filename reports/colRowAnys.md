





[matrixStats]: Benchmark report

---------------------------------------



# colAnys() and rowAnys() benchmarks

This report benchmark the performance of colAnys() and rowAnys() against alternative methods.

## Alternative methods

* apply() + any()
* colSums() > 0 or rowSums() > 0


## Data
```r
> rmatrix <- function(nrow, ncol, mode = c("logical", "double", "integer", "index"), range = c(-100, 
+     +100), na_prob = 0) {
+     mode <- match.arg(mode)
+     n <- nrow * ncol
+     if (mode == "logical") {
+         x <- sample(c(FALSE, TRUE), size = n, replace = TRUE)
+     }     else if (mode == "index") {
+         x <- seq_len(n)
+         mode <- "integer"
+     }     else {
+         x <- runif(n, min = range[1], max = range[2])
+     }
+     storage.mode(x) <- mode
+     if (na_prob > 0) 
+         x[sample(n, size = na_prob * n)] <- NA
+     dim(x) <- c(nrow, ncol)
+     x
+ }
> rmatrices <- function(scale = 10, seed = 1, ...) {
+     set.seed(seed)
+     data <- list()
+     data[[1]] <- rmatrix(nrow = scale * 1, ncol = scale * 1, ...)
+     data[[2]] <- rmatrix(nrow = scale * 10, ncol = scale * 10, ...)
+     data[[3]] <- rmatrix(nrow = scale * 100, ncol = scale * 1, ...)
+     data[[4]] <- t(data[[3]])
+     data[[5]] <- rmatrix(nrow = scale * 10, ncol = scale * 100, ...)
+     data[[6]] <- t(data[[5]])
+     names(data) <- sapply(data, FUN = function(x) paste(dim(x), collapse = "x"))
+     data
+ }
> data <- rmatrices(mode = "logical")
```

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1547339 82.7    2637877 140.9  2637877 140.9
Vcells 2627667 20.1    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, MARGIN = 2L, FUN = any), 
+     `colSums > 0` = (colSums(X) > 0L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1546489 82.6    2637877 140.9  2637877 140.9
Vcells 2626228 20.1    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, MARGIN = 1L, FUN = any), 
+     `rowSums > 0` = (rowSums(X) > 0L), unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnys     | 0.001703| 0.0019530| 0.0024287| 0.0024300| 0.0026170| 0.010359|
|3  |colSums > 0 | 0.004075| 0.0047095| 0.0054446| 0.0052845| 0.0056775| 0.025443|
|2  |apply+any   | 0.023143| 0.0241445| 0.0257721| 0.0248730| 0.0254905| 0.065501|


|   |expr        |       min|        lq|      mean|    median|       uq|      max|
|:--|:-----------|---------:|---------:|---------:|---------:|--------:|--------:|
|1  |colAnys     |  1.000000|  1.000000|  1.000000|  1.000000| 1.000000| 1.000000|
|3  |colSums > 0 |  2.392836|  2.411418|  2.241727|  2.174691| 2.169469| 2.456125|
|2  |apply+any   | 13.589548| 12.362775| 10.611344| 10.235803| 9.740351| 6.323101|
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnys     | 0.001710| 0.0020360| 0.0024813| 0.0024500| 0.0026485| 0.010717|
|3  |rowSums > 0 | 0.003775| 0.0042425| 0.0049749| 0.0047970| 0.0050900| 0.020392|
|2  |apply+any   | 0.022805| 0.0236490| 0.0248361| 0.0242325| 0.0248520| 0.063273|


|   |expr        |       min|        lq|      mean|   median|       uq|      max|
|:--|:-----------|---------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowAnys     |  1.000000|  1.000000|  1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowSums > 0 |  2.207602|  2.083743|  2.004965| 1.957959| 1.921843| 1.902771|
|2  |apply+any   | 13.336257| 11.615422| 10.009366| 9.890816| 9.383425| 5.903984|
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 10x10 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,10x10,benchmark.png)
![](figures/rowAnys,10x10,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|    lq|    mean| median|     uq|    max|
|:--|:-------|-----:|-----:|-------:|------:|------:|------:|
|1  |colAnys | 1.703| 1.953| 2.42873|   2.43| 2.6170| 10.359|
|2  |rowAnys | 1.710| 2.036| 2.48129|   2.45| 2.6485| 10.717|


|   |expr    |     min|       lq|     mean|   median|       uq|      max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnys | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnys | 1.00411| 1.042499| 1.021641| 1.008231| 1.012037| 1.034559|
_Figure: Benchmarking of colAnys() and rowAnys() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1545024 82.6    2637877 140.9  2637877 140.9
Vcells 2242849 17.2    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, MARGIN = 2L, FUN = any), 
+     `colSums > 0` = (colSums(X) > 0L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1545018 82.6    2637877 140.9  2637877 140.9
Vcells 2247892 17.2    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, MARGIN = 1L, FUN = any), 
+     `rowSums > 0` = (rowSums(X) > 0L), unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnys     | 0.002321| 0.0028370| 0.0034617| 0.0033820| 0.0038465| 0.012123|
|3  |colSums > 0 | 0.014888| 0.0160125| 0.0170861| 0.0166730| 0.0173360| 0.037110|
|2  |apply+any   | 0.185152| 0.1949340| 0.2022646| 0.2014485| 0.2052220| 0.289857|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAnys     |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums > 0 |  6.414477|  5.644166|  4.935788|  4.929923|  4.506954|  3.061123|
|2  |apply+any   | 79.772512| 68.711315| 58.429775| 59.564902| 53.352918| 23.909676|
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowAnys     | 0.008646| 0.0093870| 0.0100424| 0.0098585| 0.010230| 0.019906|
|3  |rowSums > 0 | 0.033795| 0.0353175| 0.0362860| 0.0364210| 0.036865| 0.046932|
|2  |apply+any   | 0.185632| 0.1909175| 0.1989549| 0.1964920| 0.202006| 0.296215|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowAnys     |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowSums > 0 |  3.908744|  3.762384|  3.613271|  3.694375|  3.603617|  2.357681|
|2  |apply+any   | 21.470275| 20.338500| 19.811447| 19.931227| 19.746432| 14.880689|
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 100x100 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,100x100,benchmark.png)
![](figures/rowAnys,100x100,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|    lq|     mean| median|      uq|    max|
|:--|:-------|-----:|-----:|--------:|------:|-------:|------:|
|1  |colAnys | 2.321| 2.837|  3.46167| 3.3820|  3.8465| 12.123|
|2  |rowAnys | 8.646| 9.387| 10.04242| 9.8585| 10.2300| 19.906|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnys | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnys | 3.725119| 3.308777| 2.901033| 2.914991| 2.659561| 1.642003|
_Figure: Benchmarking of colAnys() and rowAnys() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1546422 82.6    2637877 140.9  2637877 140.9
Vcells 2246747 17.2    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, MARGIN = 2L, FUN = any), 
+     `colSums > 0` = (colSums(X) > 0L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1546416 82.6    2637877 140.9  2637877 140.9
Vcells 2251790 17.2    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, MARGIN = 1L, FUN = any), 
+     `rowSums > 0` = (rowSums(X) > 0L), unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colAnys     | 0.001595| 0.0019175| 0.0025591| 0.002552| 0.0027920| 0.014084|
|3  |colSums > 0 | 0.015346| 0.0158720| 0.0169908| 0.016886| 0.0172690| 0.030113|
|2  |apply+any   | 0.105275| 0.1076520| 0.1105258| 0.108830| 0.1112315| 0.166336|


|   |expr        |       min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnys     |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|3  |colSums > 0 |  9.621317|  8.277445|  6.639373|  6.616771|  6.185172|  2.13810|
|2  |apply+any   | 66.003135| 56.141851| 43.189332| 42.644984| 39.839363| 11.81028|
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnys     | 0.008406| 0.0089615| 0.0098161| 0.0094625| 0.0098925| 0.019874|
|3  |rowSums > 0 | 0.034525| 0.0351650| 0.0366222| 0.0359540| 0.0363430| 0.052746|
|2  |apply+any   | 0.105887| 0.1082770| 0.1137581| 0.1100135| 0.1138085| 0.183546|


|   |expr        |       min|        lq|      mean|   median|        uq|      max|
|:--|:-----------|---------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowAnys     |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000| 1.000000|
|3  |rowSums > 0 |  4.107185|  3.924008|  3.730845|  3.79963|  3.673793| 2.654020|
|2  |apply+any   | 12.596598| 12.082464| 11.588965| 11.62626| 11.504524| 9.235484|
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 1000x10 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,1000x10,benchmark.png)
![](figures/rowAnys,1000x10,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|     uq|    max|
|:--|:-------|-----:|------:|-------:|------:|------:|------:|
|1  |colAnys | 1.595| 1.9175| 2.55910| 2.5520| 2.7920| 14.084|
|2  |rowAnys | 8.406| 8.9615| 9.81607| 9.4625| 9.8925| 19.874|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnys | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnys | 5.270219| 4.673533| 3.835751| 3.707876| 3.543159| 1.411105|
_Figure: Benchmarking of colAnys() and rowAnys() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1546522 82.6    2637877 140.9  2637877 140.9
Vcells 2247409 17.2    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, MARGIN = 2L, FUN = any), 
+     `colSums > 0` = (colSums(X) > 0L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1546516 82.6    2637877 140.9  2637877 140.9
Vcells 2252452 17.2    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, MARGIN = 1L, FUN = any), 
+     `rowSums > 0` = (rowSums(X) > 0L), unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colAnys     | 0.006987| 0.0083785| 0.0102824| 0.0098215| 0.011393| 0.024815|
|3  |colSums > 0 | 0.013284| 0.0149865| 0.0168333| 0.0162495| 0.017935| 0.038836|
|2  |apply+any   | 0.872251| 0.9157880| 0.9889950| 0.9779865| 1.019747| 2.514878|


|   |expr        |        min|         lq|     mean|    median|        uq|        max|
|:--|:-----------|----------:|----------:|--------:|---------:|---------:|----------:|
|1  |colAnys     |   1.000000|   1.000000|  1.00000|  1.000000|  1.000000|   1.000000|
|3  |colSums > 0 |   1.901245|   1.788685|  1.63710|  1.654483|  1.574212|   1.565021|
|2  |apply+any   | 124.839130| 109.302142| 96.18319| 99.576083| 89.506451| 101.345073|
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnys     | 0.018290| 0.0215535| 0.0237549| 0.0233365| 0.0256555| 0.039056|
|3  |rowSums > 0 | 0.030236| 0.0331615| 0.0368063| 0.0360125| 0.0383990| 0.080718|
|2  |apply+any   | 0.872326| 0.9133965| 0.9879920| 0.9780370| 1.0143275| 2.603296|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowAnys     |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowSums > 0 |  1.653144|  1.538567|  1.549422|  1.543183|  1.496716|  2.066725|
|2  |apply+any   | 47.694150| 42.378106| 41.591152| 41.910184| 39.536454| 66.655469|
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 10x1000 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,10x1000,benchmark.png)
![](figures/rowAnys,10x1000,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAnys |  6.987|  8.3785| 10.28241|  9.8215| 11.3930| 24.815|
|2  |rowAnys | 18.290| 21.5535| 23.75486| 23.3365| 25.6555| 39.056|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnys | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnys | 2.617719| 2.572477| 2.310242| 2.376063| 2.251865| 1.573887|
_Figure: Benchmarking of colAnys() and rowAnys() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1546639 82.6    2637877 140.9  2637877 140.9
Vcells 2247856 17.2    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, MARGIN = 2L, FUN = any), 
+     `colSums > 0` = (colSums(X) > 0L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1546633 82.6    2637877 140.9  2637877 140.9
Vcells 2297899 17.6    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, MARGIN = 1L, FUN = any), 
+     `rowSums > 0` = (rowSums(X) > 0L), unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnys     | 0.007786| 0.0106910| 0.0149922| 0.0124175| 0.0168370| 0.060268|
|3  |colSums > 0 | 0.088955| 0.0950635| 0.1053874| 0.1019905| 0.1104035| 0.164139|
|2  |apply+any   | 1.430840| 1.5435210| 1.8745163| 1.6416605| 1.8169540| 6.930073|


|   |expr        |       min|         lq|     mean|     median|         uq|        max|
|:--|:-----------|---------:|----------:|--------:|----------:|----------:|----------:|
|1  |colAnys     |   1.00000|   1.000000|   1.0000|   1.000000|   1.000000|   1.000000|
|3  |colSums > 0 |  11.42499|   8.891918|   7.0295|   8.213449|   6.557195|   2.723485|
|2  |apply+any   | 183.77087| 144.375737| 125.0331| 132.205396| 107.914355| 114.987605|
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnys     | 0.061020| 0.0666640| 0.0734508| 0.0721190| 0.0777135| 0.095234|
|3  |rowSums > 0 | 0.245088| 0.2616005| 0.2788443| 0.2768375| 0.2964365| 0.318590|
|2  |apply+any   | 1.448430| 1.5766800| 1.8873060| 1.6622665| 1.8091635| 6.831310|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowAnys     |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowSums > 0 |  4.016519|  3.924164|  3.796342|  3.838621|  3.814479|  3.345339|
|2  |apply+any   | 23.736971| 23.651146| 25.694836| 23.048940| 23.279913| 71.731840|
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 100x1000 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,100x1000,benchmark.png)
![](figures/rowAnys,100x1000,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean|  median|      uq|    max|
|:--|:-------|------:|------:|--------:|-------:|-------:|------:|
|1  |colAnys |  7.786| 10.691| 14.99216| 12.4175| 16.8370| 60.268|
|2  |rowAnys | 61.020| 66.664| 73.45079| 72.1190| 77.7135| 95.234|


|   |expr    |      min|       lq|    mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colAnys | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowAnys | 7.837144| 6.235525| 4.89928| 5.807852| 4.615638| 1.580175|
_Figure: Benchmarking of colAnys() and rowAnys() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1546743 82.7    2637877 140.9  2637877 140.9
Vcells 2248453 17.2    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, MARGIN = 2L, FUN = any), 
+     `colSums > 0` = (colSums(X) > 0L), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1546737 82.7    2637877 140.9  2637877 140.9
Vcells 2298496 17.6    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, MARGIN = 1L, FUN = any), 
+     `rowSums > 0` = (rowSums(X) > 0L), unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnys     | 0.002472| 0.0032485| 0.0058619| 0.0040445| 0.0056120| 0.033964|
|3  |colSums > 0 | 0.096057| 0.1067210| 0.1137401| 0.1129235| 0.1178005| 0.201351|
|2  |apply+any   | 0.771917| 0.8310710| 0.9901371| 0.8874650| 0.9178215| 3.451030|


|   |expr        |       min|        lq|      mean|    median|        uq|        max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colAnys     |   1.00000|   1.00000|   1.00000|   1.00000|   1.00000|   1.000000|
|3  |colSums > 0 |  38.85801|  32.85239|  19.40329|  27.92026|  20.99082|   5.928365|
|2  |apply+any   | 312.26416| 255.83223| 168.91061| 219.42515| 163.54624| 101.608468|
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnys     | 0.056711| 0.0608810| 0.0664069| 0.0643285| 0.0708620| 0.088155|
|3  |rowSums > 0 | 0.248245| 0.2604130| 0.2811023| 0.2798455| 0.3020260| 0.323812|
|2  |apply+any   | 0.731912| 0.7910725| 0.9393861| 0.8394575| 0.9040805| 3.584851|


|   |expr        |      min|       lq|     mean|    median|        uq|       max|
|:--|:-----------|--------:|--------:|--------:|---------:|---------:|---------:|
|1  |rowAnys     |  1.00000|  1.00000|  1.00000|  1.000000|  1.000000|  1.000000|
|3  |rowSums > 0 |  4.37737|  4.27741|  4.23303|  4.350257|  4.262172|  3.673212|
|2  |apply+any   | 12.90600| 12.99375| 14.14592| 13.049543| 12.758326| 40.665317|
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 1000x100 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,1000x100,benchmark.png)
![](figures/rowAnys,1000x100,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|     uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|------:|------:|
|1  |colAnys |  2.472|  3.2485|  5.86190|  4.0445|  5.612| 33.964|
|2  |rowAnys | 56.711| 60.8810| 66.40687| 64.3285| 70.862| 88.155|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnys |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|2  |rowAnys | 22.94134| 18.74127| 11.32856| 15.90518| 12.62687| 2.595542|
_Figure: Benchmarking of colAnys() and rowAnys() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,1000x100,benchmark.png)



## Appendix

### Session information
```r
R version 3.4.2 (2017-09-28)
Platform: x86_64-pc-linux-gnu (64-bit)
Running under: Ubuntu 16.04.3 LTS

Matrix products: default
BLAS: /usr/lib/atlas-base/atlas/libblas.so.3.0
LAPACK: /usr/lib/atlas-base/atlas/liblapack.so.3.0

locale:
 [1] LC_CTYPE=en_US.UTF-8       LC_NUMERIC=C               LC_TIME=en_US.UTF-8        LC_COLLATE=en_US.UTF-8    
 [5] LC_MONETARY=en_US.UTF-8    LC_MESSAGES=en_US.UTF-8    LC_PAPER=en_US.UTF-8       LC_NAME=C                 
 [9] LC_ADDRESS=C               LC_TELEPHONE=C             LC_MEASUREMENT=en_US.UTF-8 LC_IDENTIFICATION=C       

attached base packages:
[1] stats     graphics  grDevices utils     datasets  methods   base     

other attached packages:
[1] microbenchmark_1.4-2.1  matrixStats_0.52.2-9000 ggplot2_2.2.1           knitr_1.17             
[5] R.devices_2.15.1-9000   R.utils_2.6.0           R.oo_1.21.0             R.methodsS3_1.7.1      

loaded via a namespace (and not attached):
 [1] Rcpp_0.12.13      compiler_3.4.2    plyr_1.8.4        highr_0.6.1       base64enc_0.1-4   tools_3.4.2      
 [7] digest_0.6.12     tibble_1.3.4      gtable_0.2.0      R.cache_0.12.0    lattice_0.20-35   rlang_0.1.2      
[13] Matrix_1.2-11     mvtnorm_1.0-6     R.rsp_0.41.0-9000 grid_3.4.2        prompt_1.0.0      survival_2.41-3  
[19] multcomp_1.4-7    TH.data_1.0-8     scales_0.5.0      clisymbols_1.2.0  codetools_0.2-15  splines_3.4.2    
[25] MASS_7.3-47       mime_0.5.1        memuse_3.0-1      colorspace_1.3-2  labeling_0.3      sandwich_2.4-0   
[31] lazyeval_0.2.1    munsell_0.4.3     markdown_0.8.1    crayon_1.3.4      Cairo_1.5-9       zoo_1.8-0        
```
Total processing time was 7.13 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colAnys')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2017-11-04 15:05:38 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>




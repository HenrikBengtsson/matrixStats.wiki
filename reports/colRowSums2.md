





[matrixStats]: Benchmark report

---------------------------------------


# colSums2() and rowSums2() benchmarks

This report benchmark the performance of colSums2() and rowSums2() against alternative methods.

## Alternative methods

* apply() + sum()
* colSums() and rowSums()
* .colSums() and .rowSums()


## Data type "integer"

### Data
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
> data <- rmatrices(mode = mode)
```

### Results

#### 10x10 integer matrix

```r
> X <- data[["10x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1800316 96.2    3205452 171.2  3205452 171.2
Vcells 3671931 28.1    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colSums2 = colSums2(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colSums = colSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1799276 96.1    3205452 171.2  3205452 171.2
Vcells 3670132 28.1    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowSums2 = rowSums2(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowSums = rowSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colSums2  | 0.001430| 0.0017075| 0.0030398| 0.0020930| 0.0022530| 0.103297|
|2  |.colSums  | 0.002093| 0.0023505| 0.0027688| 0.0026085| 0.0030165| 0.011921|
|3  |colSums   | 0.003944| 0.0043685| 0.0050068| 0.0047140| 0.0051505| 0.024350|
|4  |apply+sum | 0.024674| 0.0256140| 0.0269015| 0.0260040| 0.0265195| 0.073876|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colSums2  |  1.000000|  1.000000| 1.0000000|  1.000000|  1.000000| 1.0000000|
|2  |.colSums  |  1.463636|  1.376574| 0.9108437|  1.246297|  1.338882| 0.1154051|
|3  |colSums   |  2.758042|  2.558419| 1.6470658|  2.252270|  2.286063| 0.2357280|
|4  |apply+sum | 17.254545| 15.000879| 8.8496824| 12.424271| 11.770750| 0.7151805|
_Table: Benchmarking of rowSums2(), .rowSums(), rowSums() and apply+sum() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowSums2  | 0.001374| 0.0015550| 0.0028783| 0.0019935| 0.0022100| 0.095641|
|2  |.rowSums  | 0.001931| 0.0021690| 0.0023946| 0.0023590| 0.0024980| 0.007587|
|3  |rowSums   | 0.003679| 0.0040095| 0.0045076| 0.0044345| 0.0047090| 0.011269|
|4  |apply+sum | 0.024090| 0.0249820| 0.0263574| 0.0254525| 0.0261185| 0.076129|


|   |expr      |       min|        lq|     mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|--------:|---------:|---------:|---------:|
|1  |rowSums2  |  1.000000|  1.000000| 1.000000|  1.000000|  1.000000| 1.0000000|
|2  |.rowSums  |  1.405386|  1.394855| 0.831972|  1.183346|  1.130317| 0.0793279|
|3  |rowSums   |  2.677584|  2.578457| 1.566080|  2.224480|  2.130769| 0.1178260|
|4  |apply+sum | 17.532751| 16.065595| 9.157365| 12.767745| 11.818326| 0.7959871|
_Figure: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on integer+10x10 data  as well as rowSums2(), .rowSums(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2,integer,10x10,benchmark.png)
![](figures/rowSums2,integer,10x10,benchmark.png)
_Table: Benchmarking of colSums2() and rowSums2() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |   min|     lq|    mean| median|    uq|     max|
|:--|:--------|-----:|------:|-------:|------:|-----:|-------:|
|2  |rowSums2 | 1.374| 1.5550| 2.87827| 1.9935| 2.210|  95.641|
|1  |colSums2 | 1.430| 1.7075| 3.03983| 2.0930| 2.253| 103.297|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowSums2 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colSums2 | 1.040757| 1.098071| 1.056131| 1.049912| 1.019457| 1.080049|
_Figure: Benchmarking of colSums2() and rowSums2() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_vs_rowSums2,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1797862 96.1    3205452 171.2  3205452 171.2
Vcells 3287007 25.1    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colSums2 = colSums2(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colSums = colSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1797856 96.1    3205452 171.2  3205452 171.2
Vcells 3292050 25.2    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowSums2 = rowSums2(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowSums = rowSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colSums  | 0.012339| 0.0133880| 0.0142568| 0.0138005| 0.0144775| 0.029021|
|3  |colSums   | 0.014252| 0.0154745| 0.0165542| 0.0160905| 0.0168165| 0.037150|
|1  |colSums2  | 0.014865| 0.0158085| 0.0166640| 0.0163010| 0.0167970| 0.031491|
|4  |apply+sum | 0.203740| 0.2168215| 0.2269751| 0.2238630| 0.2314960| 0.314001|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums   |  1.155037|  1.155849|  1.161144|  1.165936|  1.161561|  1.280107|
|1  |colSums2  |  1.204717|  1.180796|  1.168851|  1.181189|  1.160214|  1.085111|
|4  |apply+sum | 16.511873| 16.195212| 15.920513| 16.221369| 15.990054| 10.819786|
_Table: Benchmarking of rowSums2(), .rowSums(), rowSums() and apply+sum() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowSums2  | 0.014483| 0.0153600| 0.0159658| 0.0158655| 0.0162635| 0.022912|
|2  |.rowSums  | 0.030653| 0.0317270| 0.0324951| 0.0320775| 0.0328690| 0.044869|
|3  |rowSums   | 0.032261| 0.0338110| 0.0346292| 0.0345010| 0.0350060| 0.043285|
|4  |apply+sum | 0.198281| 0.2081775| 0.2135848| 0.2106015| 0.2160655| 0.294901|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowSums2  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |.rowSums  |  2.116481|  2.065560|  2.035294|  2.021840|  2.021029|  1.958319|
|3  |rowSums   |  2.227508|  2.201237|  2.168960|  2.174593|  2.152427|  1.889185|
|4  |apply+sum | 13.690603| 13.553223| 13.377642| 13.274180| 13.285301| 12.871028|
_Figure: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on integer+100x100 data  as well as rowSums2(), .rowSums(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2,integer,100x100,benchmark.png)
![](figures/rowSums2,integer,100x100,benchmark.png)
_Table: Benchmarking of colSums2() and rowSums2() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowSums2 | 14.483| 15.3600| 15.96580| 15.8655| 16.2635| 22.912|
|1  |colSums2 | 14.865| 15.8085| 16.66404| 16.3010| 16.7970| 31.491|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowSums2 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colSums2 | 1.026376| 1.029199| 1.043734| 1.027449| 1.032803| 1.374433|
_Figure: Benchmarking of colSums2() and rowSums2() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_vs_rowSums2,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1799254 96.1    3205452 171.2  3205452 171.2
Vcells 3291163 25.2    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colSums2 = colSums2(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colSums = colSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1799248 96.1    3205452 171.2  3205452 171.2
Vcells 3296206 25.2    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowSums2 = rowSums2(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowSums = rowSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colSums  | 0.013095| 0.0135240| 0.0140070| 0.0139155| 0.0143250| 0.018136|
|3  |colSums   | 0.015118| 0.0155775| 0.0165654| 0.0162700| 0.0167830| 0.029983|
|1  |colSums2  | 0.017108| 0.0176245| 0.0182437| 0.0180175| 0.0183465| 0.032163|
|4  |apply+sum | 0.109681| 0.1170820| 0.1210913| 0.1196445| 0.1228865| 0.185130|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |.colSums  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |colSums   | 1.154486| 1.151841| 1.182650| 1.169200| 1.171588|  1.653231|
|1  |colSums2  | 1.306453| 1.303202| 1.302474| 1.294779| 1.280733|  1.773434|
|4  |apply+sum | 8.375792| 8.657350| 8.645067| 8.597930| 8.578464| 10.207874|
_Table: Benchmarking of rowSums2(), .rowSums(), rowSums() and apply+sum() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowSums2  | 0.016866| 0.0176365| 0.0182950| 0.0180375| 0.0184940| 0.030206|
|2  |.rowSums  | 0.031706| 0.0327560| 0.0334402| 0.0329310| 0.0334615| 0.049411|
|3  |rowSums   | 0.033806| 0.0347480| 0.0358969| 0.0353705| 0.0360140| 0.048826|
|4  |apply+sum | 0.113408| 0.1169065| 0.1228612| 0.1206950| 0.1232925| 0.193363|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowSums2  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |.rowSums  | 1.879877| 1.857285| 1.827828| 1.825697| 1.809316| 1.635801|
|3  |rowSums   | 2.004387| 1.970232| 1.962109| 1.960943| 1.947334| 1.616434|
|4  |apply+sum | 6.724060| 6.628668| 6.715541| 6.691338| 6.666622| 6.401477|
_Figure: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on integer+1000x10 data  as well as rowSums2(), .rowSums(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2,integer,1000x10,benchmark.png)
![](figures/rowSums2,integer,1000x10,benchmark.png)
_Table: Benchmarking of colSums2() and rowSums2() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colSums2 | 17.108| 17.6245| 18.24373| 18.0175| 18.3465| 32.163|
|2  |rowSums2 | 16.866| 17.6365| 18.29505| 18.0375| 18.4940| 30.206|


|   |expr     |       min|       lq|     mean|  median|      uq|       max|
|:--|:--------|---------:|--------:|--------:|-------:|-------:|---------:|
|1  |colSums2 | 1.0000000| 1.000000| 1.000000| 1.00000| 1.00000| 1.0000000|
|2  |rowSums2 | 0.9858546| 1.000681| 1.002813| 1.00111| 1.00804| 0.9391537|
_Figure: Benchmarking of colSums2() and rowSums2() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_vs_rowSums2,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1799368 96.1    3205452 171.2  3205452 171.2
Vcells 3291903 25.2    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colSums2 = colSums2(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colSums = colSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1799362 96.1    3205452 171.2  3205452 171.2
Vcells 3296946 25.2    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowSums2 = rowSums2(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowSums = rowSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |.colSums  | 0.009102| 0.010447| 0.0116632| 0.0112555| 0.0124595| 0.022311|
|1  |colSums2  | 0.010343| 0.011810| 0.0133026| 0.0132055| 0.0139770| 0.029255|
|3  |colSums   | 0.011155| 0.012623| 0.0149801| 0.0136590| 0.0153355| 0.101119|
|4  |apply+sum | 0.912106| 1.005424| 1.0742403| 1.0541900| 1.0991350| 3.215751|


|   |expr      |        min|        lq|      mean|    median|        uq|        max|
|:--|:---------|----------:|---------:|---------:|---------:|---------:|----------:|
|2  |.colSums  |   1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|1  |colSums2  |   1.136344|  1.130468|  1.140559|  1.173249|  1.121795|   1.311237|
|3  |colSums   |   1.225555|  1.208290|  1.284386|  1.213540|  1.230828|   4.532249|
|4  |apply+sum | 100.209405| 96.240452| 92.104953| 93.659988| 88.216622| 144.132984|
_Table: Benchmarking of rowSums2(), .rowSums(), rowSums() and apply+sum() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowSums2  | 0.010800| 0.0120150| 0.0139407| 0.0135705| 0.0147195| 0.027979|
|2  |.rowSums  | 0.026133| 0.0277905| 0.0305354| 0.0297655| 0.0329635| 0.045616|
|3  |rowSums   | 0.027985| 0.0304010| 0.0332116| 0.0331495| 0.0355245| 0.046300|
|4  |apply+sum | 0.913168| 0.9747350| 1.0524300| 1.0255315| 1.0802160| 3.231385|


|   |expr      |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowSums2  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|2  |.rowSums  |  2.419722|  2.312984|  2.190380|  2.193397|  2.239444|   1.630366|
|3  |rowSums   |  2.591204|  2.530254|  2.382353|  2.442762|  2.413431|   1.654813|
|4  |apply+sum | 84.552593| 81.126508| 75.493505| 75.570650| 73.386732| 115.493227|
_Figure: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on integer+10x1000 data  as well as rowSums2(), .rowSums(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2,integer,10x1000,benchmark.png)
![](figures/rowSums2,integer,10x1000,benchmark.png)
_Table: Benchmarking of colSums2() and rowSums2() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|     lq|     mean|  median|      uq|    max|
|:--|:--------|------:|------:|--------:|-------:|-------:|------:|
|1  |colSums2 | 10.343| 11.810| 13.30259| 13.2055| 13.9770| 29.255|
|2  |rowSums2 | 10.800| 12.015| 13.94067| 13.5705| 14.7195| 27.979|


|   |expr     |      min|       lq|     mean|  median|       uq|       max|
|:--|:--------|--------:|--------:|--------:|-------:|--------:|---------:|
|1  |colSums2 | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|2  |rowSums2 | 1.044185| 1.017358| 1.047967| 1.02764| 1.053123| 0.9563835|
_Figure: Benchmarking of colSums2() and rowSums2() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_vs_rowSums2,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1799471 96.2    3205452 171.2  3205452 171.2
Vcells 3292407 25.2    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colSums2 = colSums2(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colSums = colSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1799465 96.2    3205452 171.2  3205452 171.2
Vcells 3342450 25.6    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowSums2 = rowSums2(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowSums = rowSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |.colSums  | 0.090257| 0.1007945| 0.1037829| 0.1039345| 0.106722| 0.123214|
|3  |colSums   | 0.092504| 0.1017625| 0.1075340| 0.1067765| 0.111860| 0.130164|
|1  |colSums2  | 0.116741| 0.1311825| 0.1362912| 0.1362435| 0.140254| 0.164215|
|4  |apply+sum | 1.652510| 1.8409615| 2.2264253| 1.9409725| 2.003083| 7.359812|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums   |  1.024896|  1.009604|  1.036143|  1.027344|  1.048144|  1.056406|
|1  |colSums2  |  1.293429|  1.301485|  1.313234|  1.310859|  1.314199|  1.332763|
|4  |apply+sum | 18.308940| 18.264504| 21.452718| 18.674959| 18.769162| 59.731946|
_Table: Benchmarking of rowSums2(), .rowSums(), rowSums() and apply+sum() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowSums2  | 0.119040| 0.1277500| 0.1439206| 0.1416440| 0.1513295| 0.240613|
|2  |.rowSums  | 0.239937| 0.2591145| 0.2770541| 0.2776035| 0.2914875| 0.319983|
|3  |rowSums   | 0.241510| 0.2628140| 0.2818748| 0.2840145| 0.2996135| 0.341872|
|4  |apply+sum | 1.594159| 1.7533830| 2.2029456| 1.9139255| 1.9994510| 7.492706|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowSums2  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |.rowSums  |  2.015600|  2.028294|  1.925048|  1.959868|  1.926178|  1.329866|
|3  |rowSums   |  2.028814|  2.057252|  1.958543|  2.005129|  1.979875|  1.420838|
|4  |apply+sum | 13.391793| 13.725112| 15.306671| 13.512224| 13.212566| 31.140071|
_Figure: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on integer+100x1000 data  as well as rowSums2(), .rowSums(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2,integer,100x1000,benchmark.png)
![](figures/rowSums2,integer,100x1000,benchmark.png)
_Table: Benchmarking of colSums2() and rowSums2() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|   median|       uq|     max|
|:--|:--------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colSums2 | 116.741| 131.1825| 136.2912| 136.2435| 140.2540| 164.215|
|2  |rowSums2 | 119.040| 127.7500| 143.9206| 141.6440| 151.3295| 240.613|


|   |expr     |      min|        lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|---------:|--------:|--------:|--------:|--------:|
|1  |colSums2 | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums2 | 1.019693| 0.9738342| 1.055979| 1.039639| 1.078967| 1.465232|
_Figure: Benchmarking of colSums2() and rowSums2() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_vs_rowSums2,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1799575 96.2    3205452 171.2  3205452 171.2
Vcells 3293021 25.2    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colSums2 = colSums2(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colSums = colSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1799569 96.2    3205452 171.2  3205452 171.2
Vcells 3343064 25.6    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowSums2 = rowSums2(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowSums = rowSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colSums  | 0.097538| 0.1061985| 0.1093685| 0.1099585| 0.1121925| 0.132502|
|3  |colSums   | 0.101270| 0.1065800| 0.1127776| 0.1124990| 0.1160785| 0.178131|
|1  |colSums2  | 0.128300| 0.1385700| 0.1451944| 0.1459925| 0.1511315| 0.176083|
|4  |apply+sum | 0.881348| 0.9496180| 1.1507843| 0.9900535| 1.0180580| 3.884212|


|   |expr      |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |.colSums  | 1.000000| 1.000000|  1.000000| 1.000000| 1.000000|  1.000000|
|3  |colSums   | 1.038262| 1.003592|  1.031171| 1.023104| 1.034637|  1.344365|
|1  |colSums2  | 1.315385| 1.304821|  1.327571| 1.327705| 1.347073|  1.328908|
|4  |apply+sum | 9.035945| 8.941915| 10.522085| 9.003883| 9.074207| 29.314365|
_Table: Benchmarking of rowSums2(), .rowSums(), rowSums() and apply+sum() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowSums2  | 0.126734| 0.1381475| 0.1489696| 0.1483805| 0.1578015| 0.218167|
|2  |.rowSums  | 0.245542| 0.2666620| 0.2836712| 0.2827460| 0.2995960| 0.324739|
|3  |rowSums   | 0.247760| 0.2714715| 0.2881492| 0.2909315| 0.3026740| 0.332260|
|4  |apply+sum | 0.826494| 0.8989150| 1.1385275| 0.9685920| 1.0237765| 4.496483|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowSums2  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |.rowSums  | 1.937460| 1.930270| 1.904222| 1.905547| 1.898562|  1.488488|
|3  |rowSums   | 1.954961| 1.965084| 1.934281| 1.960713| 1.918068|  1.522962|
|4  |apply+sum | 6.521486| 6.506922| 7.642682| 6.527758| 6.487749| 20.610280|
_Figure: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on integer+1000x100 data  as well as rowSums2(), .rowSums(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2,integer,1000x100,benchmark.png)
![](figures/rowSums2,integer,1000x100,benchmark.png)
_Table: Benchmarking of colSums2() and rowSums2() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|   median|       uq|     max|
|:--|:--------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colSums2 | 128.300| 138.5700| 145.1944| 145.9925| 151.1315| 176.083|
|2  |rowSums2 | 126.734| 138.1475| 148.9696| 148.3805| 157.8015| 218.167|


|   |expr     |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colSums2 | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums2 | 0.9877942| 0.996951| 1.026001| 1.016357| 1.044134| 1.239001|
_Figure: Benchmarking of colSums2() and rowSums2() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_vs_rowSums2,integer,1000x100,benchmark.png)



## Data type "double"

### Data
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
> data <- rmatrices(mode = mode)
```

### Results

#### 10x10 double matrix

```r
> X <- data[["10x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1799693 96.2    3205452 171.2  3205452 171.2
Vcells 3408860 26.1    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colSums2 = colSums2(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colSums = colSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1799678 96.2    3205452 171.2  3205452 171.2
Vcells 3408988 26.1    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowSums2 = rowSums2(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowSums = rowSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colSums2  | 0.001498| 0.0018905| 0.0023170| 0.0022665| 0.0025380| 0.011429|
|2  |.colSums  | 0.002098| 0.0024350| 0.0027646| 0.0027050| 0.0030140| 0.005886|
|3  |colSums   | 0.004023| 0.0044560| 0.0055987| 0.0049280| 0.0055475| 0.036742|
|4  |apply+sum | 0.026020| 0.0275620| 0.0290490| 0.0282325| 0.0289250| 0.083705|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colSums2  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|2  |.colSums  |  1.400534|  1.288019|  1.193173|  1.193470|  1.187549| 0.5150057|
|3  |colSums   |  2.685581|  2.357048|  2.416376|  2.174278|  2.185776| 3.2148044|
|4  |apply+sum | 17.369826| 14.579212| 12.537370| 12.456431| 11.396769| 7.3239129|
_Table: Benchmarking of rowSums2(), .rowSums(), rowSums() and apply+sum() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowSums2  | 0.001399| 0.0017155| 0.0022685| 0.0021505| 0.0023720| 0.019996|
|2  |.rowSums  | 0.002013| 0.0022060| 0.0024458| 0.0023855| 0.0025905| 0.006227|
|3  |rowSums   | 0.003703| 0.0040485| 0.0045848| 0.0044780| 0.0049000| 0.012783|
|4  |apply+sum | 0.025239| 0.0261515| 0.0275789| 0.0266155| 0.0270890| 0.091948|


|   |expr      |       min|        lq|     mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|--------:|---------:|---------:|---------:|
|1  |rowSums2  |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000| 1.0000000|
|2  |.rowSums  |  1.438885|  1.285923|  1.07817|  1.109277|  1.092116| 0.3114123|
|3  |rowSums   |  2.646891|  2.359953|  2.02104|  2.082306|  2.065767| 0.6392779|
|4  |apply+sum | 18.040743| 15.244244| 12.15723| 12.376424| 11.420320| 4.5983197|
_Figure: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on double+10x10 data  as well as rowSums2(), .rowSums(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2,double,10x10,benchmark.png)
![](figures/rowSums2,double,10x10,benchmark.png)
_Table: Benchmarking of colSums2() and rowSums2() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |   min|     lq|    mean| median|    uq|    max|
|:--|:--------|-----:|------:|-------:|------:|-----:|------:|
|2  |rowSums2 | 1.399| 1.7155| 2.26852| 2.1505| 2.372| 19.996|
|1  |colSums2 | 1.498| 1.8905| 2.31699| 2.2665| 2.538| 11.429|


|   |expr     |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowSums2 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colSums2 | 1.070765| 1.102011| 1.021366| 1.053941| 1.069983| 0.5715643|
_Figure: Benchmarking of colSums2() and rowSums2() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_vs_rowSums2,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1799797 96.2    3205452 171.2  3205452 171.2
Vcells 3409800 26.1    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colSums2 = colSums2(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colSums = colSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1799791 96.2    3205452 171.2  3205452 171.2
Vcells 3419843 26.1    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowSums2 = rowSums2(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowSums = rowSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colSums  | 0.009804| 0.0104570| 0.0111228| 0.0108740| 0.0112105| 0.022632|
|3  |colSums   | 0.011924| 0.0127960| 0.0137055| 0.0132390| 0.0137760| 0.026964|
|1  |colSums2  | 0.015189| 0.0160165| 0.0168467| 0.0164955| 0.0172945| 0.024881|
|4  |apply+sum | 0.203575| 0.2150365| 0.2733670| 0.2194275| 0.2293870| 5.080765|


|   |expr      |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|----------:|
|2  |.colSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|3  |colSums   |  1.216238|  1.223678|  1.232203|  1.217491|  1.228848|   1.191410|
|1  |colSums2  |  1.549266|  1.531653|  1.514611|  1.516967|  1.542706|   1.099373|
|4  |apply+sum | 20.764484| 20.563881| 24.577223| 20.179097| 20.461799| 224.494742|
_Table: Benchmarking of rowSums2(), .rowSums(), rowSums() and apply+sum() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowSums2  | 0.015145| 0.0160895| 0.0169704| 0.0166590| 0.017402| 0.030097|
|2  |.rowSums  | 0.031416| 0.0321700| 0.0332622| 0.0329160| 0.033549| 0.044144|
|3  |rowSums   | 0.033397| 0.0345485| 0.0358431| 0.0352685| 0.036250| 0.051001|
|4  |apply+sum | 0.206428| 0.2134220| 0.2747831| 0.2193350| 0.233469| 5.042428|


|   |expr      |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowSums2  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|2  |.rowSums  |  2.074348|  1.999441|  1.960014|  1.975869|  1.927882|   1.466724|
|3  |rowSums   |  2.205150|  2.147270|  2.112099|  2.117084|  2.083094|   1.694554|
|4  |apply+sum | 13.630109| 13.264676| 16.191934| 13.166156| 13.416217| 167.539223|
_Figure: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on double+100x100 data  as well as rowSums2(), .rowSums(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2,double,100x100,benchmark.png)
![](figures/rowSums2,double,100x100,benchmark.png)
_Table: Benchmarking of colSums2() and rowSums2() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colSums2 | 15.189| 16.0165| 16.84668| 16.4955| 17.2945| 24.881|
|2  |rowSums2 | 15.145| 16.0895| 16.97037| 16.6590| 17.4020| 30.097|


|   |expr     |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colSums2 | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums2 | 0.9971032| 1.004558| 1.007342| 1.009912| 1.006216| 1.209638|
_Figure: Benchmarking of colSums2() and rowSums2() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_vs_rowSums2,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1799902 96.2    3205452 171.2  3205452 171.2
Vcells 3410814 26.1    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colSums2 = colSums2(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colSums = colSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1799896 96.2    3205452 171.2  3205452 171.2
Vcells 3420857 26.1    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowSums2 = rowSums2(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowSums = rowSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colSums  | 0.012807| 0.0133320| 0.0148042| 0.0141085| 0.0149350| 0.032587|
|3  |colSums   | 0.014934| 0.0157235| 0.0177006| 0.0164435| 0.0176225| 0.034503|
|1  |colSums2  | 0.016972| 0.0177140| 0.0194228| 0.0181485| 0.0195450| 0.035733|
|4  |apply+sum | 0.119697| 0.1236450| 0.1752771| 0.1272470| 0.1441410| 2.873470|


|   |expr      |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |.colSums  | 1.000000| 1.000000|  1.000000| 1.000000| 1.000000|  1.000000|
|3  |colSums   | 1.166081| 1.179380|  1.195649| 1.165503| 1.179946|  1.058796|
|1  |colSums2  | 1.325213| 1.328683|  1.311981| 1.286352| 1.308671|  1.096542|
|4  |apply+sum | 9.346217| 9.274302| 11.839680| 9.019173| 9.651222| 88.178415|
_Table: Benchmarking of rowSums2(), .rowSums(), rowSums() and apply+sum() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowSums2  | 0.016600| 0.0176485| 0.0188123| 0.0182070| 0.0187930| 0.033140|
|2  |.rowSums  | 0.031113| 0.0323560| 0.0333143| 0.0326610| 0.0335675| 0.048721|
|3  |rowSums   | 0.033249| 0.0344790| 0.0355082| 0.0351280| 0.0358650| 0.045892|
|4  |apply+sum | 0.117437| 0.1230250| 0.1560989| 0.1259165| 0.1299265| 2.894270|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowSums2  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |.rowSums  | 1.874277| 1.833357| 1.770881| 1.793870| 1.786170|  1.470157|
|3  |rowSums   | 2.002952| 1.953650| 1.887503| 1.929368| 1.908423|  1.384792|
|4  |apply+sum | 7.074518| 6.970847| 8.297724| 6.915829| 6.913558| 87.334641|
_Figure: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on double+1000x10 data  as well as rowSums2(), .rowSums(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2,double,1000x10,benchmark.png)
![](figures/rowSums2,double,1000x10,benchmark.png)
_Table: Benchmarking of colSums2() and rowSums2() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|     uq|    max|
|:--|:--------|------:|-------:|--------:|-------:|------:|------:|
|1  |colSums2 | 16.972| 17.7140| 19.42285| 18.1485| 19.545| 35.733|
|2  |rowSums2 | 16.600| 17.6485| 18.81226| 18.2070| 18.793| 33.140|


|   |expr     |       min|        lq|      mean|   median|        uq|      max|
|:--|:--------|---------:|---------:|---------:|--------:|---------:|--------:|
|1  |colSums2 | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.000000|
|2  |rowSums2 | 0.9780815| 0.9963024| 0.9685633| 1.003223| 0.9615247| 0.927434|
_Figure: Benchmarking of colSums2() and rowSums2() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_vs_rowSums2,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1800016 96.2    3205452 171.2  3205452 171.2
Vcells 3410892 26.1    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colSums2 = colSums2(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colSums = colSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1800010 96.2    3205452 171.2  3205452 171.2
Vcells 3420935 26.1    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowSums2 = rowSums2(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowSums = rowSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colSums  | 0.008648| 0.0091910| 0.0104626| 0.0097955| 0.0105775| 0.029787|
|3  |colSums   | 0.009970| 0.0114360| 0.0373874| 0.0125875| 0.0135075| 2.427088|
|1  |colSums2  | 0.015788| 0.0178675| 0.0197720| 0.0184615| 0.0196585| 0.034541|
|4  |apply+sum | 1.004653| 1.0698885| 1.1061938| 1.0921000| 1.1130285| 1.910687|


|   |expr      |        min|         lq|       mean|     median|         uq|      max|
|:--|:---------|----------:|----------:|----------:|----------:|----------:|--------:|
|2  |.colSums  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|  1.00000|
|3  |colSums   |   1.152868|   1.244261|   3.573437|   1.285029|   1.277003| 81.48145|
|1  |colSums2  |   1.825624|   1.944021|   1.889784|   1.884692|   1.858520|  1.15960|
|4  |apply+sum | 116.171716| 116.406104| 105.728490| 111.489970| 105.226046| 64.14500|
_Table: Benchmarking of rowSums2(), .rowSums(), rowSums() and apply+sum() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowSums2  | 0.015921| 0.0174600| 0.0185334| 0.0180885| 0.0190925| 0.028614|
|2  |.rowSums  | 0.028894| 0.0311185| 0.0324802| 0.0321300| 0.0331445| 0.052507|
|3  |rowSums   | 0.031280| 0.0333755| 0.0351540| 0.0346705| 0.0362660| 0.045708|
|4  |apply+sum | 1.014180| 1.0637725| 1.1075651| 1.0809585| 1.1072705| 3.426869|


|   |expr      |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowSums2  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|2  |.rowSums  |  1.814836|  1.782274|  1.752524|  1.776267|  1.735996|   1.835011|
|3  |rowSums   |  1.964701|  1.911541|  1.896793|  1.916715|  1.899489|   1.597400|
|4  |apply+sum | 63.700773| 60.926260| 59.760556| 59.759433| 57.995050| 119.761970|
_Figure: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on double+10x1000 data  as well as rowSums2(), .rowSums(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2,double,10x1000,benchmark.png)
![](figures/rowSums2,double,10x1000,benchmark.png)
_Table: Benchmarking of colSums2() and rowSums2() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowSums2 | 15.921| 17.4600| 18.53338| 18.0885| 19.0925| 28.614|
|1  |colSums2 | 15.788| 17.8675| 19.77203| 18.4615| 19.6585| 34.541|


|   |expr     |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowSums2 | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colSums2 | 0.9916463| 1.023339| 1.066833| 1.020621| 1.029645| 1.207136|
_Figure: Benchmarking of colSums2() and rowSums2() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_vs_rowSums2,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1800128 96.2    3205452 171.2  3205452 171.2
Vcells 3412108 26.1    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colSums2 = colSums2(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colSums = colSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1800116 96.2    3205452 171.2  3205452 171.2
Vcells 3512141 26.8    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowSums2 = rowSums2(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowSums = rowSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |.colSums  | 0.076020| 0.076753| 0.0836899| 0.0796895| 0.0895680| 0.113186|
|3  |colSums   | 0.078353| 0.079621| 0.0879082| 0.0827235| 0.0929905| 0.118259|
|1  |colSums2  | 0.137944| 0.138888| 0.1447284| 0.1429225| 0.1489900| 0.167833|
|4  |apply+sum | 1.943258| 1.980350| 2.5504894| 2.0313890| 2.1132935| 6.916177|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums   |  1.030689|  1.037367|  1.050403|  1.038073|  1.038211|  1.044820|
|1  |colSums2  |  1.814575|  1.809545|  1.729340|  1.793492|  1.663429|  1.482807|
|4  |apply+sum | 25.562457| 25.801597| 30.475460| 25.491301| 23.594292| 61.104527|
_Table: Benchmarking of rowSums2(), .rowSums(), rowSums() and apply+sum() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowSums2  | 0.142251| 0.147715| 0.1654771| 0.1530905| 0.1707700| 0.267298|
|2  |.rowSums  | 0.280964| 0.291183| 0.2958086| 0.2941375| 0.2977160| 0.325321|
|3  |rowSums   | 0.286024| 0.293792| 0.2990297| 0.2967190| 0.3025425| 0.333795|
|4  |apply+sum | 1.950140| 2.017627| 2.6788863| 2.0722635| 2.1816250| 6.909045|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowSums2  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |.rowSums  |  1.975129|  1.971249|  1.787611|  1.921331|  1.743374|  1.217072|
|3  |rowSums   |  2.010699|  1.988911|  1.807076|  1.938193|  1.771637|  1.248775|
|4  |apply+sum | 13.709148| 13.658917| 16.188867| 13.536199| 12.775224| 25.847724|
_Figure: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on double+100x1000 data  as well as rowSums2(), .rowSums(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2,double,100x1000,benchmark.png)
![](figures/rowSums2,double,100x1000,benchmark.png)
_Table: Benchmarking of colSums2() and rowSums2() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|      lq|     mean|   median|     uq|     max|
|:--|:--------|-------:|-------:|--------:|--------:|------:|-------:|
|1  |colSums2 | 137.944| 138.888| 144.7284| 142.9225| 148.99| 167.833|
|2  |rowSums2 | 142.251| 147.715| 165.4771| 153.0905| 170.77| 267.298|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colSums2 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums2 | 1.031223| 1.063555| 1.143363| 1.071144| 1.146184| 1.592643|
_Figure: Benchmarking of colSums2() and rowSums2() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_vs_rowSums2,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1800227 96.2    3205452 171.2  3205452 171.2
Vcells 3412167 26.1    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colSums2 = colSums2(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colSums = colSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1800221 96.2    3205452 171.2  3205452 171.2
Vcells 3512210 26.8    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowSums2 = rowSums2(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowSums = rowSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|        max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|----------:|
|2  |.colSums  | 0.106664| 0.1080335| 0.1153566| 0.1112505| 0.1187945|   0.181263|
|3  |colSums   | 0.108983| 0.1098395| 0.1191712| 0.1135890| 0.1231035|   0.176598|
|1  |colSums2  | 0.145225| 0.1460645| 0.1561450| 0.1498005| 0.1557350|   0.227873|
|4  |apply+sum | 1.025355| 1.0603150| 2.8460453| 1.0961925| 1.2479945| 141.445224|


|   |expr      |      min|       lq|      mean|   median|        uq|         max|
|:--|:---------|--------:|--------:|---------:|--------:|---------:|-----------:|
|2  |.colSums  | 1.000000| 1.000000|  1.000000| 1.000000|  1.000000|   1.0000000|
|3  |colSums   | 1.021741| 1.016717|  1.033068| 1.021020|  1.036273|   0.9742639|
|1  |colSums2  | 1.361518| 1.352030|  1.353585| 1.346515|  1.310961|   1.2571402|
|4  |apply+sum | 9.612943| 9.814687| 24.671716| 9.853371| 10.505491| 780.3314742|
_Table: Benchmarking of rowSums2(), .rowSums(), rowSums() and apply+sum() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowSums2  | 0.135542| 0.148621| 0.1562432| 0.150358| 0.1567265| 0.247612|
|2  |.rowSums  | 0.270063| 0.297782| 0.2978657| 0.298640| 0.3013455| 0.324476|
|3  |rowSums   | 0.272710| 0.300314| 0.3049404| 0.301963| 0.3088485| 0.406974|
|4  |apply+sum | 0.978667| 1.089938| 1.4658779| 1.109033| 1.1460940| 4.591252|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowSums2  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |.rowSums  | 1.992467| 2.003633| 1.906424| 1.986193| 1.922748|  1.310421|
|3  |rowSums   | 2.011996| 2.020670| 1.951704| 2.008294| 1.970621|  1.643596|
|4  |apply+sum | 7.220397| 7.333671| 9.382029| 7.375946| 7.312701| 18.542122|
_Figure: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on double+1000x100 data  as well as rowSums2(), .rowSums(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2,double,1000x100,benchmark.png)
![](figures/rowSums2,double,1000x100,benchmark.png)
_Table: Benchmarking of colSums2() and rowSums2() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|   median|       uq|     max|
|:--|:--------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colSums2 | 145.225| 146.0645| 156.1450| 149.8005| 155.7350| 227.873|
|2  |rowSums2 | 135.542| 148.6210| 156.2432| 150.3580| 156.7265| 247.612|


|   |expr     |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colSums2 | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums2 | 0.9333242| 1.017502| 1.000629| 1.003722| 1.006367| 1.086623|
_Figure: Benchmarking of colSums2() and rowSums2() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_vs_rowSums2,double,1000x100,benchmark.png)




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
 [1] Rcpp_0.12.13        compiler_3.4.2      plyr_1.8.4          highr_0.6.1         base64enc_0.1-4    
 [6] tools_3.4.2         digest_0.6.12       tibble_1.3.4        gtable_0.2.0        R.cache_0.12.0     
[11] lattice_0.20-35     rlang_0.1.2         Matrix_1.2-11       parallel_3.4.2      mvtnorm_1.0-6      
[16] R.rsp_0.41.0-9000   grid_3.4.2          prompt_1.0.0        Biobase_2.36.2      survival_2.41-3    
[21] multcomp_1.4-7      TH.data_1.0-8       BiocGenerics_0.22.1 scales_0.5.0        clisymbols_1.2.0   
[26] codetools_0.2-15    splines_3.4.2       MASS_7.3-47         mime_0.5.1          memuse_3.0-1       
[31] colorspace_1.3-2    labeling_0.3        sandwich_2.4-0      lazyeval_0.2.1      munsell_0.4.3      
[36] markdown_0.8.1      crayon_1.3.4        Cairo_1.5-9         zoo_1.8-0          
```
Total processing time was 19.11 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colSums2')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2017-11-04 15:19:35 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>


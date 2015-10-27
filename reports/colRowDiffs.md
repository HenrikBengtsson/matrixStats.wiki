





[matrixStats]: Benchmark report

---------------------------------------



# colDiffs() and rowDiffs() benchmarks

This report benchmark the performance of colDiffs() and rowDiffs() against alternative methods.

## Alternative methods

* apply() + diff()
* apply() + diff2()
* diff()


## Data type "integer"

### Data
```r
> rmatrix <- function(nrow, ncol, mode = c("logical", 
+     "double", "integer", "index"), range = c(-100, +100), naProb = 0) {
+     mode <- match.arg(mode)
+     n <- nrow * ncol
+     if (mode == "logical") {
+         X <- sample(c(FALSE, TRUE), size = n, replace = TRUE)
+     }
+     else if (mode == "index") {
+         X <- seq_len(n)
+         mode <- "integer"
+     }
+     else {
+         X <- runif(n, min = range[1], max = range[2])
+     }
+     storage.mode(X) <- mode
+     if (naProb > 0) 
+         X[sample(n, size = naProb * n)] <- NA
+     dim(X) <- c(nrow, ncol)
+     X
+ }
> rmatrices <- function(scale = 10, seed = 1, ...) {
+     set.seed(seed)
+     data <- list()
+     data[[1]] <- rmatrix(nrow = scale * 1, ncol = scale * 1, 
+         ...)
+     data[[2]] <- rmatrix(nrow = scale * 10, ncol = scale * 10, 
+         ...)
+     data[[3]] <- rmatrix(nrow = scale * 100, ncol = scale * 1, 
+         ...)
+     data[[4]] <- t(data[[3]])
+     data[[5]] <- rmatrix(nrow = scale * 10, ncol = scale * 100, 
+         ...)
+     data[[6]] <- t(data[[5]])
+     names(data) <- sapply(data, FUN = function(x) paste(dim(x), 
+         collapse = "x"))
+     data
+ }
> data <- rmatrices(mode = mode)
```

### Results

#### 10x10 integer matrix


```r
> X <- data[["10x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614579 32.9    1168576 62.5  1168576  62.5
Vcells 826323  6.4    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colDiffs = colDiffs(X), 
+     `apply+diff` = apply(X, MARGIN = 2, FUN = diff), `apply+diff2` = apply(X, 
+         MARGIN = 2, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613158 32.8    1168576 62.5  1168576  62.5
Vcells 822678  6.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), 
+     `apply+diff` = apply(X, MARGIN = 1, FUN = diff), `apply+diff2` = apply(X, 
+         MARGIN = 1, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colDiffs    | 0.007576| 0.0087585| 0.0098610| 0.009235| 0.0095650| 0.079707|
|4  |diff        | 0.032334| 0.0343950| 0.0357651| 0.035288| 0.0360200| 0.072854|
|3  |apply+diff2 | 0.173867| 0.1785110| 0.1842394| 0.179616| 0.1824455| 0.484957|
|2  |apply+diff  | 0.310448| 0.3175820| 0.3216569| 0.319965| 0.3244285| 0.343847|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|4  |diff        |  4.267951|  3.927042|  3.626924|  3.821115|  3.765813| 0.9140226|
|3  |apply+diff2 | 22.949710| 20.381458| 18.683623| 19.449486| 19.074281| 6.0842461|
|2  |apply+diff  | 40.977825| 36.259862| 32.619063| 34.646995| 33.918296| 4.3138871|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    | 0.007105| 0.0080390| 0.0101967| 0.0088655| 0.0094165| 0.147453|
|4  |diff + t    | 0.044992| 0.0471085| 0.0495577| 0.0485000| 0.0493865| 0.116653|
|3  |apply+diff2 | 0.173242| 0.1779310| 0.1814908| 0.1797780| 0.1822280| 0.256480|
|2  |apply+diff  | 0.309273| 0.3175920| 0.3217552| 0.3207470| 0.3243320| 0.345918|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|4  |diff + t    |  6.332442|  5.859995|  4.860166|  5.470645|  5.244677| 0.7911199|
|3  |apply+diff2 | 24.383111| 22.133474| 17.798953| 20.278382| 19.351989| 1.7394017|
|2  |apply+diff  | 43.528923| 39.506406| 31.554806| 36.179234| 34.442946| 2.3459543|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+10x10 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,10x10,benchmark.png)
![](figures/rowDiffs,integer,10x10,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |   min|     lq|     mean| median|     uq|     max|
|:--|:--------|-----:|------:|--------:|------:|------:|-------:|
|2  |rowDiffs | 7.105| 8.0390| 10.19671| 8.8655| 9.4165| 147.453|
|1  |colDiffs | 7.576| 8.7585|  9.86101| 9.2350| 9.5650|  79.707|


|   |expr     |      min|       lq|      mean|   median|      uq|       max|
|:--|:--------|--------:|--------:|---------:|--------:|-------:|---------:|
|2  |rowDiffs | 1.000000| 1.000000| 1.0000000| 1.000000| 1.00000| 1.0000000|
|1  |colDiffs | 1.066291| 1.089501| 0.9670776| 1.041678| 1.01577| 0.5405587|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613257 32.8    1168576 62.5  1168576  62.5
Vcells 824077  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colDiffs = colDiffs(X), 
+     `apply+diff` = apply(X, MARGIN = 2, FUN = diff), `apply+diff2` = apply(X, 
+         MARGIN = 2, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613251 32.8    1168576 62.5  1168576  62.5
Vcells 829120  6.4    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), 
+     `apply+diff` = apply(X, MARGIN = 1, FUN = diff), `apply+diff2` = apply(X, 
+         MARGIN = 1, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colDiffs    | 0.105893| 0.107610| 0.1100122| 0.1095225| 0.1110220| 0.125266|
|4  |diff        | 0.646492| 0.663740| 0.6717694| 0.6714000| 0.6789235| 0.702928|
|3  |apply+diff2 | 1.802554| 1.815045| 1.9434414| 1.8238715| 1.8336490| 7.736787|
|2  |apply+diff  | 3.755495| 3.792117| 3.9862490| 3.8055760| 3.8212635| 9.799405|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |diff        |  6.105144|  6.168014|  6.106315|  6.130247|  6.115216|  5.611483|
|3  |apply+diff2 | 17.022409| 16.866880| 17.665683| 16.652939| 16.516087| 61.762865|
|2  |apply+diff  | 35.464998| 35.239443| 36.234595| 34.746979| 34.418976| 78.228769|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowDiffs    | 0.094957| 0.0966855| 0.1003592| 0.098139| 0.1005485| 0.140976|
|4  |diff + t    | 0.744693| 0.7592090| 0.7688319| 0.768353| 0.7755915| 0.846513|
|3  |apply+diff2 | 1.807627| 1.8220220| 1.8346135| 1.830420| 1.8428770| 1.959294|
|2  |apply+diff  | 3.764670| 3.8061615| 4.1156405| 3.819367| 3.8459930| 9.783396|


|   |expr        |       min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|4  |diff + t    |  7.842423|  7.852356|  7.660798|  7.829232|  7.713606|  6.00466|
|3  |apply+diff2 | 19.036269| 18.844832| 18.280465| 18.651296| 18.328240| 13.89807|
|2  |apply+diff  | 39.646050| 39.366415| 41.009084| 38.917928| 38.250128| 69.39760|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+100x100 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,100x100,benchmark.png)
![](figures/rowDiffs,integer,100x100,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|   median|       uq|     max|
|:--|:--------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowDiffs |  94.957|  96.6855| 100.3592|  98.1390| 100.5485| 140.976|
|1  |colDiffs | 105.893| 107.6100| 110.0122| 109.5225| 111.0220| 125.266|


|   |expr     |      min|      lq|     mean|   median|       uq|       max|
|:--|:--------|--------:|-------:|--------:|--------:|--------:|---------:|
|2  |rowDiffs | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colDiffs | 1.115168| 1.11299| 1.096184| 1.115994| 1.104164| 0.8885626|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613293 32.8    1168576 62.5  1168576  62.5
Vcells 824559  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colDiffs = colDiffs(X), 
+     `apply+diff` = apply(X, MARGIN = 2, FUN = diff), `apply+diff2` = apply(X, 
+         MARGIN = 2, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613287 32.8    1168576 62.5  1168576  62.5
Vcells 829602  6.4    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), 
+     `apply+diff` = apply(X, MARGIN = 1, FUN = diff), `apply+diff2` = apply(X, 
+         MARGIN = 1, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs    | 0.106118| 0.1075495| 0.1105566| 0.1088660| 0.1102850| 0.162003|
|4  |diff        | 0.622679| 0.6463150| 0.6639884| 0.6617175| 0.6756575| 0.837073|
|3  |apply+diff2 | 0.913309| 0.9278470| 1.0154995| 0.9350375| 0.9473605| 4.644258|
|2  |apply+diff  | 1.686315| 1.7041075| 1.8339606| 1.7177040| 1.7327530| 5.455685|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |diff        |  5.867798|  6.009465|  6.005869|  6.078275|  6.126468|  5.167022|
|3  |apply+diff2 |  8.606542|  8.627162|  9.185338|  8.588885|  8.590112| 28.667728|
|2  |apply+diff  | 15.890942| 15.844867| 16.588435| 15.778149| 15.711593| 33.676444|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    | 0.096350| 0.0982785| 0.1374678| 0.0994095| 0.1011310| 3.750577|
|4  |diff + t    | 0.691614| 0.7401585| 0.7916538| 0.7551020| 0.7663110| 4.399601|
|3  |apply+diff2 | 0.915391| 0.9505475| 0.9972467| 0.9555440| 0.9684845| 4.606723|
|2  |apply+diff  | 1.704467| 1.7268145| 1.8144634| 1.7384955| 1.7542170| 5.436209|


|   |expr        |       min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|4  |diff + t    |  7.178142|  7.531235|  5.758832|  7.595874|  7.577409| 1.173046|
|3  |apply+diff2 |  9.500685|  9.671978|  7.254404|  9.612200|  9.576534| 1.228271|
|2  |apply+diff  | 17.690368| 17.570623| 13.199191| 17.488223| 17.345987| 1.449433|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+1000x10 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,1000x10,benchmark.png)
![](figures/rowDiffs,integer,1000x10,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|   median|      uq|      max|
|:--|:--------|-------:|--------:|--------:|--------:|-------:|--------:|
|2  |rowDiffs |  96.350|  98.2785| 137.4678|  99.4095| 101.131| 3750.577|
|1  |colDiffs | 106.118| 107.5495| 110.5566| 108.8660| 110.285|  162.003|


|   |expr     |     min|       lq|      mean|   median|       uq|       max|
|:--|:--------|-------:|--------:|---------:|--------:|--------:|---------:|
|2  |rowDiffs | 1.00000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colDiffs | 1.10138| 1.094334| 0.8042364| 1.095127| 1.090516| 0.0431942|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613332 32.8    1168576 62.5  1168576  62.5
Vcells 825241  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colDiffs = colDiffs(X), 
+     `apply+diff` = apply(X, MARGIN = 2, FUN = diff), `apply+diff2` = apply(X, 
+         MARGIN = 2, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613326 32.8    1168576 62.5  1168576  62.5
Vcells 830284  6.4    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), 
+     `apply+diff` = apply(X, MARGIN = 1, FUN = diff), `apply+diff2` = apply(X, 
+         MARGIN = 1, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |       min|         lq|       mean|     median|         uq|       max|
|:--|:-----------|---------:|----------:|----------:|----------:|----------:|---------:|
|1  |colDiffs    |  0.100370|  0.1036045|  0.1119366|  0.1088935|  0.1180060|  0.145011|
|4  |diff        |  0.520315|  0.5342110|  0.5451021|  0.5421160|  0.5517325|  0.722439|
|3  |apply+diff2 | 10.027769| 10.1615680| 10.4029370| 10.2262335| 10.2993785| 14.085264|
|2  |apply+diff  | 23.342929| 23.6830945| 24.4411989| 23.8614840| 24.0563550| 28.349022|


|   |expr        |        min|         lq|      mean|     median|         uq|       max|
|:--|:-----------|----------:|----------:|---------:|----------:|----------:|---------:|
|1  |colDiffs    |   1.000000|   1.000000|   1.00000|   1.000000|   1.000000|   1.00000|
|4  |diff        |   5.183969|   5.156253|   4.86974|   4.978406|   4.675461|   4.98196|
|3  |apply+diff2 |  99.908030|  98.080373|  92.93599|  93.910413|  87.278431|  97.13238|
|2  |apply+diff  | 232.568785| 228.591369| 218.34863| 219.126798| 203.857050| 195.49567|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |       min|        lq|       mean|    median|         uq|       max|
|:--|:-----------|---------:|---------:|----------:|---------:|----------:|---------:|
|1  |rowDiffs    |  0.087313|  0.089516|  0.0966089|  0.093021|  0.1040235|  0.116151|
|4  |diff + t    |  0.603369|  0.624446|  0.6443703|  0.644045|  0.6614665|  0.689320|
|3  |apply+diff2 | 10.046884| 10.169550| 10.6115692| 10.242300| 10.3473470| 27.623252|
|2  |apply+diff  | 23.506438| 23.765845| 24.5109400| 23.910046| 24.2513550| 29.135349|


|   |expr        |        min|         lq|       mean|     median|         uq|        max|
|:--|:-----------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |rowDiffs    |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|4  |diff + t    |   6.910414|   6.975803|   6.669888|   6.923652|   6.358818|   5.934689|
|3  |apply+diff2 | 115.067447| 113.605942| 109.840527| 110.107395|  99.471244| 237.821904|
|2  |apply+diff  | 269.220368| 265.492705| 253.713143| 257.039228| 233.133427| 250.840277|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+10x1000 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,10x1000,benchmark.png)
![](figures/rowDiffs,integer,10x1000,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|      mean|   median|       uq|     max|
|:--|:--------|-------:|--------:|---------:|--------:|--------:|-------:|
|2  |rowDiffs |  87.313|  89.5160|  96.60887|  93.0210| 104.0235| 116.151|
|1  |colDiffs | 100.370| 103.6045| 111.93658| 108.8935| 118.0060| 145.011|


|   |expr     |      min|       lq|     mean|   median|       uq|     max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowDiffs | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|1  |colDiffs | 1.149542| 1.157385| 1.158657| 1.170634| 1.134417| 1.24847|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613365 32.8    1168576 62.5  1168576  62.5
Vcells 825692  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colDiffs = colDiffs(X), 
+     `apply+diff` = apply(X, MARGIN = 2, FUN = diff), `apply+diff2` = apply(X, 
+         MARGIN = 2, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613359 32.8    1168576 62.5  1168576  62.5
Vcells 875735  6.7    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), 
+     `apply+diff` = apply(X, MARGIN = 1, FUN = diff), `apply+diff2` = apply(X, 
+         MARGIN = 1, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |       min|        lq|      mean|    median|        uq|        max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colDiffs    |  1.007334|  1.020631|  1.231409|  1.034188|  1.052910|   6.701593|
|4  |diff        |  5.441811|  5.807434|  6.466987|  6.100475|  6.413773|  12.113993|
|3  |apply+diff2 | 17.428060| 17.580779| 18.809500| 17.672049| 17.882644|  23.662002|
|2  |apply+diff  | 37.208907| 37.577909| 42.507425| 38.063029| 43.221148| 151.711011|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |diff        |  5.402191|  5.690042|  5.251699|  5.898807|  6.091473|  1.807629|
|3  |apply+diff2 | 17.301173| 17.225402| 15.274784| 17.087850| 16.984019|  3.530803|
|2  |apply+diff  | 36.938004| 36.818310| 34.519351| 36.804749| 41.049233| 22.638052|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |       min|         lq|      mean|    median|         uq|        max|
|:--|:-----------|---------:|----------:|---------:|---------:|----------:|----------:|
|1  |rowDiffs    |  0.884196|  0.8988275|  1.117802|  0.913055|  0.9304375|   6.709009|
|4  |diff + t    |  6.294517|  6.5978950|  7.652817|  6.940680|  7.4327560|  13.224080|
|3  |apply+diff2 | 17.561157| 17.7621555| 20.405324| 18.077583| 20.4164880| 127.306506|
|2  |apply+diff  | 37.290378| 37.8464920| 40.342328| 38.484532| 43.1619515|  44.977489|


|   |expr        |       min|        lq|     mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|--------:|---------:|---------:|---------:|
|1  |rowDiffs    |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|
|4  |diff + t    |  7.118916|  7.340558|  6.84631|  7.601601|  7.988453|  1.971093|
|3  |apply+diff2 | 19.861159| 19.761473| 18.25487| 19.799008| 21.942890| 18.975456|
|2  |apply+diff  | 42.174335| 42.106513| 36.09077| 42.149193| 46.388878|  6.704044|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+100x1000 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,100x1000,benchmark.png)
![](figures/rowDiffs,integer,100x1000,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|        lq|     mean|   median|        uq|      max|
|:--|:--------|--------:|---------:|--------:|--------:|---------:|--------:|
|2  |rowDiffs |  884.196|  898.8275| 1117.802|  913.055|  930.4375| 6709.009|
|1  |colDiffs | 1007.334| 1020.6310| 1231.409| 1034.188| 1052.9100| 6701.593|


|   |expr     |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowDiffs | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colDiffs | 1.139266| 1.135514| 1.101634| 1.132668| 1.131629| 0.9988946|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613402 32.8    1168576 62.5  1168576  62.5
Vcells 826276  6.4    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colDiffs = colDiffs(X), 
+     `apply+diff` = apply(X, MARGIN = 2, FUN = diff), `apply+diff2` = apply(X, 
+         MARGIN = 2, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613396 32.8    1168576 62.5  1168576  62.5
Vcells 876319  6.7    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), 
+     `apply+diff` = apply(X, MARGIN = 1, FUN = diff), `apply+diff2` = apply(X, 
+         MARGIN = 1, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |       min|        lq|      mean|    median|        uq|        max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colDiffs    |  0.999117|  1.012468|  1.229006|  1.020938|  1.036312|   4.620435|
|4  |diff        |  5.686588|  6.598655|  6.942639|  6.727313|  6.932298|  10.370180|
|3  |apply+diff2 |  8.561503|  8.630417| 10.458688|  8.698498|  9.021708| 114.838980|
|2  |apply+diff  | 16.421118| 16.529958| 19.280472| 16.801481| 20.040163| 125.496345|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |diff        |  5.691614|  6.517396|  5.648985|  6.589342|  6.689396|  2.244416|
|3  |apply+diff2 |  8.569069|  8.524138|  8.509873|  8.520100|  8.705595| 24.854582|
|2  |apply+diff  | 16.435631| 16.326400| 15.687852| 16.456898| 19.337972| 27.161154|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |       min|        lq|      mean|     median|         uq|        max|
|:--|:-----------|---------:|---------:|---------:|----------:|----------:|----------:|
|1  |rowDiffs    |  0.903582|  0.916979|  1.127826|  0.9264335|  0.9417775|   4.465495|
|4  |diff + t    |  6.833858|  7.521131|  7.999343|  7.7159835|  8.0351040|  11.291857|
|3  |apply+diff2 |  8.689100|  8.798702|  9.567139|  8.9268180|  9.2805585|  12.572390|
|2  |apply+diff  | 16.573767| 16.696234| 19.559522| 19.5242245| 20.2308020| 122.635877|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |diff + t    |  7.563074|  8.202075|  7.092708|  8.328697|  8.531850|  2.528691|
|3  |apply+diff2 |  9.616283|  9.595315|  8.482812|  9.635681|  9.854301|  2.815453|
|2  |apply+diff  | 18.342294| 18.207870| 17.342671| 21.074610| 21.481509| 27.462997|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+1000x100 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,1000x100,benchmark.png)
![](figures/rowDiffs,integer,1000x100,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|    median|        uq|      max|
|:--|:--------|-------:|--------:|--------:|---------:|---------:|--------:|
|2  |rowDiffs | 903.582|  916.979| 1127.826|  926.4335|  941.7775| 4465.495|
|1  |colDiffs | 999.117| 1012.468| 1229.006| 1020.9385| 1036.3115| 4620.435|


|   |expr     |      min|       lq|     mean|  median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowDiffs | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|1  |colDiffs | 1.105729| 1.104134| 1.089713| 1.10201| 1.100378| 1.034697|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,1000x100,benchmark.png)



## Data type "double"

### Data
```r
> rmatrix <- function(nrow, ncol, mode = c("logical", 
+     "double", "integer", "index"), range = c(-100, +100), naProb = 0) {
+     mode <- match.arg(mode)
+     n <- nrow * ncol
+     if (mode == "logical") {
+         X <- sample(c(FALSE, TRUE), size = n, replace = TRUE)
+     }
+     else if (mode == "index") {
+         X <- seq_len(n)
+         mode <- "integer"
+     }
+     else {
+         X <- runif(n, min = range[1], max = range[2])
+     }
+     storage.mode(X) <- mode
+     if (naProb > 0) 
+         X[sample(n, size = naProb * n)] <- NA
+     dim(X) <- c(nrow, ncol)
+     X
+ }
> rmatrices <- function(scale = 10, seed = 1, ...) {
+     set.seed(seed)
+     data <- list()
+     data[[1]] <- rmatrix(nrow = scale * 1, ncol = scale * 1, 
+         ...)
+     data[[2]] <- rmatrix(nrow = scale * 10, ncol = scale * 10, 
+         ...)
+     data[[3]] <- rmatrix(nrow = scale * 100, ncol = scale * 1, 
+         ...)
+     data[[4]] <- t(data[[3]])
+     data[[5]] <- rmatrix(nrow = scale * 10, ncol = scale * 100, 
+         ...)
+     data[[6]] <- t(data[[5]])
+     names(data) <- sapply(data, FUN = function(x) paste(dim(x), 
+         collapse = "x"))
+     data
+ }
> data <- rmatrices(mode = mode)
```

### Results

#### 10x10 double matrix


```r
> X <- data[["10x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613444 32.8    1168576 62.5  1168576  62.5
Vcells 942835  7.2    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colDiffs = colDiffs(X), 
+     `apply+diff` = apply(X, MARGIN = 2, FUN = diff), `apply+diff2` = apply(X, 
+         MARGIN = 2, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613429 32.8    1168576 62.5  1168576  62.5
Vcells 942963  7.2    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), 
+     `apply+diff` = apply(X, MARGIN = 1, FUN = diff), `apply+diff2` = apply(X, 
+         MARGIN = 1, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs    | 0.007451| 0.0084585| 0.0089732| 0.0088540| 0.0092570| 0.022354|
|4  |diff        | 0.030455| 0.0331800| 0.0348176| 0.0342895| 0.0348815| 0.065622|
|3  |apply+diff2 | 0.174512| 0.1777705| 0.1830314| 0.1797730| 0.1823330| 0.325995|
|2  |apply+diff  | 0.307724| 0.3150655| 0.3184878| 0.3173735| 0.3203995| 0.345927|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |diff        |  4.087371|  3.922681|  3.880155|  3.872769|  3.768121|  2.935582|
|3  |apply+diff2 | 23.421286| 21.016788| 20.397450| 20.304156| 19.696770| 14.583296|
|2  |apply+diff  | 41.299691| 37.248389| 35.493023| 35.845211| 34.611591| 15.474949|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    | 0.007156| 0.0077825| 0.0087915| 0.0085505| 0.0091405| 0.040644|
|4  |diff + t    | 0.043567| 0.0457465| 0.0479185| 0.0473025| 0.0481600| 0.121020|
|3  |apply+diff2 | 0.174286| 0.1783890| 0.1818815| 0.1799395| 0.1819335| 0.247434|
|2  |apply+diff  | 0.306198| 0.3153075| 0.3208268| 0.3195550| 0.3244400| 0.339255|


|   |expr        |       min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|4  |diff + t    |  6.088178|  5.878124|  5.450547|  5.532133|  5.268858| 2.977561|
|3  |apply+diff2 | 24.355226| 22.921812| 20.688316| 21.044325| 19.904108| 6.087836|
|2  |apply+diff  | 42.788988| 40.514937| 36.492800| 37.372668| 35.494776| 8.346989|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+10x10 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,10x10,benchmark.png)
![](figures/rowDiffs,double,10x10,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |   min|     lq|    mean| median|     uq|    max|
|:--|:--------|-----:|------:|-------:|------:|------:|------:|
|2  |rowDiffs | 7.156| 7.7825| 8.79151| 8.5505| 9.1405| 40.644|
|1  |colDiffs | 7.451| 8.4585| 8.97325| 8.8540| 9.2570| 22.354|


|   |expr     |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowDiffs | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colDiffs | 1.041224| 1.086861| 1.020672| 1.035495| 1.012746| 0.5499951|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613473 32.8    1168576 62.5  1168576  62.5
Vcells 942846  7.2    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colDiffs = colDiffs(X), 
+     `apply+diff` = apply(X, MARGIN = 2, FUN = diff), `apply+diff2` = apply(X, 
+         MARGIN = 2, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613467 32.8    1168576 62.5  1168576  62.5
Vcells 952889  7.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), 
+     `apply+diff` = apply(X, MARGIN = 1, FUN = diff), `apply+diff2` = apply(X, 
+         MARGIN = 1, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|        max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|----------:|
|1  |colDiffs    | 0.066138| 0.0677765| 0.0714358| 0.0707935| 0.0728025|   0.088014|
|4  |diff        | 0.566571| 0.5853985| 0.7104829| 0.6026765| 0.6237650|   5.933303|
|3  |apply+diff2 | 1.740318| 1.7661175| 2.0427309| 1.7741055| 1.7848320|   7.272480|
|2  |apply+diff  | 3.611237| 3.6411185| 4.7888700| 3.6495960| 3.6704340| 111.605135|


|   |expr        |       min|       lq|      mean|    median|        uq|        max|
|:--|:-----------|---------:|--------:|---------:|---------:|---------:|----------:|
|1  |colDiffs    |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|    1.00000|
|4  |diff        |  8.566497|  8.63719|  9.945752|  8.513162|  8.567906|   67.41317|
|3  |apply+diff2 | 26.313436| 26.05796| 28.595334| 25.060288| 24.516081|   82.62867|
|2  |apply+diff  | 54.601545| 53.72243| 67.037386| 51.552699| 50.416318| 1268.03844|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    | 0.068620| 0.070391| 0.1230490| 0.0723735| 0.0745375| 5.008458|
|4  |diff + t    | 0.615659| 0.659557| 0.6803103| 0.6725765| 0.6980960| 0.799243|
|3  |apply+diff2 | 1.758545| 1.772948| 1.9868659| 1.7827815| 1.7901195| 7.199584|
|2  |apply+diff  | 3.601146| 3.642202| 3.9667280| 3.6568220| 3.6760160| 9.096804|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|4  |diff + t    |  8.972005|  9.369905|  5.528775|  9.293132|  9.365702| 0.1595787|
|3  |apply+diff2 | 25.627295| 25.187140| 16.146948| 24.633070| 24.016361| 1.4374852|
|2  |apply+diff  | 52.479540| 51.742439| 32.236976| 50.527085| 49.317672| 1.8162884|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+100x100 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,100x100,benchmark.png)
![](figures/rowDiffs,double,100x100,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |    min|      lq|      mean|  median|      uq|      max|
|:--------|------:|-------:|---------:|-------:|-------:|--------:|
|colDiffs | 66.138| 67.7765|  71.43581| 70.7935| 72.8025|   88.014|
|rowDiffs | 68.620| 70.3910| 123.04901| 72.3735| 74.5375| 5008.458|


|expr     |      min|       lq|     mean|   median|       uq|      max|
|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|colDiffs | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|rowDiffs | 1.037528| 1.038575| 1.722512| 1.022318| 1.023832| 56.90524|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613509 32.8    1168576 62.5  1168576  62.5
Vcells 943790  7.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colDiffs = colDiffs(X), 
+     `apply+diff` = apply(X, MARGIN = 2, FUN = diff), `apply+diff2` = apply(X, 
+         MARGIN = 2, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613503 32.8    1168576 62.5  1168576  62.5
Vcells 953833  7.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), 
+     `apply+diff` = apply(X, MARGIN = 1, FUN = diff), `apply+diff2` = apply(X, 
+         MARGIN = 1, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs    | 0.065809| 0.0673265| 0.1044476| 0.0689445| 0.0709140| 3.549191|
|4  |diff        | 0.484338| 0.5309445| 0.5632307| 0.5622355| 0.5903915| 0.764459|
|3  |apply+diff2 | 0.854346| 0.8649325| 0.9399190| 0.8698365| 0.8757700| 4.340166|
|2  |apply+diff  | 1.516896| 1.5310430| 1.7859935| 1.5416760| 1.5527240| 5.061637|


|   |expr        |       min|        lq|      mean|   median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|--------:|---------:|---------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000| 1.0000000|
|4  |diff        |  7.359753|  7.886115|  5.392471|  8.15490|  8.325458| 0.2153896|
|3  |apply+diff2 | 12.982206| 12.846836|  8.998950| 12.61647| 12.349748| 1.2228606|
|2  |apply+diff  | 23.049978| 22.740570| 17.099418| 22.36112| 21.895874| 1.4261382|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    | 0.069196| 0.0706315| 0.1078752| 0.0723220| 0.0750255| 3.515577|
|4  |diff + t    | 0.525876| 0.5910655| 0.7698751| 0.6384935| 0.6701745| 4.198202|
|3  |apply+diff2 | 0.855754| 0.8669570| 0.8756306| 0.8714635| 0.8792850| 0.952898|
|2  |apply+diff  | 1.515468| 1.5353030| 1.7529357| 1.5464315| 1.5600450| 5.033650|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|4  |diff + t    |  7.599804|  8.368299|  7.136719|  8.828482|  8.932623| 1.1941715|
|3  |apply+diff2 | 12.367102| 12.274368|  8.117070| 12.049770| 11.719815| 0.2710502|
|2  |apply+diff  | 21.901093| 21.736803| 16.249662| 21.382588| 20.793530| 1.4318133|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+1000x10 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,1000x10,benchmark.png)
![](figures/rowDiffs,double,1000x10,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |    min|      lq|     mean|  median|      uq|      max|
|:--------|------:|-------:|--------:|-------:|-------:|--------:|
|colDiffs | 65.809| 67.3265| 104.4476| 68.9445| 70.9140| 3549.191|
|rowDiffs | 69.196| 70.6315| 107.8752| 72.3220| 75.0255| 3515.577|


|expr     |      min|       lq|     mean|   median|       uq|       max|
|:--------|--------:|--------:|--------:|--------:|--------:|---------:|
|colDiffs | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|rowDiffs | 1.051467| 1.049089| 1.032816| 1.048989| 1.057979| 0.9905291|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613548 32.8    1168576 62.5  1168576  62.5
Vcells 944923  7.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colDiffs = colDiffs(X), 
+     `apply+diff` = apply(X, MARGIN = 2, FUN = diff), `apply+diff2` = apply(X, 
+         MARGIN = 2, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613542 32.8    1168576 62.5  1168576  62.5
Vcells 954966  7.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), 
+     `apply+diff` = apply(X, MARGIN = 1, FUN = diff), `apply+diff2` = apply(X, 
+         MARGIN = 1, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |       min|         lq|       mean|     median|         uq|       max|
|:--|:-----------|---------:|----------:|----------:|----------:|----------:|---------:|
|1  |colDiffs    |  0.062952|  0.0649755|  0.0739123|  0.0705410|  0.0810745|  0.102438|
|4  |diff        |  0.383183|  0.3987805|  0.4081714|  0.4081805|  0.4178995|  0.443685|
|3  |apply+diff2 | 10.136125| 10.2689135| 10.4944323| 10.3258235| 10.4159105| 15.559473|
|2  |apply+diff  | 23.195981| 23.6567375| 24.3904367| 23.7939155| 24.0044365| 27.909642|


|   |expr        |        min|         lq|       mean|     median|         uq|        max|
|:--|:-----------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |colDiffs    |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|4  |diff        |   6.086907|   6.137398|   5.522376|   5.786429|   5.154512|   4.331254|
|3  |apply+diff2 | 161.013550| 158.042855| 141.984962| 146.380452| 128.473324| 151.891613|
|2  |apply+diff  | 368.470914| 364.087041| 329.991670| 337.306184| 296.078749| 272.453992|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |       min|        lq|       mean|     median|        uq|       max|
|:--|:-----------|---------:|---------:|----------:|----------:|---------:|---------:|
|1  |rowDiffs    |  0.062944|  0.064884|  0.0736041|  0.0687735|  0.081009|  0.107253|
|4  |diff + t    |  0.459085|  0.474814|  0.5369666|  0.4957855|  0.523591|  4.227527|
|3  |apply+diff2 | 10.071799| 10.264383| 10.6131240| 10.3522190| 10.422977| 16.105766|
|2  |apply+diff  | 23.274949| 23.683727| 24.5245699| 23.7925995| 24.067335| 43.103496|


|   |expr        |        min|        lq|      mean|     median|         uq|      max|
|:--|:-----------|----------:|---------:|---------:|----------:|----------:|--------:|
|1  |rowDiffs    |   1.000000|   1.00000|   1.00000|   1.000000|   1.000000|   1.0000|
|4  |diff + t    |   7.293547|   7.31789|   7.29533|   7.208961|   6.463368|  39.4164|
|3  |apply+diff2 | 160.012058| 158.19590| 144.19192| 150.526278| 128.664432| 150.1661|
|2  |apply+diff  | 369.772321| 365.01645| 333.19548| 345.955920| 297.094576| 401.8862|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+10x1000 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,10x1000,benchmark.png)
![](figures/rowDiffs,double,10x1000,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|      uq|     max|
|:--|:--------|------:|-------:|--------:|-------:|-------:|-------:|
|2  |rowDiffs | 62.944| 64.8840| 73.60415| 68.7735| 81.0090| 107.253|
|1  |colDiffs | 62.952| 64.9755| 73.91228| 70.5410| 81.0745| 102.438|


|   |expr     |      min|      lq|     mean| median|       uq|       max|
|:--|:--------|--------:|-------:|--------:|------:|--------:|---------:|
|2  |rowDiffs | 1.000000| 1.00000| 1.000000| 1.0000| 1.000000| 1.0000000|
|1  |colDiffs | 1.000127| 1.00141| 1.004186| 1.0257| 1.000809| 0.9551062|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613581 32.8    1168576 62.5  1168576  62.5
Vcells 944944  7.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colDiffs = colDiffs(X), 
+     `apply+diff` = apply(X, MARGIN = 2, FUN = diff), `apply+diff2` = apply(X, 
+         MARGIN = 2, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613575 32.8    1168576 62.5  1168576  62.5
Vcells 1044987  8.0    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), 
+     `apply+diff` = apply(X, MARGIN = 1, FUN = diff), `apply+diff2` = apply(X, 
+         MARGIN = 1, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |       min|         lq|      mean|     median|         uq|        max|
|:--|:-----------|---------:|----------:|---------:|----------:|----------:|----------:|
|1  |colDiffs    |  0.606774|  0.6305825|  1.137215|  0.6550095|  0.6822685|   6.640518|
|4  |diff        |  5.709659|  6.5018655|  8.577197|  6.8267330|  7.1368695| 113.549205|
|3  |apply+diff2 | 17.041601| 17.2493475| 20.280489| 17.5282080| 21.3750290| 125.287424|
|2  |apply+diff  | 35.985705| 40.1282665| 44.550765| 40.7551315| 41.4368745| 148.856396|


|   |expr        |       min|       lq|      mean|   median|       uq|      max|
|:--|:-----------|---------:|--------:|---------:|--------:|--------:|--------:|
|1  |colDiffs    |  1.000000|  1.00000|  1.000000|  1.00000|  1.00000|  1.00000|
|4  |diff        |  9.409861| 10.31089|  7.542283| 10.42234| 10.46050| 17.09945|
|3  |apply+diff2 | 28.085582| 27.35462| 17.833470| 26.76023| 31.32935| 18.86712|
|2  |apply+diff  | 59.306603| 63.63682| 39.175324| 62.22067| 60.73397| 22.41638|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |       min|         lq|      mean|     median|         uq|        max|
|:--|:-----------|---------:|----------:|---------:|----------:|----------:|----------:|
|1  |rowDiffs    |  0.623788|  0.6577915|  1.163975|  0.6811445|  0.7021195|   5.637078|
|4  |diff + t    |  6.501728|  7.6532120| 11.004606|  8.0160865| 10.7379000| 114.983056|
|3  |apply+diff2 | 17.416869| 18.4816405| 23.823930| 21.5200055| 22.8906895| 126.367585|
|2  |apply+diff  | 36.499426| 40.4608745| 43.179654| 41.4500845| 42.5889870| 146.142196|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs    |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|4  |diff + t    | 10.42298| 11.63471|  9.45433| 11.76855| 15.29355| 20.39763|
|3  |apply+diff2 | 27.92114| 28.09650| 20.46773| 31.59389| 32.60227| 22.41721|
|2  |apply+diff  | 58.51255| 61.51018| 37.09671| 60.85358| 60.65775| 25.92517|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+100x1000 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,100x1000,benchmark.png)
![](figures/rowDiffs,double,100x1000,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |     min|       lq|     mean|   median|       uq|      max|
|:--------|-------:|--------:|--------:|--------:|--------:|--------:|
|colDiffs | 606.774| 630.5825| 1137.215| 655.0095| 682.2685| 6640.518|
|rowDiffs | 623.788| 657.7915| 1163.975| 681.1445| 702.1195| 5637.078|


|expr     |     min|       lq|     mean| median|       uq|       max|
|:--------|-------:|--------:|--------:|------:|--------:|---------:|
|colDiffs | 1.00000| 1.000000| 1.000000| 1.0000| 1.000000| 1.0000000|
|rowDiffs | 1.02804| 1.043149| 1.023532| 1.0399| 1.029096| 0.8488913|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613618 32.8    1168576 62.5  1168576  62.5
Vcells 946295  7.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colDiffs = colDiffs(X), 
+     `apply+diff` = apply(X, MARGIN = 2, FUN = diff), `apply+diff2` = apply(X, 
+         MARGIN = 2, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  613612 32.8    1168576 62.5  1168576  62.5
Vcells 1046338  8.0    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), 
+     `apply+diff` = apply(X, MARGIN = 1, FUN = diff), `apply+diff2` = apply(X, 
+         MARGIN = 1, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |       min|         lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|----------:|---------:|---------:|---------:|---------:|
|1  |colDiffs    |  0.598916|  0.6201145|  2.001772|  0.639213|  0.669169| 106.18985|
|4  |diff        |  5.570540|  6.8951300|  8.678865|  7.236968|  7.714023| 113.02922|
|3  |apply+diff2 |  8.072698|  8.1716975|  9.971195| 10.947428| 11.480605|  13.41949|
|2  |apply+diff  | 14.761574| 15.1823035| 21.558056| 18.168472| 18.367062| 120.82715|


|   |expr        |       min|       lq|      mean|   median|       uq|       max|
|:--|:-----------|---------:|--------:|---------:|--------:|--------:|---------:|
|1  |colDiffs    |  1.000000|  1.00000|  1.000000|  1.00000|  1.00000| 1.0000000|
|4  |diff        |  9.301037| 11.11912|  4.335591| 11.32168| 11.52777| 1.0644070|
|3  |apply+diff2 | 13.478848| 13.17772|  4.981183| 17.12642| 17.15651| 0.1263726|
|2  |apply+diff  | 24.647153| 24.48306| 10.769485| 28.42319| 27.44757| 1.1378409|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |       min|         lq|       mean|     median|        uq|        max|
|:--|:-----------|---------:|----------:|----------:|----------:|---------:|----------:|
|1  |rowDiffs    |  0.638982|  0.6637205|  0.9987251|  0.6882415|  0.712574|   4.132854|
|4  |diff + t    |  6.277340|  7.9001565|  9.5926528|  8.1064575|  8.527684| 113.563394|
|3  |apply+diff2 |  8.477937|  8.6878500| 12.5980373| 11.5672175| 11.947193| 114.404285|
|2  |apply+diff  | 15.226801| 18.1735040| 21.2557406| 18.6271345| 18.790187| 123.594435|


|   |expr        |      min|       lq|      mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |rowDiffs    |  1.00000|  1.00000|  1.000000|  1.00000|  1.00000|  1.00000|
|4  |diff + t    |  9.82397| 11.90284|  9.604898| 11.77851| 11.96744| 27.47820|
|3  |apply+diff2 | 13.26788| 13.08962| 12.614119| 16.80692| 16.76625| 27.68167|
|2  |apply+diff  | 23.82978| 27.38126| 21.282874| 27.06482| 26.36945| 29.90535|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+1000x100 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,1000x100,benchmark.png)
![](figures/rowDiffs,double,1000x100,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |     min|       lq|      mean|   median|      uq|        max|
|:--------|-------:|--------:|---------:|--------:|-------:|----------:|
|colDiffs | 598.916| 620.1145| 2001.7723| 639.2130| 669.169| 106189.851|
|rowDiffs | 638.982| 663.7205|  998.7251| 688.2415| 712.574|   4132.854|


|expr     |      min|       lq|      mean|   median|       uq|       max|
|:--------|--------:|--------:|---------:|--------:|--------:|---------:|
|colDiffs | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|rowDiffs | 1.066898| 1.070319| 0.4989204| 1.076701| 1.064864| 0.0389195|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,1000x100,benchmark.png)



## Appendix

### Session information
```r
R version 3.2.2 Patched (2015-10-26 r69575)
Platform: x86_64-pc-linux-gnu (64-bit)

locale:
[1] C

attached base packages:
[1] methods   stats     graphics  grDevices utils     datasets  base     

other attached packages:
[1] markdown_0.7.7       microbenchmark_1.4-2 matrixStats_0.15.0  
[4] ggplot2_1.0.1        knitr_1.11           R.devices_2.13.1    
[7] R.utils_2.1.0        R.oo_1.19.0          R.methodsS3_1.7.0   

loaded via a namespace (and not attached):
 [1] Rcpp_0.12.1      magrittr_1.5     MASS_7.3-44      munsell_0.4.2   
 [5] colorspace_1.2-6 R.cache_0.11.0   stringr_1.0.0    highr_0.5.1     
 [9] plyr_1.8.3       tools_3.2.2      grid_3.2.2       gtable_0.1.2    
[13] digest_0.6.8     R.rsp_0.20.0     reshape2_1.4.1   base64enc_0.1-3 
[17] mime_0.4         labeling_0.3     stringi_1.0-1    scales_0.3.0    
[21] proto_0.3-10    
```
Total processing time was 1.41 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colDiffs')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-10-27 11:34:18 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABI1BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0GBvkHB/gfH+AgIN8hId4iIt0kJNslJdomJtk+PsE/P8BAQL9yco10dIt1dYp2dol9fYJ/f4CAgH+Dg3yVlWqWlmmYmGeZmWacnGOdnWKenmGfn2CgoF+hoV6iol3l5Rrm5hno6Bfy8g3z8wz39wj4+Af5+Qb//wAmJPJOAAAAYXRSTlMAAQMGBwgJCgsMDiUmKD4/QFlaXF1eY2RmaGprbJ+goaWqrK2vsbu8vsTGx8jh5OXm5/Lz+vv/////////////////////////////////////////////////////////hU9TewAAATpJREFUOI29k9daAjEQhYNuUxewgBV7w4KiyFlQFBbsvRdEdt//KZzwLWy2oFf6XyU5J9/MZCaM/TNqNB6Pyt1UJZXOg8inU0qYnsyiw1YyIMtzXCiYtZpZ4KtZX6D+TTos39dton5Xps2GJuo9y3T72rIdrCsDWIoIhgm68mYLPNPBmKtrO8C57eEUyKodQwI4tLyG5gEw3DEs+AJwnoD5ti7lsN/wGxpF5Hodgw6Yft22S4DuGAaB46BBqONXQ3gIKmPgpyQ/i9htJ8nLfPUbHoUy2QhQanr1L89DaTQKZ17DCbDtPjUbp5RfRP2BDkaFbkao3cal2+4Lavei2G7Wt84H5vaDy+83R7RZU5kHaaY1cpVqtWLw1bTE/CQy7tBmhgIyoUyttsZ+b2UydOw5sh6L6V0/zl/xDYw9kI6Afx8rAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>




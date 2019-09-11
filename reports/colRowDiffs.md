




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
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3146297 168.1    4823098 257.6  4823098 257.6
Vcells 6014059  45.9   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3144911 168.0    4823098 257.6  4823098 257.6
Vcells 6010344  45.9   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colDiffs    | 0.001392| 0.001888| 0.0023948| 0.0022885| 0.0026800| 0.013233|
|4  |diff        | 0.007526| 0.008144| 0.0099332| 0.0094420| 0.0099840| 0.077094|
|3  |apply+diff2 | 0.036808| 0.038056| 0.0402262| 0.0388715| 0.0394285| 0.144185|
|2  |apply+diff  | 0.075300| 0.077442| 0.0796754| 0.0785145| 0.0797985| 0.147634|


|   |expr        |       min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|4  |diff        |  5.406609|  4.313559|  4.147824|  4.125847|  3.725373|  5.82589|
|3  |apply+diff2 | 26.442529| 20.156780| 16.797315| 16.985580| 14.712127| 10.89587|
|2  |apply+diff  | 54.094828| 41.018009| 33.270173| 34.308281| 29.775560| 11.15650|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    | 0.001347| 0.0019015| 0.0022390| 0.0022815| 0.0024465| 0.008293|
|4  |diff + t    | 0.009756| 0.0111690| 0.0128835| 0.0129315| 0.0134540| 0.032185|
|3  |apply+diff2 | 0.034455| 0.0352455| 0.0375234| 0.0358570| 0.0368285| 0.147823|
|2  |apply+diff  | 0.071111| 0.0728435| 0.0744578| 0.0737955| 0.0752715| 0.098815|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |diff + t    |  7.242762|  5.873784|  5.754269|  5.667982|  5.499285|  3.880984|
|3  |apply+diff2 | 25.579065| 18.535630| 16.759383| 15.716415| 15.053546| 17.825033|
|2  |apply+diff  | 52.792131| 38.308441| 33.255687| 32.345168| 30.767014| 11.915471|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+10x10 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,10x10,benchmark.png)
![](figures/rowDiffs,integer,10x10,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |   min|     lq|    mean| median|     uq|    max|
|:--|:--------|-----:|------:|-------:|------:|------:|------:|
|2  |rowDiffs | 1.347| 1.9015| 2.23895| 2.2815| 2.4465|  8.293|
|1  |colDiffs | 1.392| 1.8880| 2.39480| 2.2885| 2.6800| 13.233|


|   |expr     |      min|        lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|---------:|--------:|--------:|--------:|--------:|
|2  |rowDiffs | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colDiffs | 1.033408| 0.9929003| 1.069608| 1.003068| 1.095443| 1.595683|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3143547 167.9    4823098 257.6  4823098 257.6
Vcells 5627194  43.0   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3143541 167.9    4823098 257.6  4823098 257.6
Vcells 5632237  43.0   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs    | 0.011137| 0.0123765| 0.0130157| 0.0130800| 0.0134985| 0.016980|
|4  |diff        | 0.082560| 0.0942115| 0.0962189| 0.0966115| 0.0988150| 0.109469|
|3  |apply+diff2 | 0.255717| 0.2831660| 0.2901839| 0.2869845| 0.2959195| 0.431394|
|2  |apply+diff  | 0.752757| 0.8306260| 0.8525966| 0.8521955| 0.8700790| 1.398410|


|   |expr        |       min|        lq|     mean|   median|        uq|       max|
|:--|:-----------|---------:|---------:|--------:|--------:|---------:|---------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.00000|  1.00000|  1.000000|  1.000000|
|4  |diff        |  7.413127|  7.612128|  7.39252|  7.38620|  7.320443|  6.446938|
|3  |apply+diff2 | 22.961031| 22.879328| 22.29490| 21.94071| 21.922399| 25.406007|
|2  |apply+diff  | 67.590644| 67.113158| 65.50520| 65.15256| 64.457458| 82.356302|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    | 0.011033| 0.0123970| 0.0130452| 0.0128750| 0.0133535| 0.024269|
|4  |diff + t    | 0.102546| 0.1129605| 0.1153772| 0.1150950| 0.1180635| 0.133842|
|3  |apply+diff2 | 0.258297| 0.2845785| 0.2892394| 0.2891630| 0.2950645| 0.316220|
|2  |apply+diff  | 0.756594| 0.8313975| 0.8470171| 0.8476015| 0.8631940| 1.028635|


|   |expr        |      min|        lq|      mean|    median|       uq|       max|
|:--|:-----------|--------:|---------:|---------:|---------:|--------:|---------:|
|1  |rowDiffs    |  1.00000|  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|
|4  |diff + t    |  9.29448|  9.111922|  8.844405|  8.939417|  8.84139|  5.514937|
|3  |apply+diff2 | 23.41131| 22.955433| 22.172062| 22.459262| 22.09642| 13.029791|
|2  |apply+diff  | 68.57555| 67.064411| 64.929305| 65.833126| 64.64178| 42.384729|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+100x100 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,100x100,benchmark.png)
![](figures/rowDiffs,integer,100x100,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean| median|      uq|    max|
|:--|:--------|------:|-------:|--------:|------:|-------:|------:|
|2  |rowDiffs | 11.033| 12.3970| 13.04522| 12.875| 13.3535| 24.269|
|1  |colDiffs | 11.137| 12.3765| 13.01571| 13.080| 13.4985| 16.980|


|   |expr     |      min|        lq|      mean|   median|       uq|      max|
|:--|:--------|--------:|---------:|---------:|--------:|--------:|--------:|
|2  |rowDiffs | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|1  |colDiffs | 1.009426| 0.9983464| 0.9977379| 1.015922| 1.010859| 0.699658|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3144306  168    4823098 257.6  4823098 257.6
Vcells 5630980   43   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3144300  168    4823098 257.6  4823098 257.6
Vcells 5636023   43   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs    | 0.009859| 0.0114515| 0.0134521| 0.0124360| 0.0133655| 0.029967|
|4  |diff        | 0.086320| 0.0979050| 0.1028320| 0.1003070| 0.1042965| 0.157799|
|3  |apply+diff2 | 0.109761| 0.1205705| 0.1365053| 0.1263845| 0.1320965| 0.254269|
|2  |apply+diff  | 0.252328| 0.2727565| 0.3032898| 0.2805550| 0.2905640| 0.487223|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |diff        |  8.755452|  8.549535|  7.644322|  8.065857|  7.803412|  5.265759|
|3  |apply+diff2 | 11.133076| 10.528795| 10.147528| 10.162793|  9.883394|  8.484967|
|2  |apply+diff  | 25.593671| 23.818408| 22.545955| 22.559907| 21.739853| 16.258651|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    | 0.010321| 0.0116125| 0.0124226| 0.0122610| 0.0128350| 0.026561|
|4  |diff + t    | 0.102359| 0.1100540| 0.1144080| 0.1143110| 0.1167865| 0.188753|
|3  |apply+diff2 | 0.110577| 0.1196120| 0.1221551| 0.1224455| 0.1249475| 0.140263|
|2  |apply+diff  | 0.249933| 0.2692200| 0.2739102| 0.2728520| 0.2774040| 0.325912|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |diff + t    |  9.917547|  9.477201|  9.209646|  9.323138|  9.099065|  7.106397|
|3  |apply+diff2 | 10.713787| 10.300280|  9.833275|  9.986584|  9.734905|  5.280788|
|2  |apply+diff  | 24.215967| 23.183638| 22.049290| 22.253650| 21.613089| 12.270321|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+1000x10 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,1000x10,benchmark.png)
![](figures/rowDiffs,integer,1000x10,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean| median|      uq|    max|
|:--|:--------|------:|-------:|--------:|------:|-------:|------:|
|2  |rowDiffs | 10.321| 11.6125| 12.42263| 12.261| 12.8350| 26.561|
|1  |colDiffs |  9.859| 11.4515| 13.45207| 12.436| 13.3655| 29.967|


|   |expr     |       min|        lq|     mean|   median|       uq|      max|
|:--|:--------|---------:|---------:|--------:|--------:|--------:|--------:|
|2  |rowDiffs | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colDiffs | 0.9552369| 0.9861356| 1.082868| 1.014273| 1.041332| 1.128233|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3144530  168    4823098 257.6  4823098 257.6
Vcells 5631796   43   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3144524 168.0    4823098 257.6  4823098 257.6
Vcells 5636839  43.1   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|       uq|       max|
|:--|:-----------|--------:|---------:|---------:|--------:|--------:|---------:|
|1  |colDiffs    | 0.009041| 0.0117695| 0.0158450| 0.013663| 0.017345|  0.092790|
|4  |diff        | 0.086227| 0.0941250| 0.1057876| 0.098704| 0.105330|  0.336464|
|3  |apply+diff2 | 1.686136| 1.8388805| 2.0285677| 1.879374| 1.931711|  7.068156|
|2  |apply+diff  | 5.388328| 6.0156070| 6.5889551| 6.193608| 6.495385| 18.523822|


|   |expr        |       min|         lq|       mean|     median|         uq|       max|
|:--|:-----------|---------:|----------:|----------:|----------:|----------:|---------:|
|1  |colDiffs    |   1.00000|   1.000000|   1.000000|   1.000000|   1.000000|   1.00000|
|4  |diff        |   9.53733|   7.997366|   6.676404|   7.224182|   6.072643|   3.62608|
|3  |apply+diff2 | 186.49884| 156.241174| 128.025733| 137.552038| 111.369876|  76.17368|
|2  |apply+diff  | 595.98805| 511.118314| 415.838124| 453.312450| 374.481666| 199.63166|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowDiffs    | 0.009776| 0.0113550| 0.0131843| 0.0124235| 0.0148575|  0.021986|
|4  |diff + t    | 0.101583| 0.1111375| 0.1182615| 0.1162765| 0.1223410|  0.183379|
|3  |apply+diff2 | 1.654475| 1.8148815| 1.9519612| 1.8529470| 1.9031485|  6.917749|
|2  |apply+diff  | 5.232581| 5.9158420| 6.2486591| 6.0578060| 6.1733170| 11.651038|


|   |expr        |       min|         lq|       mean|   median|         uq|        max|
|:--|:-----------|---------:|----------:|----------:|--------:|----------:|----------:|
|1  |rowDiffs    |   1.00000|   1.000000|   1.000000|   1.0000|   1.000000|   1.000000|
|4  |diff + t    |  10.39106|   9.787539|   8.969873|   9.3594|   8.234292|   8.340717|
|3  |apply+diff2 | 169.23844| 159.831044| 148.051939| 149.1485| 128.093455| 314.643364|
|2  |apply+diff  | 535.24765| 520.990048| 473.946972| 487.6086| 415.501733| 529.929865|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+10x1000 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,10x1000,benchmark.png)
![](figures/rowDiffs,integer,10x1000,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |   min|      lq|    mean|  median|      uq|    max|
|:--|:--------|-----:|-------:|-------:|-------:|-------:|------:|
|2  |rowDiffs | 9.776| 11.3550| 13.1843| 12.4235| 14.8575| 21.986|
|1  |colDiffs | 9.041| 11.7695| 15.8450| 13.6630| 17.3450| 92.790|


|   |expr     |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowDiffs | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colDiffs | 0.9248159| 1.036504| 1.201808| 1.099771| 1.167424| 4.220413|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3144756  168    4823098 257.6  4823098 257.6
Vcells 5632384   43   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3144750 168.0    4823098 257.6  4823098 257.6
Vcells 5682427  43.4   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|       uq|       max|
|:--|:-----------|--------:|---------:|---------:|--------:|--------:|---------:|
|1  |colDiffs    | 0.093977| 0.1059970| 0.1142170| 0.110273| 0.116121|  0.252551|
|4  |diff        | 0.770779| 0.8686565| 0.9057497| 0.895057| 0.925776|  1.315593|
|3  |apply+diff2 | 2.377813| 2.6722955| 3.2152097| 2.761686| 2.866071| 17.009229|
|2  |apply+diff  | 7.380821| 8.2029760| 9.2948845| 8.419779| 8.794173| 23.570963|


|   |expr        |       min|        lq|     mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|--------:|---------:|---------:|---------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|
|4  |diff        |  8.201783|  8.195105|  7.93008|  8.116738|  7.972511|  5.209217|
|3  |apply+diff2 | 25.302074| 25.211048| 28.15002| 25.044077| 24.681767| 67.349680|
|2  |apply+diff  | 78.538589| 77.388756| 81.37919| 76.353949| 75.732839| 93.331497|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|       max|
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|---------:|
|1  |rowDiffs    | 0.087662| 0.097350| 0.1026665| 0.1007885| 0.1059495|  0.163042|
|4  |diff + t    | 0.913673| 1.026698| 1.3982354| 1.0610640| 1.1141600| 18.759125|
|3  |apply+diff2 | 2.382686| 2.714501| 2.9738413| 2.7744300| 2.9274370| 17.603463|
|2  |apply+diff  | 7.367939| 8.213102| 9.3071270| 8.3965715| 8.8038925| 24.995711|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs    |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   1.0000|
|4  |diff + t    | 10.42268| 10.54647| 13.61919| 10.52763| 10.51595| 115.0570|
|3  |apply+diff2 | 27.18037| 27.88394| 28.96603| 27.52725| 27.63049| 107.9689|
|2  |apply+diff  | 84.04941| 84.36674| 90.65396| 83.30882| 83.09518| 153.3084|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+100x1000 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,100x1000,benchmark.png)
![](figures/rowDiffs,integer,100x1000,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|   median|       uq|     max|
|:--|:--------|------:|-------:|--------:|--------:|--------:|-------:|
|2  |rowDiffs | 87.662|  97.350| 102.6665| 100.7885| 105.9495| 163.042|
|1  |colDiffs | 93.977| 105.997| 114.2170| 110.2730| 116.1210| 252.551|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowDiffs | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colDiffs | 1.072038| 1.088824| 1.112505| 1.094103| 1.096003| 1.548993|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3144989  168    4823098 257.6  4823098 257.6
Vcells 5633069   43   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3144983 168.0    4823098 257.6  4823098 257.6
Vcells 5683112  43.4   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colDiffs    | 0.088332| 0.0964230| 0.1034046| 0.1006280| 0.107200| 0.191115|
|4  |diff        | 0.805741| 0.8500190| 0.9689997| 0.9037945| 0.948765| 7.670233|
|3  |apply+diff2 | 0.892299| 0.9704805| 1.1606968| 1.0149335| 1.086062| 7.712411|
|2  |apply+diff  | 2.249680| 2.4420335| 2.9223380| 2.5486505| 2.769897| 9.173336|


|   |expr        |       min|        lq|      mean|    median|       uq|      max|
|:--|:-----------|---------:|---------:|---------:|---------:|--------:|--------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|  1.00000|
|4  |diff        |  9.121734|  8.815521|  9.370952|  8.981541|  8.85042| 40.13412|
|3  |apply+diff2 | 10.101651| 10.064824| 11.224808| 10.085995| 10.13117| 40.35482|
|2  |apply+diff  | 25.468460| 25.326255| 28.261196| 25.327449| 25.83859| 47.99904|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|     mean|    median|        uq|       max|
|:--|:-----------|--------:|---------:|--------:|---------:|---------:|---------:|
|1  |rowDiffs    | 0.089104| 0.0999020| 0.113404| 0.1082015| 0.1158805|  0.266917|
|4  |diff + t    | 0.883443| 0.9999925| 1.204263| 1.0510250| 1.1233665|  7.888967|
|3  |apply+diff2 | 0.904730| 1.0229480| 1.457914| 1.1014140| 1.1771840|  7.905706|
|2  |apply+diff  | 2.240459| 2.4766710| 2.890313| 2.6291805| 2.8624425| 13.743998|


|   |expr        |      min|       lq|     mean|   median|        uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |rowDiffs    |  1.00000|  1.00000|  1.00000|  1.00000|  1.000000|  1.00000|
|4  |diff + t    |  9.91474| 10.00973| 10.61923|  9.71359|  9.694181| 29.55588|
|3  |apply+diff2 | 10.15364| 10.23951| 12.85592| 10.17929| 10.158603| 29.61859|
|2  |apply+diff  | 25.14431| 24.79101| 25.48686| 24.29893| 24.701675| 51.49165|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+1000x100 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,1000x100,benchmark.png)
![](figures/rowDiffs,integer,1000x100,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|     lq|     mean|   median|       uq|     max|
|:--|:--------|------:|------:|--------:|--------:|--------:|-------:|
|1  |colDiffs | 88.332| 96.423| 103.4046| 100.6280| 107.2000| 191.115|
|2  |rowDiffs | 89.104| 99.902| 113.4040| 108.2015| 115.8805| 266.917|


|   |expr     |     min|       lq|     mean|   median|       uq|     max|
|:--|:--------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colDiffs | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowDiffs | 1.00874| 1.036081| 1.096702| 1.075262| 1.080975| 1.39663|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,1000x100,benchmark.png)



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
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3145229 168.0    4823098 257.6  4823098 257.6
Vcells 5748940  43.9   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3145214 168.0    4823098 257.6  4823098 257.6
Vcells 5749068  43.9   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs    | 0.001275| 0.0018855| 0.0031075| 0.0022810| 0.0025645| 0.018751|
|4  |diff        | 0.007067| 0.0079770| 0.0110067| 0.0093185| 0.0100725| 0.074691|
|3  |apply+diff2 | 0.034416| 0.0359200| 0.0426199| 0.0369025| 0.0397780| 0.138091|
|2  |apply+diff  | 0.069015| 0.0724030| 0.0913025| 0.0755530| 0.0995330| 0.288117|


|   |expr        |       min|        lq|      mean|   median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|--------:|---------:|---------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|
|4  |diff        |  5.542745|  4.230708|  3.541958|  4.08527|  3.927666|  3.983308|
|3  |apply+diff2 | 26.992941| 19.050650| 13.715057| 16.17821| 15.511016|  7.364461|
|2  |apply+diff  | 54.129412| 38.399894| 29.381052| 33.12275| 38.811854| 15.365421|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    | 0.001359| 0.0019495| 0.0022540| 0.0022160| 0.0024525| 0.008041|
|4  |diff + t    | 0.009994| 0.0111510| 0.0126903| 0.0127760| 0.0131680| 0.032777|
|3  |apply+diff2 | 0.033927| 0.0352445| 0.0371311| 0.0358725| 0.0366450| 0.144003|
|2  |apply+diff  | 0.069365| 0.0711480| 0.0731842| 0.0723635| 0.0741430| 0.097890|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |diff + t    |  7.353937|  5.719928|  5.630095|  5.765343|  5.369215|  4.076234|
|3  |apply+diff2 | 24.964680| 18.078738| 16.473343| 16.187951| 14.941896| 17.908593|
|2  |apply+diff  | 51.041207| 36.495512| 32.468463| 32.655009| 30.231600| 12.173859|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+10x10 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,10x10,benchmark.png)
![](figures/rowDiffs,double,10x10,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |   min|     lq|    mean| median|     uq|    max|
|:--|:--------|-----:|------:|-------:|------:|------:|------:|
|2  |rowDiffs | 1.359| 1.9495| 2.25401|  2.216| 2.4525|  8.041|
|1  |colDiffs | 1.275| 1.8855| 3.10753|  2.281| 2.5645| 18.751|


|   |expr     |       min|        lq|     mean|   median|       uq|      max|
|:--|:--------|---------:|---------:|--------:|--------:|--------:|--------:|
|2  |rowDiffs | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colDiffs | 0.9381898| 0.9671711| 1.378667| 1.029332| 1.045668| 2.331924|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3145445 168.0    4823098 257.6  4823098 257.6
Vcells 5749941  43.9   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3145439  168    4823098 257.6  4823098 257.6
Vcells 5759984   44   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colDiffs    | 0.008579| 0.0120185| 0.0127489| 0.0127175| 0.0132975|  0.018737|
|4  |diff        | 0.076361| 0.0856225| 0.0883993| 0.0876415| 0.0896115|  0.137246|
|3  |apply+diff2 | 0.304861| 0.3418755| 0.4617696| 0.3443430| 0.3557860| 11.820406|
|2  |apply+diff  | 0.767093| 0.8498875| 0.8719641| 0.8619020| 0.8879600|  1.124323|


|   |expr        |       min|        lq|      mean|    median|        uq|        max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|4  |diff        |  8.900921|  7.124225|  6.933856|  6.891409|  6.738974|   7.324865|
|3  |apply+diff2 | 35.535727| 28.445771| 36.220239| 27.076312| 26.755856| 630.859049|
|2  |apply+diff  | 89.415200| 70.714939| 68.395031| 67.772911| 66.776462|  60.005497|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|       uq|       max|
|:--|:-----------|--------:|---------:|---------:|---------:|--------:|---------:|
|1  |rowDiffs    | 0.008400| 0.0123205| 0.0128262| 0.0127245| 0.013194|  0.020146|
|4  |diff + t    | 0.061862| 0.0656155| 0.0702604| 0.0679000| 0.072465|  0.111895|
|3  |apply+diff2 | 0.265965| 0.2875240| 0.4171792| 0.2935495| 0.300929| 12.208944|
|2  |apply+diff  | 0.721732| 0.7867640| 0.8129583| 0.8063095| 0.828069|  1.059216|


|   |expr        |       min|        lq|      mean|    median|        uq|        max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|4  |diff + t    |  7.364524|  5.325717|  5.477902|  5.336163|  5.492269|   5.554204|
|3  |apply+diff2 | 31.662500| 23.337040| 32.525654| 23.069630| 22.808019| 606.023230|
|2  |apply+diff  | 85.920476| 63.858123| 63.382826| 63.366694| 62.761028|  52.576988|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+100x100 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,100x100,benchmark.png)
![](figures/rowDiffs,double,100x100,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |   min|      lq|     mean|  median|      uq|    max|
|:--|:--------|-----:|-------:|--------:|-------:|-------:|------:|
|1  |colDiffs | 8.579| 12.0185| 12.74894| 12.7175| 13.2975| 18.737|
|2  |rowDiffs | 8.400| 12.3205| 12.82616| 12.7245| 13.1940| 20.146|


|   |expr     |       min|       lq|     mean|  median|        uq|      max|
|:--|:--------|---------:|--------:|--------:|-------:|---------:|--------:|
|1  |colDiffs | 1.0000000| 1.000000| 1.000000| 1.00000| 1.0000000| 1.000000|
|2  |rowDiffs | 0.9791351| 1.025128| 1.006057| 1.00055| 0.9922166| 1.075199|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3145664 168.0    4823098 257.6  4823098 257.6
Vcells 5751016  43.9   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3145658  168    4823098 257.6  4823098 257.6
Vcells 5761059   44   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colDiffs    | 0.008152| 0.0092475| 0.0104199| 0.010134| 0.0108290| 0.023149|
|4  |diff        | 0.077194| 0.0861075| 0.1481221| 0.088724| 0.0912150| 6.009822|
|3  |apply+diff2 | 0.154108| 0.1672340| 0.1733318| 0.173600| 0.1790015| 0.201696|
|2  |apply+diff  | 0.252178| 0.2741565| 0.2834401| 0.279983| 0.2920595| 0.378682|


|   |expr        |       min|        lq|     mean|    median|        uq|        max|
|:--|:-----------|---------:|---------:|--------:|---------:|---------:|----------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|   1.000000|
|4  |diff        |  9.469333|  9.311435| 14.21533|  8.755082|  8.423215| 259.614757|
|3  |apply+diff2 | 18.904318| 18.084239| 16.63470| 17.130452| 16.529827|   8.712947|
|2  |apply+diff  | 30.934495| 29.646553| 27.20183| 27.628084| 26.970126|  16.358460|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    | 0.007525| 0.0091500| 0.0099415| 0.0097155| 0.0103145| 0.017660|
|4  |diff + t    | 0.057742| 0.0625550| 0.0675601| 0.0656165| 0.0697445| 0.154078|
|3  |apply+diff2 | 0.107487| 0.1180670| 0.1238130| 0.1223650| 0.1281430| 0.155185|
|2  |apply+diff  | 0.207930| 0.2167965| 0.2879708| 0.2239390| 0.2417750| 6.020960|


|   |expr        |       min|        lq|      mean|    median|        uq|        max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|4  |diff + t    |  7.673356|  6.836612|  6.795754|  6.753795|  6.761792|   8.724689|
|3  |apply+diff2 | 14.283987| 12.903497| 12.454148| 12.594823| 12.423578|   8.787373|
|2  |apply+diff  | 27.631894| 23.693607| 28.966510| 23.049663| 23.440303| 340.937712|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+1000x10 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,1000x10,benchmark.png)
![](figures/rowDiffs,double,1000x10,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |   min|     lq|     mean|  median|      uq|    max|
|:--|:--------|-----:|------:|--------:|-------:|-------:|------:|
|2  |rowDiffs | 7.525| 9.1500|  9.94151|  9.7155| 10.3145| 17.660|
|1  |colDiffs | 8.152| 9.2475| 10.41989| 10.1340| 10.8290| 23.149|


|   |expr     |      min|       lq|    mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|-------:|--------:|--------:|--------:|
|2  |rowDiffs | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|1  |colDiffs | 1.083322| 1.010656| 1.04812| 1.043076| 1.049881| 1.310815|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3145888 168.1    4823098 257.6  4823098 257.6
Vcells 5751165  43.9   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3145882 168.1    4823098 257.6  4823098 257.6
Vcells 5761208  44.0   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|       max|
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|---------:|
|1  |colDiffs    | 0.008887| 0.0107360| 0.0147733| 0.013498| 0.0174110|  0.043058|
|4  |diff        | 0.044427| 0.0481375| 0.0533769| 0.052324| 0.0573815|  0.085143|
|3  |apply+diff2 | 1.687748| 1.8014370| 1.9729135| 1.855543| 1.9266285|  7.119786|
|2  |apply+diff  | 5.162597| 6.0295625| 6.3719971| 6.156315| 6.2879720| 12.072546|


|   |expr        |      min|         lq|      mean|     median|         uq|        max|
|:--|:-----------|--------:|----------:|---------:|----------:|----------:|----------:|
|1  |colDiffs    |   1.0000|   1.000000|   1.00000|   1.000000|   1.000000|   1.000000|
|4  |diff        |   4.9991|   4.483746|   3.61307|   3.876426|   3.295704|   1.977403|
|3  |apply+diff2 | 189.9120| 167.794057| 133.54607| 137.467995| 110.655821| 165.353384|
|2  |apply+diff  | 580.9156| 561.620948| 431.31905| 456.090939| 361.149388| 280.378698|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowDiffs    | 0.008658| 0.0110975| 0.0151409| 0.0141435| 0.0180770|  0.035629|
|4  |diff + t    | 0.064549| 0.0698850| 0.0824958| 0.0771425| 0.0899475|  0.193836|
|3  |apply+diff2 | 1.703344| 1.8410895| 2.0391192| 1.8889460| 1.9517835|  7.217766|
|2  |apply+diff  | 5.260139| 6.0193050| 6.4795629| 6.1566970| 6.3659765| 15.987328|


|   |expr        |        min|         lq|       mean|     median|         uq|      max|
|:--|:-----------|----------:|----------:|----------:|----------:|----------:|--------:|
|1  |rowDiffs    |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.0000|
|4  |diff + t    |   7.455417|   6.297364|   5.448541|   5.454272|   4.975798|   5.4404|
|3  |apply+diff2 | 196.736429| 165.901284| 134.676313| 133.555768| 107.970543| 202.5812|
|2  |apply+diff  | 607.546662| 542.401892| 427.951258| 435.302224| 352.158904| 448.7167|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+10x1000 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,10x1000,benchmark.png)
![](figures/rowDiffs,double,10x1000,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |   min|      lq|     mean|  median|     uq|    max|
|:--|:--------|-----:|-------:|--------:|-------:|------:|------:|
|1  |colDiffs | 8.887| 10.7360| 14.77328| 13.4980| 17.411| 43.058|
|2  |rowDiffs | 8.658| 11.0975| 15.14089| 14.1435| 18.077| 35.629|


|   |expr     |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colDiffs | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowDiffs | 0.974232| 1.033672| 1.024883| 1.047822| 1.038252| 0.8274653|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3146114 168.1    4823098 257.6  4823098 257.6
Vcells 5752439  43.9   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3146108 168.1    4823098 257.6  4823098 257.6
Vcells 5852482  44.7   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|        max|
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|----------:|
|1  |colDiffs    | 0.075734| 0.084625| 0.1014850| 0.0981465| 0.1101125|   0.452318|
|4  |diff        | 0.679092| 0.768299| 0.9309523| 0.8025170| 0.8541470|  12.365601|
|3  |apply+diff2 | 2.727960| 3.109087| 6.2595778| 3.2331815| 3.4424115| 253.935218|
|2  |apply+diff  | 7.248205| 8.011563| 9.4430674| 8.3570620| 8.8641775|  21.071843|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.00000|
|4  |diff        |  8.966805|  9.078866|  9.173302|  8.176726|  7.757039|  27.33829|
|3  |apply+diff2 | 36.020282| 36.739575| 61.679851| 32.942402| 31.262677| 561.40861|
|2  |apply+diff  | 95.706090| 94.671356| 93.048926| 85.148854| 80.501101|  46.58635|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    | 0.069829| 0.082397| 0.2025254| 0.0960415| 0.1033385| 10.48957|
|4  |diff + t    | 0.475249| 0.560504| 0.7093212| 0.5996215| 0.6430475| 11.44020|
|3  |apply+diff2 | 2.440311| 2.638695| 3.3884269| 2.8021975| 3.0019620| 14.53413|
|2  |apply+diff  | 6.974944| 7.579880| 9.2319405| 8.0362185| 8.8419420| 21.33703|


|   |expr        |       min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|4  |diff + t    |  6.805897|  6.802481|  3.502381|  6.243358|  6.222729| 1.090626|
|3  |apply+diff2 | 34.946956| 32.024170| 16.730871| 29.176944| 29.049793| 1.385580|
|2  |apply+diff  | 99.886065| 91.992190| 45.584105| 83.674438| 85.562903| 2.034119|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+100x1000 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,100x1000,benchmark.png)
![](figures/rowDiffs,double,100x1000,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|     lq|     mean|  median|       uq|       max|
|:--|:--------|------:|------:|--------:|-------:|--------:|---------:|
|2  |rowDiffs | 69.829| 82.397| 202.5254| 96.0415| 103.3385| 10489.569|
|1  |colDiffs | 75.734| 84.625| 101.4850| 98.1465| 110.1125|   452.318|


|   |expr     |      min|      lq|      mean|   median|       uq|       max|
|:--|:--------|--------:|-------:|---------:|--------:|--------:|---------:|
|2  |rowDiffs | 1.000000| 1.00000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colDiffs | 1.084564| 1.02704| 0.5010974| 1.021918| 1.065552| 0.0431207|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3146347 168.1    4823098 257.6  4823098 257.6
Vcells 5752597  43.9   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3146341 168.1    4823098 257.6  4823098 257.6
Vcells 5852640  44.7   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs    | 0.069078| 0.0852130| 0.1551499| 0.0945535| 0.1050740| 6.042699|
|4  |diff        | 0.353788| 0.4194135| 0.5069109| 0.4371335| 0.4613435| 6.569350|
|3  |apply+diff2 | 0.916606| 1.0958420| 1.3904870| 1.1225545| 1.1767225| 7.738735|
|2  |apply+diff  | 1.967757| 2.2207050| 2.9880071| 2.3318675| 2.5486325| 9.967520|


|   |expr        |       min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|4  |diff        |  5.121573|  4.921943|  3.267233|  4.623134|  4.390653| 1.087155|
|3  |apply+diff2 | 13.269145| 12.860033|  8.962215| 11.872162| 11.198988| 1.280675|
|2  |apply+diff  | 28.486016| 26.060636| 19.258837| 24.661884| 24.255596| 1.649515|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|       max|
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|---------:|
|1  |rowDiffs    | 0.071031| 0.081744| 0.0890012| 0.0881915| 0.0944585|  0.120674|
|4  |diff + t    | 0.463270| 0.570415| 0.8425968| 0.5977805| 0.6300335|  6.745720|
|3  |apply+diff2 | 0.978724| 1.105582| 1.3980496| 1.1702845| 1.2232020| 10.890522|
|2  |apply+diff  | 1.991295| 2.221805| 2.8790755| 2.3125280| 2.4918520|  8.994263|


|   |expr        |       min|        lq|      mean|   median|       uq|      max|
|:--|:-----------|---------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowDiffs    |  1.000000|  1.000000|  1.000000|  1.00000|  1.00000|  1.00000|
|4  |diff + t    |  6.522082|  6.978066|  9.467256|  6.77821|  6.66995| 55.90036|
|3  |apply+diff2 | 13.778829| 13.524931| 15.708216| 13.26981| 12.94962| 90.24746|
|2  |apply+diff  | 28.034168| 27.180044| 32.348738| 26.22167| 26.38039| 74.53356|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+1000x100 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,1000x100,benchmark.png)
![](figures/rowDiffs,double,1000x100,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|     lq|      mean|  median|       uq|      max|
|:--|:--------|------:|------:|---------:|-------:|--------:|--------:|
|2  |rowDiffs | 71.031| 81.744|  89.00117| 88.1915|  94.4585|  120.674|
|1  |colDiffs | 69.078| 85.213| 155.14992| 94.5535| 105.0740| 6042.699|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowDiffs | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|1  |colDiffs | 0.972505| 1.042437| 1.743235| 1.072139| 1.112383| 50.07457|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,1000x100,benchmark.png)



## Appendix

### Session information
```r
R version 3.6.1 Patched (2019-08-27 r77078)
Platform: x86_64-pc-linux-gnu (64-bit)
Running under: Ubuntu 18.04.3 LTS

Matrix products: default
BLAS:   /home/hb/software/R-devel/R-3-6-branch/lib/R/lib/libRblas.so
LAPACK: /home/hb/software/R-devel/R-3-6-branch/lib/R/lib/libRlapack.so

locale:
 [1] LC_CTYPE=en_US.UTF-8       LC_NUMERIC=C              
 [3] LC_TIME=en_US.UTF-8        LC_COLLATE=en_US.UTF-8    
 [5] LC_MONETARY=en_US.UTF-8    LC_MESSAGES=en_US.UTF-8   
 [7] LC_PAPER=en_US.UTF-8       LC_NAME=C                 
 [9] LC_ADDRESS=C               LC_TELEPHONE=C            
[11] LC_MEASUREMENT=en_US.UTF-8 LC_IDENTIFICATION=C       

attached base packages:
[1] grid      stats     graphics  grDevices utils     datasets  methods  
[8] base     

other attached packages:
 [1] genefilter_1.66.0       laeken_0.5.0            ergm_3.10.4            
 [4] network_1.15            cwhmisc_6.6             lattice_0.20-38        
 [7] microbenchmark_1.4-6    matrixStats_0.55.0-9000 ggplot2_3.2.1          
[10] knitr_1.24              R.devices_2.16.0        R.utils_2.9.0          
[13] R.oo_1.22.0             R.methodsS3_1.7.1       history_0.0.0-9002     

loaded via a namespace (and not attached):
 [1] Biobase_2.45.0       bit64_0.9-7          splines_3.6.1       
 [4] assertthat_0.2.1     highr_0.8            stats4_3.6.1        
 [7] blob_1.2.0           robustbase_0.93-5    pillar_1.4.2        
[10] RSQLite_2.1.2        backports_1.1.4      glue_1.3.1          
[13] digest_0.6.20        colorspace_1.4-1     sandwich_2.5-1      
[16] Matrix_1.2-17        XML_3.98-1.20        lpSolve_5.6.13.3    
[19] pkgconfig_2.0.2      purrr_0.3.2          xtable_1.8-4        
[22] mvtnorm_1.0-11       scales_1.0.0         tibble_2.1.3        
[25] annotate_1.62.0      IRanges_2.18.2       TH.data_1.0-10      
[28] withr_2.1.2          BiocGenerics_0.30.0  lazyeval_0.2.2      
[31] mime_0.7             survival_2.44-1.1    magrittr_1.5        
[34] crayon_1.3.4         statnet.common_4.3.0 memoise_1.1.0       
[37] R.cache_0.13.0       MASS_7.3-51.4        R.rsp_0.43.1        
[40] tools_3.6.1          multcomp_1.4-10      S4Vectors_0.22.1    
[43] trust_0.1-7          munsell_0.5.0        AnnotationDbi_1.46.1
[46] compiler_3.6.1       rlang_0.4.0          RCurl_1.95-4.12     
[49] rappdirs_0.3.1       labeling_0.3         bitops_1.0-6        
[52] base64enc_0.1-3      boot_1.3-23          gtable_0.3.0        
[55] codetools_0.2-16     DBI_1.0.0            markdown_1.1        
[58] R6_2.4.0             zoo_1.8-6            dplyr_0.8.3         
[61] bit_1.1-14           zeallot_0.1.0        parallel_3.6.1      
[64] Rcpp_1.0.2           vctrs_0.2.0          DEoptimR_1.0-8      
[67] tidyselect_0.2.5     xfun_0.9             coda_0.19-3         
```
Total processing time was 39.08 secs.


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
Copyright Henrik Bengtsson. Last updated on 2019-09-10 15:03:47 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>




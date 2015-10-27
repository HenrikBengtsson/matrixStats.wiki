





[matrixStats]: Benchmark report

---------------------------------------



# colSums() and rowSums() benchmarks

This report benchmark the performance of colSums() and rowSums() against alternative methods.

## Alternative methods

* .colSums() and .rowSums()
* apply() + sum()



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
Ncells 773740 41.4    1442291 77.1  1442291  77.1
Vcells 986504  7.6    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), 
+     .colSums = .colSums(X, m = nrow(X), n = ncol(X), na.rm = FALSE), 
+     `apply+sum` = apply(X, MARGIN = 2, FUN = sum, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 771977 41.3    1442291 77.1  1442291  77.1
Vcells 981695  7.5    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), 
+     .rowSums = .rowSums(X, m = nrow(X), n = ncol(X), na.rm = FALSE), 
+     `apply+sum` = apply(X, MARGIN = 1, FUN = sum, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |.colSums  | 0.007059| 0.0078795| 0.0085496| 0.008321| 0.0088300| 0.032274|
|1  |colSums   | 0.014417| 0.0151515| 0.0158978| 0.015796| 0.0163865| 0.025363|
|3  |apply+sum | 0.093166| 0.0944420| 0.0964910| 0.095104| 0.0959285| 0.181052|


|   |expr      |       min|        lq|      mean|   median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|--------:|---------:|---------:|
|2  |.colSums  |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000| 1.0000000|
|1  |colSums   |  2.042357|  1.922901|  1.859476|  1.89833|  1.855776| 0.7858648|
|3  |apply+sum | 13.198187| 11.985786| 11.286030| 11.42940| 10.863930| 5.6098407|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowSums  | 0.006495| 0.0071765| 0.0076638| 0.0075710| 0.0079480| 0.019171|
|1  |rowSums   | 0.012873| 0.0139805| 0.0146632| 0.0146540| 0.0150610| 0.022941|
|3  |apply+sum | 0.091143| 0.0931600| 0.0953622| 0.0938455| 0.0950675| 0.175128|


|   |expr      |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|1  |rowSums   |  1.981986|  1.948095|  1.913313|  1.935544|  1.894942| 1.196651|
|3  |apply+sum | 14.032794| 12.981258| 12.443265| 12.395390| 11.961185| 9.135048|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on integer+10x10 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,integer,10x10,benchmark.png)
![](figures/rowSums,integer,10x10,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean| median|      uq|    max|
|:--|:-------|------:|-------:|--------:|------:|-------:|------:|
|2  |rowSums | 12.873| 13.9805| 14.66317| 14.654| 15.0610| 22.941|
|1  |colSums | 14.417| 15.1515| 15.89778| 15.796| 16.3865| 25.363|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowSums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colSums | 1.119941| 1.083759| 1.084198| 1.077931| 1.088009| 1.105575|
_Figure: Benchmarking of colSums() and rowSums() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 772047 41.3    1442291 77.1  1442291  77.1
Vcells 982883  7.5    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), 
+     .colSums = .colSums(X, m = nrow(X), n = ncol(X), na.rm = FALSE), 
+     `apply+sum` = apply(X, MARGIN = 2, FUN = sum, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 772041 41.3    1442291 77.1  1442291  77.1
Vcells 987926  7.6    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), 
+     .rowSums = .rowSums(X, m = nrow(X), n = ncol(X), na.rm = FALSE), 
+     `apply+sum` = apply(X, MARGIN = 1, FUN = sum, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colSums  | 0.106882| 0.1078915| 0.1091785| 0.1086105| 0.1093435| 0.123310|
|1  |colSums   | 0.113561| 0.1157900| 0.1177024| 0.1165605| 0.1175990| 0.148946|
|3  |apply+sum | 0.984296| 1.0045975| 1.0163182| 1.0125265| 1.0218720| 1.186979|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |.colSums  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colSums   | 1.062490| 1.073208| 1.078074| 1.073197| 1.075501| 1.207899|
|3  |apply+sum | 9.209184| 9.311183| 9.308777| 9.322547| 9.345521| 9.625975|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowSums  | 0.108443| 0.1091605| 0.1100692| 0.1096565| 0.1100360| 0.124186|
|1  |rowSums   | 0.114814| 0.1162060| 0.1180206| 0.1169230| 0.1174855| 0.161684|
|3  |apply+sum | 0.987284| 0.9975370| 1.0067264| 1.0038870| 1.0100050| 1.163569|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |.rowSums  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowSums   | 1.058750| 1.064543| 1.072239| 1.066266| 1.067701| 1.301950|
|3  |apply+sum | 9.104174| 9.138260| 9.146302| 9.154834| 9.178860| 9.369567|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on integer+100x100 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,integer,100x100,benchmark.png)
![](figures/rowSums,integer,100x100,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|      lq|     mean|   median|       uq|     max|
|:-------|-------:|-------:|--------:|--------:|--------:|-------:|
|colSums | 113.561| 115.790| 117.7024| 116.5605| 117.5990| 148.946|
|rowSums | 114.814| 116.206| 118.0206| 116.9230| 117.4855| 161.684|


|expr    |      min|       lq|     mean|  median|        uq|      max|
|:-------|--------:|--------:|--------:|-------:|---------:|--------:|
|colSums | 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000| 1.000000|
|rowSums | 1.011034| 1.003593| 1.002703| 1.00311| 0.9990349| 1.085521|
_Figure: Benchmarking of colSums() and rowSums() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 772079 41.3    1442291 77.1  1442291  77.1
Vcells 983356  7.6    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), 
+     .colSums = .colSums(X, m = nrow(X), n = ncol(X), na.rm = FALSE), 
+     `apply+sum` = apply(X, MARGIN = 2, FUN = sum, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 772073 41.3    1442291 77.1  1442291  77.1
Vcells 988399  7.6    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), 
+     .rowSums = .rowSums(X, m = nrow(X), n = ncol(X), na.rm = FALSE), 
+     `apply+sum` = apply(X, MARGIN = 1, FUN = sum, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |.colSums  | 0.103806| 0.1047005| 0.1068991| 0.1054515| 0.108298| 0.127090|
|1  |colSums   | 0.110639| 0.1119150| 0.1137235| 0.1128540| 0.115090| 0.121521|
|3  |apply+sum | 0.607378| 0.6141230| 0.6234864| 0.6167355| 0.624424| 0.806605|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |.colSums  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colSums   | 1.065825| 1.068906| 1.063840| 1.070198| 1.062716| 0.9561807|
|3  |apply+sum | 5.851088| 5.865521| 5.832475| 5.848523| 5.765794| 6.3467228|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |.rowSums  | 0.112960| 0.1165840| 0.1175636| 0.117097| 0.1177655| 0.125147|
|1  |rowSums   | 0.120916| 0.1234850| 0.1249316| 0.124560| 0.1254095| 0.152968|
|3  |apply+sum | 0.621856| 0.6383535| 0.6478122| 0.643326| 0.6535775| 0.736208|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |.rowSums  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowSums   | 1.070432| 1.059193| 1.062672| 1.063734| 1.064909| 1.222307|
|3  |apply+sum | 5.505099| 5.475481| 5.510313| 5.493958| 5.549822| 5.882746|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on integer+1000x10 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,integer,1000x10,benchmark.png)
![](figures/rowSums,integer,1000x10,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|      lq|     mean|  median|       uq|     max|
|:-------|-------:|-------:|--------:|-------:|--------:|-------:|
|colSums | 110.639| 111.915| 113.7235| 112.854| 115.0900| 121.521|
|rowSums | 120.916| 123.485| 124.9316| 124.560| 125.4095| 152.968|


|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colSums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowSums | 1.092888| 1.103382| 1.098555| 1.103727| 1.089665| 1.258778|
_Figure: Benchmarking of colSums() and rowSums() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 772109 41.3    1442291 77.1  1442291  77.1
Vcells 983675  7.6    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), 
+     .colSums = .colSums(X, m = nrow(X), n = ncol(X), na.rm = FALSE), 
+     `apply+sum` = apply(X, MARGIN = 2, FUN = sum, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 772112 41.3    1442291 77.1  1442291  77.1
Vcells 988733  7.6    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), 
+     .rowSums = .rowSums(X, m = nrow(X), n = ncol(X), na.rm = FALSE), 
+     `apply+sum` = apply(X, MARGIN = 1, FUN = sum, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|--------:|---------:|--------:|
|2  |.colSums  | 0.110224| 0.111546| 0.1136803| 0.112467| 0.1142415| 0.158266|
|1  |colSums   | 0.117921| 0.119172| 0.1219637| 0.121423| 0.1231440| 0.141670|
|3  |apply+sum | 4.204480| 4.335107| 4.5191561| 4.422649| 4.5184205| 8.384930|


|   |expr      |      min|        lq|      mean|    median|        uq|        max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|----------:|
|2  |.colSums  |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|
|1  |colSums   |  1.06983|  1.068366|  1.072865|  1.079632|  1.077927|  0.8951386|
|3  |apply+sum | 38.14487| 38.863845| 39.753190| 39.323971| 39.551481| 52.9799831|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowSums  | 0.113408| 0.1150470| 0.1164488| 0.1158795| 0.1173225| 0.126891|
|1  |rowSums   | 0.120785| 0.1223845| 0.1246056| 0.1239080| 0.1254145| 0.154060|
|3  |apply+sum | 4.197249| 4.2979540| 4.4917936| 4.3674550| 4.5023435| 8.370427|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.rowSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |rowSums   |  1.065048|  1.063778|  1.070046|  1.069283|  1.068972|  1.214113|
|3  |apply+sum | 37.010167| 37.358245| 38.573134| 37.689626| 38.375789| 65.965490|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on integer+10x1000 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,integer,10x1000,benchmark.png)
![](figures/rowSums,integer,10x1000,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|       lq|     mean|  median|       uq|    max|
|:-------|-------:|--------:|--------:|-------:|--------:|------:|
|colSums | 117.921| 119.1720| 121.9637| 121.423| 123.1440| 141.67|
|rowSums | 120.785| 122.3845| 124.6056| 123.908| 125.4145| 154.06|


|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colSums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowSums | 1.024287| 1.026957| 1.021662| 1.020466| 1.018438| 1.087457|
_Figure: Benchmarking of colSums() and rowSums() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 772152 41.3    1442291 77.1  1442291  77.1
Vcells 984591  7.6    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), 
+     .colSums = .colSums(X, m = nrow(X), n = ncol(X), na.rm = FALSE), 
+     `apply+sum` = apply(X, MARGIN = 2, FUN = sum, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772146 41.3    1442291 77.1  1442291  77.1
Vcells 1034634  7.9    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), 
+     .rowSums = .rowSums(X, m = nrow(X), n = ncol(X), na.rm = FALSE), 
+     `apply+sum` = apply(X, MARGIN = 1, FUN = sum, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |.colSums  | 1.004557| 1.007467|  1.012915| 1.010965| 1.016075|  1.042196|
|1  |colSums   | 1.013109| 1.016188|  1.022766| 1.020172| 1.025306|  1.068582|
|3  |apply+sum | 9.364786| 9.443997| 10.167901| 9.497243| 9.542329| 16.503415|


|   |expr      |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |.colSums  | 1.000000| 1.000000|  1.000000| 1.000000| 1.000000|  1.000000|
|1  |colSums   | 1.008513| 1.008656|  1.009725| 1.009107| 1.009084|  1.025318|
|3  |apply+sum | 9.322304| 9.374001| 10.038253| 9.394240| 9.391359| 15.835232|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |.rowSums  | 1.022758| 1.024827|  1.030571| 1.029485| 1.034577|  1.050969|
|1  |rowSums   | 1.029973| 1.032488|  1.040315| 1.039136| 1.043295|  1.070987|
|3  |apply+sum | 9.409426| 9.507431| 10.295134| 9.567165| 9.694575| 16.993640|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |.rowSums  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |rowSums   | 1.007054| 1.007476| 1.009454| 1.009375| 1.008426|  1.019047|
|3  |apply+sum | 9.200051| 9.277113| 9.989737| 9.293156| 9.370569| 16.169497|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on integer+100x1000 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,integer,100x1000,benchmark.png)
![](figures/rowSums,integer,100x1000,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colSums | 1.013109| 1.016188| 1.022766| 1.020172| 1.025306| 1.068582|
|rowSums | 1.029973| 1.032488| 1.040315| 1.039136| 1.043295| 1.070987|


|expr    |      min|       lq|     mean|  median|       uq|      max|
|:-------|--------:|--------:|--------:|-------:|--------:|--------:|
|colSums | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|rowSums | 1.016646| 1.016041| 1.017158| 1.01859| 1.017545| 1.002251|
_Figure: Benchmarking of colSums() and rowSums() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 772188 41.3    1442291 77.1  1442291  77.1
Vcells 985158  7.6    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), 
+     .colSums = .colSums(X, m = nrow(X), n = ncol(X), na.rm = FALSE), 
+     `apply+sum` = apply(X, MARGIN = 2, FUN = sum, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772182 41.3    1442291 77.1  1442291  77.1
Vcells 1035201  7.9    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), 
+     .rowSums = .rowSums(X, m = nrow(X), n = ncol(X), na.rm = FALSE), 
+     `apply+sum` = apply(X, MARGIN = 1, FUN = sum, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |.colSums  | 0.980880| 0.9869110| 0.9951419| 0.9939105| 1.001812| 1.042207|
|1  |colSums   | 0.990608| 0.9945815| 1.0017575| 0.9987920| 1.005470| 1.037075|
|3  |apply+sum | 5.625913| 5.6636270| 6.0629439| 5.6881665| 5.741305| 9.816299|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |.colSums  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colSums   | 1.009918| 1.007772| 1.006648| 1.004911| 1.003651| 0.9950758|
|3  |apply+sum | 5.735577| 5.738741| 6.092542| 5.723017| 5.730920| 9.4187613|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |.rowSums  | 1.027500| 1.029319| 1.032521| 1.031001| 1.033556| 1.058038|
|1  |rowSums   | 1.034955| 1.036890| 1.041260| 1.040324| 1.044039| 1.062453|
|3  |apply+sum | 5.699732| 5.742338| 6.197394| 5.766513| 5.884268| 9.974361|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |.rowSums  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowSums   | 1.007256| 1.007356| 1.008464| 1.009042| 1.010142| 1.004173|
|3  |apply+sum | 5.547184| 5.578777| 6.002198| 5.593118| 5.693223| 9.427224|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on integer+1000x100 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,integer,1000x100,benchmark.png)
![](figures/rowSums,integer,1000x100,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|        lq|     mean|   median|       uq|      max|
|:-------|--------:|---------:|--------:|--------:|--------:|--------:|
|colSums |  990.608|  994.5815| 1001.757|  998.792| 1005.470| 1037.075|
|rowSums | 1034.955| 1036.8900| 1041.260| 1040.324| 1044.039| 1062.453|


|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colSums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowSums | 1.044768| 1.042539| 1.039433| 1.041582| 1.038359| 1.024471|
_Figure: Benchmarking of colSums() and rowSums() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,integer,1000x100,benchmark.png)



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
Ncells  772235 41.3    1442291 77.1  1442291  77.1
Vcells 1100897  8.4    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), 
+     .colSums = .colSums(X, m = nrow(X), n = ncol(X), na.rm = FALSE), 
+     `apply+sum` = apply(X, MARGIN = 2, FUN = sum, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772220 41.3    1442291 77.1  1442291  77.1
Vcells 1101025  8.5    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), 
+     .rowSums = .rowSums(X, m = nrow(X), n = ncol(X), na.rm = FALSE), 
+     `apply+sum` = apply(X, MARGIN = 1, FUN = sum, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colSums  | 0.006697| 0.0075360| 0.0081675| 0.0080510| 0.0084900| 0.019949|
|1  |colSums   | 0.013744| 0.0148160| 0.0154447| 0.0154345| 0.0159105| 0.025176|
|3  |apply+sum | 0.092418| 0.0937965| 0.0961254| 0.0945595| 0.0953770| 0.180462|


|   |expr      |       min|       lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|--------:|---------:|---------:|---------:|--------:|
|2  |.colSums  |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000| 1.000000|
|1  |colSums   |  2.052262|  1.96603|  1.890996|  1.917091|  1.874028| 1.262018|
|3  |apply+sum | 13.799910| 12.44646| 11.769290| 11.745063| 11.234040| 9.046168|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowSums  | 0.006305| 0.0068135| 0.0072777| 0.0073275| 0.0076155| 0.012581|
|1  |rowSums   | 0.012666| 0.0137080| 0.0145833| 0.0142685| 0.0147655| 0.035725|
|3  |apply+sum | 0.091433| 0.0930975| 0.0950430| 0.0938605| 0.0945940| 0.176625|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.rowSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |rowSums   |  2.008882|  2.011888|  2.003838|  1.947253|  1.938875|  2.839599|
|3  |apply+sum | 14.501665| 13.663682| 13.059502| 12.809348| 12.421246| 14.039027|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on double+10x10 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,double,10x10,benchmark.png)
![](figures/rowSums,double,10x10,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean|  median|      uq|    max|
|:--|:-------|------:|------:|--------:|-------:|-------:|------:|
|2  |rowSums | 12.666| 13.708| 14.58331| 14.2685| 14.7655| 35.725|
|1  |colSums | 13.744| 14.816| 15.44467| 15.4345| 15.9105| 25.176|


|   |expr    |     min|       lq|     mean|   median|       uq|       max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowSums | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colSums | 1.08511| 1.080829| 1.059065| 1.081719| 1.077546| 0.7047166|
_Figure: Benchmarking of colSums() and rowSums() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772263 41.3    1442291 77.1  1442291  77.1
Vcells 1101690  8.5    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), 
+     .colSums = .colSums(X, m = nrow(X), n = ncol(X), na.rm = FALSE), 
+     `apply+sum` = apply(X, MARGIN = 2, FUN = sum, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772257 41.3    1442291 77.1  1442291  77.1
Vcells 1111733  8.5    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), 
+     .rowSums = .rowSums(X, m = nrow(X), n = ncol(X), na.rm = FALSE), 
+     `apply+sum` = apply(X, MARGIN = 1, FUN = sum, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |.colSums  | 0.096953| 0.0994435| 0.1009280| 0.1007795| 0.102436| 0.105803|
|1  |colSums   | 0.104531| 0.1069225| 0.1091366| 0.1087390| 0.110457| 0.143939|
|3  |apply+sum | 1.008468| 1.0207815| 1.0919668| 1.0279930| 1.039218| 7.146992|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |colSums   |  1.078162|  1.075209|  1.081331|  1.078979|  1.078302|  1.360443|
|3  |apply+sum | 10.401617| 10.264939| 10.819264| 10.200418| 10.145047| 67.549994|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowSums  | 0.096923| 0.0975915| 0.0983688| 0.0979695| 0.0985285| 0.113203|
|1  |rowSums   | 0.103659| 0.1046125| 0.1059036| 0.1052435| 0.1061930| 0.127422|
|3  |apply+sum | 1.010852| 1.0263705| 1.0979095| 1.0327325| 1.0471815| 7.183128|


|   |expr      |       min|        lq|      mean|    median|       uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|--------:|---------:|
|2  |.rowSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|
|1  |rowSums   |  1.069498|  1.071943|  1.076598|  1.074248|  1.07779|  1.125606|
|3  |apply+sum | 10.429434| 10.517007| 11.161159| 10.541367| 10.62821| 63.453513|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on double+100x100 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,double,100x100,benchmark.png)
![](figures/rowSums,double,100x100,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|      uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|-------:|-------:|
|2  |rowSums | 103.659| 104.6125| 105.9036| 105.2435| 106.193| 127.422|
|1  |colSums | 104.531| 106.9225| 109.1366| 108.7390| 110.457| 143.939|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowSums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colSums | 1.008412| 1.022082| 1.030528| 1.033214| 1.040153| 1.129624|
_Figure: Benchmarking of colSums() and rowSums() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772295 41.3    1442291 77.1  1442291  77.1
Vcells 1101710  8.5    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), 
+     .colSums = .colSums(X, m = nrow(X), n = ncol(X), na.rm = FALSE), 
+     `apply+sum` = apply(X, MARGIN = 2, FUN = sum, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772289 41.3    1442291 77.1  1442291  77.1
Vcells 1111753  8.5    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), 
+     .rowSums = .rowSums(X, m = nrow(X), n = ncol(X), na.rm = FALSE), 
+     `apply+sum` = apply(X, MARGIN = 1, FUN = sum, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |.colSums  | 0.104115| 0.1103820| 0.1279902| 0.122824| 0.1461245| 0.163443|
|1  |colSums   | 0.111289| 0.1178145| 0.1338929| 0.128548| 0.1472365| 0.170284|
|3  |apply+sum | 0.630382| 0.6370550| 0.6948253| 0.646667| 0.6673600| 4.570752|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |.colSums  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |colSums   | 1.068905| 1.067334| 1.046118| 1.046603| 1.007610|  1.041856|
|3  |apply+sum | 6.054670| 5.771367| 5.428738| 5.264989| 4.567064| 27.965419|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowSums  | 0.098240| 0.0988505| 0.0995252| 0.0992965| 0.0996075| 0.108742|
|1  |rowSums   | 0.104577| 0.1060965| 0.1078117| 0.1068340| 0.1075635| 0.134097|
|3  |apply+sum | 0.633012| 0.6387150| 0.6936844| 0.6514975| 0.6657225| 4.514199|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |.rowSums  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |rowSums   | 1.064505| 1.073303| 1.083261| 1.075909| 1.079873|  1.233167|
|3  |apply+sum | 6.443526| 6.461424| 6.969941| 6.561133| 6.683458| 41.512930|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on double+1000x10 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,double,1000x10,benchmark.png)
![](figures/rowSums,double,1000x10,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|  median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|-------:|--------:|-------:|
|2  |rowSums | 104.577| 106.0965| 107.8117| 106.834| 107.5635| 134.097|
|1  |colSums | 111.289| 117.8145| 133.8929| 128.548| 147.2365| 170.284|


|   |expr    |      min|       lq|     mean|  median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowSums | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|1  |colSums | 1.064182| 1.110447| 1.241914| 1.20325| 1.368833| 1.269857|
_Figure: Benchmarking of colSums() and rowSums() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772334 41.3    1442291 77.1  1442291  77.1
Vcells 1102672  8.5    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), 
+     .colSums = .colSums(X, m = nrow(X), n = ncol(X), na.rm = FALSE), 
+     `apply+sum` = apply(X, MARGIN = 2, FUN = sum, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772328 41.3    1442291 77.1  1442291  77.1
Vcells 1112715  8.5    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), 
+     .rowSums = .rowSums(X, m = nrow(X), n = ncol(X), na.rm = FALSE), 
+     `apply+sum` = apply(X, MARGIN = 1, FUN = sum, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colSums  | 0.099294| 0.1011455| 0.1033568| 0.1023300| 0.1044745| 0.121461|
|1  |colSums   | 0.106893| 0.1090095| 0.1115677| 0.1107605| 0.1133310| 0.130253|
|3  |apply+sum | 4.309070| 4.3965470| 4.5679464| 4.4663380| 4.5434360| 8.302484|


|   |expr      |      min|        lq|      mean|    median|        uq|       max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colSums  |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |colSums   |  1.07653|  1.077749|  1.079442|  1.082385|  1.084772|  1.072385|
|3  |apply+sum | 43.39708| 43.467549| 44.195897| 43.646419| 43.488469| 68.355143|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |.rowSums  | 0.102310| 0.1033090| 0.1048349| 0.1043715| 0.105361| 0.116913|
|1  |rowSums   | 0.109539| 0.1108845| 0.1134175| 0.1129150| 0.114205| 0.139991|
|3  |apply+sum | 4.252585| 4.3959745| 4.5719599| 4.4724720| 4.561992| 8.441370|


|   |expr      |       min|        lq|      mean|    median|       uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|--------:|---------:|
|2  |.rowSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|
|1  |rowSums   |  1.070658|  1.073329|  1.081868|  1.081857|  1.08394|  1.197395|
|3  |apply+sum | 41.565683| 42.551709| 43.611061| 42.851468| 43.29868| 72.202150|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on double+10x1000 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,double,10x1000,benchmark.png)
![](figures/rowSums,double,10x1000,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|       lq|     mean|   median|      uq|     max|
|:-------|-------:|--------:|--------:|--------:|-------:|-------:|
|colSums | 106.893| 109.0095| 111.5677| 110.7605| 113.331| 130.253|
|rowSums | 109.539| 110.8845| 113.4175| 112.9150| 114.205| 139.991|


|expr    |      min|     lq|    mean|   median|       uq|      max|
|:-------|--------:|------:|-------:|--------:|--------:|--------:|
|colSums | 1.000000| 1.0000| 1.00000| 1.000000| 1.000000| 1.000000|
|rowSums | 1.024754| 1.0172| 1.01658| 1.019452| 1.007712| 1.074762|
_Figure: Benchmarking of colSums() and rowSums() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772368 41.3    1442291 77.1  1442291  77.1
Vcells 1102694  8.5    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), 
+     .colSums = .colSums(X, m = nrow(X), n = ncol(X), na.rm = FALSE), 
+     `apply+sum` = apply(X, MARGIN = 2, FUN = sum, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772362 41.3    1442291 77.1  1442291  77.1
Vcells 1202737  9.2    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), 
+     .rowSums = .rowSums(X, m = nrow(X), n = ncol(X), na.rm = FALSE), 
+     `apply+sum` = apply(X, MARGIN = 1, FUN = sum, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|       mean|   median|         uq|       max|
|:--|:---------|--------:|---------:|----------:|--------:|----------:|---------:|
|2  |.colSums  | 0.939381| 0.9482280|  0.9556654| 0.953748|  0.9596470|  1.004360|
|1  |colSums   | 0.947337| 0.9558635|  1.0220557| 0.962332|  0.9711865|  6.637942|
|3  |apply+sum | 9.731658| 9.8163105| 10.9876895| 9.902627| 10.0007835| 15.959547|


|   |expr      |       min|        lq|     mean|   median|        uq|       max|
|:--|:---------|---------:|---------:|--------:|--------:|---------:|---------:|
|2  |.colSums  |  1.000000|  1.000000|  1.00000|  1.00000|  1.000000|  1.000000|
|1  |colSums   |  1.008469|  1.008052|  1.06947|  1.00900|  1.012025|  6.609126|
|3  |apply+sum | 10.359650| 10.352268| 11.49742| 10.38285| 10.421315| 15.890265|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|       mean|     median|         uq|        max|
|:--|:---------|--------:|---------:|----------:|----------:|----------:|----------:|
|2  |.rowSums  | 0.900534| 0.9040765|  0.9105999|  0.9062255|  0.9141220|   0.971402|
|1  |rowSums   | 0.908161| 0.9119390|  0.9221804|  0.9165375|  0.9287245|   0.965004|
|3  |apply+sum | 9.755359| 9.9247365| 12.7436363| 10.1209225| 11.4562815| 145.780398|


|   |expr      |       min|        lq|      mean|    median|        uq|         max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|-----------:|
|2  |.rowSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.0000000|
|1  |rowSums   |  1.008469|  1.008697|  1.012717|  1.011379|  1.015974|   0.9934136|
|3  |apply+sum | 10.832860| 10.977762| 13.994770| 11.168216| 12.532552| 150.0721617|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on double+100x1000 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,double,100x1000,benchmark.png)
![](figures/rowSums,double,100x1000,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|      mean|   median|       uq|      max|
|:--|:-------|-------:|--------:|---------:|--------:|--------:|--------:|
|2  |rowSums | 908.161| 911.9390|  922.1804| 916.5375| 928.7245|  965.004|
|1  |colSums | 947.337| 955.8635| 1022.0557| 962.3320| 971.1865| 6637.942|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowSums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colSums | 1.043138| 1.048166| 1.108303| 1.049965| 1.045721| 6.878668|
_Figure: Benchmarking of colSums() and rowSums() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772404 41.3    1442291 77.1  1442291  77.1
Vcells 1103895  8.5    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colSums = colSums(X, na.rm = FALSE), 
+     .colSums = .colSums(X, m = nrow(X), n = ncol(X), na.rm = FALSE), 
+     `apply+sum` = apply(X, MARGIN = 2, FUN = sum, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772398 41.3    1442291 77.1  1442291  77.1
Vcells 1203938  9.2    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowSums = rowSums(X, na.rm = FALSE), 
+     .rowSums = .rowSums(X, m = nrow(X), n = ncol(X), na.rm = FALSE), 
+     `apply+sum` = apply(X, MARGIN = 1, FUN = sum, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colSums(), .colSums() and apply+sum() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |.colSums  | 1.084459| 1.178640| 1.253025| 1.264643| 1.330012|  1.405991|
|1  |colSums   | 1.107405| 1.202217| 1.267620| 1.276825| 1.327838|  1.426833|
|3  |apply+sum | 5.940694| 6.043899| 6.903948| 6.093024| 6.252872| 10.012279|


|   |expr      |      min|       lq|     mean|   median|        uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|---------:|--------:|
|2  |.colSums  | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |colSums   | 1.021159| 1.020004| 1.011648| 1.009632| 0.9983651| 1.014824|
|3  |apply+sum | 5.478025| 5.127856| 5.509826| 4.817979| 4.7013651| 7.121154|
_Table: Benchmarking of rowSums(), .rowSums() and apply+sum() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|        max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|----------:|
|2  |.rowSums  | 0.916023| 0.9195615| 0.9264626| 0.9222185| 0.9291925|   0.965806|
|1  |rowSums   | 0.923850| 0.9273970| 0.9360276| 0.9342905| 0.9412930|   0.965181|
|3  |apply+sum | 6.391329| 6.5292125| 8.7874899| 6.6825590| 7.0087950| 139.650397|


|   |expr      |      min|       lq|     mean|   median|       uq|         max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|-----------:|
|2  |.rowSums  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   1.0000000|
|1  |rowSums   | 1.008544| 1.008521| 1.010324| 1.013090| 1.013023|   0.9993529|
|3  |apply+sum | 6.977258| 7.100354| 9.484992| 7.246178| 7.542888| 144.5946670|
_Figure: Benchmarking of colSums(), .colSums() and apply+sum() on double+1000x100 data  as well as rowSums(), .rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums,double,1000x100,benchmark.png)
![](figures/rowSums,double,1000x100,benchmark.png)
_Table: Benchmarking of colSums() and rowSums() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|      mean|    median|       uq|      max|
|:--|:-------|--------:|--------:|---------:|---------:|--------:|--------:|
|2  |rowSums |  923.850|  927.397|  936.0276|  934.2905|  941.293|  965.181|
|1  |colSums | 1107.405| 1202.217| 1267.6204| 1276.8245| 1327.838| 1426.833|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowSums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colSums | 1.198685| 1.296335| 1.354255| 1.366625| 1.410653| 1.478306|
_Figure: Benchmarking of colSums() and rowSums() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums_vs_rowSums,double,1000x100,benchmark.png)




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
 [1] Rcpp_0.12.1         magrittr_1.5        BiocGenerics_0.16.0
 [4] MASS_7.3-44         munsell_0.4.2       colorspace_1.2-6   
 [7] R.cache_0.11.0      stringr_1.0.0       highr_0.5.1        
[10] plyr_1.8.3          tools_3.2.2         parallel_3.2.2     
[13] grid_3.2.2          Biobase_2.30.0      gtable_0.1.2       
[16] digest_0.6.8        R.rsp_0.20.0        reshape2_1.4.1     
[19] base64enc_0.1-3     mime_0.4            labeling_0.3       
[22] stringi_1.0-1       scales_0.3.0        proto_0.3-10       
```
Total processing time was 33.36 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colSums')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-10-27 11:54:26 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABI1BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0GBvkHB/gfH+AgIN8hId4iIt0kJNslJdomJtk+PsE/P8BAQL9yco10dIt1dYp2dol9fYJ/f4CAgH+Dg3yVlWqWlmmYmGeZmWacnGOdnWKenmGfn2CgoF+hoV6iol3l5Rrm5hno6Bfy8g3z8wz39wj4+Af5+Qb//wAmJPJOAAAAYXRSTlMAAQMGBwgJCgsMDiUmKD4/QFlaXF1eY2RmaGprbJ+goaWqrK2vsbu8vsTGx8jh5OXm5/Lz+vv/////////////////////////////////////////////////////////hU9TewAAATpJREFUOI29k9daAjEQhYNuUxewgBV7w4KiyFlQFBbsvRdEdt//KZzwLWy2oFf6XyU5J9/MZCaM/TNqNB6Pyt1UJZXOg8inU0qYnsyiw1YyIMtzXCiYtZpZ4KtZX6D+TTos39dton5Xps2GJuo9y3T72rIdrCsDWIoIhgm68mYLPNPBmKtrO8C57eEUyKodQwI4tLyG5gEw3DEs+AJwnoD5ti7lsN/wGxpF5Hodgw6Yft22S4DuGAaB46BBqONXQ3gIKmPgpyQ/i9htJ8nLfPUbHoUy2QhQanr1L89DaTQKZ17DCbDtPjUbp5RfRP2BDkaFbkao3cal2+4Lavei2G7Wt84H5vaDy+83R7RZU5kHaaY1cpVqtWLw1bTE/CQy7tBmhgIyoUyttsZ+b2UydOw5sh6L6V0/zl/xDYw9kI6Afx8rAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>




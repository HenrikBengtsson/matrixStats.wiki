





[matrixStats]: Benchmark report

---------------------------------------



# colRanks() and rowRanks() benchmarks

This report benchmark the performance of colRanks() and rowRanks() against alternative methods.

## Alternative methods

* apply() + rank()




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
Ncells 1795085 95.9    3205452 171.2  3205452 171.2
Vcells 3638388 27.8    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1793945 95.9    3205452 171.2  3205452 171.2
Vcells 3636065 27.8    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colRanks   | 0.008709| 0.0094665| 0.0136344| 0.012278| 0.0131905| 0.200320|
|2  |apply+rank | 0.149235| 0.1524985| 0.1573971| 0.155083| 0.1580075| 0.272398|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|2  |apply+rank | 17.13572| 16.10928| 11.54416| 12.63097| 11.97889| 1.359814|
_Table: Benchmarking of rowRanks() and apply+rank() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanks   | 0.004936| 0.0057075| 0.0096963| 0.0075335| 0.0086475| 0.154971|
|2  |apply+rank | 0.148878| 0.1553075| 0.1647234| 0.1584405| 0.1677585| 0.285756|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanks   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|2  |apply+rank | 30.16167| 27.21113| 16.98827| 21.03146| 19.39965| 1.843932|
_Figure: Benchmarking of colRanks() and apply+rank() on integer+10x10 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,10x10,benchmark.png)
![](figures/rowRanks,integer,10x10,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |   min|     lq|     mean|  median|      uq|     max|
|:--|:--------|-----:|------:|--------:|-------:|-------:|-------:|
|2  |rowRanks | 4.936| 5.7075|  9.69630|  7.5335|  8.6475| 154.971|
|1  |colRanks | 8.709| 9.4665| 13.63435| 12.2780| 13.1905| 200.320|


|   |expr     |      min|       lq|    mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|-------:|--------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.764384| 1.658607| 1.40614| 1.629787| 1.525354| 1.292629|
_Figure: Benchmarking of colRanks() and rowRanks() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1792606 95.8    3205452 171.2  3205452 171.2
Vcells 3252839 24.9    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1792600 95.8    3205452 171.2  3205452 171.2
Vcells 3257882 24.9    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colRanks   | 0.358700| 0.388411| 0.4252475| 0.423767| 0.4551855| 0.581777|
|2  |apply+rank | 1.751378| 1.870733| 2.1380689| 2.007546| 2.1432530| 7.390835|


|   |expr       |     min|       lq|     mean|   median|       uq|     max|
|:--|:----------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colRanks   | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000|
|2  |apply+rank | 4.88257| 4.816375| 5.027822| 4.737382| 4.708526| 12.7039|
_Table: Benchmarking of rowRanks() and apply+rank() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |rowRanks   | 0.349822| 0.371317| 0.4080507| 0.416535| 0.432573| 0.557592|
|2  |apply+rank | 1.737144| 1.830752| 2.1358455| 1.999944| 2.142884| 7.564463|


|   |expr       |      min|       lq|     mean|   median|       uq|     max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |rowRanks   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000|
|2  |apply+rank | 4.965794| 4.930429| 5.234265| 4.801383| 4.953809| 13.5663|
_Figure: Benchmarking of colRanks() and apply+rank() on integer+100x100 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,100x100,benchmark.png)
![](figures/rowRanks,integer,100x100,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|      lq|     mean|  median|       uq|     max|
|:--|:--------|-------:|-------:|--------:|-------:|--------:|-------:|
|2  |rowRanks | 349.822| 371.317| 408.0507| 416.535| 432.5730| 557.592|
|1  |colRanks | 358.700| 388.411| 425.2475| 423.767| 455.1855| 581.777|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.025379| 1.046036| 1.042144| 1.017362| 1.052274| 1.043374|
_Figure: Benchmarking of colRanks() and rowRanks() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1794000 95.9    3205452 171.2  3205452 171.2
Vcells 3256736 24.9    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1793994 95.9    3205452 171.2  3205452 171.2
Vcells 3261779 24.9    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colRanks   | 0.442798| 0.453080| 0.4842606| 0.4607995| 0.5043985| 0.652591|
|2  |apply+rank | 1.156229| 1.178541| 1.3338019| 1.2316590| 1.3765640| 4.196066|


|   |expr       |      min|       lq|     mean|   median|      uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colRanks   | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |apply+rank | 2.611188| 2.601177| 2.754306| 2.672874| 2.72912| 6.429856|
_Table: Benchmarking of rowRanks() and apply+rank() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanks   | 0.431110| 0.4433895| 0.4814824| 0.4668665| 0.5181535| 0.640749|
|2  |apply+rank | 1.150985| 1.1833070| 1.3412363| 1.2246605| 1.3768295| 4.056474|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanks   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |apply+rank | 2.669817| 2.668775| 2.785639| 2.623149| 2.657185| 6.330832|
_Figure: Benchmarking of colRanks() and apply+rank() on integer+1000x10 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,1000x10,benchmark.png)
![](figures/rowRanks,integer,1000x10,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|   median|       uq|     max|
|:--|:--------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colRanks | 442.798| 453.0800| 484.2606| 460.7995| 504.3985| 652.591|
|2  |rowRanks | 431.110| 443.3895| 481.4824| 466.8665| 518.1535| 640.749|


|   |expr     |       min|        lq|     mean|   median|      uq|       max|
|:--|:--------|---------:|---------:|--------:|--------:|-------:|---------:|
|1  |colRanks | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|2  |rowRanks | 0.9736042| 0.9786119| 0.994263| 1.013166| 1.02727| 0.9818539|
_Figure: Benchmarking of colRanks() and rowRanks() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1794112 95.9    3205452 171.2  3205452 171.2
Vcells 3257370 24.9    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1794106 95.9    3205452 171.2  3205452 171.2
Vcells 3262413 24.9    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|         lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|----------:|---------:|---------:|---------:|---------:|
|1  |colRanks   |  0.240517|  0.2608975|  0.284111|  0.283313|  0.305806|  0.340913|
|2  |apply+rank | 11.198545| 11.8745605| 12.782791| 12.404734| 13.251796| 16.984450|


|   |expr       |      min|       lq|     mean|   median|     uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|------:|--------:|
|1  |colRanks   |  1.00000|  1.00000|  1.00000|  1.00000|  1.000|  1.00000|
|2  |apply+rank | 46.56031| 45.51427| 44.99223| 43.78456| 43.334| 49.82048|
_Table: Benchmarking of rowRanks() and apply+rank() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|        lq|       mean|    median|         uq|       max|
|:--|:----------|---------:|---------:|----------:|---------:|----------:|---------:|
|1  |rowRanks   |  0.216328|  0.243913|  0.2613796|  0.260189|  0.2740355|  0.320544|
|2  |apply+rank | 10.832186| 11.930820| 12.7601765| 12.435289| 13.0957295| 21.586881|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanks   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+rank | 50.07297| 48.91424| 48.81856| 47.79329| 47.78844| 67.34452|
_Figure: Benchmarking of colRanks() and apply+rank() on integer+10x1000 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,10x1000,benchmark.png)
![](figures/rowRanks,integer,10x1000,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|  median|       uq|     max|
|:--|:--------|-------:|--------:|--------:|-------:|--------:|-------:|
|2  |rowRanks | 216.328| 243.9130| 261.3796| 260.189| 274.0355| 320.544|
|1  |colRanks | 240.517| 260.8975| 284.1110| 283.313| 305.8060| 340.913|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.111816| 1.069633| 1.086967| 1.088874| 1.115936| 1.063545|
_Figure: Benchmarking of colRanks() and rowRanks() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1794225 95.9    3205452 171.2  3205452 171.2
Vcells 3257819 24.9    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1794213 95.9    3205452 171.2  3205452 171.2
Vcells 3307852 25.3    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|     mean|    median|        uq|       max|
|:--|:----------|--------:|---------:|--------:|---------:|---------:|---------:|
|1  |colRanks   |  3.52341|  3.694825|  4.10044|  3.833762|  4.090536|  10.09443|
|2  |apply+rank | 17.59141| 18.734838| 22.56229| 19.976456| 24.112093| 165.75161|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |apply+rank | 4.992724| 5.070562| 5.502407| 5.210667| 5.894605| 16.42011|
_Table: Benchmarking of rowRanks() and apply+rank() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|        lq|      mean|    median|        uq|      max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanks   |  3.438182|  3.578352|  3.913497|  3.735102|  3.964142| 10.32429|
|2  |apply+rank | 17.604648| 18.654742| 21.299077| 20.153514| 24.520557| 27.48017|


|   |expr       |      min|       lq|     mean|   median|      uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |rowRanks   | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |apply+rank | 5.120336| 5.213221| 5.442467| 5.395707| 6.18559| 2.661701|
_Figure: Benchmarking of colRanks() and apply+rank() on integer+100x1000 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,100x1000,benchmark.png)
![](figures/rowRanks,integer,100x1000,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 3.438182| 3.578352| 3.913497| 3.735102| 3.964142| 10.32429|
|1  |colRanks | 3.523410| 3.694825| 4.100440| 3.833762| 4.090536| 10.09443|


|   |expr     |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colRanks | 1.024789| 1.032549| 1.047769| 1.026414| 1.031884| 0.9777361|
_Figure: Benchmarking of colRanks() and rowRanks() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1794325 95.9    3205452 171.2  3205452 171.2
Vcells 3258316 24.9    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1794319 95.9    3205452 171.2  3205452 171.2
Vcells 3308359 25.3    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colRanks   |  4.365359|  4.471179|  4.760749|  4.600181|  4.769086|   7.804488|
|2  |apply+rank | 11.393298| 11.706601| 14.438669| 12.502833| 14.326598| 151.125921|


|   |expr       |      min|       lq|     mean| median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|------:|--------:|--------:|
|1  |colRanks   | 1.000000| 1.000000| 1.000000| 1.0000| 1.000000|  1.00000|
|2  |apply+rank | 2.609934| 2.618236| 3.032857| 2.7179| 3.004056| 19.36398|
_Table: Benchmarking of rowRanks() and apply+rank() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowRanks   |  4.316798|  4.416785|  4.644885|  4.517539|  4.654556|   7.485956|
|2  |apply+rank | 11.390277| 11.609768| 14.274453| 11.965627| 14.431339| 154.942705|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanks   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |apply+rank | 2.638594| 2.628556| 3.073156| 2.648705| 3.100476| 20.69778|
_Figure: Benchmarking of colRanks() and apply+rank() on integer+1000x100 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,1000x100,benchmark.png)
![](figures/rowRanks,integer,1000x100,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 4.316798| 4.416785| 4.644885| 4.517539| 4.654556| 7.485956|
|1  |colRanks | 4.365359| 4.471179| 4.760749| 4.600181| 4.769086| 7.804488|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.011249| 1.012315| 1.024944| 1.018294| 1.024606| 1.042551|
_Figure: Benchmarking of colRanks() and rowRanks() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,integer,1000x100,benchmark.png)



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
Ncells 1794442 95.9    3205452 171.2  3205452 171.2
Vcells 3374608 25.8    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1794427 95.9    3205452 171.2  3205452 171.2
Vcells 3374736 25.8    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colRanks   | 0.009002| 0.0098735| 0.0145376| 0.012951| 0.0155860| 0.039821|
|2  |apply+rank | 0.148396| 0.1528285| 0.1763468| 0.157128| 0.1627695| 0.308455|


|   |expr       |      min|       lq|     mean|  median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colRanks   |  1.00000|  1.00000|  1.00000|  1.0000|  1.00000| 1.000000|
|2  |apply+rank | 16.48478| 15.47865| 12.13038| 12.1325| 10.44331| 7.746039|
_Table: Benchmarking of rowRanks() and apply+rank() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowRanks   | 0.004951| 0.0055720| 0.0067974| 0.006837| 0.0074555| 0.022055|
|2  |apply+rank | 0.149940| 0.1538735| 0.1589584| 0.156513| 0.1608120| 0.267343|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanks   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+rank | 30.28479| 27.61549| 23.38535| 22.89206| 21.56958| 12.12165|
_Figure: Benchmarking of colRanks() and apply+rank() on double+10x10 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,10x10,benchmark.png)
![](figures/rowRanks,double,10x10,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |   min|     lq|     mean| median|      uq|    max|
|:--|:--------|-----:|------:|--------:|------:|-------:|------:|
|2  |rowRanks | 4.951| 5.5720|  6.79735|  6.837|  7.4555| 22.055|
|1  |colRanks | 9.002| 9.8735| 14.53762| 12.951| 15.5860| 39.821|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.818218| 1.771985| 2.138719| 1.894252| 2.090537| 1.805532|
_Figure: Benchmarking of colRanks() and rowRanks() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1794541 95.9    3205452 171.2  3205452 171.2
Vcells 3374666 25.8    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1794535 95.9    3205452 171.2  3205452 171.2
Vcells 3384709 25.9    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colRanks   | 0.359512| 0.380650| 0.4103337| 0.4024695| 0.4361305| 0.537759|
|2  |apply+rank | 1.720710| 1.828243| 2.1004655| 1.9156905| 2.1011595| 7.052387|


|   |expr       |      min|      lq|    mean|  median|       uq|     max|
|:--|:----------|--------:|-------:|-------:|-------:|--------:|-------:|
|1  |colRanks   | 1.000000| 1.00000| 1.00000| 1.00000| 1.000000|  1.0000|
|2  |apply+rank | 4.786238| 4.80295| 5.11892| 4.75984| 4.817731| 13.1144|
_Table: Benchmarking of rowRanks() and apply+rank() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowRanks   | 0.344113| 0.366450| 0.4433284| 0.3989505| 0.4275605| 4.958881|
|2  |apply+rank | 1.709245| 1.815351| 2.0600318| 1.9127975| 2.0758845| 7.345963|


|   |expr       |      min|       lq|    mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |rowRanks   | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |apply+rank | 4.967104| 4.953883| 4.64674| 4.794574| 4.855183| 1.481375|
_Figure: Benchmarking of colRanks() and apply+rank() on double+100x100 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,100x100,benchmark.png)
![](figures/rowRanks,double,100x100,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|     lq|     mean|   median|       uq|      max|
|:--|:--------|-------:|------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 344.113| 366.45| 443.3284| 398.9505| 427.5605| 4958.881|
|1  |colRanks | 359.512| 380.65| 410.3337| 402.4695| 436.1305|  537.759|


|   |expr     |     min|      lq|      mean|   median|       uq|       max|
|:--|:--------|-------:|-------:|---------:|--------:|--------:|---------:|
|2  |rowRanks | 1.00000| 1.00000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colRanks | 1.04475| 1.03875| 0.9255751| 1.008821| 1.020044| 0.1084436|
_Figure: Benchmarking of colRanks() and rowRanks() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1794648 95.9    3205452 171.2  3205452 171.2
Vcells 3375497 25.8    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1794642 95.9    3205452 171.2  3205452 171.2
Vcells 3385540 25.9    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanks   | 0.495008| 0.5169975| 0.5793605| 0.5427115| 0.5814735| 3.054440|
|2  |apply+rank | 1.029744| 1.0834105| 1.2139827| 1.1347305| 1.2081390| 3.869226|


|   |expr       |      min|       lq|     mean|   median|      uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colRanks   | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |apply+rank | 2.080257| 2.095582| 2.095384| 2.090854| 2.07772| 1.266755|
_Table: Benchmarking of rowRanks() and apply+rank() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|     mean|   median|        uq|      max|
|:--|:----------|--------:|---------:|--------:|--------:|---------:|--------:|
|1  |rowRanks   | 0.490912| 0.4984805| 0.541472| 0.528199| 0.5699775| 0.739654|
|2  |apply+rank | 1.036553| 1.0736430| 1.233786| 1.123358| 1.2114020| 3.803115|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanks   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |apply+rank | 2.111484| 2.153831| 2.278578| 2.126771| 2.125351| 5.141749|
_Figure: Benchmarking of colRanks() and apply+rank() on double+1000x10 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,1000x10,benchmark.png)
![](figures/rowRanks,double,1000x10,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 490.912| 498.4805| 541.4720| 528.1990| 569.9775|  739.654|
|1  |colRanks | 495.008| 516.9975| 579.3605| 542.7115| 581.4735| 3054.440|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.008344| 1.037147| 1.069973| 1.027475| 1.020169| 4.129552|
_Figure: Benchmarking of colRanks() and rowRanks() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1794760 95.9    3205452 171.2  3205452 171.2
Vcells 3376476 25.8    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1794754 95.9    3205452 171.2  3205452 171.2
Vcells 3386519 25.9    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|         lq|       mean|     median|        uq|       max|
|:--|:----------|--------:|----------:|----------:|----------:|---------:|---------:|
|1  |colRanks   |  0.24148|  0.2643535|  0.2871042|  0.2819095|  0.308605|  0.400258|
|2  |apply+rank | 11.17381| 12.1971225| 12.8372914| 12.5703380| 13.119843| 16.273464|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+rank | 46.27218| 46.13944| 44.71301| 44.58998| 42.51338| 40.65744|
_Table: Benchmarking of rowRanks() and apply+rank() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|        lq|       mean|     median|        uq|       max|
|:--|:----------|---------:|---------:|----------:|----------:|---------:|---------:|
|1  |rowRanks   |  0.212052|  0.235313|  0.2527218|  0.2517605|  0.266442|  0.295882|
|2  |apply+rank | 11.173158| 12.109190| 12.8237574| 12.5149975| 12.947233| 22.684422|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanks   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+rank | 52.69065| 51.45993| 50.74258| 49.70993| 48.59306| 76.66712|
_Figure: Benchmarking of colRanks() and apply+rank() on double+10x1000 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,10x1000,benchmark.png)
![](figures/rowRanks,double,10x1000,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|   median|      uq|     max|
|:--|:--------|-------:|--------:|--------:|--------:|-------:|-------:|
|2  |rowRanks | 212.052| 235.3130| 252.7218| 251.7605| 266.442| 295.882|
|1  |colRanks | 241.480| 264.3535| 287.1042| 281.9095| 308.605| 400.258|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.138777| 1.123412| 1.136048| 1.119753| 1.158245| 1.352762|
_Figure: Benchmarking of colRanks() and rowRanks() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1794873 95.9    3205452 171.2  3205452 171.2
Vcells 3376557 25.8    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1794861 95.9    3205452 171.2  3205452 171.2
Vcells 3476590 26.6    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colRanks   |  3.520389|  3.754015|  4.072783|  3.892487|  4.150568|   8.937009|
|2  |apply+rank | 17.756305| 19.620453| 23.672341| 21.476239| 24.701094| 167.712289|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |apply+rank | 5.043847| 5.226525| 5.812325| 5.517357| 5.951257| 18.76604|
_Table: Benchmarking of rowRanks() and apply+rank() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|       lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|--------:|---------:|---------:|---------:|----------:|
|1  |rowRanks   |  3.452252|  3.71832|  4.146395|  3.922845|  4.145625|   9.237075|
|2  |apply+rank | 17.435711| 19.53400| 23.509266| 21.338804| 24.601389| 167.560602|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanks   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |apply+rank | 5.050533| 5.253447| 5.669809| 5.439625| 5.934302| 18.14001|
_Figure: Benchmarking of colRanks() and apply+rank() on double+100x1000 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,100x1000,benchmark.png)
![](figures/rowRanks,double,100x1000,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks | 3.520389| 3.754015| 4.072783| 3.892487| 4.150568| 8.937009|
|2  |rowRanks | 3.452252| 3.718320| 4.146395| 3.922845| 4.145625| 9.237075|


|   |expr     |      min|        lq|     mean|   median|        uq|      max|
|:--|:--------|--------:|---------:|--------:|--------:|---------:|--------:|
|1  |colRanks | 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |rowRanks | 0.980645| 0.9904915| 1.018074| 1.007799| 0.9988091| 1.033576|
_Figure: Benchmarking of colRanks() and rowRanks() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1794973 95.9    3205452 171.2  3205452 171.2
Vcells 3377706 25.8    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colRanks = colRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1794967 95.9    3205452 171.2  3205452 171.2
Vcells 3477749 26.6    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowRanks = rowRanks(X, na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1L, 
+     FUN = rank, na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|       lq|     mean|    median|        uq|        max|
|:--|:----------|---------:|--------:|--------:|---------:|---------:|----------:|
|1  |colRanks   |  4.880524|  5.00413|  5.33488|  5.070822|  5.328279|   8.037866|
|2  |apply+rank | 10.170091| 10.60918| 14.91892| 12.198171| 13.281458| 153.932201|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |apply+rank | 2.083811| 2.120085| 2.796487| 2.405561| 2.492636| 19.15088|
_Table: Benchmarking of rowRanks() and apply+rank() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|        lq|      mean|   median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|--------:|---------:|----------:|
|1  |rowRanks   |  4.852017|  4.964664|  5.336747|  5.12056|  5.357568|   8.895107|
|2  |apply+rank | 10.325062| 10.771418| 13.611859| 12.01436| 13.618661| 152.800132|


|   |expr       |      min|       lq|     mean|   median|       uq|    max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|------:|
|1  |rowRanks   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000|
|2  |apply+rank | 2.127994| 2.169617| 2.550591| 2.346299| 2.541948| 17.178|
_Figure: Benchmarking of colRanks() and apply+rank() on double+1000x100 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,1000x100,benchmark.png)
![](figures/rowRanks,double,1000x100,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanks | 4.880524| 5.004130| 5.334880| 5.070822| 5.328279| 8.037866|
|2  |rowRanks | 4.852017| 4.964664| 5.336747| 5.120560| 5.357568| 8.895107|


|   |expr     |      min|        lq|    mean|   median|       uq|     max|
|:--|:--------|--------:|---------:|-------:|--------:|--------:|-------:|
|1  |colRanks | 1.000000| 1.0000000| 1.00000| 1.000000| 1.000000| 1.00000|
|2  |rowRanks | 0.994159| 0.9921134| 1.00035| 1.009809| 1.005497| 1.10665|
_Figure: Benchmarking of colRanks() and rowRanks() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,1000x100,benchmark.png)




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
Total processing time was 39.06 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRanks')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2017-11-04 15:18:54 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>




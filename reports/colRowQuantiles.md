





[matrixStats]: Benchmark report

---------------------------------------



# colQuantiles() and rowQuantiles() benchmarks

This report benchmark the performance of colQuantiles() and rowQuantiles() against alternative methods.

## Alternative methods

* apply() + quantile()


## Data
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
> data <- rmatrices(mode = "double")
```

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  770387 41.2    1442291 77.1  1442291  77.1
Vcells 1096674  8.4    2720218 20.8 46816319 357.2
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles = colQuantiles(X, 
+     probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2, FUN = quantile, probs = probs, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  769520 41.1    1442291 77.1  1442291  77.1
Vcells 1093680  8.4    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowQuantiles = rowQuantiles(X, 
+     probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1, FUN = quantile, probs = probs, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colQuantiles() and apply+quantile() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |      min|        lq|      mean|   median|       uq|      max|
|:--------------|--------:|---------:|---------:|--------:|--------:|--------:|
|colQuantiles   | 0.888551| 0.9086255| 0.9817764| 0.921234| 0.959201| 5.255103|
|apply+quantile | 2.772996| 2.8259015| 2.8987882| 2.850054| 3.029386| 3.116359|


|expr           |      min|       lq|     mean|   median|       uq|       max|
|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|colQuantiles   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|apply+quantile | 3.120807| 3.110084| 2.952595| 3.093735| 3.158238| 0.5930158|
_Table: Benchmarking of rowQuantiles() and apply+quantile() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |      min|        lq|      mean|   median|        uq|      max|
|:--------------|--------:|---------:|---------:|--------:|---------:|--------:|
|rowQuantiles   | 0.883392| 0.9092055| 0.9396079| 0.919014| 0.9601615| 1.659382|
|apply+quantile | 2.781655| 2.8310885| 2.9550906| 2.858875| 3.0465500| 7.373580|


|expr           |      min|       lq|     mean|   median|       uq|     max|
|:--------------|--------:|--------:|--------:|--------:|--------:|-------:|
|rowQuantiles   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|apply+quantile | 3.148834| 3.113805| 3.145025| 3.110807| 3.172956| 4.44357|
_Figure: Benchmarking of colQuantiles() and apply+quantile() on 10x10 data  as well as rowQuantiles() and apply+quantile() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles,10x10,benchmark.png)
![](figures/rowQuantiles,10x10,benchmark.png)
_Table: Benchmarking of colQuantiles() and rowQuantiles() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |     min|       lq|     mean|  median|       uq|      max|
|:--|:------------|-------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowQuantiles | 883.392| 909.2055| 939.6079| 919.014| 960.1615| 1659.382|
|1  |colQuantiles | 888.551| 908.6255| 981.7764| 921.234| 959.2010| 5255.103|


|   |expr         |     min|        lq|     mean|   median|        uq|      max|
|:--|:------------|-------:|---------:|--------:|--------:|---------:|--------:|
|2  |rowQuantiles | 1.00000| 1.0000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |colQuantiles | 1.00584| 0.9993621| 1.044879| 1.002416| 0.9989996| 3.166904|
_Figure: Benchmarking of colQuantiles() and rowQuantiles() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_vs_rowQuantiles,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  770222 41.2    1442291 77.1  1442291  77.1
Vcells 1095850  8.4    2720218 20.8 46816319 357.2
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles = colQuantiles(X, 
+     probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2, FUN = quantile, probs = probs, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  770216 41.2    1442291 77.1  1442291  77.1
Vcells 1105893  8.5    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowQuantiles = rowQuantiles(X, 
+     probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1, FUN = quantile, probs = probs, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colQuantiles() and apply+quantile() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |      min|        lq|      mean|    median|       uq|      max|
|:--------------|--------:|---------:|---------:|---------:|--------:|--------:|
|colQuantiles   |  8.09346|  8.205637|  8.535374|  8.268578|  8.36565| 14.29052|
|apply+quantile | 29.51725| 29.760121| 30.767582| 29.893019| 30.04514| 47.19586|


|expr           |     min|      lq|     mean|   median|       uq|    max|
|:--------------|-------:|-------:|--------:|--------:|--------:|------:|
|colQuantiles   | 1.00000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000|
|apply+quantile | 3.64705| 3.62679| 3.604714| 3.615255| 3.591489| 3.3026|
_Table: Benchmarking of rowQuantiles() and apply+quantile() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |      min|        lq|      mean|    median|        uq|      max|
|:--------------|--------:|---------:|---------:|---------:|---------:|--------:|
|rowQuantiles   |  8.14215|  8.251245|  8.692956|  8.331255|  8.411148| 14.63198|
|apply+quantile | 29.58026| 29.766252| 30.493837| 29.924874| 30.006248| 36.01958|


|expr           |      min|       lq|     mean|  median|       uq|      max|
|:--------------|--------:|--------:|--------:|-------:|--------:|--------:|
|rowQuantiles   | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|apply+quantile | 3.632979| 3.607486| 3.507879| 3.59188| 3.567438| 2.461703|
_Figure: Benchmarking of colQuantiles() and apply+quantile() on 100x100 data  as well as rowQuantiles() and apply+quantile() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles,100x100,benchmark.png)
![](figures/rowQuantiles,100x100,benchmark.png)
_Table: Benchmarking of colQuantiles() and rowQuantiles() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |     min|       lq|     mean|   median|       uq|      max|
|:------------|-------:|--------:|--------:|--------:|--------:|--------:|
|colQuantiles | 8.09346| 8.205637| 8.535374| 8.268578| 8.365650| 14.29052|
|rowQuantiles | 8.14215| 8.251245| 8.692956| 8.331255| 8.411148| 14.63198|


|expr         |      min|       lq|     mean|  median|       uq|      max|
|:------------|--------:|--------:|--------:|-------:|--------:|--------:|
|colQuantiles | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|rowQuantiles | 1.006016| 1.005558| 1.018462| 1.00758| 1.005439| 1.023894|
_Figure: Benchmarking of colQuantiles() and rowQuantiles() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_vs_rowQuantiles,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  770256 41.2    1442291 77.1  1442291  77.1
Vcells 1096079  8.4    2720218 20.8 46816319 357.2
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles = colQuantiles(X, 
+     probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2, FUN = quantile, probs = probs, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  770250 41.2    1442291 77.1  1442291  77.1
Vcells 1106122  8.5    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowQuantiles = rowQuantiles(X, 
+     probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1, FUN = quantile, probs = probs, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colQuantiles() and apply+quantile() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |      min|       lq|     mean|   median|       uq|      max|
|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colQuantiles   | 4.141600| 4.168174| 4.460424| 4.186934| 4.215823| 8.884884|
|apply+quantile | 4.978337| 5.018376| 5.225226| 5.045902| 5.074835| 9.578314|


|expr           |      min|       lq|     mean|   median|       uq|      max|
|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colQuantiles   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|apply+quantile | 1.202032| 1.203975| 1.171464| 1.205155| 1.203759| 1.078046|
_Table: Benchmarking of rowQuantiles() and apply+quantile() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |      min|       lq|     mean|   median|       uq|      max|
|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowQuantiles   | 4.158637| 4.200155| 4.575905| 4.216571| 4.234570| 8.754129|
|apply+quantile | 4.969848| 5.020007| 5.133714| 5.044792| 5.070836| 9.503375|


|expr           |      min|       lq|     mean|   median|       uq|      max|
|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowQuantiles   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|apply+quantile | 1.195067| 1.195196| 1.121901| 1.196421| 1.197485| 1.085588|
_Figure: Benchmarking of colQuantiles() and apply+quantile() on 1000x10 data  as well as rowQuantiles() and apply+quantile() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles,1000x10,benchmark.png)
![](figures/rowQuantiles,1000x10,benchmark.png)
_Table: Benchmarking of colQuantiles() and rowQuantiles() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colQuantiles | 4.141600| 4.168174| 4.460424| 4.186934| 4.215823| 8.884884|
|rowQuantiles | 4.158637| 4.200155| 4.575905| 4.216571| 4.234570| 8.754129|


|expr         |      min|       lq|    mean|   median|       uq|       max|
|:------------|--------:|--------:|-------:|--------:|--------:|---------:|
|colQuantiles | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|
|rowQuantiles | 1.004114| 1.007672| 1.02589| 1.007079| 1.004447| 0.9852834|
_Figure: Benchmarking of colQuantiles() and rowQuantiles() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_vs_rowQuantiles,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  770293 41.2    1442291 77.1  1442291  77.1
Vcells 1096693  8.4    2720218 20.8 46816319 357.2
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles = colQuantiles(X, 
+     probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2, FUN = quantile, probs = probs, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  770287 41.2    1442291 77.1  1442291  77.1
Vcells 1106736  8.5    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowQuantiles = rowQuantiles(X, 
+     probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1, FUN = quantile, probs = probs, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colQuantiles() and apply+quantile() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |       min|        lq|      mean|    median|        uq|       max|
|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|colQuantiles   |  43.50959|  44.27685|  46.33411|  44.83797|  48.45468|  55.91622|
|apply+quantile | 277.25643| 281.50986| 288.94594| 284.60838| 289.55664| 446.58339|


|expr           |      min|       lq|     mean|   median|       uq|      max|
|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colQuantiles   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|apply+quantile | 6.372306| 6.357947| 6.236139| 6.347485| 5.975824| 7.986653|
_Table: Benchmarking of rowQuantiles() and apply+quantile() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |       min|        lq|      mean|    median|        uq|       max|
|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|rowQuantiles   |  43.43187|  44.23141|  45.91831|  44.52384|  45.43073|  56.80565|
|apply+quantile | 277.39996| 281.51884| 287.60421| 284.22570| 289.14658| 446.32683|


|expr           |      min|       lq|     mean|   median|       uq|      max|
|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowQuantiles   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|apply+quantile | 6.387013| 6.364681| 6.263389| 6.383675| 6.364559| 7.857086|
_Figure: Benchmarking of colQuantiles() and apply+quantile() on 10x1000 data  as well as rowQuantiles() and apply+quantile() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles,10x1000,benchmark.png)
![](figures/rowQuantiles,10x1000,benchmark.png)
_Table: Benchmarking of colQuantiles() and rowQuantiles() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowQuantiles | 43.43187| 44.23141| 45.91831| 44.52384| 45.43073| 56.80565|
|1  |colQuantiles | 43.50959| 44.27685| 46.33411| 44.83797| 48.45468| 55.91622|


|   |expr         |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowQuantiles | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colQuantiles | 1.001789| 1.001027| 1.009055| 1.007056| 1.066562| 0.9843426|
_Figure: Benchmarking of colQuantiles() and rowQuantiles() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_vs_rowQuantiles,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  770331 41.2    1442291 77.1  1442291  77.1
Vcells 1097085  8.4    2720218 20.8 46816319 357.2
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles = colQuantiles(X, 
+     probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2, FUN = quantile, probs = probs, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  770325 41.2    1442291 77.1  1442291  77.1
Vcells 1197128  9.2    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowQuantiles = rowQuantiles(X, 
+     probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1, FUN = quantile, probs = probs, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colQuantiles() and apply+quantile() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |       min|        lq|      mean|    median|        uq|     max|
|:--------------|---------:|---------:|---------:|---------:|---------:|-------:|
|colQuantiles   |  77.02911|  83.62295|  95.01443|  84.56395|  89.25046| 235.023|
|apply+quantile | 301.27587| 303.64221| 311.32267| 307.06085| 310.71372| 462.866|


|expr           |      min|       lq|     mean|   median|       uq|      max|
|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colQuantiles   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|apply+quantile | 3.911195| 3.631087| 3.276583| 3.631108| 3.481368| 1.969449|
_Table: Benchmarking of rowQuantiles() and apply+quantile() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |       min|        lq|      mean|    median|        uq|      max|
|:--------------|---------:|---------:|---------:|---------:|---------:|--------:|
|rowQuantiles   |  78.20429|  84.18453|  97.46181|  85.41619|  91.58511| 240.4049|
|apply+quantile | 303.45274| 305.84165| 314.37258| 310.12239| 312.43004| 456.7927|


|expr           |      min|       lq|     mean|   median|       uq|      max|
|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowQuantiles   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|apply+quantile | 3.880257| 3.632991| 3.225598| 3.630721| 3.411363| 1.900097|
_Figure: Benchmarking of colQuantiles() and apply+quantile() on 100x1000 data  as well as rowQuantiles() and apply+quantile() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles,100x1000,benchmark.png)
![](figures/rowQuantiles,100x1000,benchmark.png)
_Table: Benchmarking of colQuantiles() and rowQuantiles() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colQuantiles | 77.02911| 83.62295| 95.01443| 84.56395| 89.25046| 235.0230|
|rowQuantiles | 78.20429| 84.18453| 97.46181| 85.41619| 91.58511| 240.4049|


|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colQuantiles | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowQuantiles | 1.015256| 1.006716| 1.025758| 1.010078| 1.026158| 1.022899|
_Figure: Benchmarking of colQuantiles() and rowQuantiles() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_vs_rowQuantiles,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  770355 41.2    1442291 77.1  1442291  77.1
Vcells 1097563  8.4    2720218 20.8 46816319 357.2
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles = colQuantiles(X, 
+     probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2, FUN = quantile, probs = probs, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  770358 41.2    1442291 77.1  1442291  77.1
Vcells 1197621  9.2    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowQuantiles = rowQuantiles(X, 
+     probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1, FUN = quantile, probs = probs, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colQuantiles() and apply+quantile() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |      min|       lq|     mean|   median|       uq|      max|
|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colQuantiles   | 37.95913| 42.40358| 46.97868| 42.60365| 45.64240| 177.4728|
|apply+quantile | 49.67708| 49.91360| 54.64457| 50.18820| 54.25985| 185.1301|


|expr           |      min|       lq|     mean|   median|       uq|      max|
|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colQuantiles   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|apply+quantile | 1.308699| 1.177108| 1.163178| 1.178026| 1.188804| 1.043146|
_Table: Benchmarking of rowQuantiles() and apply+quantile() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |      min|       lq|     mean|   median|       uq|      max|
|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowQuantiles   | 38.47896| 42.91029| 50.34063| 43.09734| 46.47058| 179.3052|
|apply+quantile | 50.16293| 50.46067| 53.79843| 50.73512| 54.76629| 184.7332|


|expr           |      min|       lq|     mean|   median|       uq|      max|
|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowQuantiles   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|apply+quantile | 1.303646| 1.175957| 1.068688| 1.177222| 1.178515| 1.030272|
_Figure: Benchmarking of colQuantiles() and apply+quantile() on 1000x100 data  as well as rowQuantiles() and apply+quantile() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles,1000x100,benchmark.png)
![](figures/rowQuantiles,1000x100,benchmark.png)
_Table: Benchmarking of colQuantiles() and rowQuantiles() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colQuantiles | 37.95913| 42.40358| 46.97868| 42.60365| 45.64240| 177.4728|
|rowQuantiles | 38.47896| 42.91029| 50.34063| 43.09734| 46.47058| 179.3052|


|expr         |      min|      lq|     mean|   median|       uq|      max|
|:------------|--------:|-------:|--------:|--------:|--------:|--------:|
|colQuantiles | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowQuantiles | 1.013694| 1.01195| 1.071563| 1.011588| 1.018145| 1.010325|
_Figure: Benchmarking of colQuantiles() and rowQuantiles() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_vs_rowQuantiles,1000x100,benchmark.png)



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
Total processing time was 3.18 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colQuantiles')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-10-27 11:50:38 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABI1BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0GBvkHB/gfH+AgIN8hId4iIt0kJNslJdomJtk+PsE/P8BAQL9yco10dIt1dYp2dol9fYJ/f4CAgH+Dg3yVlWqWlmmYmGeZmWacnGOdnWKenmGfn2CgoF+hoV6iol3l5Rrm5hno6Bfy8g3z8wz39wj4+Af5+Qb//wAmJPJOAAAAYXRSTlMAAQMGBwgJCgsMDiUmKD4/QFlaXF1eY2RmaGprbJ+goaWqrK2vsbu8vsTGx8jh5OXm5/Lz+vv/////////////////////////////////////////////////////////hU9TewAAATpJREFUOI29k9daAjEQhYNuUxewgBV7w4KiyFlQFBbsvRdEdt//KZzwLWy2oFf6XyU5J9/MZCaM/TNqNB6Pyt1UJZXOg8inU0qYnsyiw1YyIMtzXCiYtZpZ4KtZX6D+TTos39dton5Xps2GJuo9y3T72rIdrCsDWIoIhgm68mYLPNPBmKtrO8C57eEUyKodQwI4tLyG5gEw3DEs+AJwnoD5ti7lsN/wGxpF5Hodgw6Yft22S4DuGAaB46BBqONXQ3gIKmPgpyQ/i9htJ8nLfPUbHoUy2QhQanr1L89DaTQKZ17DCbDtPjUbp5RfRP2BDkaFbkao3cal2+4Lavei2G7Wt84H5vaDy+83R7RZU5kHaaY1cpVqtWLw1bTE/CQy7tBmhgIyoUyttsZ+b2UydOw5sh6L6V0/zl/xDYw9kI6Afx8rAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>




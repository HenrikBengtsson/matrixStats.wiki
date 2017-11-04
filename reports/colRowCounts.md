





[matrixStats]: Benchmark report

---------------------------------------



# colCounts() and rowCounts() benchmarks

This report benchmark the performance of colCounts() and rowCounts() against alternative methods.

## Alternative methods

* colSums() and rowSums()
* apply() + sum()



## Data type "logical"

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

#### 10x10 matrix


```r
> X <- data[["10x10"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on logical+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCounts | 0.002826| 0.0032800| 0.0060806| 0.0038610| 0.004267| 0.214042|
|2  |colSums   | 0.004923| 0.0055210| 0.0061046| 0.0058950| 0.006357| 0.018822|
|3  |apply+sum | 0.028334| 0.0300115| 0.0318958| 0.0307535| 0.031691| 0.082601|


|   |expr      |       min|       lq|     mean|   median|       uq|       max|
|:--|:---------|---------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts |  1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colSums   |  1.742038| 1.683232| 1.003950| 1.526806| 1.489805| 0.0879360|
|3  |apply+sum | 10.026185| 9.149848| 5.245545| 7.965165| 7.426998| 0.3859102|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.002791| 0.0031590| 0.0058175| 0.0036255| 0.0039870| 0.225408|
|2  |rowSums   | 0.004345| 0.0048165| 0.0053616| 0.0052855| 0.0056015| 0.013380|
|3  |apply+sum | 0.028335| 0.0294205| 0.0313422| 0.0299065| 0.0307175| 0.102356|


|   |expr      |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowCounts |  1.00000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowSums   |  1.55679| 1.524691| 0.9216244| 1.457868| 1.404941| 0.0593590|
|3  |apply+sum | 10.15228| 9.313232| 5.3875685| 8.248931| 7.704414| 0.4540921|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+10x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,10x10,benchmark.png)
![](figures/rowCounts,logical,10x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |   min|    lq|    mean| median|    uq|     max|
|:--|:---------|-----:|-----:|-------:|------:|-----:|-------:|
|2  |rowCounts | 2.791| 3.159| 5.81750| 3.6255| 3.987| 225.408|
|1  |colCounts | 2.826| 3.280| 6.08055| 3.8610| 4.267| 214.042|


|   |expr      |     min|       lq|     mean|   median|       uq|       max|
|:--|:---------|-------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowCounts | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCounts | 1.01254| 1.038303| 1.045217| 1.064957| 1.070228| 0.9495759|
_Figure: Benchmarking of colCounts() and rowCounts() on logical+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,logical,10x10,benchmark.png)

#### 100x100 matrix


```r
> X <- data[["100x100"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on logical+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |colSums   | 0.036913| 0.0419375| 0.0448293| 0.0451845| 0.0474875| 0.065630|
|1  |colCounts | 0.047959| 0.0511370| 0.0531402| 0.0526480| 0.0542405| 0.070991|
|3  |apply+sum | 0.263252| 0.2790270| 0.2888633| 0.2852760| 0.2952860| 0.406483|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colSums   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCounts | 1.299244| 1.219362| 1.185390| 1.165178| 1.142206| 1.081685|
|3  |apply+sum | 7.131688| 6.653401| 6.443631| 6.313581| 6.218184| 6.193555|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.053159| 0.0551400| 0.0582985| 0.0562330| 0.0585160| 0.085303|
|2  |rowSums   | 0.057070| 0.0582210| 0.0614792| 0.0595625| 0.0622790| 0.112696|
|3  |apply+sum | 0.269716| 0.2802735| 0.2974764| 0.2907725| 0.3009505| 0.566099|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums   | 1.073572| 1.055876| 1.054558| 1.059209| 1.064307| 1.321126|
|3  |apply+sum | 5.073760| 5.082943| 5.102641| 5.170852| 5.143046| 6.636332|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+100x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,100x100,benchmark.png)
![](figures/rowCounts,logical,100x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|     lq|     mean| median|      uq|    max|
|:--|:---------|------:|------:|--------:|------:|-------:|------:|
|1  |colCounts | 47.959| 51.137| 53.14016| 52.648| 54.2405| 70.991|
|2  |rowCounts | 53.159| 55.140| 58.29852| 56.233| 58.5160| 85.303|


|   |expr      |      min|      lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.108426| 1.07828| 1.097071| 1.068094| 1.078825| 1.201603|
_Figure: Benchmarking of colCounts() and rowCounts() on logical+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,logical,100x100,benchmark.png)

#### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on logical+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |colSums   | 0.038425| 0.0404125| 0.0418429| 0.0413805| 0.042499| 0.061489|
|1  |colCounts | 0.049223| 0.0516385| 0.0537571| 0.0531545| 0.054493| 0.074345|
|3  |apply+sum | 0.138058| 0.1424640| 0.1490231| 0.1497635| 0.151846| 0.207482|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colSums   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCounts | 1.281015| 1.277785| 1.284736| 1.284530| 1.282218| 1.209078|
|3  |apply+sum | 3.592921| 3.525246| 3.561492| 3.619181| 3.572931| 3.374295|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowSums   | 0.055962| 0.0580075| 0.0600334| 0.0593880| 0.0611670| 0.082202|
|1  |rowCounts | 0.060047| 0.0626105| 0.0647094| 0.0640355| 0.0658410| 0.085437|
|3  |apply+sum | 0.139203| 0.1450860| 0.1508017| 0.1499390| 0.1537965| 0.215073|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowSums   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowCounts | 1.072996| 1.079352| 1.077889| 1.078257| 1.076414| 1.039354|
|3  |apply+sum | 2.487456| 2.501159| 2.511961| 2.524736| 2.514371| 2.616396|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+1000x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,1000x10,benchmark.png)
![](figures/rowCounts,logical,1000x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|     uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|------:|------:|
|1  |colCounts | 49.223| 51.6385| 53.75707| 53.1545| 54.493| 74.345|
|2  |rowCounts | 60.047| 62.6105| 64.70941| 64.0355| 65.841| 85.437|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.219897| 1.212477| 1.203738| 1.204705| 1.208247| 1.149196|
_Figure: Benchmarking of colCounts() and rowCounts() on logical+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,logical,1000x10,benchmark.png)

#### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on logical+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|--------:|---------:|--------:|
|2  |colSums   | 0.033431| 0.037340| 0.0400251| 0.038586| 0.0403475| 0.077156|
|1  |colCounts | 0.052912| 0.058872| 0.0621848| 0.060865| 0.0638185| 0.090082|
|3  |apply+sum | 1.477911| 1.531576| 1.6180800| 1.559031| 1.6274555| 3.568711|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |colSums   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |colCounts |  1.582723|  1.576647|  1.553647|  1.577386|  1.581721|  1.167531|
|3  |apply+sum | 44.207801| 41.017033| 40.426663| 40.404071| 40.335969| 46.253188|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCounts | 0.047083| 0.0531830| 0.0568534| 0.055576| 0.0595115| 0.077349|
|2  |rowSums   | 0.049071| 0.0552905| 0.0603003| 0.059297| 0.0635985| 0.087822|
|3  |apply+sum | 1.353257| 1.5120020| 1.6266395| 1.570415| 1.6649480| 3.431330|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |rowSums   |  1.042223|  1.039627|  1.060627|  1.066953|  1.068676|  1.135399|
|3  |apply+sum | 28.741945| 28.430175| 28.611110| 28.257080| 27.976912| 44.361660|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+10x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,10x1000,benchmark.png)
![](figures/rowCounts,logical,10x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|     lq|     mean| median|      uq|    max|
|:--|:---------|------:|------:|--------:|------:|-------:|------:|
|2  |rowCounts | 47.083| 53.183| 56.85342| 55.576| 59.5115| 77.349|
|1  |colCounts | 52.912| 58.872| 62.18484| 60.865| 63.8185| 90.082|


|   |expr      |      min|      lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowCounts | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCounts | 1.123803| 1.10697| 1.093775| 1.095167| 1.072373| 1.164618|
_Figure: Benchmarking of colCounts() and rowCounts() on logical+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,logical,10x1000,benchmark.png)

#### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on logical+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |colSums   | 0.274881| 0.294560| 0.3175812| 0.3153990| 0.3383995| 0.434073|
|1  |colCounts | 0.409053| 0.435440| 0.4596418| 0.4518725| 0.4813680| 0.594038|
|3  |apply+sum | 2.165411| 2.296057| 2.7852383| 2.4592690| 2.6040055| 7.686802|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colSums   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |colCounts | 1.488109| 1.478273| 1.447321| 1.432701| 1.422484|  1.368521|
|3  |apply+sum | 7.877631| 7.794870| 8.770161| 7.797327| 7.695063| 17.708547|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|        max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|----------:|
|2  |rowSums   | 0.430099| 0.4668080| 0.6157676| 0.504168| 0.5280705|   6.816000|
|1  |rowCounts | 0.434804| 0.4776385| 0.5161732| 0.504731| 0.5332865|   0.973079|
|3  |apply+sum | 2.151920| 2.4004785| 3.9350737| 2.587122| 2.7189650| 117.824215|


|   |expr      |      min|       lq|      mean|   median|       uq|        max|
|:--|:---------|--------:|--------:|---------:|--------:|--------:|----------:|
|2  |rowSums   | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000|  1.0000000|
|1  |rowCounts | 1.010939| 1.023201| 0.8382598| 1.001117| 1.009877|  0.1427639|
|3  |apply+sum | 5.003313| 5.142325| 6.3905180| 5.131468| 5.148867| 17.2864165|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+100x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,100x1000,benchmark.png)
![](figures/rowCounts,logical,100x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|   median|       uq|     max|
|:--|:---------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCounts | 409.053| 435.4400| 459.6418| 451.8725| 481.3680| 594.038|
|2  |rowCounts | 434.804| 477.6385| 516.1732| 504.7310| 533.2865| 973.079|


|   |expr      |      min|      lq|    mean|   median|       uq|      max|
|:--|:---------|--------:|-------:|-------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.00000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.062953| 1.09691| 1.12299| 1.116977| 1.107856| 1.638075|
_Figure: Benchmarking of colCounts() and rowCounts() on logical+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,logical,100x1000,benchmark.png)

#### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on logical+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |colSums   | 0.281615| 0.3185290| 0.4025268| 0.3466470| 0.3644685| 3.829025|
|1  |colCounts | 0.401504| 0.4369655| 0.4727822| 0.4776805| 0.5013610| 0.571590|
|3  |apply+sum | 1.041296| 1.1887615| 1.4599786| 1.2999145| 1.3866305| 5.456302|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colSums   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCounts | 1.425720| 1.371823| 1.174536| 1.378003| 1.375595| 0.1492782|
|3  |apply+sum | 3.697587| 3.732035| 3.627034| 3.749966| 3.804528| 1.4249847|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.469818| 0.5010495| 0.5290678| 0.5261045| 0.5544775| 0.649293|
|2  |rowSums   | 0.463479| 0.5005790| 0.5283582| 0.5300405| 0.5503510| 0.644653|
|3  |apply+sum | 1.127328| 1.2482845| 1.5194192| 1.3231950| 1.4445970| 4.173055|


|   |expr      |       min|       lq|      mean|   median|        uq|       max|
|:--|:---------|---------:|--------:|---------:|--------:|---------:|---------:|
|1  |rowCounts | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowSums   | 0.9865075| 0.999061| 0.9986587| 1.007481| 0.9925579| 0.9928538|
|3  |apply+sum | 2.3994994| 2.491340| 2.8718796| 2.515080| 2.6053302| 6.4270753|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+1000x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,1000x100,benchmark.png)
![](figures/rowCounts,logical,1000x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|   median|       uq|     max|
|:--|:---------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCounts | 401.504| 436.9655| 472.7822| 477.6805| 501.3610| 571.590|
|2  |rowCounts | 469.818| 501.0495| 529.0679| 526.1045| 554.4775| 649.293|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.170145| 1.146657| 1.119052| 1.101373| 1.105945| 1.135942|
_Figure: Benchmarking of colCounts() and rowCounts() on logical+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,logical,1000x100,benchmark.png)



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

#### 10x10 matrix


```r
> X <- data[["10x10"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.002811| 0.0032340| 0.0039102| 0.0038150| 0.0041930| 0.017893|
|2  |colSums   | 0.004759| 0.0055290| 0.0061620| 0.0058400| 0.0064035| 0.018906|
|3  |apply+sum | 0.028495| 0.0298345| 0.0323675| 0.0308665| 0.0324045| 0.110739|


|   |expr      |       min|       lq|     mean|   median|       uq|      max|
|:--|:---------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts |  1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colSums   |  1.692992| 1.709647| 1.575870| 1.530800| 1.527188| 1.056614|
|3  |apply+sum | 10.136962| 9.225263| 8.277741| 8.090826| 7.728237| 6.188957|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.002800| 0.0031260| 0.0037065| 0.0036035| 0.0040170| 0.014915|
|2  |rowSums   | 0.004339| 0.0048475| 0.0053063| 0.0052535| 0.0055690| 0.012942|
|3  |apply+sum | 0.028129| 0.0295205| 0.0310843| 0.0299805| 0.0306925| 0.082096|


|   |expr      |       min|       lq|     mean|   median|       uq|       max|
|:--|:---------|---------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts |  1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowSums   |  1.549643| 1.550704| 1.431625| 1.457888| 1.386358| 0.8677171|
|3  |apply+sum | 10.046071| 9.443538| 8.386469| 8.319828| 7.640652| 5.5042575|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+10x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,10x10,benchmark.png)
![](figures/rowCounts,integer,10x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |   min|    lq|    mean| median|    uq|    max|
|:--|:---------|-----:|-----:|-------:|------:|-----:|------:|
|2  |rowCounts | 2.800| 3.126| 3.70648| 3.6035| 4.017| 14.915|
|1  |colCounts | 2.811| 3.234| 3.91019| 3.8150| 4.193| 17.893|


|   |expr      |      min|       lq|    mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|-------:|--------:|--------:|--------:|
|2  |rowCounts | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|1  |colCounts | 1.003929| 1.034549| 1.05496| 1.058693| 1.043814| 1.199665|
_Figure: Benchmarking of colCounts() and rowCounts() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,integer,10x10,benchmark.png)

#### 100x100 matrix


```r
> X <- data[["100x100"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.012004| 0.0130345| 0.0144252| 0.0136775| 0.0146975| 0.031022|
|2  |colSums   | 0.037952| 0.0395755| 0.0424866| 0.0408050| 0.0433135| 0.061871|
|3  |apply+sum | 0.268020| 0.2770080| 0.2990464| 0.2835400| 0.3157400| 0.459285|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |colSums   |  3.161613|  3.036212|  2.945299|  2.983367|  2.946998|  1.994423|
|3  |apply+sum | 22.327558| 21.251908| 20.730806| 20.730397| 21.482565| 14.805138|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.014219| 0.0148615| 0.0157252| 0.0153500| 0.0158520| 0.030091|
|2  |rowSums   | 0.057100| 0.0577970| 0.0595921| 0.0587985| 0.0604305| 0.080943|
|3  |apply+sum | 0.265951| 0.2701755| 0.2829745| 0.2800300| 0.2864595| 0.380381|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |rowSums   |  4.015754|  3.889042|  3.789596|  3.830521|  3.812169|  2.689941|
|3  |apply+sum | 18.703917| 18.179558| 17.994981| 18.242997| 18.070874| 12.641022|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+100x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,100x100,benchmark.png)
![](figures/rowCounts,integer,100x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCounts | 12.004| 13.0345| 14.42522| 13.6775| 14.6975| 31.022|
|2  |rowCounts | 14.219| 14.8615| 15.72519| 15.3500| 15.8520| 30.091|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.184522| 1.140167| 1.090118| 1.122281| 1.078551| 0.969989|
_Figure: Benchmarking of colCounts() and rowCounts() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,integer,100x100,benchmark.png)

#### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.010670| 0.0113880| 0.0122802| 0.0121935| 0.0125685| 0.030614|
|2  |colSums   | 0.038845| 0.0403185| 0.0419252| 0.0414080| 0.0421405| 0.061992|
|3  |apply+sum | 0.138468| 0.1431870| 0.1483849| 0.1476800| 0.1509390| 0.206230|


|   |expr      |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|2  |colSums   |  3.640581|  3.540437|  3.414057|  3.395908|  3.352866| 2.024956|
|3  |apply+sum | 12.977320| 12.573498| 12.083299| 12.111371| 12.009309| 6.736460|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCounts | 0.014513| 0.0153485| 0.0161117| 0.015867| 0.0165175| 0.030054|
|2  |rowSums   | 0.056879| 0.0583080| 0.0602185| 0.059646| 0.0607105| 0.080571|
|3  |apply+sum | 0.138836| 0.1446685| 0.1500409| 0.149747| 0.1524530| 0.203886|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums   | 3.919176| 3.798938| 3.737567| 3.759123| 3.675526| 2.680874|
|3  |apply+sum | 9.566320| 9.425579| 9.312553| 9.437638| 9.229787| 6.783989|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+1000x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,1000x10,benchmark.png)
![](figures/rowCounts,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCounts | 10.670| 11.3880| 12.28016| 12.1935| 12.5685| 30.614|
|2  |rowCounts | 14.513| 15.3485| 16.11168| 15.8670| 16.5175| 30.054|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts | 1.360169| 1.347778| 1.312009| 1.301267| 1.314198| 0.9817077|
_Figure: Benchmarking of colCounts() and rowCounts() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,integer,1000x10,benchmark.png)

#### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.012076| 0.013206| 0.0151370| 0.0139670| 0.0155080| 0.045388|
|2  |colSums   | 0.034659| 0.036416| 0.0388518| 0.0376165| 0.0396545| 0.079228|
|3  |apply+sum | 1.409991| 1.480638| 1.5612048| 1.5170015| 1.5609560| 3.357462|


|   |expr      |        min|         lq|       mean|     median|         uq|       max|
|:--|:---------|----------:|----------:|----------:|----------:|----------:|---------:|
|1  |colCounts |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|  1.000000|
|2  |colSums   |   2.870073|   2.757535|   2.566672|   2.693241|   2.557035|  1.745572|
|3  |apply+sum | 116.759771| 112.118545| 103.137983| 108.613267| 100.654888| 73.972460|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCounts | 0.013053| 0.0141595| 0.0160042| 0.015047| 0.0160770| 0.030411|
|2  |rowSums   | 0.050611| 0.0540305| 0.0575644| 0.056266| 0.0602105| 0.078420|
|3  |apply+sum | 1.349550| 1.4349875| 1.5501446| 1.532005| 1.5647505| 3.290134|


|   |expr      |        min|         lq|      mean|    median|        uq|        max|
|:--|:---------|----------:|----------:|---------:|---------:|---------:|----------:|
|1  |rowCounts |   1.000000|   1.000000|  1.000000|   1.00000|  1.000000|   1.000000|
|2  |rowSums   |   3.877346|   3.815848|  3.596822|   3.73935|  3.745133|   2.578672|
|3  |apply+sum | 103.390025| 101.344504| 96.858433| 101.81465| 97.328513| 108.188945|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+10x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,10x1000,benchmark.png)
![](figures/rowCounts,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean| median|     uq|    max|
|:--|:---------|------:|-------:|--------:|------:|------:|------:|
|1  |colCounts | 12.076| 13.2060| 15.13705| 13.967| 15.508| 45.388|
|2  |rowCounts | 13.053| 14.1595| 16.00423| 15.047| 16.077| 30.411|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts | 1.080904| 1.072202| 1.057289| 1.077325| 1.036691| 0.6700229|
_Figure: Benchmarking of colCounts() and rowCounts() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,integer,10x1000,benchmark.png)

#### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |colCounts | 0.085439| 0.0921185| 0.1016908| 0.098335| 0.108343| 0.161382|
|2  |colSums   | 0.289141| 0.3130585| 0.3339072| 0.334134| 0.348495| 0.424283|
|3  |apply+sum | 2.257114| 2.3903865| 2.8969296| 2.561207| 2.670618| 8.416844|


|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCounts |  1.00000|  1.000000|  1.000000|  1.000000|  1.00000|  1.00000|
|2  |colSums   |  3.38418|  3.398433|  3.283554|  3.397915|  3.21659|  2.62906|
|3  |apply+sum | 26.41784| 25.949039| 28.487622| 26.045731| 24.64966| 52.15479|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCounts | 0.095162| 0.1023550| 0.1125323| 0.1130835| 0.118022| 0.172792|
|2  |rowSums   | 0.442302| 0.4718225| 0.5564058| 0.5052690| 0.530034| 5.432154|
|3  |apply+sum | 2.192498| 2.3483955| 2.7989231| 2.5290765| 2.685795| 7.643578|


|   |expr      |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |rowSums   |  4.647885|  4.609667|  4.944408|  4.468105|  4.490976| 31.43753|
|3  |apply+sum | 23.039638| 22.943632| 24.872167| 22.364682| 22.756732| 44.23572|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+100x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,100x1000,benchmark.png)
![](figures/rowCounts,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|       lq|     mean|   median|      uq|     max|
|:--|:---------|------:|--------:|--------:|--------:|-------:|-------:|
|1  |colCounts | 85.439|  92.1185| 101.6908|  98.3350| 108.343| 161.382|
|2  |rowCounts | 95.162| 102.3550| 112.5323| 113.0835| 118.022| 172.792|


|   |expr      |    min|       lq|     mean|   median|       uq|      max|
|:--|:---------|------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.0000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.1138| 1.111123| 1.106613| 1.149982| 1.089337| 1.070702|
_Figure: Benchmarking of colCounts() and rowCounts() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,integer,100x1000,benchmark.png)

#### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCounts | 0.072167| 0.0800635| 0.0853758| 0.0837755| 0.088431| 0.123467|
|2  |colSums   | 0.307658| 0.3296990| 0.3916588| 0.3441515| 0.354197| 2.855810|
|3  |apply+sum | 1.135538| 1.2472640| 1.4038688| 1.2919655| 1.329284| 3.912592|


|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |colSums   |  4.26314|  4.117969|  4.587467|  4.108021|  4.005349| 23.13015|
|3  |apply+sum | 15.73486| 15.578435| 16.443400| 15.421758| 15.031878| 31.68937|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.101695| 0.1119365| 0.1175467| 0.1169855| 0.1206265| 0.172616|
|2  |rowSums   | 0.462669| 0.5111705| 0.5264075| 0.5304545| 0.5406210| 0.639828|
|3  |apply+sum | 1.115401| 1.2458915| 1.4577855| 1.3089855| 1.3404830| 3.826565|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |rowSums   |  4.549575|  4.566611|  4.478285|  4.534361|  4.481776|  3.706655|
|3  |apply+sum | 10.968101| 11.130342| 12.401758| 11.189297| 11.112674| 22.168078|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+1000x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,1000x100,benchmark.png)
![](figures/rowCounts,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|      mean|   median|       uq|     max|
|:--|:---------|-------:|--------:|---------:|--------:|--------:|-------:|
|1  |colCounts |  72.167|  80.0635|  85.37582|  83.7755|  88.4310| 123.467|
|2  |rowCounts | 101.695| 111.9365| 117.54668| 116.9855| 120.6265| 172.616|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.409162| 1.398097| 1.376815| 1.396417| 1.364075| 1.398074|
_Figure: Benchmarking of colCounts() and rowCounts() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,integer,1000x100,benchmark.png)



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

#### 10x10 matrix


```r
> X <- data[["10x10"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.002931| 0.0032890| 0.0040062| 0.0039295| 0.0043510| 0.016059|
|2  |colSums   | 0.005108| 0.0055835| 0.0064231| 0.0060935| 0.0066755| 0.019776|
|3  |apply+sum | 0.029595| 0.0314130| 0.0336579| 0.0324050| 0.0334975| 0.094518|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts |  1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colSums   |  1.74275| 1.697628| 1.603305| 1.550706| 1.534245| 1.231459|
|3  |apply+sum | 10.09724| 9.550927| 8.401492| 8.246596| 7.698805| 5.885672|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.002916| 0.0033410| 0.0039516| 0.0038080| 0.0041780| 0.016992|
|2  |rowSums   | 0.004716| 0.0051580| 0.0059225| 0.0056610| 0.0060755| 0.014975|
|3  |apply+sum | 0.030072| 0.0309885| 0.0331923| 0.0319015| 0.0330100| 0.110684|


|   |expr      |       min|       lq|     mean|   median|       uq|       max|
|:--|:---------|---------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts |  1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowSums   |  1.617284| 1.543849| 1.498789| 1.486607| 1.454165| 0.8812971|
|3  |apply+sum | 10.312757| 9.275217| 8.399808| 8.377495| 7.900910| 6.5138889|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+10x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,10x10,benchmark.png)
![](figures/rowCounts,double,10x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |   min|    lq|    mean| median|    uq|    max|
|:--|:---------|-----:|-----:|-------:|------:|-----:|------:|
|2  |rowCounts | 2.916| 3.341| 3.95155| 3.8080| 4.178| 16.992|
|1  |colCounts | 2.931| 3.289| 4.00618| 3.9295| 4.351| 16.059|


|   |expr      |      min|        lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|---------:|--------:|--------:|--------:|---------:|
|2  |rowCounts | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCounts | 1.005144| 0.9844358| 1.013825| 1.031907| 1.041407| 0.9450918|
_Figure: Benchmarking of colCounts() and rowCounts() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,double,10x10,benchmark.png)

#### 100x100 matrix


```r
> X <- data[["100x100"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.016865| 0.0177215| 0.0187831| 0.0183285| 0.0192360| 0.031597|
|2  |colSums   | 0.041464| 0.0426315| 0.0447400| 0.0436755| 0.0452355| 0.068846|
|3  |apply+sum | 0.272466| 0.2804015| 0.3393310| 0.2872315| 0.2943800| 5.036738|


|   |expr      |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|2  |colSums   |  2.458583|  2.405637|  2.381921|  2.382928|  2.351606|   2.178878|
|3  |apply+sum | 16.155707| 15.822673| 18.065711| 15.671304| 15.303597| 159.405576|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCounts | 0.019105| 0.0197650| 0.0208117| 0.0203115| 0.020828| 0.047282|
|2  |rowSums   | 0.060187| 0.0612990| 0.0635727| 0.0625115| 0.064280| 0.090716|
|3  |apply+sum | 0.273661| 0.2814665| 0.3420030| 0.2882845| 0.299559| 5.025271|


|   |expr      |       min|        lq|      mean|    median|       uq|        max|
|:--|:---------|---------:|---------:|---------:|---------:|--------:|----------:|
|1  |rowCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|   1.000000|
|2  |rowSums   |  3.150327|  3.101391|  3.054667|  3.077641|  3.08623|   1.918616|
|3  |apply+sum | 14.324051| 14.240653| 16.433241| 14.193166| 14.38251| 106.282962|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+100x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,100x100,benchmark.png)
![](figures/rowCounts,double,100x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|     uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|------:|------:|
|1  |colCounts | 16.865| 17.7215| 18.78315| 18.3285| 19.236| 31.597|
|2  |rowCounts | 19.105| 19.7650| 20.81166| 20.3115| 20.828| 47.282|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.132819| 1.115312| 1.107996| 1.108192| 1.082761| 1.496408|
_Figure: Benchmarking of colCounts() and rowCounts() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,double,100x100,benchmark.png)

#### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.015662| 0.0167030| 0.0177511| 0.0175695| 0.0180865| 0.034354|
|2  |colSums   | 0.042113| 0.0437650| 0.0456376| 0.0447325| 0.0460535| 0.067019|
|3  |apply+sum | 0.142314| 0.1523765| 0.1563761| 0.1545905| 0.1584630| 0.212534|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colSums   | 2.688865| 2.620188| 2.570974| 2.546031| 2.546291| 1.950835|
|3  |apply+sum | 9.086579| 9.122703| 8.809373| 8.798799| 8.761397| 6.186587|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCounts | 0.018159| 0.0191435| 0.0199754| 0.0197720| 0.020365| 0.033115|
|2  |rowSums   | 0.060263| 0.0613315| 0.0635332| 0.0631350| 0.063899| 0.085889|
|3  |apply+sum | 0.143281| 0.1514385| 0.1555459| 0.1540315| 0.157922| 0.214493|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums   | 3.318630| 3.203777| 3.180577| 3.193152| 3.137687| 2.593659|
|3  |apply+sum | 7.890357| 7.910701| 7.786885| 7.790385| 7.754579| 6.477216|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+1000x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,1000x10,benchmark.png)
![](figures/rowCounts,double,1000x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCounts | 15.662| 16.7030| 17.75111| 17.5695| 18.0865| 34.354|
|2  |rowCounts | 18.159| 19.1435| 19.97537| 19.7720| 20.3650| 33.115|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts | 1.159431| 1.146111| 1.125303| 1.125359| 1.125978| 0.9639343|
_Figure: Benchmarking of colCounts() and rowCounts() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,double,1000x10,benchmark.png)

#### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.016739| 0.0177200| 0.0203298| 0.0190295| 0.0207195| 0.035142|
|2  |colSums   | 0.037183| 0.0395545| 0.0429563| 0.0415615| 0.0439700| 0.084585|
|3  |apply+sum | 1.399330| 1.4742045| 1.5851935| 1.5348870| 1.6225770| 3.363563|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |colSums   |  2.221339|  2.232195|  2.112967|  2.184056|  2.122155|  2.406949|
|3  |apply+sum | 83.596989| 83.194385| 77.973733| 80.658294| 78.311590| 95.713477|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowCounts | 0.016001| 0.0182905| 0.0209660| 0.019211| 0.021345| 0.049850|
|2  |rowSums   | 0.052763| 0.0608190| 0.0637834| 0.062138| 0.065501| 0.112904|
|3  |apply+sum | 1.351225| 1.5200095| 1.6166220| 1.571097| 1.649925| 3.296024|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |rowSums   |  3.297481|  3.325169|  3.042238|  3.234501|  3.068681|  2.264875|
|3  |apply+sum | 84.446285| 83.103770| 77.107023| 81.781115| 77.297985| 66.118837|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+10x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,10x1000,benchmark.png)
![](figures/rowCounts,double,10x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCounts | 16.739| 17.7200| 20.32984| 19.0295| 20.7195| 35.142|
|2  |rowCounts | 16.001| 18.2905| 20.96595| 19.2110| 21.3450| 49.850|


|   |expr      |       min|       lq|     mean|   median|       uq|     max|
|:--|:---------|---------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCounts | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowCounts | 0.9559113| 1.032195| 1.031289| 1.009538| 1.030189| 1.41853|
_Figure: Benchmarking of colCounts() and rowCounts() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,double,10x1000,benchmark.png)

#### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.129265| 0.1433170| 0.1513509| 0.1484560| 0.1616980| 0.187543|
|2  |colSums   | 0.333997| 0.3641595| 0.4944701| 0.3721455| 0.3836655| 4.566527|
|3  |apply+sum | 2.433424| 2.6162645| 3.0890971| 2.6874030| 2.7787570| 9.141405|


|   |expr      |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |colSums   |  2.583816|  2.540937|  3.267044|  2.506773|  2.372729| 24.34923|
|3  |apply+sum | 18.825080| 18.255088| 20.410161| 18.102354| 17.184857| 48.74298|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.139330| 0.1501640| 0.1594043| 0.1559390| 0.1631555| 0.353652|
|2  |rowSums   | 0.509536| 0.5520745| 0.6466553| 0.5603005| 0.5749505| 5.143547|
|3  |apply+sum | 2.436417| 2.6629405| 3.1882244| 2.7568070| 2.8720580| 7.522462|


|   |expr      |       min|        lq|     mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|--------:|---------:|---------:|--------:|
|1  |rowCounts |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|  1.00000|
|2  |rowSums   |  3.657044|  3.676477|  4.05670|  3.593075|  3.523942| 14.54409|
|3  |apply+sum | 17.486665| 17.733548| 20.00087| 17.678753| 17.603195| 21.27080|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+100x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,100x1000,benchmark.png)
![](figures/rowCounts,double,100x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|      lq|     mean|  median|       uq|     max|
|:--|:---------|-------:|-------:|--------:|-------:|--------:|-------:|
|1  |colCounts | 129.265| 143.317| 151.3509| 148.456| 161.6980| 187.543|
|2  |rowCounts | 139.330| 150.164| 159.4043| 155.939| 163.1555| 353.652|


|   |expr      |      min|       lq|    mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.077863| 1.047775| 1.05321| 1.050406| 1.009014| 1.885711|
_Figure: Benchmarking of colCounts() and rowCounts() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,double,100x1000,benchmark.png)

#### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, value = value, na.rm = FALSE), colSums = colSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, value = value, na.rm = FALSE), rowSums = rowSums(X == 
+     value, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, FUN = function(x) sum(x == value, 
+     na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|        max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|----------:|
|1  |colCounts | 0.120332| 0.1328535| 0.1410428| 0.138522| 0.1473935|   0.186345|
|2  |colSums   | 0.331495| 0.3726860| 1.5179205| 0.382450| 0.3963970| 113.308220|
|3  |apply+sum | 1.207346| 1.3442020| 1.6303874| 1.372447| 1.4314350|   3.703022|


|   |expr      |       min|       lq|     mean|   median|       uq|       max|
|:--|:---------|---------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts |  1.000000|  1.00000|  1.00000| 1.000000| 1.000000|   1.00000|
|2  |colSums   |  2.754837|  2.80524| 10.76213| 2.760933| 2.689379| 608.05613|
|3  |apply+sum | 10.033457| 10.11793| 11.55952| 9.907791| 9.711656|  19.87186|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCounts | 0.142787| 0.1553480| 0.1658246| 0.1630455| 0.169776| 0.309360|
|2  |rowSums   | 0.491082| 0.5260495| 0.5507419| 0.5469885| 0.567756| 0.763597|
|3  |apply+sum | 1.209387| 1.3001340| 1.6593091| 1.3654900| 1.439183| 4.599574|


|   |expr      |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowCounts | 1.000000| 1.000000|  1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowSums   | 3.439263| 3.386265|  3.321232| 3.354821| 3.344148|  2.468312|
|3  |apply+sum | 8.469868| 8.369171| 10.006412| 8.374901| 8.476952| 14.868031|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+1000x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,1000x100,benchmark.png)
![](figures/rowCounts,double,1000x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|   median|       uq|     max|
|:--|:---------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCounts | 120.332| 132.8535| 141.0428| 138.5220| 147.3935| 186.345|
|2  |rowCounts | 142.787| 155.3480| 165.8246| 163.0455| 169.7760| 309.360|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.186609| 1.169318| 1.175704| 1.177037| 1.151855| 1.660146|
_Figure: Benchmarking of colCounts() and rowCounts() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,double,1000x100,benchmark.png)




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
Total processing time was 24.14 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colCounts')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2017-11-04 15:06:11 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>




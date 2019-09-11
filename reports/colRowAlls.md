




[matrixStats]: Benchmark report

---------------------------------------



# colAlls() and rowAlls() benchmarks

This report benchmark the performance of colAlls() and rowAlls() against alternative methods.

## Alternative methods

* apply() + all()
* colSums() == n or rowSums() == n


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
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3092067 165.2    4823098 257.6  4823098 257.6
Vcells 5450555  41.6   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colAlls = colAlls(X), `apply+all` = apply(X, MARGIN = 2L, FUN = all), 
+     `colSums==n` = (colSums(X) == nrow(X)), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3090591 165.1    4823098 257.6  4823098 257.6
Vcells 5446445  41.6   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `apply+all` = apply(X, MARGIN = 1L, FUN = all), 
+     `rowSums==n` = (rowSums(X) == ncol(X)), unit = "ms")
```

_Table: Benchmarking of colAlls(), apply+all() and colSums==n() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAlls    | 0.001357| 0.0015845| 0.0020933| 0.0019895| 0.0022410| 0.014365|
|3  |colSums==n | 0.003705| 0.0041500| 0.0054149| 0.0047010| 0.0054180| 0.063337|
|2  |apply+all  | 0.019498| 0.0205300| 0.0218809| 0.0212225| 0.0215935| 0.068966|


|   |expr       |       min|        lq|     mean|    median|       uq|      max|
|:--|:----------|---------:|---------:|--------:|---------:|--------:|--------:|
|1  |colAlls    |  1.000000|  1.000000|  1.00000|  1.000000| 1.000000| 1.000000|
|3  |colSums==n |  2.730287|  2.619123|  2.58680|  2.362905| 2.417671| 4.409119|
|2  |apply+all  | 14.368460| 12.956769| 10.45298| 10.667253| 9.635654| 4.800975|
_Table: Benchmarking of rowAlls(), apply+all() and rowSums==n() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |rowAlls    | 0.001397| 0.001691| 0.0022096| 0.002159| 0.002303| 0.014743|
|3  |rowSums==n | 0.004211| 0.004583| 0.0057705| 0.005107| 0.005519| 0.056555|
|2  |apply+all  | 0.019441| 0.020262| 0.0215113| 0.020651| 0.021268| 0.066481|


|   |expr       |       min|        lq|     mean|   median|       uq|      max|
|:--|:----------|---------:|---------:|--------:|--------:|--------:|--------:|
|1  |rowAlls    |  1.000000|  1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowSums==n |  3.014316|  2.710231| 2.611550| 2.365447| 2.396439| 3.836058|
|2  |apply+all  | 13.916249| 11.982259| 9.735373| 9.565076| 9.234911| 4.509327|
_Figure: Benchmarking of colAlls(), apply+all() and colSums==n() on 10x10 data  as well as rowAlls(), apply+all() and rowSums==n() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,10x10,benchmark.png)
![](figures/rowAlls,10x10,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|    uq|    max|
|:--|:-------|-----:|------:|-------:|------:|-----:|------:|
|1  |colAlls | 1.357| 1.5845| 2.09327| 1.9895| 2.241| 14.365|
|2  |rowAlls | 1.397| 1.6910| 2.20960| 2.1590| 2.303| 14.743|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAlls | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAlls | 1.029477| 1.067214| 1.055573| 1.085197| 1.027666| 1.026314|
_Figure: Benchmarking of colAlls() and rowAlls() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3089208 165.0    4823098 257.6  4823098 257.6
Vcells 5252680  40.1   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colAlls = colAlls(X), `apply+all` = apply(X, MARGIN = 2L, FUN = all), 
+     `colSums==n` = (colSums(X) == nrow(X)), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3089202 165.0    4823098 257.6  4823098 257.6
Vcells 5257723  40.2   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `apply+all` = apply(X, MARGIN = 1L, FUN = all), 
+     `rowSums==n` = (rowSums(X) == ncol(X)), unit = "ms")
```

_Table: Benchmarking of colAlls(), apply+all() and colSums==n() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colAlls    | 0.002141| 0.003026| 0.0059636| 0.004363| 0.0072465| 0.046873|
|3  |colSums==n | 0.012775| 0.016137| 0.0220738| 0.019197| 0.0276420| 0.049785|
|2  |apply+all  | 0.184927| 0.212982| 0.2520931| 0.231131| 0.2935395| 0.406749|


|   |expr       |       min|        lq|      mean|    median|        uq|      max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAlls    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|3  |colSums==n |  5.966838|  5.332783|  3.701395|  4.399954|  3.814531| 1.062125|
|2  |apply+all  | 86.374124| 70.384005| 42.271681| 52.975246| 40.507762| 8.677682|
_Table: Benchmarking of rowAlls(), apply+all() and rowSums==n() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowAlls    | 0.005647| 0.0066715| 0.0073051| 0.0071805| 0.007690| 0.018144|
|3  |rowSums==n | 0.036057| 0.0397595| 0.0416206| 0.0411380| 0.042948| 0.077523|
|2  |apply+all  | 0.142348| 0.1490300| 0.1553184| 0.1533300| 0.157823| 0.232713|


|   |expr       |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowAlls    |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowSums==n |  6.38516|  5.959604|  5.697475|  5.729127|  5.584916|  4.272652|
|2  |apply+all  | 25.20772| 22.338305| 21.261670| 21.353666| 20.523147| 12.825893|
_Figure: Benchmarking of colAlls(), apply+all() and colSums==n() on 100x100 data  as well as rowAlls(), apply+all() and rowSums==n() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,100x100,benchmark.png)
![](figures/rowAlls,100x100,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|     uq|    max|
|:--|:-------|-----:|------:|-------:|------:|------:|------:|
|1  |colAlls | 2.141| 3.0260| 5.96364| 4.3630| 7.2465| 46.873|
|2  |rowAlls | 5.647| 6.6715| 7.30509| 7.1805| 7.6900| 18.144|


|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAlls | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAlls | 2.637552| 2.204726| 1.224938| 1.645771| 1.061202| 0.3870885|
_Figure: Benchmarking of colAlls() and rowAlls() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3089958 165.1    4823098 257.6  4823098 257.6
Vcells 5256202  40.2   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colAlls = colAlls(X), `apply+all` = apply(X, MARGIN = 2L, FUN = all), 
+     `colSums==n` = (colSums(X) == nrow(X)), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3089952 165.1    4823098 257.6  4823098 257.6
Vcells 5261245  40.2   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `apply+all` = apply(X, MARGIN = 1L, FUN = all), 
+     `rowSums==n` = (rowSums(X) == ncol(X)), unit = "ms")
```

_Table: Benchmarking of colAlls(), apply+all() and colSums==n() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAlls    | 0.001489| 0.0025990| 0.0050601| 0.0045005| 0.0078140| 0.014193|
|3  |colSums==n | 0.012264| 0.0151885| 0.0219664| 0.0184165| 0.0278725| 0.062411|
|2  |apply+all  | 0.110890| 0.1219095| 0.1789666| 0.1353745| 0.2545510| 0.286121|


|   |expr       |     min|        lq|      mean|    median|        uq|       max|
|:--|:----------|-------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAlls    |  1.0000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums==n |  8.2364|  5.843979|  4.341082|  4.092101|  3.566995|  4.397309|
|2  |apply+all  | 74.4728| 46.906310| 35.367975| 30.079880| 32.576273| 20.159304|
_Table: Benchmarking of rowAlls(), apply+all() and rowSums==n() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowAlls    | 0.006761| 0.007497| 0.0088559| 0.0081710| 0.0091365| 0.033778|
|2  |apply+all  | 0.069848| 0.074011| 0.0832624| 0.0764265| 0.0877045| 0.160042|
|3  |rowSums==n | 0.145826| 0.151010| 0.1570530| 0.1551450| 0.1615305| 0.195974|


|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAlls    |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|2  |apply+all  | 10.33102|  9.872082|  9.401887|  9.353384|  9.599354| 4.738054|
|3  |rowSums==n | 21.56870| 20.142724| 17.734222| 18.987272| 17.679691| 5.801824|
_Figure: Benchmarking of colAlls(), apply+all() and colSums==n() on 1000x10 data  as well as rowAlls(), apply+all() and rowSums==n() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,1000x10,benchmark.png)
![](figures/rowAlls,1000x10,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|    lq|    mean| median|     uq|    max|
|:--|:-------|-----:|-----:|-------:|------:|------:|------:|
|1  |colAlls | 1.489| 2.599| 5.06013| 4.5005| 7.8140| 14.193|
|2  |rowAlls | 6.761| 7.497| 8.85593| 8.1710| 9.1365| 33.778|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAlls | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAlls | 4.540631| 2.884571| 1.750139| 1.815576| 1.169247| 2.379906|
_Figure: Benchmarking of colAlls() and rowAlls() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3090171 165.1    4823098 257.6  4823098 257.6
Vcells 5256937  40.2   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colAlls = colAlls(X), `apply+all` = apply(X, MARGIN = 2L, FUN = all), 
+     `colSums==n` = (colSums(X) == nrow(X)), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3090165 165.1    4823098 257.6  4823098 257.6
Vcells 5261980  40.2   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `apply+all` = apply(X, MARGIN = 1L, FUN = all), 
+     `rowSums==n` = (rowSums(X) == ncol(X)), unit = "ms")
```

_Table: Benchmarking of colAlls(), apply+all() and colSums==n() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colAlls    | 0.010294| 0.0120300| 0.0136297| 0.013408| 0.0147475| 0.022137|
|3  |colSums==n | 0.014891| 0.0178830| 0.0196117| 0.019476| 0.0207970| 0.031654|
|2  |apply+all  | 0.749035| 0.9255175| 0.9489276| 0.954298| 0.9861675| 1.167627|


|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAlls    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums==n |  1.446571|  1.486534|  1.438891|  1.452566|  1.410205|  1.429914|
|2  |apply+all  | 72.764232| 76.934123| 69.621994| 71.173777| 66.870148| 52.745494|
_Table: Benchmarking of rowAlls(), apply+all() and rowSums==n() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAlls    | 0.014649| 0.0166555| 0.0189091| 0.0184950| 0.0204040| 0.057069|
|3  |rowSums==n | 0.028087| 0.0341555| 0.0359615| 0.0361630| 0.0376600| 0.057081|
|2  |apply+all  | 0.754860| 0.9258735| 0.9441104| 0.9531195| 0.9702285| 1.422635|


|   |expr       |       min|        lq|      mean|    median|        uq|      max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAlls    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|3  |rowSums==n |  1.917332|  2.050704|  1.901813|  1.955285|  1.845716|  1.00021|
|2  |apply+all  | 51.529797| 55.589655| 49.928995| 51.533901| 47.550897| 24.92833|
_Figure: Benchmarking of colAlls(), apply+all() and colSums==n() on 10x1000 data  as well as rowAlls(), apply+all() and rowSums==n() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,10x1000,benchmark.png)
![](figures/rowAlls,10x1000,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean| median|      uq|    max|
|:--|:-------|------:|-------:|--------:|------:|-------:|------:|
|1  |colAlls | 10.294| 12.0300| 13.62971| 13.408| 14.7475| 22.137|
|2  |rowAlls | 14.649| 16.6555| 18.90906| 18.495| 20.4040| 57.069|


|   |expr    |      min|       lq|     mean| median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|------:|--------:|--------:|
|1  |colAlls | 1.000000| 1.000000| 1.000000| 1.0000| 1.000000| 1.000000|
|2  |rowAlls | 1.423062| 1.384497| 1.387341| 1.3794| 1.383557| 2.577992|
_Figure: Benchmarking of colAlls() and rowAlls() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3090376 165.1    4823098 257.6  4823098 257.6
Vcells 5257443  40.2   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colAlls = colAlls(X), `apply+all` = apply(X, MARGIN = 2L, FUN = all), 
+     `colSums==n` = (colSums(X) == nrow(X)), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3090364 165.1    4823098 257.6  4823098 257.6
Vcells 5307476  40.5   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `apply+all` = apply(X, MARGIN = 1L, FUN = all), 
+     `rowSums==n` = (rowSums(X) == ncol(X)), unit = "ms")
```

_Table: Benchmarking of colAlls(), apply+all() and colSums==n() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAlls    | 0.013200| 0.0165710| 0.0257720| 0.0228430| 0.0313335|  0.079393|
|3  |colSums==n | 0.103418| 0.1144395| 0.1324497| 0.1241605| 0.1352525|  0.251890|
|2  |apply+all  | 2.027165| 2.1751740| 2.6775905| 2.2663535| 2.5790430| 18.129887|


|   |expr       |        min|        lq|      mean|    median|        uq|        max|
|:--|:----------|----------:|---------:|---------:|---------:|---------:|----------:|
|1  |colAlls    |   1.000000|   1.00000|   1.00000|  1.000000|  1.000000|   1.000000|
|3  |colSums==n |   7.834697|   6.90601|   5.13929|  5.435385|  4.316546|   3.172698|
|2  |apply+all  | 153.573106| 131.26389| 103.89541| 99.214354| 82.309445| 228.356241|
_Table: Benchmarking of rowAlls(), apply+all() and rowSums==n() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|       uq|       max|
|:--|:----------|--------:|---------:|---------:|---------:|--------:|---------:|
|1  |rowAlls    | 0.045837| 0.0514750| 0.0552637| 0.0532585| 0.056172|  0.133724|
|3  |rowSums==n | 0.239599| 0.2777375| 0.2817521| 0.2811425| 0.284797|  0.351362|
|2  |apply+all  | 1.297779| 1.5029350| 1.9084925| 1.8515060| 1.932227| 18.216982|


|   |expr       |       min|       lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|--------:|---------:|---------:|---------:|----------:|
|1  |rowAlls    |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|   1.000000|
|3  |rowSums==n |  5.227196|  5.39558|  5.098322|  5.278829|  5.070088|   2.627516|
|2  |apply+all  | 28.312913| 29.19738| 34.534294| 34.764516| 34.398401| 136.228216|
_Figure: Benchmarking of colAlls(), apply+all() and colSums==n() on 100x1000 data  as well as rowAlls(), apply+all() and rowSums==n() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,100x1000,benchmark.png)
![](figures/rowAlls,100x1000,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean|  median|      uq|     max|
|:--|:-------|------:|------:|--------:|-------:|-------:|-------:|
|1  |colAlls | 13.200| 16.571| 25.77198| 22.8430| 31.3335|  79.393|
|2  |rowAlls | 45.837| 51.475| 55.26369| 53.2585| 56.1720| 133.724|


|   |expr    |    min|      lq|     mean|   median|       uq|     max|
|:--|:-------|------:|-------:|--------:|--------:|--------:|-------:|
|1  |colAlls | 1.0000| 1.00000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowAlls | 3.4725| 3.10633| 2.144332| 2.331502| 1.792714| 1.68433|
_Figure: Benchmarking of colAlls() and rowAlls() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3090579 165.1    4823098 257.6  4823098 257.6
Vcells 5258098  40.2   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colAlls = colAlls(X), `apply+all` = apply(X, MARGIN = 2L, FUN = all), 
+     `colSums==n` = (colSums(X) == nrow(X)), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3090573 165.1    4823098 257.6  4823098 257.6
Vcells 5308141  40.5   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `apply+all` = apply(X, MARGIN = 1L, FUN = all), 
+     `rowSums==n` = (rowSums(X) == ncol(X)), unit = "ms")
```

_Table: Benchmarking of colAlls(), apply+all() and colSums==n() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colAlls    | 0.002567| 0.003633| 0.0052866| 0.0045500| 0.0055110| 0.034367|
|3  |colSums==n | 0.082252| 0.098025| 0.1003956| 0.0996210| 0.1018145| 0.130566|
|2  |apply+all  | 0.540224| 0.598361| 0.8796779| 0.9354755| 0.9671835| 7.461115|


|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colAlls    |   1.00000|   1.00000|   1.00000|   1.00000|   1.00000|   1.000000|
|3  |colSums==n |  32.04207|  26.98183|  18.99055|  21.89473|  18.47478|   3.799168|
|2  |apply+all  | 210.44955| 164.70162| 166.39735| 205.59901| 175.50054| 217.101144|
_Table: Benchmarking of rowAlls(), apply+all() and rowSums==n() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|       uq|       max|
|:--|:----------|--------:|---------:|---------:|---------:|--------:|---------:|
|1  |rowAlls    | 0.041259| 0.0500265| 0.0529061| 0.0516725| 0.053665|  0.099751|
|3  |rowSums==n | 0.323659| 0.3837265| 0.3921183| 0.3948855| 0.399784|  0.448368|
|2  |apply+all  | 0.594165| 0.6726600| 0.9569977| 0.9806455| 1.016815| 10.083827|


|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowAlls    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|3  |rowSums==n |  7.844567|  7.670465|  7.411592|  7.642082|  7.449623|   4.494872|
|2  |apply+all  | 14.400858| 13.446074| 18.088615| 18.978093| 18.947452| 101.089984|
_Figure: Benchmarking of colAlls(), apply+all() and colSums==n() on 1000x100 data  as well as rowAlls(), apply+all() and rowSums==n() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,1000x100,benchmark.png)
![](figures/rowAlls,1000x100,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|     uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|------:|------:|
|1  |colAlls |  2.567|  3.6330|  5.28661|  4.5500|  5.511| 34.367|
|2  |rowAlls | 41.259| 50.0265| 52.90608| 51.6725| 53.665| 99.751|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAlls |  1.00000|  1.00000|  1.00000|  1.00000| 1.000000| 1.000000|
|2  |rowAlls | 16.07285| 13.77002| 10.00756| 11.35659| 9.737797| 2.902523|
_Figure: Benchmarking of colAlls() and rowAlls() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,1000x100,benchmark.png)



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
Total processing time was 13.15 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colAlls')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2019-09-10 14:57:22 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>




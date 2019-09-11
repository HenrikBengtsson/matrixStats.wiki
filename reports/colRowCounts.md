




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



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.002206| 0.0026945| 0.0033100| 0.0031195| 0.0034915| 0.019281|
|2  |colSums   | 0.003889| 0.0044465| 0.0051035| 0.0049115| 0.0054435| 0.020504|
|3  |apply+sum | 0.024062| 0.0250710| 0.0267092| 0.0256620| 0.0260955| 0.115773|


|   |expr      |       min|       lq|     mean|   median|       uq|      max|
|:--|:---------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts |  1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colSums   |  1.762919| 1.650213| 1.541841| 1.574451| 1.559072| 1.063430|
|3  |apply+sum | 10.907525| 9.304509| 8.069159| 8.226318| 7.474008| 6.004512|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.002251| 0.0025990| 0.0032082| 0.0032020| 0.0034510| 0.017756|
|2  |rowSums   | 0.004157| 0.0046555| 0.0052291| 0.0051175| 0.0055055| 0.012706|
|3  |apply+sum | 0.023579| 0.0243005| 0.0257748| 0.0248665| 0.0254380| 0.091236|


|   |expr      |       min|       lq|     mean|   median|       uq|       max|
|:--|:---------|---------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts |  1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowSums   |  1.846735| 1.791266| 1.629919| 1.598220| 1.595335| 0.7155891|
|3  |apply+sum | 10.474900| 9.349942| 8.033978| 7.765928| 7.371197| 5.1383194|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+10x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,10x10,benchmark.png)
![](figures/rowCounts,logical,10x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |   min|     lq|    mean| median|     uq|    max|
|:--|:---------|-----:|------:|-------:|------:|------:|------:|
|1  |colCounts | 2.206| 2.6945| 3.31003| 3.1195| 3.4915| 19.281|
|2  |rowCounts | 2.251| 2.5990| 3.20822| 3.2020| 3.4510| 17.756|


|   |expr      |      min|        lq|     mean|   median|        uq|       max|
|:--|:---------|--------:|---------:|--------:|--------:|---------:|---------:|
|1  |colCounts | 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowCounts | 1.020399| 0.9645574| 0.969242| 1.026447| 0.9884004| 0.9209066|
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



|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |colSums   | 0.028666| 0.0319995| 0.0352123| 0.0345620| 0.036692| 0.058432|
|1  |colCounts | 0.037187| 0.0406075| 0.0446733| 0.0438630| 0.046379| 0.083277|
|3  |apply+sum | 0.254899| 0.2749275| 0.2930040| 0.2925135| 0.301309| 0.432532|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colSums   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCounts | 1.297251| 1.269004| 1.268685| 1.269111| 1.264009| 1.425195|
|3  |apply+sum | 8.892032| 8.591619| 8.321071| 8.463442| 8.211844| 7.402314|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCounts | 0.040921| 0.0447700| 0.0495120| 0.048405| 0.0511605| 0.082900|
|2  |rowSums   | 0.054364| 0.0598375| 0.0636696| 0.062412| 0.0646175| 0.096719|
|3  |apply+sum | 0.223030| 0.2396985| 0.2596271| 0.246818| 0.2596440| 0.498992|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums   | 1.328511| 1.336553| 1.285945| 1.289371| 1.263035| 1.166695|
|3  |apply+sum | 5.450258| 5.353998| 5.243725| 5.099019| 5.075087| 6.019204|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+100x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,100x100,benchmark.png)
![](figures/rowCounts,logical,100x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean| median|      uq|    max|
|:--|:---------|------:|-------:|--------:|------:|-------:|------:|
|1  |colCounts | 37.187| 40.6075| 44.67331| 43.863| 46.3790| 83.277|
|2  |rowCounts | 40.921| 44.7700| 49.51196| 48.405| 51.1605| 82.900|


|   |expr      |      min|       lq|     mean|  median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|-------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|2  |rowCounts | 1.100411| 1.102506| 1.108312| 1.10355| 1.103096| 0.9954729|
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



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |colSums   | 0.028992| 0.0306300| 0.0322248| 0.0314975| 0.0331020| 0.048788|
|1  |colCounts | 0.035353| 0.0391335| 0.0411094| 0.0405735| 0.0423430| 0.061595|
|3  |apply+sum | 0.138192| 0.1430325| 0.1489970| 0.1471355| 0.1516835| 0.232967|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |colSums   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCounts | 1.219405| 1.277620| 1.275708| 1.288150| 1.279167| 1.262503|
|3  |apply+sum | 4.766556| 4.669687| 4.623680| 4.671339| 4.582306| 4.775088|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCounts | 0.043790| 0.0478835| 0.0512933| 0.0494840| 0.051631| 0.095257|
|3  |apply+sum | 0.096442| 0.1011830| 0.1112617| 0.1053670| 0.110257| 0.266257|
|2  |rowSums   | 0.151908| 0.1607225| 0.1682854| 0.1675275| 0.172151| 0.221133|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |apply+sum | 2.202375| 2.113108| 2.169129| 2.129314| 2.135481| 2.795144|
|2  |rowSums   | 3.469011| 3.356532| 3.280849| 3.385488| 3.334257| 2.321436|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+1000x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,1000x10,benchmark.png)
![](figures/rowCounts,logical,1000x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|     uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|------:|------:|
|1  |colCounts | 35.353| 39.1335| 41.10940| 40.5735| 42.343| 61.595|
|2  |rowCounts | 43.790| 47.8835| 51.29326| 49.4840| 51.631| 95.257|


|   |expr      |     min|       lq|     mean|   median|       uq|      max|
|:--|:---------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.23865| 1.223594| 1.247726| 1.219614| 1.219351| 1.546505|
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



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |colSums   | 0.030677| 0.0356825| 0.0389242| 0.037353| 0.0399305| 0.084206|
|1  |colCounts | 0.047574| 0.0522920| 0.0561217| 0.055064| 0.0586960| 0.074848|
|3  |apply+sum | 1.156796| 1.3994405| 1.4807186| 1.431347| 1.4740035| 5.865401|


|   |expr      |       min|       lq|      mean|    median|        uq|        max|
|:--|:---------|---------:|--------:|---------:|---------:|---------:|----------:|
|2  |colSums   |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.0000000|
|1  |colCounts |  1.550804|  1.46548|  1.441823|  1.474152|  1.469954|  0.8888678|
|3  |apply+sum | 37.708902| 39.21924| 38.041119| 38.319452| 36.914226| 69.6553809|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.041495| 0.047150| 0.0509478| 0.0492540| 0.0516775| 0.087212|
|2  |rowSums   | 0.049132| 0.051744| 0.0550458| 0.0535155| 0.0556415| 0.085637|
|3  |apply+sum | 1.161319| 1.361822| 1.4625303| 1.4039635| 1.4813885| 6.160272|


|   |expr      |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|
|2  |rowSums   |  1.184046|  1.097434|  1.080437|  1.086521|  1.076707|  0.9819406|
|3  |apply+sum | 27.986962| 28.882757| 28.706475| 28.504558| 28.666025| 70.6356006|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+10x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,10x1000,benchmark.png)
![](figures/rowCounts,logical,10x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|     lq|     mean| median|      uq|    max|
|:--|:---------|------:|------:|--------:|------:|-------:|------:|
|2  |rowCounts | 41.495| 47.150| 50.94775| 49.254| 51.6775| 87.212|
|1  |colCounts | 47.574| 52.292| 56.12174| 55.064| 58.6960| 74.848|


|   |expr      |    min|       lq|     mean|  median|       uq|       max|
|:--|:---------|------:|--------:|--------:|-------:|--------:|---------:|
|2  |rowCounts | 1.0000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|1  |colCounts | 1.1465| 1.109056| 1.101555| 1.11796| 1.135814| 0.8582305|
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



|   |expr      |      min|        lq|      mean|   median|      uq|       max|
|:--|:---------|--------:|---------:|---------:|--------:|-------:|---------:|
|2  |colSums   | 0.262623| 0.2870365| 0.2929864| 0.292229| 0.29871|  0.386107|
|1  |colCounts | 0.383308| 0.4243445| 0.4309613| 0.429146| 0.43856|  0.487804|
|3  |apply+sum | 2.464740| 2.7362455| 2.9249927| 2.780442| 2.84932| 15.798727|


|   |expr      |      min|       lq|     mean|   median|      uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|-------:|---------:|
|2  |colSums   | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|  1.000000|
|1  |colCounts | 1.459537| 1.478364| 1.470926| 1.468526| 1.46818|  1.263391|
|3  |apply+sum | 9.385088| 9.532744| 9.983374| 9.514600| 9.53875| 40.918002|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|       max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|---------:|
|1  |rowCounts | 0.422616| 0.4624905| 0.4896768| 0.4788885| 0.505904|  0.609596|
|2  |rowSums   | 0.437782| 0.4745450| 0.5054374| 0.4870305| 0.514463|  0.696998|
|3  |apply+sum | 2.192300| 2.3576675| 2.7774350| 2.4993920| 2.693529| 15.967876|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowSums   | 1.035886| 1.026064| 1.032186| 1.017002| 1.016918|  1.143377|
|3  |apply+sum | 5.187451| 5.097764| 5.671976| 5.219152| 5.324191| 26.194194|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+100x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,100x1000,benchmark.png)
![](figures/rowCounts,logical,100x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|   median|      uq|     max|
|:--|:---------|-------:|--------:|--------:|--------:|-------:|-------:|
|1  |colCounts | 383.308| 424.3445| 430.9613| 429.1460| 438.560| 487.804|
|2  |rowCounts | 422.616| 462.4905| 489.6768| 478.8885| 505.904| 609.596|


|   |expr      |      min|       lq|     mean|  median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowCounts | 1.102549| 1.089894| 1.136243| 1.11591| 1.153557| 1.249674|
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
|2  |colSums   | 0.283649| 0.3019185| 0.3078687| 0.3061075| 0.3113080| 0.378846|
|1  |colCounts | 0.374223| 0.4281285| 0.4334901| 0.4320510| 0.4455685| 0.470556|
|3  |apply+sum | 0.892431| 0.9421225| 1.0271213| 0.9553230| 0.9792585| 7.588679|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |colSums   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |colCounts | 1.319317| 1.418027| 1.408035| 1.411436| 1.431279|  1.242077|
|3  |apply+sum | 3.146251| 3.120453| 3.336231| 3.120874| 3.145626| 20.031039|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCounts | 0.419181| 0.4695875| 0.4822081| 0.4806745| 0.497554| 0.630318|
|2  |rowSums   | 0.548795| 0.5956195| 0.6178897| 0.6129265| 0.627815| 0.862455|
|3  |apply+sum | 0.940845| 0.9965870| 1.1372384| 1.0248695| 1.087203| 7.778468|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowSums   | 1.309208| 1.268389| 1.281376| 1.275138| 1.261803|  1.368286|
|3  |apply+sum | 2.244484| 2.122260| 2.358398| 2.132149| 2.185096| 12.340546|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+1000x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,1000x100,benchmark.png)
![](figures/rowCounts,logical,1000x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|   median|       uq|     max|
|:--|:---------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCounts | 374.223| 428.1285| 433.4901| 432.0510| 445.5685| 470.556|
|2  |rowCounts | 419.181| 469.5875| 482.2081| 480.6745| 497.5540| 630.318|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.120137| 1.096838| 1.112386| 1.112541| 1.116672| 1.339517|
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
|1  |colCounts | 0.002293| 0.0028015| 0.0035381| 0.0033520| 0.0038235| 0.018908|
|2  |colSums   | 0.003798| 0.0045605| 0.0053513| 0.0052550| 0.0057675| 0.019429|
|3  |apply+sum | 0.024747| 0.0262070| 0.0285373| 0.0268825| 0.0274985| 0.120970|


|   |expr      |       min|       lq|     mean|   median|       uq|      max|
|:--|:---------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts |  1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colSums   |  1.656345| 1.627878| 1.512498| 1.567721| 1.508435| 1.027554|
|3  |apply+sum | 10.792412| 9.354631| 8.065813| 8.019839| 7.191971| 6.397821|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.002222| 0.0026485| 0.0032347| 0.0032100| 0.0035880| 0.015772|
|2  |rowSums   | 0.004302| 0.0048510| 0.0054262| 0.0052510| 0.0058255| 0.011942|
|3  |apply+sum | 0.023535| 0.0258075| 0.0273135| 0.0263195| 0.0268825| 0.099029|


|   |expr      |       min|       lq|     mean|   median|       uq|       max|
|:--|:---------|---------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts |  1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowSums   |  1.936094| 1.831603| 1.677487| 1.635825| 1.623606| 0.7571646|
|3  |apply+sum | 10.591809| 9.744195| 8.443931| 8.199221| 7.492336| 6.2787852|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+10x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,10x10,benchmark.png)
![](figures/rowCounts,integer,10x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |   min|     lq|    mean| median|     uq|    max|
|:--|:---------|-----:|------:|-------:|------:|------:|------:|
|2  |rowCounts | 2.222| 2.6485| 3.23469|  3.210| 3.5880| 15.772|
|1  |colCounts | 2.293| 2.8015| 3.53806|  3.352| 3.8235| 18.908|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCounts | 1.031953| 1.057768| 1.093786| 1.044237| 1.065635| 1.198833|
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



|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCounts | 0.010445| 0.0126730| 0.0170758| 0.0139835| 0.016229| 0.093073|
|2  |colSums   | 0.029516| 0.0359625| 0.0408783| 0.0377455| 0.040060| 0.124020|
|3  |apply+sum | 0.228370| 0.2519925| 0.2857206| 0.2580300| 0.274001| 0.732747|


|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|2  |colSums   |  2.82585|  2.837726|  2.393927|  2.699288|  2.468421| 1.332502|
|3  |apply+sum | 21.86405| 19.884203| 16.732440| 18.452462| 16.883419| 7.872820|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.010860| 0.0123190| 0.0136971| 0.0132745| 0.0142145| 0.028862|
|2  |rowSums   | 0.056928| 0.0617980| 0.0648060| 0.0647825| 0.0663010| 0.100460|
|3  |apply+sum | 0.230838| 0.2416085| 0.2545254| 0.2503970| 0.2572635| 0.395045|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |rowSums   |  5.241989|  5.016479|  4.731356|  4.880222|  4.664322|  3.480701|
|3  |apply+sum | 21.255801| 19.612672| 18.582373| 18.863008| 18.098667| 13.687374|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+100x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,100x100,benchmark.png)
![](figures/rowCounts,integer,100x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|     lq|     mean|  median|      uq|    max|
|:--|:---------|------:|------:|--------:|-------:|-------:|------:|
|2  |rowCounts | 10.860| 12.319| 13.69714| 13.2745| 14.2145| 28.862|
|1  |colCounts | 10.445| 12.673| 17.07585| 13.9835| 16.2290| 93.073|


|   |expr      |       min|       lq|     mean|   median|       uq|      max|
|:--|:---------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCounts | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCounts | 0.9617864| 1.028736| 1.246673| 1.053411| 1.141722| 3.224759|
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
|1  |colCounts | 0.009282| 0.0103720| 0.0115336| 0.0112295| 0.0121930| 0.025216|
|2  |colSums   | 0.031558| 0.0333745| 0.0349191| 0.0343625| 0.0359940| 0.047204|
|3  |apply+sum | 0.105750| 0.1080600| 0.1122500| 0.1097870| 0.1129735| 0.209237|


|   |expr      |       min|       lq|     mean|  median|       uq|      max|
|:--|:---------|---------:|--------:|--------:|-------:|--------:|--------:|
|1  |colCounts |  1.000000|  1.00000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |colSums   |  3.399914|  3.21775| 3.027601| 3.06002| 2.952022| 1.871986|
|3  |apply+sum | 11.393019| 10.41843| 9.732430| 9.77666| 9.265439| 8.297787|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.011140| 0.0124120| 0.0161970| 0.0133200| 0.0152615| 0.061689|
|3  |apply+sum | 0.102122| 0.1074575| 0.1216226| 0.1097985| 0.1207795| 0.244927|
|2  |rowSums   | 0.156152| 0.1682610| 0.1756082| 0.1736535| 0.1798935| 0.207396|


|   |expr      |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|3  |apply+sum |  9.167145|  8.657549|  7.508977|  8.243131|  7.913999| 3.970351|
|2  |rowSums   | 14.017235| 13.556316| 10.842050| 13.037050| 11.787406| 3.361961|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+1000x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,1000x10,benchmark.png)
![](figures/rowCounts,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|     lq|     mean|  median|      uq|    max|
|:--|:---------|------:|------:|--------:|-------:|-------:|------:|
|1  |colCounts |  9.282| 10.372| 11.53360| 11.2295| 12.1930| 25.216|
|2  |rowCounts | 11.140| 12.412| 16.19696| 13.3200| 15.2615| 61.689|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.200172| 1.196683| 1.404328| 1.186161| 1.251661| 2.446423|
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



|   |expr      |      min|       lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colCounts | 0.013238| 0.015355| 0.0188765| 0.017091| 0.0204835| 0.043372|
|2  |colSums   | 0.032073| 0.037707| 0.0418777| 0.039496| 0.0435440| 0.084193|
|3  |apply+sum | 1.253485| 1.438982| 1.5679263| 1.505296| 1.5559730| 6.276478|


|   |expr      |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|2  |colSums   |  2.422798|  2.455682|  2.218513|  2.310924|  2.125809|   1.941183|
|3  |apply+sum | 94.688397| 93.714230| 83.062519| 88.075361| 75.962262| 144.712672|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCounts | 0.011087| 0.0123690| 0.0152538| 0.013922| 0.0164015| 0.056196|
|2  |rowSums   | 0.052483| 0.0555225| 0.0575326| 0.057096| 0.0592305| 0.068860|
|3  |apply+sum | 1.224001| 1.4589555| 1.5410333| 1.494690| 1.5599475| 6.240909|


|   |expr      |        min|         lq|      mean|     median|        uq|        max|
|:--|:---------|----------:|----------:|---------:|----------:|---------:|----------:|
|1  |rowCounts |   1.000000|   1.000000|   1.00000|   1.000000|  1.000000|   1.000000|
|2  |rowSums   |   4.733742|   4.488843|   3.77169|   4.101135|  3.611286|   1.225354|
|3  |apply+sum | 110.399657| 117.952583| 101.02619| 107.361694| 95.110051| 111.056107|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+10x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,10x1000,benchmark.png)
![](figures/rowCounts,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|     lq|     mean| median|      uq|    max|
|:--|:---------|------:|------:|--------:|------:|-------:|------:|
|2  |rowCounts | 11.087| 12.369| 15.25380| 13.922| 16.4015| 56.196|
|1  |colCounts | 13.238| 15.355| 18.87646| 17.091| 20.4835| 43.372|


|   |expr      |      min|      lq|     mean|   median|      uq|       max|
|:--|:---------|--------:|-------:|--------:|--------:|-------:|---------:|
|2  |rowCounts | 1.000000| 1.00000| 1.000000| 1.000000| 1.00000| 1.0000000|
|1  |colCounts | 1.194011| 1.24141| 1.237492| 1.227625| 1.24888| 0.7717987|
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



|   |expr      |      min|       lq|      mean|    median|        uq|       max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|---------:|
|1  |colCounts | 0.087810| 0.092565| 0.0980098| 0.0942315| 0.0979315|  0.229275|
|2  |colSums   | 0.277676| 0.305035| 0.3095655| 0.3076890| 0.3127705|  0.353407|
|3  |apply+sum | 2.132134| 2.336612| 2.5101674| 2.3681825| 2.4172225| 15.598371|


|   |expr      |       min|       lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|--------:|---------:|---------:|---------:|---------:|
|1  |colCounts |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |colSums   |  3.162237|  3.29536|  3.158516|  3.265246|  3.193768|  1.541411|
|3  |apply+sum | 24.281221| 25.24293| 25.611389| 25.131538| 24.682789| 68.033458|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|       uq|       max|
|:--|:---------|--------:|---------:|---------:|--------:|--------:|---------:|
|1  |rowCounts | 0.071197| 0.0808215| 0.0841404| 0.082646| 0.086491|  0.104620|
|2  |rowSums   | 0.435050| 0.4730410| 0.4814719| 0.486339| 0.490633|  0.521558|
|3  |apply+sum | 2.151734| 2.3206970| 2.4890589| 2.353131| 2.377585| 15.677417|


|   |expr      |      min|       lq|     mean|    median|        uq|        max|
|:--|:---------|--------:|--------:|--------:|---------:|---------:|----------:|
|1  |rowCounts |  1.00000|  1.00000|  1.00000|  1.000000|  1.000000|   1.000000|
|2  |rowSums   |  6.11051|  5.85291|  5.72224|  5.884604|  5.672648|   4.985261|
|3  |apply+sum | 30.22226| 28.71386| 29.58219| 28.472413| 27.489398| 149.851051|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+100x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,100x1000,benchmark.png)
![](figures/rowCounts,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|     max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|-------:|
|2  |rowCounts | 71.197| 80.8215| 84.14045| 82.6460| 86.4910| 104.620|
|1  |colCounts | 87.810| 92.5650| 98.00981| 94.2315| 97.9315| 229.275|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCounts | 1.233338| 1.145302| 1.164836| 1.140182| 1.132274| 2.191503|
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



|   |expr      |      min|        lq|      mean|    median|        uq|       max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colCounts | 0.068476| 0.0819115| 0.0935253| 0.0879835| 0.1056505|  0.154761|
|2  |colSums   | 0.283256| 0.3104660| 0.3449804| 0.3377485| 0.3755830|  0.481798|
|3  |apply+sum | 0.876372| 0.9866795| 1.2280825| 1.0587110| 1.2150945| 14.465182|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |colSums   |  4.136573|  3.790261|  3.688631|  3.838771|  3.554957|  3.113174|
|3  |apply+sum | 12.798236| 12.045677| 13.131016| 12.033063| 11.501077| 93.467876|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.082588| 0.0948910| 0.0969250| 0.0965865| 0.0985230| 0.124809|
|2  |rowSums   | 0.523832| 0.5929515| 0.5958265| 0.5951335| 0.6021955| 0.645276|
|3  |apply+sum | 0.921413| 0.9553470| 1.0375195| 0.9633620| 0.9861130| 7.788342|


|   |expr      |       min|        lq|      mean|   median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|--------:|---------:|---------:|
|1  |rowCounts |  1.000000|  1.000000|  1.000000| 1.000000|  1.000000|  1.000000|
|2  |rowSums   |  6.342713|  6.248764|  6.147295| 6.161663|  6.112233|  5.170108|
|3  |apply+sum | 11.156742| 10.067836| 10.704355| 9.974085| 10.008962| 62.402086|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+1000x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,1000x100,benchmark.png)
![](figures/rowCounts,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|       uq|     max|
|:--|:---------|------:|-------:|--------:|-------:|--------:|-------:|
|1  |colCounts | 68.476| 81.9115| 93.52532| 87.9835| 105.6505| 154.761|
|2  |rowCounts | 82.588| 94.8910| 96.92499| 96.5865|  98.5230| 124.809|


|   |expr      |      min|       lq|    mean|  median|       uq|       max|
|:--|:---------|--------:|--------:|-------:|-------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.000000| 1.00000| 1.00000| 1.000000| 1.0000000|
|2  |rowCounts | 1.206087| 1.158458| 1.03635| 1.09778| 0.932537| 0.8064629|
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
|1  |colCounts | 0.002233| 0.0027960| 0.0035775| 0.0032935| 0.0036445| 0.032504|
|2  |colSums   | 0.003819| 0.0045290| 0.0055527| 0.0050905| 0.0058895| 0.020740|
|3  |apply+sum | 0.023869| 0.0262565| 0.0284082| 0.0269895| 0.0278260| 0.117730|


|   |expr      |       min|       lq|     mean|   median|       uq|       max|
|:--|:---------|---------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts |  1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colSums   |  1.710255| 1.619814| 1.552118| 1.545620| 1.615997| 0.6380753|
|3  |apply+sum | 10.689207| 9.390737| 7.940847| 8.194778| 7.635066| 3.6220158|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.002174| 0.0026200| 0.0032230| 0.0031695| 0.0035350| 0.018426|
|2  |rowSums   | 0.003978| 0.0047760| 0.0053043| 0.0051275| 0.0057135| 0.014202|
|3  |apply+sum | 0.023799| 0.0255925| 0.0277121| 0.0261810| 0.0268465| 0.116982|


|   |expr      |       min|       lq|     mean|   median|       uq|       max|
|:--|:---------|---------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts |  1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowSums   |  1.829807| 1.822901| 1.645740| 1.617763| 1.616266| 0.7707587|
|3  |apply+sum | 10.947102| 9.768130| 8.598161| 8.260293| 7.594484| 6.3487463|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+10x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,10x10,benchmark.png)
![](figures/rowCounts,double,10x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |   min|    lq|    mean| median|     uq|    max|
|:--|:---------|-----:|-----:|-------:|------:|------:|------:|
|2  |rowCounts | 2.174| 2.620| 3.22303| 3.1695| 3.5350| 18.426|
|1  |colCounts | 2.233| 2.796| 3.57748| 3.2935| 3.6445| 32.504|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCounts | 1.027139| 1.067176| 1.109974| 1.039123| 1.030976| 1.764029|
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



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCounts | 0.013124| 0.0140760| 0.0161212| 0.014750| 0.0154090| 0.106093|
|2  |colSums   | 0.024077| 0.0258635| 0.0279816| 0.026629| 0.0277445| 0.064619|
|3  |apply+sum | 0.242402| 0.2564940| 0.2694924| 0.262262| 0.2709900| 0.537060|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|2  |colSums   |  1.834578|  1.837418|  1.735698|  1.805356|  1.800539| 0.6090788|
|3  |apply+sum | 18.470131| 18.222080| 16.716608| 17.780475| 17.586475| 5.0621624|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.013848| 0.0148670| 0.0157788| 0.0154355| 0.0159365| 0.034969|
|2  |rowSums   | 0.047722| 0.0488950| 0.0509519| 0.0506600| 0.0519290| 0.070615|
|3  |apply+sum | 0.201478| 0.2083145| 0.2164374| 0.2138785| 0.2186640| 0.340036|


|   |expr      |       min|        lq|     mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|--------:|---------:|---------:|--------:|
|1  |rowCounts |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000| 1.000000|
|2  |rowSums   |  3.446129|  3.288828|  3.22913|  3.282045|  3.258495| 2.019360|
|3  |apply+sum | 14.549249| 14.011872| 13.71695| 13.856273| 13.720955| 9.723927|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+100x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,100x100,benchmark.png)
![](figures/rowCounts,double,100x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|     lq|     mean|  median|      uq|     max|
|:--|:---------|------:|------:|--------:|-------:|-------:|-------:|
|1  |colCounts | 13.124| 14.076| 16.12124| 14.7500| 15.4090| 106.093|
|2  |rowCounts | 13.848| 14.867| 15.77883| 15.4355| 15.9365|  34.969|


|   |expr      |      min|       lq|      mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.055166| 1.056195| 0.9787603| 1.046475| 1.034233| 0.329607|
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
|1  |colCounts | 0.011799| 0.0127670| 0.0133548| 0.0131585| 0.0138015| 0.027460|
|2  |colSums   | 0.024287| 0.0252075| 0.0264618| 0.0259090| 0.0268305| 0.047481|
|3  |apply+sum | 0.133816| 0.1378435| 0.1427070| 0.1411845| 0.1429125| 0.243175|


|   |expr      |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|2  |colSums   |  2.058395|  1.974426|  1.981443|  1.968993|  1.944028| 1.729097|
|3  |apply+sum | 11.341300| 10.796859| 10.685809| 10.729528| 10.354853| 8.855608|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.013398| 0.0137970| 0.0147703| 0.0144185| 0.0147525| 0.055891|
|3  |apply+sum | 0.092042| 0.0937970| 0.0966242| 0.0948180| 0.0975075| 0.165540|
|2  |rowSums   | 0.146152| 0.1467195| 0.1480150| 0.1471245| 0.1475610| 0.181955|


|   |expr      |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|3  |apply+sum |  6.869831|  6.798362|  6.541794|  6.576135|  6.609558| 2.961836|
|2  |rowSums   | 10.908494| 10.634160| 10.021128| 10.203870| 10.002440| 3.255533|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+1000x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,1000x10,benchmark.png)
![](figures/rowCounts,double,1000x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|     lq|     mean|  median|      uq|    max|
|:--|:---------|------:|------:|--------:|-------:|-------:|------:|
|1  |colCounts | 11.799| 12.767| 13.35482| 13.1585| 13.8015| 27.460|
|2  |rowCounts | 13.398| 13.797| 14.77029| 14.4185| 14.7525| 55.891|


|   |expr      |     min|       lq|     mean|   median|       uq|     max|
|:--|:---------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCounts | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowCounts | 1.13552| 1.080677| 1.105989| 1.095756| 1.068906| 2.03536|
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



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.014732| 0.015783| 0.0179061| 0.0167195| 0.0182415| 0.059530|
|2  |colSums   | 0.025502| 0.027717| 0.0296564| 0.0288585| 0.0301245| 0.057184|
|3  |apply+sum | 1.106627| 1.271931| 1.3629297| 1.3070585| 1.3448130| 5.556097|


|   |expr      |       min|       lq|      mean|    median|        uq|        max|
|:--|:---------|---------:|--------:|---------:|---------:|---------:|----------:|
|1  |colCounts |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.0000000|
|2  |colSums   |  1.731062|  1.75613|  1.656214|  1.726039|  1.651427|  0.9605913|
|3  |apply+sum | 75.117228| 80.58870| 76.115212| 78.175693| 73.722720| 93.3327230|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCounts | 0.014291| 0.0158415| 0.0176502| 0.016727| 0.0180775| 0.059276|
|2  |rowSums   | 0.040556| 0.0438760| 0.0449569| 0.044892| 0.0458565| 0.058466|
|3  |apply+sum | 1.114919| 1.2641360| 1.3580466| 1.323667| 1.3674725| 6.067168|


|   |expr      |      min|        lq|      mean|    median|        uq|         max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|-----------:|
|1  |rowCounts |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|   1.0000000|
|2  |rowSums   |  2.83787|  2.769687|  2.547102|  2.683805|  2.536662|   0.9863351|
|3  |apply+sum | 78.01546| 79.799009| 76.942236| 79.133556| 75.645001| 102.3545448|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+10x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,10x1000,benchmark.png)
![](figures/rowCounts,double,10x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCounts | 14.732| 15.7830| 17.90614| 16.7195| 18.2415| 59.530|
|2  |rowCounts | 14.291| 15.8415| 17.65021| 16.7270| 18.0775| 59.276|


|   |expr      |       min|       lq|      mean|   median|        uq|       max|
|:--|:---------|---------:|--------:|---------:|--------:|---------:|---------:|
|1  |colCounts | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowCounts | 0.9700652| 1.003707| 0.9857071| 1.000449| 0.9910095| 0.9957332|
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



|   |expr      |      min|        lq|      mean|    median|        uq|       max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colCounts | 0.102615| 0.1145450| 0.1195726| 0.1186130| 0.1248295|  0.147466|
|2  |colSums   | 0.194911| 0.2209595| 0.2266574| 0.2247445| 0.2313260|  0.272194|
|3  |apply+sum | 2.348043| 2.5221395| 2.8311107| 2.5890480| 2.6325310| 15.270686|


|   |expr      |      min|        lq|      mean|    median|        uq|        max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|----------:|
|1  |colCounts |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|2  |colSums   |  1.89944|  1.929019|  1.895563|  1.894771|  1.853136|   1.845808|
|3  |apply+sum | 22.88206| 22.018766| 23.676913| 21.827692| 21.089013| 103.553945|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|       max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|---------:|
|1  |rowCounts | 0.110687| 0.1198975| 0.1244908| 0.123656| 0.1269670|  0.147423|
|2  |rowSums   | 0.338099| 0.3692410| 0.3827900| 0.380688| 0.3904615|  0.445374|
|3  |apply+sum | 1.907275| 2.0327315| 2.3501500| 2.101565| 2.1470085| 14.470089|


|   |expr      |      min|        lq|      mean|    median|        uq|       max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowCounts |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |rowSums   |  3.05455|  3.079639|  3.074846|  3.078605|  3.075299|  3.021062|
|3  |apply+sum | 17.23125| 16.953911| 18.878099| 16.995257| 16.909973| 98.153538|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+100x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,100x1000,benchmark.png)
![](figures/rowCounts,double,100x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|  median|       uq|     max|
|:--|:---------|-------:|--------:|--------:|-------:|--------:|-------:|
|1  |colCounts | 102.615| 114.5450| 119.5726| 118.613| 124.8295| 147.466|
|2  |rowCounts | 110.687| 119.8975| 124.4908| 123.656| 126.9670| 147.423|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts | 1.078663| 1.046728| 1.041131| 1.042516| 1.017123| 0.9997084|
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



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts | 0.096796| 0.1044915| 0.1094700| 0.1076220| 0.1109590| 0.152289|
|2  |colSums   | 0.198846| 0.2156015| 0.2224934| 0.2216690| 0.2266735| 0.251616|
|3  |apply+sum | 0.751493| 0.7929420| 0.9405371| 0.8129645| 0.8438040| 6.534184|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colSums   | 2.054279| 2.063340| 2.032461| 2.059700| 2.042858|  1.652227|
|3  |apply+sum | 7.763678| 7.588579| 8.591738| 7.553888| 7.604647| 42.906474|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts | 0.114910| 0.1235130| 0.1302946| 0.1290770| 0.1351435| 0.162769|
|2  |rowSums   | 0.440184| 0.4751095| 0.4887844| 0.4882810| 0.5003640| 0.557820|
|3  |apply+sum | 0.789258| 0.8400745| 1.0009818| 0.8642185| 0.9244325| 6.576823|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowSums   | 3.830685| 3.846636| 3.751380| 3.782866| 3.702464|  3.427065|
|3  |apply+sum | 6.868488| 6.801507| 7.682453| 6.695372| 6.840377| 40.405870|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+1000x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,1000x100,benchmark.png)
![](figures/rowCounts,double,1000x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|  median|       uq|     max|
|:--|:---------|-------:|--------:|--------:|-------:|--------:|-------:|
|1  |colCounts |  96.796| 104.4915| 109.4699| 107.622| 110.9590| 152.289|
|2  |rowCounts | 114.910| 123.5130| 130.2945| 129.077| 135.1435| 162.769|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts | 1.187136| 1.182039| 1.190231| 1.199355| 1.217959| 1.068817|
_Figure: Benchmarking of colCounts() and rowCounts() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,double,1000x100,benchmark.png)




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
Total processing time was 40.74 secs.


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
Copyright Henrik Bengtsson. Last updated on 2019-09-10 15:00:05 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>




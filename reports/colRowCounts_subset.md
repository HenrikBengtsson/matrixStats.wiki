




[matrixStats]: Benchmark report

---------------------------------------



# colCounts() and rowCounts() benchmarks on subsetted computation

This report benchmark the performance of colCounts() and rowCounts() on subsetted computation.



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
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X, rows, cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows, cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X, cols, rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols, rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on logical+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S            | 0.002303| 0.0023880| 0.0043689| 0.0024640| 0.0025710| 0.186184|
|2  |colCounts(X, rows, cols) | 0.002495| 0.0025875| 0.0027072| 0.0026465| 0.0027850| 0.005076|
|3  |colCounts(X[rows, cols]) | 0.003121| 0.0034270| 0.0036064| 0.0035115| 0.0036535| 0.009805|


|   |expr                     |      min|       lq|      mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCounts_X_S            | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colCounts(X, rows, cols) | 1.083370| 1.083543| 0.6196506| 1.074067| 1.083236| 0.0272634|
|3  |colCounts(X[rows, cols]) | 1.355189| 1.435092| 0.8254721| 1.425122| 1.421042| 0.0526630|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on logical+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCounts_X_S            | 0.002372| 0.0024550| 0.0026542| 0.002495| 0.0026080| 0.009268|
|2  |rowCounts(X, cols, rows) | 0.002607| 0.0027030| 0.0047584| 0.002765| 0.0028840| 0.194956|
|3  |rowCounts(X[cols, rows]) | 0.003170| 0.0034065| 0.0036031| 0.003480| 0.0036395| 0.008115|


|   |expr                     |      min|       lq|     mean|   median|       uq|        max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |rowCounts_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000000|
|2  |rowCounts(X, cols, rows) | 1.099072| 1.101018| 1.792735| 1.108216| 1.105828| 21.0353906|
|3  |rowCounts(X[cols, rows]) | 1.336425| 1.387576| 1.357503| 1.394790| 1.395514|  0.8755934|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on logical+10x10 data  as well as rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,logical,10x10,benchmark.png)
![](figures/rowCounts_X_S,logical,10x10,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|    lq|    mean| median|    uq|     max|
|:--|:-------------|-----:|-----:|-------:|------:|-----:|-------:|
|1  |colCounts_X_S | 2.303| 2.388| 4.36893|  2.464| 2.571| 186.184|
|2  |rowCounts_X_S | 2.372| 2.455| 2.65424|  2.495| 2.608|   9.268|


|   |expr          |      min|       lq|      mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCounts_X_S | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts_X_S | 1.029961| 1.028057| 0.6075263| 1.012581| 1.014391| 0.0497787|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,logical,10x10,benchmark.png)

#### 100x100 matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X, rows, cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows, cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X, cols, rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols, rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on logical+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S            | 0.017751| 0.019321| 0.0214089| 0.0200165| 0.0207595| 0.036479|
|2  |colCounts(X, rows, cols) | 0.032234| 0.033553| 0.0371744| 0.0343510| 0.0424415| 0.055580|
|3  |colCounts(X[rows, cols]) | 0.036777| 0.038633| 0.0445493| 0.0395500| 0.0532105| 0.109627|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(X, rows, cols) | 1.815898| 1.736608| 1.736401| 1.716134| 2.044437| 1.523616|
|3  |colCounts(X[rows, cols]) | 2.071827| 1.999534| 2.080879| 1.975870| 2.563188| 3.005209|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on logical+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S            | 0.019853| 0.0215080| 0.0223618| 0.0223565| 0.0231365| 0.026172|
|2  |rowCounts(X, cols, rows) | 0.023021| 0.0274755| 0.0286646| 0.0287710| 0.0298870| 0.042870|
|3  |rowCounts(X[cols, rows]) | 0.027926| 0.0302070| 0.0317373| 0.0310900| 0.0317405| 0.085693|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(X, cols, rows) | 1.159573| 1.277455| 1.281853| 1.286919| 1.291768| 1.638010|
|3  |rowCounts(X[cols, rows]) | 1.406639| 1.404454| 1.419262| 1.390647| 1.371880| 3.274224|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on logical+100x100 data  as well as rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,logical,100x100,benchmark.png)
![](figures/rowCounts_X_S,logical,100x100,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|     lq|     mean|  median|      uq|    max|
|:--|:-------------|------:|------:|--------:|-------:|-------:|------:|
|1  |colCounts_X_S | 17.751| 19.321| 21.40887| 20.0165| 20.7595| 36.479|
|2  |rowCounts_X_S | 19.853| 21.508| 22.36185| 22.3565| 23.1365| 26.172|


|   |expr          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts_X_S | 1.118416| 1.113193| 1.044513| 1.116904| 1.114502| 0.7174539|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,logical,100x100,benchmark.png)

#### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X, rows, cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows, cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X, cols, rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols, rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on logical+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S            | 0.016148| 0.0173390| 0.0181554| 0.0177540| 0.0182050| 0.045757|
|2  |colCounts(X, rows, cols) | 0.028717| 0.0299810| 0.0310597| 0.0308545| 0.0313015| 0.058202|
|3  |colCounts(X[rows, cols]) | 0.032398| 0.0345075| 0.0351475| 0.0351335| 0.0357120| 0.043303|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCounts(X, rows, cols) | 1.778363| 1.729108| 1.710767| 1.737890| 1.719390| 1.2719802|
|3  |colCounts(X[rows, cols]) | 2.006317| 1.990167| 1.935922| 1.978906| 1.961659| 0.9463689|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on logical+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S            | 0.019683| 0.021969| 0.0234322| 0.0227680| 0.0236240| 0.063110|
|2  |rowCounts(X, cols, rows) | 0.025843| 0.028971| 0.0305426| 0.0304845| 0.0318325| 0.045051|
|3  |rowCounts(X[cols, rows]) | 0.029535| 0.032438| 0.0332086| 0.0330880| 0.0339705| 0.042344|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts(X, cols, rows) | 1.312960| 1.318722| 1.303442| 1.338919| 1.347464| 0.7138488|
|3  |rowCounts(X[cols, rows]) | 1.500533| 1.476535| 1.417218| 1.453268| 1.437966| 0.6709555|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on logical+1000x10 data  as well as rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,logical,1000x10,benchmark.png)
![](figures/rowCounts_X_S,logical,1000x10,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|     lq|     mean| median|     uq|    max|
|:--|:-------------|------:|------:|--------:|------:|------:|------:|
|1  |colCounts_X_S | 16.148| 17.339| 18.15542| 17.754| 18.205| 45.757|
|2  |rowCounts_X_S | 19.683| 21.969| 23.43224| 22.768| 23.624| 63.110|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts_X_S | 1.218913| 1.267028| 1.290647| 1.282415| 1.297665| 1.379242|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,logical,1000x10,benchmark.png)

#### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X, rows, cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows, cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X, cols, rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols, rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on logical+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S            | 0.017394| 0.0191710| 0.0204303| 0.0201145| 0.0206135| 0.065187|
|3  |colCounts(X[rows, cols]) | 0.027698| 0.0296310| 0.0308117| 0.0305395| 0.0311430| 0.043858|
|2  |colCounts(X, rows, cols) | 0.034264| 0.0362065| 0.0378580| 0.0373730| 0.0389605| 0.051487|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |colCounts(X[rows, cols]) | 1.592388| 1.545616| 1.508134| 1.518283| 1.510806| 0.6728029|
|2  |colCounts(X, rows, cols) | 1.969875| 1.888608| 1.853029| 1.858013| 1.890048| 0.7898354|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on logical+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCounts_X_S            | 0.019670| 0.0217300| 0.0228578| 0.022541| 0.0233575| 0.064391|
|2  |rowCounts(X, cols, rows) | 0.024451| 0.0282260| 0.0294147| 0.029515| 0.0304565| 0.041553|
|3  |rowCounts(X[cols, rows]) | 0.029231| 0.0306905| 0.0318956| 0.031776| 0.0325565| 0.045800|


|   |expr                     |     min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|-------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts_X_S            | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts(X, cols, rows) | 1.24306| 1.298942| 1.286854| 1.309392| 1.303928| 0.6453231|
|3  |rowCounts(X[cols, rows]) | 1.48607| 1.412356| 1.395392| 1.409698| 1.393835| 0.7112795|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on logical+10x1000 data  as well as rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,logical,10x1000,benchmark.png)
![](figures/rowCounts_X_S,logical,10x1000,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|     lq|     mean|  median|      uq|    max|
|:--|:-------------|------:|------:|--------:|-------:|-------:|------:|
|1  |colCounts_X_S | 17.394| 19.171| 20.43033| 20.1145| 20.6135| 65.187|
|2  |rowCounts_X_S | 19.670| 21.730| 22.85783| 22.5410| 23.3575| 64.391|


|   |expr          |     min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts_X_S | 1.13085| 1.133483| 1.118818| 1.120634| 1.133117| 0.987789|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,logical,10x1000,benchmark.png)

#### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X, rows, cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows, cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X, cols, rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols, rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on logical+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCounts_X_S            | 0.199000| 0.2108625| 0.2124668| 0.211757| 0.2145595| 0.228765|
|2  |colCounts(X, rows, cols) | 0.280719| 0.3012725| 0.3044303| 0.302575| 0.3049045| 0.342302|
|3  |colCounts(X[rows, cols]) | 0.362175| 0.3844810| 0.3861080| 0.385378| 0.3868980| 0.471689|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(X, rows, cols) | 1.410648| 1.428763| 1.432837| 1.428878| 1.421072| 1.496304|
|3  |colCounts(X[rows, cols]) | 1.819975| 1.823373| 1.817263| 1.819907| 1.803220| 2.061893|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on logical+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S            | 0.194630| 0.220828| 0.2259808| 0.2277215| 0.2297845| 0.264580|
|3  |rowCounts(X[cols, rows]) | 0.272900| 0.292602| 0.3023960| 0.2994885| 0.3071045| 0.372910|
|2  |rowCounts(X, cols, rows) | 0.254128| 0.288635| 0.2977182| 0.3009140| 0.3049770| 0.364147|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowCounts(X[cols, rows]) | 1.402148| 1.325022| 1.338149| 1.315152| 1.336489| 1.409441|
|2  |rowCounts(X, cols, rows) | 1.305698| 1.307058| 1.317449| 1.321412| 1.327230| 1.376321|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on logical+100x1000 data  as well as rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,logical,100x1000,benchmark.png)
![](figures/rowCounts_X_S,logical,100x1000,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|       lq|     mean|   median|       uq|     max|
|:--|:-------------|------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCounts_X_S | 199.00| 210.8625| 212.4668| 211.7570| 214.5595| 228.765|
|2  |rowCounts_X_S | 194.63| 220.8280| 225.9808| 227.7215| 229.7845| 264.580|


|   |expr          |       min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts_X_S | 0.9780402| 1.047261| 1.063605| 1.075391| 1.070959| 1.156558|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,logical,100x1000,benchmark.png)

#### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X, rows, cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows, cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X, cols, rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols, rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on logical+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S            | 0.181927| 0.1989095| 0.2040073| 0.2026220| 0.2055355| 0.301786|
|3  |colCounts(X[rows, cols]) | 0.250367| 0.2715335| 0.2819560| 0.2783125| 0.2811905| 0.574843|
|2  |colCounts(X, rows, cols) | 0.260470| 0.2833715| 0.2919052| 0.2905965| 0.2934640| 0.460213|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |colCounts(X[rows, cols]) | 1.376195| 1.365111| 1.382088| 1.373555| 1.368087| 1.904803|
|2  |colCounts(X, rows, cols) | 1.431728| 1.424625| 1.430857| 1.434180| 1.427802| 1.524965|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on logical+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S            | 0.195434| 0.2257900| 0.2482101| 0.2324315| 0.2563870| 0.336980|
|2  |rowCounts(X, cols, rows) | 0.272112| 0.3020490| 0.3285982| 0.3119390| 0.3336715| 0.447194|
|3  |rowCounts(X[cols, rows]) | 0.274644| 0.3049025| 0.3444475| 0.3181440| 0.3432090| 0.517187|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(X, cols, rows) | 1.392347| 1.337743| 1.323871| 1.342069| 1.301437| 1.327064|
|3  |rowCounts(X[cols, rows]) | 1.405303| 1.350381| 1.387726| 1.368765| 1.338637| 1.534771|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on logical+1000x100 data  as well as rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,logical,1000x100,benchmark.png)
![](figures/rowCounts_X_S,logical,1000x100,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCounts_X_S | 181.927| 198.9095| 204.0073| 202.6220| 205.5355| 301.786|
|2  |rowCounts_X_S | 195.434| 225.7900| 248.2101| 232.4315| 256.3870| 336.980|


|   |expr          |      min|       lq|     mean|   median|      uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowCounts_X_S | 1.074244| 1.135139| 1.216672| 1.147119| 1.24741| 1.116619|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on logical+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,logical,1000x100,benchmark.png)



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
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X, rows, cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows, cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X, cols, rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols, rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S            | 0.002162| 0.002230| 0.0027353| 0.0023020| 0.0024060| 0.041164|
|2  |colCounts(X, rows, cols) | 0.002373| 0.002478| 0.0026165| 0.0025765| 0.0027070| 0.004252|
|3  |colCounts(X[rows, cols]) | 0.002941| 0.003270| 0.0035178| 0.0033785| 0.0035395| 0.011665|


|   |expr                     |      min|       lq|      mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCounts_X_S            | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colCounts(X, rows, cols) | 1.097595| 1.111211| 0.9565607| 1.119244| 1.125104| 0.1032941|
|3  |colCounts(X[rows, cols]) | 1.360315| 1.466368| 1.2860736| 1.467637| 1.471114| 0.2833787|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S            | 0.002175| 0.0022510| 0.0026267| 0.0023485| 0.0025185| 0.008266|
|2  |rowCounts(X, cols, rows) | 0.002357| 0.0024750| 0.0032715| 0.0025240| 0.0027130| 0.047564|
|3  |rowCounts(X[cols, rows]) | 0.002965| 0.0032525| 0.0036204| 0.0033290| 0.0035195| 0.012244|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(X, cols, rows) | 1.083678| 1.099511| 1.245468| 1.074729| 1.077228| 5.754174|
|3  |rowCounts(X[cols, rows]) | 1.363218| 1.444913| 1.378286| 1.417501| 1.397459| 1.481248|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on integer+10x10 data  as well as rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,integer,10x10,benchmark.png)
![](figures/rowCounts_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|    lq|    mean| median|     uq|    max|
|:--|:-------------|-----:|-----:|-------:|------:|------:|------:|
|1  |colCounts_X_S | 2.162| 2.230| 2.73531| 2.3020| 2.4060| 41.164|
|2  |rowCounts_X_S | 2.175| 2.251| 2.62674| 2.3485| 2.5185|  8.266|


|   |expr          |      min|       lq|     mean| median|       uq|       max|
|:--|:-------------|--------:|--------:|--------:|------:|--------:|---------:|
|1  |colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.0000| 1.000000| 1.0000000|
|2  |rowCounts_X_S | 1.006013| 1.009417| 0.960308| 1.0202| 1.046758| 0.2008065|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,integer,10x10,benchmark.png)

#### 100x100 matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X, rows, cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows, cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X, cols, rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols, rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCounts_X_S            | 0.005779| 0.0061855| 0.0064136| 0.006356| 0.0065825| 0.010486|
|2  |colCounts(X, rows, cols) | 0.010102| 0.0106155| 0.0113772| 0.010950| 0.0114265| 0.024793|
|3  |colCounts(X[rows, cols]) | 0.013653| 0.0144990| 0.0154836| 0.014801| 0.0154005| 0.070897|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(X, rows, cols) | 1.748053| 1.716191| 1.773923| 1.722782| 1.735891| 2.364391|
|3  |colCounts(X[rows, cols]) | 2.362519| 2.344030| 2.414195| 2.328666| 2.339613| 6.761110|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S            | 0.006327| 0.0065515| 0.0066943| 0.0066465| 0.0067605| 0.009916|
|2  |rowCounts(X, cols, rows) | 0.008899| 0.0091830| 0.0093263| 0.0092950| 0.0094450| 0.011226|
|3  |rowCounts(X[cols, rows]) | 0.014157| 0.0144655| 0.0152054| 0.0145900| 0.0147330| 0.062542|


|   |expr                     |      min|       lq|     mean|  median|       uq|     max|
|:--|:------------------------|--------:|--------:|--------:|-------:|--------:|-------:|
|1  |rowCounts_X_S            | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.00000|
|2  |rowCounts(X, cols, rows) | 1.406512| 1.401664| 1.393178| 1.39848| 1.397086| 1.13211|
|3  |rowCounts(X[cols, rows]) | 2.237553| 2.207968| 2.271408| 2.19514| 2.179277| 6.30718|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on integer+100x100 data  as well as rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,integer,100x100,benchmark.png)
![](figures/rowCounts_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|    mean| median|     uq|    max|
|:--|:-------------|-----:|------:|-------:|------:|------:|------:|
|1  |colCounts_X_S | 5.779| 6.1855| 6.41357| 6.3560| 6.5825| 10.486|
|2  |rowCounts_X_S | 6.327| 6.5515| 6.69427| 6.6465| 6.7605|  9.916|


|   |expr          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts_X_S | 1.094826| 1.059171| 1.043767| 1.045705| 1.027041| 0.9456418|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,integer,100x100,benchmark.png)

#### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X, rows, cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows, cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X, cols, rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols, rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S            | 0.005091| 0.0052855| 0.0054292| 0.0053835| 0.0054775| 0.009565|
|2  |colCounts(X, rows, cols) | 0.009083| 0.0093285| 0.0099129| 0.0094665| 0.0096370| 0.052696|
|3  |colCounts(X[rows, cols]) | 0.012711| 0.0130210| 0.0133934| 0.0131625| 0.0133215| 0.022718|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(X, rows, cols) | 1.784129| 1.764923| 1.825858| 1.758428| 1.759379| 5.509252|
|3  |colCounts(X[rows, cols]) | 2.496759| 2.463532| 2.466922| 2.444971| 2.432040| 2.375118|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCounts_X_S            | 0.006354| 0.0064875| 0.0070902| 0.006643| 0.0067680| 0.046651|
|2  |rowCounts(X, cols, rows) | 0.009677| 0.0098275| 0.0102349| 0.010001| 0.0101335| 0.023583|
|3  |rowCounts(X[cols, rows]) | 0.015155| 0.0154225| 0.0158057| 0.015533| 0.0156670| 0.025710|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts(X, cols, rows) | 1.522978| 1.514836| 1.443535| 1.505494| 1.497267| 0.5055197|
|3  |rowCounts(X[cols, rows]) | 2.385112| 2.377264| 2.229253| 2.338251| 2.314864| 0.5511136|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on integer+1000x10 data  as well as rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,integer,1000x10,benchmark.png)
![](figures/rowCounts_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|    mean| median|     uq|    max|
|:--|:-------------|-----:|------:|-------:|------:|------:|------:|
|1  |colCounts_X_S | 5.091| 5.2855| 5.42919| 5.3835| 5.4775|  9.565|
|2  |rowCounts_X_S | 6.354| 6.4875| 7.09015| 6.6430| 6.7680| 46.651|


|   |expr          |      min|       lq|     mean|   median|     uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|------:|--------:|
|1  |colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000| 1.000000|
|2  |rowCounts_X_S | 1.248085| 1.227415| 1.305932| 1.233956| 1.2356| 4.877261|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,integer,1000x10,benchmark.png)

#### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X, rows, cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows, cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X, cols, rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols, rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S            | 0.007346| 0.0078135| 0.0085151| 0.0079815| 0.0081895| 0.048683|
|2  |colCounts(X, rows, cols) | 0.011518| 0.0117670| 0.0120959| 0.0119540| 0.0120955| 0.023418|
|3  |colCounts(X[rows, cols]) | 0.016114| 0.0168745| 0.0174132| 0.0170620| 0.0173495| 0.029756|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCounts(X, rows, cols) | 1.567928| 1.505983| 1.420520| 1.497713| 1.476952| 0.4810303|
|3  |colCounts(X[rows, cols]) | 2.193575| 2.159660| 2.044975| 2.137693| 2.118505| 0.6112195|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S            | 0.005696| 0.0059685| 0.0065678| 0.0060690| 0.0062275| 0.050735|
|2  |rowCounts(X, cols, rows) | 0.009473| 0.0098275| 0.0099762| 0.0099335| 0.0100760| 0.011370|
|3  |rowCounts(X[cols, rows]) | 0.013459| 0.0137905| 0.0143207| 0.0140320| 0.0141950| 0.029812|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts(X, cols, rows) | 1.663097| 1.646561| 1.518943| 1.636761| 1.617985| 0.2241056|
|3  |rowCounts(X[cols, rows]) | 2.362886| 2.310547| 2.180433| 2.312078| 2.279406| 0.5876022|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on integer+10x1000 data  as well as rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,integer,10x1000,benchmark.png)
![](figures/rowCounts_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|    mean| median|     uq|    max|
|:--|:-------------|-----:|------:|-------:|------:|------:|------:|
|2  |rowCounts_X_S | 5.696| 5.9685| 6.56783| 6.0690| 6.2275| 50.735|
|1  |colCounts_X_S | 7.346| 7.8135| 8.51510| 7.9815| 8.1895| 48.683|


|   |expr          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCounts_X_S | 1.289677| 1.309123| 1.296486| 1.315126| 1.315054| 0.9595545|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,integer,10x1000,benchmark.png)

#### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X, rows, cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows, cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X, cols, rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols, rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colCounts_X_S            | 0.034394| 0.034931| 0.0358787| 0.035343| 0.0361630| 0.050405|
|2  |colCounts(X, rows, cols) | 0.074775| 0.075471| 0.0772595| 0.076153| 0.0784335| 0.094425|
|3  |colCounts(X[rows, cols]) | 0.104967| 0.105963| 0.1100115| 0.107204| 0.1112300| 0.225321|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(X, rows, cols) | 2.174071| 2.160574| 2.153350| 2.154684| 2.168888| 1.873326|
|3  |colCounts(X[rows, cols]) | 3.051899| 3.033495| 3.066203| 3.033246| 3.075796| 4.470211|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S            | 0.033438| 0.0343865| 0.0365551| 0.0354635| 0.0363500| 0.078814|
|2  |rowCounts(X, cols, rows) | 0.066857| 0.0674865| 0.0705768| 0.0707300| 0.0716485| 0.116461|
|3  |rowCounts(X[cols, rows]) | 0.096029| 0.0973280| 0.1009358| 0.0998755| 0.1026775| 0.117107|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(X, cols, rows) | 1.999432| 1.962587| 1.930694| 1.994445| 1.971073| 1.477669|
|3  |rowCounts(X[cols, rows]) | 2.871852| 2.830413| 2.761192| 2.816290| 2.824690| 1.485866|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on integer+100x1000 data  as well as rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,integer,100x1000,benchmark.png)
![](figures/rowCounts_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean|  median|     uq|    max|
|:--|:-------------|------:|-------:|--------:|-------:|------:|------:|
|1  |colCounts_X_S | 34.394| 34.9310| 35.87874| 35.3430| 36.163| 50.405|
|2  |rowCounts_X_S | 33.438| 34.3865| 36.55514| 35.4635| 36.350| 78.814|


|   |expr          |       min|        lq|     mean|   median|       uq|      max|
|:--|:-------------|---------:|---------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts_X_S | 0.9722045| 0.9844121| 1.018852| 1.003409| 1.005171| 1.563615|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,integer,100x1000,benchmark.png)

#### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X, rows, cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows, cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X, cols, rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols, rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S            | 0.032458| 0.032871| 0.0340788| 0.0334525| 0.0346765| 0.044423|
|2  |colCounts(X, rows, cols) | 0.067401| 0.067912| 0.0702772| 0.0687635| 0.0715255| 0.106441|
|3  |colCounts(X[rows, cols]) | 0.095102| 0.096043| 0.1004926| 0.0983040| 0.1015375| 0.189135|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(X, rows, cols) | 2.076560| 2.066016| 2.062195| 2.055556| 2.062651| 2.396079|
|3  |colCounts(X[rows, cols]) | 2.930002| 2.921816| 2.948831| 2.938614| 2.928136| 4.257592|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S            | 0.042859| 0.0436435| 0.0452961| 0.0454465| 0.0464375| 0.060254|
|2  |rowCounts(X, cols, rows) | 0.069901| 0.0705075| 0.0734653| 0.0738385| 0.0755500| 0.088756|
|3  |rowCounts(X[cols, rows]) | 0.113608| 0.1149320| 0.1202101| 0.1198645| 0.1228310| 0.222922|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(X, cols, rows) | 1.630953| 1.615533| 1.621891| 1.624735| 1.626918| 1.473031|
|3  |rowCounts(X[cols, rows]) | 2.650739| 2.633428| 2.653875| 2.637486| 2.645082| 3.699705|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on integer+1000x100 data  as well as rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,integer,1000x100,benchmark.png)
![](figures/rowCounts_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCounts_X_S | 32.458| 32.8710| 34.07881| 33.4525| 34.6765| 44.423|
|2  |rowCounts_X_S | 42.859| 43.6435| 45.29606| 45.4465| 46.4375| 60.254|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts_X_S | 1.320445| 1.327721| 1.329156| 1.358538| 1.339163| 1.356369|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,integer,1000x100,benchmark.png)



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
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X, rows, cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows, cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X, cols, rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols, rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S            | 0.002072| 0.0021475| 0.0026588| 0.0022185| 0.0023565| 0.040497|
|2  |colCounts(X, rows, cols) | 0.002240| 0.0023400| 0.0024863| 0.0023990| 0.0025750| 0.005337|
|3  |colCounts(X[rows, cols]) | 0.002937| 0.0031920| 0.0034335| 0.0032590| 0.0034505| 0.012523|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCounts(X, rows, cols) | 1.081081| 1.089639| 0.935099| 1.081361| 1.092722| 0.1317875|
|3  |colCounts(X[rows, cols]) | 1.417471| 1.486379| 1.291374| 1.469011| 1.464248| 0.3092328|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S            | 0.002074| 0.0021760| 0.0023049| 0.0022320| 0.0024025| 0.004543|
|2  |rowCounts(X, cols, rows) | 0.002315| 0.0024080| 0.0029305| 0.0024830| 0.0026390| 0.042478|
|3  |rowCounts(X[cols, rows]) | 0.002795| 0.0030715| 0.0032612| 0.0031435| 0.0033235| 0.008803|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(X, cols, rows) | 1.116201| 1.106618| 1.271419| 1.112455| 1.098439| 9.350209|
|3  |rowCounts(X[cols, rows]) | 1.347637| 1.411535| 1.414926| 1.408378| 1.383351| 1.937706|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on double+10x10 data  as well as rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,double,10x10,benchmark.png)
![](figures/rowCounts_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|    mean| median|     uq|    max|
|:--|:-------------|-----:|------:|-------:|------:|------:|------:|
|1  |colCounts_X_S | 2.072| 2.1475| 2.65882| 2.2185| 2.3565| 40.497|
|2  |rowCounts_X_S | 2.074| 2.1760| 2.30489| 2.2320| 2.4025|  4.543|


|   |expr          |      min|       lq|      mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCounts_X_S | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts_X_S | 1.000965| 1.013271| 0.8668846| 1.006085| 1.019521| 0.1121811|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,double,10x10,benchmark.png)

#### 100x100 matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X, rows, cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows, cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X, cols, rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols, rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S            | 0.009438| 0.0096675| 0.0100392| 0.0098060| 0.0099760| 0.015610|
|2  |colCounts(X, rows, cols) | 0.012824| 0.0132420| 0.0139202| 0.0134740| 0.0136855| 0.024908|
|3  |colCounts(X[rows, cols]) | 0.030099| 0.0304575| 0.0319218| 0.0307075| 0.0311055| 0.083845|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(X, rows, cols) | 1.358762| 1.369744| 1.386575| 1.374057| 1.371842| 1.595644|
|3  |colCounts(X[rows, cols]) | 3.189129| 3.150504| 3.179697| 3.131501| 3.118033| 5.371236|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S            | 0.007448| 0.0078560| 0.0081916| 0.0079995| 0.0081645| 0.022262|
|2  |rowCounts(X, cols, rows) | 0.010541| 0.0107840| 0.0114459| 0.0110040| 0.0111990| 0.036940|
|3  |rowCounts(X[cols, rows]) | 0.015336| 0.0158865| 0.0169997| 0.0161390| 0.0163735| 0.073898|


|   |expr                     |      min|       lq|     mean|   median|      uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |rowCounts_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowCounts(X, cols, rows) | 1.415279| 1.372709| 1.397271| 1.375586| 1.37167| 1.659330|
|3  |rowCounts(X[cols, rows]) | 2.059076| 2.022212| 2.075250| 2.017501| 2.00545| 3.319468|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on double+100x100 data  as well as rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,double,100x100,benchmark.png)
![](figures/rowCounts_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|     mean| median|     uq|    max|
|:--|:-------------|-----:|------:|--------:|------:|------:|------:|
|2  |rowCounts_X_S | 7.448| 7.8560|  8.19162| 7.9995| 8.1645| 22.262|
|1  |colCounts_X_S | 9.438| 9.6675| 10.03925| 9.8060| 9.9760| 15.610|


|   |expr          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCounts_X_S | 1.267186| 1.230588| 1.225551| 1.225827| 1.221875| 0.7011949|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,double,100x100,benchmark.png)

#### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X, rows, cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows, cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X, cols, rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols, rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S            | 0.006819| 0.007001| 0.0072023| 0.0070905| 0.0071995| 0.011324|
|2  |colCounts(X, rows, cols) | 0.009965| 0.010208| 0.0108168| 0.0103130| 0.0104330| 0.060744|
|3  |colCounts(X[rows, cols]) | 0.023025| 0.023211| 0.0236588| 0.0233310| 0.0235325| 0.031525|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(X, rows, cols) | 1.461358| 1.458077| 1.501859| 1.454481| 1.449128| 5.364182|
|3  |colCounts(X[rows, cols]) | 3.376595| 3.315383| 3.284909| 3.290459| 3.268630| 2.783910|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S            | 0.007780| 0.007962| 0.0084716| 0.0080805| 0.0082070| 0.045999|
|2  |rowCounts(X, cols, rows) | 0.011516| 0.011791| 0.0122962| 0.0120390| 0.0122015| 0.036239|
|3  |rowCounts(X[cols, rows]) | 0.017092| 0.017654| 0.0182673| 0.0178640| 0.0180645| 0.033894|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts(X, cols, rows) | 1.480206| 1.480909| 1.451461| 1.489883| 1.486719| 0.7878215|
|3  |rowCounts(X[cols, rows]) | 2.196915| 2.217282| 2.156311| 2.210754| 2.201109| 0.7368421|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on double+1000x10 data  as well as rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,double,1000x10,benchmark.png)
![](figures/rowCounts_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|    lq|    mean| median|     uq|    max|
|:--|:-------------|-----:|-----:|-------:|------:|------:|------:|
|1  |colCounts_X_S | 6.819| 7.001| 7.20226| 7.0905| 7.1995| 11.324|
|2  |rowCounts_X_S | 7.780| 7.962| 8.47157| 8.0805| 8.2070| 45.999|


|   |expr          |     min|       lq|     mean|   median|      uq|      max|
|:--|:-------------|-------:|--------:|--------:|--------:|-------:|--------:|
|1  |colCounts_X_S | 1.00000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowCounts_X_S | 1.14093| 1.137266| 1.176238| 1.139623| 1.13994| 4.062081|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,double,1000x10,benchmark.png)

#### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X, rows, cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows, cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X, cols, rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols, rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S            | 0.008204| 0.0085360| 0.0109304| 0.0086700| 0.0089320| 0.155582|
|2  |colCounts(X, rows, cols) | 0.011950| 0.0124885| 0.0144402| 0.0127595| 0.0131650| 0.102208|
|3  |colCounts(X[rows, cols]) | 0.017605| 0.0182820| 0.0200665| 0.0186325| 0.0191885| 0.046865|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCounts(X, rows, cols) | 1.456606| 1.463039| 1.321108| 1.471684| 1.473914| 0.6569397|
|3  |colCounts(X[rows, cols]) | 2.145904| 2.141753| 1.835850| 2.149077| 2.148287| 0.3012238|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S            | 0.007995| 0.0081615| 0.0087278| 0.0083145| 0.0084435| 0.046733|
|2  |rowCounts(X, cols, rows) | 0.011274| 0.0115520| 0.0117433| 0.0116765| 0.0118710| 0.013282|
|3  |rowCounts(X[cols, rows]) | 0.016073| 0.0164550| 0.0170542| 0.0166745| 0.0169575| 0.036628|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCounts_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts(X, cols, rows) | 1.410131| 1.415426| 1.345498| 1.404354| 1.405934| 0.2842103|
|3  |rowCounts(X[cols, rows]) | 2.010381| 2.016173| 1.954002| 2.005472| 2.008350| 0.7837716|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on double+10x1000 data  as well as rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,double,10x1000,benchmark.png)
![](figures/rowCounts_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|     mean| median|     uq|     max|
|:--|:-------------|-----:|------:|--------:|------:|------:|-------:|
|2  |rowCounts_X_S | 7.995| 8.1615|  8.72783| 8.3145| 8.4435|  46.733|
|1  |colCounts_X_S | 8.204| 8.5360| 10.93037| 8.6700| 8.9320| 155.582|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCounts_X_S | 1.026141| 1.045886| 1.252358| 1.042757| 1.057855| 3.329168|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,double,10x1000,benchmark.png)

#### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X, rows, cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows, cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X, cols, rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols, rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S            | 0.049308| 0.051530| 0.0551854| 0.0535615| 0.0545740| 0.102490|
|2  |colCounts(X, rows, cols) | 0.077219| 0.080151| 0.0856065| 0.0839220| 0.0847190| 0.157190|
|3  |colCounts(X[rows, cols]) | 0.196978| 0.204016| 0.2256859| 0.2126325| 0.2223295| 0.601765|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(X, rows, cols) | 1.566054| 1.555424| 1.551253| 1.566834| 1.552369| 1.533711|
|3  |colCounts(X[rows, cols]) | 3.994849| 3.959169| 4.089596| 3.969876| 4.073909| 5.871451|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S            | 0.054628| 0.0563740| 0.0586899| 0.0579970| 0.0597335| 0.102104|
|2  |rowCounts(X, cols, rows) | 0.082497| 0.0831665| 0.0881636| 0.0873840| 0.0899455| 0.176815|
|3  |rowCounts(X[cols, rows]) | 0.123043| 0.1256305| 0.1305485| 0.1301225| 0.1341125| 0.164732|


|   |expr                     |     min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts_X_S            | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(X, cols, rows) | 1.51016| 1.475263| 1.502193| 1.506699| 1.505780| 1.731715|
|3  |rowCounts(X[cols, rows]) | 2.25238| 2.228518| 2.224378| 2.243607| 2.245181| 1.613375|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on double+100x1000 data  as well as rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,double,100x1000,benchmark.png)
![](figures/rowCounts_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|     lq|     mean|  median|      uq|     max|
|:--|:-------------|------:|------:|--------:|-------:|-------:|-------:|
|1  |colCounts_X_S | 49.308| 51.530| 55.18538| 53.5615| 54.5740| 102.490|
|2  |rowCounts_X_S | 54.628| 56.374| 58.68992| 57.9970| 59.7335| 102.104|


|   |expr          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts_X_S | 1.107893| 1.094003| 1.063505| 1.082811| 1.094541| 0.9962338|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,double,100x1000,benchmark.png)

#### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts_X_S = colCounts(X_S, value = value, na.rm = FALSE), `colCounts(X, rows, cols)` = colCounts(X, 
+     value = value, na.rm = FALSE, rows = rows, cols = cols), `colCounts(X[rows, cols])` = colCounts(X[rows, 
+     cols], value = value, na.rm = FALSE), unit = "ms")
```

```r
> X <- t(X)
> X_S <- t(X_S)
```


```r
> rowStats <- microbenchmark(rowCounts_X_S = rowCounts(X_S, value = value, na.rm = FALSE), `rowCounts(X, cols, rows)` = rowCounts(X, 
+     value = value, na.rm = FALSE, rows = cols, cols = rows), `rowCounts(X[cols, rows])` = rowCounts(X[cols, 
+     rows], value = value, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCounts_X_S            | 0.048857| 0.0493505| 0.0513241| 0.0498315| 0.0520805| 0.095788|
|2  |colCounts(X, rows, cols) | 0.075629| 0.0760110| 0.0791783| 0.0763020| 0.0785325| 0.139032|
|3  |colCounts(X[rows, cols]) | 0.116780| 0.1189800| 0.1270548| 0.1203370| 0.1238170| 0.307565|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCounts_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCounts(X, rows, cols) | 1.547967| 1.540228| 1.542712| 1.531200| 1.507906| 1.451455|
|3  |colCounts(X[rows, cols]) | 2.390241| 2.410918| 2.475538| 2.414878| 2.377416| 3.210893|
_Table: Benchmarking of rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCounts_X_S            | 0.053987| 0.0550465| 0.0564891| 0.0560140| 0.0576010| 0.065416|
|2  |rowCounts(X, cols, rows) | 0.082774| 0.0831505| 0.0862791| 0.0853185| 0.0876760| 0.102472|
|3  |rowCounts(X[cols, rows]) | 0.126171| 0.1278850| 0.1333566| 0.1305935| 0.1341335| 0.270149|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCounts_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCounts(X, cols, rows) | 1.533221| 1.510550| 1.527357| 1.523164| 1.522126| 1.566467|
|3  |rowCounts(X[cols, rows]) | 2.337063| 2.323218| 2.360747| 2.331444| 2.328666| 4.129708|
_Figure: Benchmarking of colCounts_X_S(), colCounts(X, rows, cols)() and colCounts(X[rows, cols])() on double+1000x100 data  as well as rowCounts_X_S(), rowCounts(X, cols, rows)() and rowCounts(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts_X_S,double,1000x100,benchmark.png)
![](figures/rowCounts_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCounts_X_S | 48.857| 49.3505| 51.32410| 49.8315| 52.0805| 95.788|
|2  |rowCounts_X_S | 53.987| 55.0465| 56.48914| 56.0140| 57.6010| 65.416|


|   |expr          |   min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|-----:|--------:|--------:|--------:|--------:|---------:|
|1  |colCounts_X_S | 1.000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCounts_X_S | 1.105| 1.115419| 1.100636| 1.124068| 1.105999| 0.6829248|
_Figure: Benchmarking of colCounts_X_S() and rowCounts_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_X_S_vs_rowCounts_X_S,double,1000x100,benchmark.png)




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
Total processing time was 37.29 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowCounts_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2019-09-10 14:59:22 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>




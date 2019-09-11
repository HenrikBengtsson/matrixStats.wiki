




[matrixStats]: Benchmark report

---------------------------------------



# colMads() and rowMads() benchmarks on subsetted computation

This report benchmark the performance of colMads() and rowMads() on subsetted computation.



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
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3156349 168.6    4823098 257.6  4823098 257.6
Vcells 6045537  46.2   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X, rows, cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows, cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3155102 168.6    4823098 257.6  4823098 257.6
Vcells 6042005  46.1   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X, cols, rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols, rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X, rows, cols)() and colMads(X[rows, cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMads_X_S            | 0.001663| 0.0017220| 0.0032043| 0.0017575| 0.0018660| 0.140669|
|2  |colMads(X, rows, cols) | 0.001832| 0.0018955| 0.0019995| 0.0019370| 0.0020335| 0.004273|
|3  |colMads(X[rows, cols]) | 0.002232| 0.0025245| 0.0026727| 0.0025895| 0.0027235| 0.007239|


|   |expr                   |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colMads_X_S            | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colMads(X, rows, cols) | 1.101624| 1.100755| 0.6240123| 1.102134| 1.089764| 0.0303763|
|3  |colMads(X[rows, cols]) | 1.342153| 1.466028| 0.8340969| 1.473400| 1.459539| 0.0514612|
_Table: Benchmarking of rowMads_X_S(), rowMads(X, cols, rows)() and rowMads(X[cols, rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowMads_X_S            | 0.001639| 0.001690| 0.0020062| 0.0017195| 0.0018205| 0.020298|
|2  |rowMads(X, cols, rows) | 0.001809| 0.001874| 0.0036489| 0.0019385| 0.0020750| 0.158157|
|3  |rowMads(X[cols, rows]) | 0.002233| 0.002536| 0.0032688| 0.0026600| 0.0028575| 0.021454|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads(X, cols, rows) | 1.103722| 1.108876| 1.818833| 1.127363| 1.139797| 7.791753|
|3  |rowMads(X[cols, rows]) | 1.362416| 1.500592| 1.629382| 1.546961| 1.569624| 1.056951|
_Figure: Benchmarking of colMads_X_S(), colMads(X, rows, cols)() and colMads(X[rows, cols])() on integer+10x10 data  as well as rowMads_X_S(), rowMads(X, cols, rows)() and rowMads(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,integer,10x10,benchmark.png)
![](figures/rowMads_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|    lq|    mean| median|     uq|     max|
|:--|:-----------|-----:|-----:|-------:|------:|------:|-------:|
|2  |rowMads_X_S | 1.639| 1.690| 2.00616| 1.7195| 1.8205|  20.298|
|1  |colMads_X_S | 1.663| 1.722| 3.20428| 1.7575| 1.8660| 140.669|


|   |expr        |      min|       lq|     mean|   median|       uq|     max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowMads_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|1  |colMads_X_S | 1.014643| 1.018935| 1.597221| 1.022099| 1.024993| 6.93019|
_Figure: Benchmarking of colMads_X_S() and rowMads_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_X_S_vs_rowMads_X_S,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3153860 168.5    4823098 257.6  4823098 257.6
Vcells 5710554  43.6   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X, rows, cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows, cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3153863 168.5    4823098 257.6  4823098 257.6
Vcells 5715652  43.7   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X, cols, rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols, rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X, rows, cols)() and colMads(X[rows, cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMads_X_S            | 0.127144| 0.1283100| 0.1288563| 0.1287910| 0.1290815| 0.134092|
|2  |colMads(X, rows, cols) | 0.129246| 0.1304295| 0.1312130| 0.1309665| 0.1316030| 0.136117|
|3  |colMads(X[rows, cols]) | 0.135501| 0.1367010| 0.1380746| 0.1370910| 0.1377965| 0.175733|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMads(X, rows, cols) | 1.016532| 1.016519| 1.018289| 1.016892| 1.019534| 1.015102|
|3  |colMads(X[rows, cols]) | 1.065729| 1.065396| 1.071540| 1.064445| 1.067516| 1.310541|
_Table: Benchmarking of rowMads_X_S(), rowMads(X, cols, rows)() and rowMads(X[cols, rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMads_X_S            | 0.126649| 0.1284195| 0.1295251| 0.1289075| 0.1299470| 0.137409|
|2  |rowMads(X, cols, rows) | 0.129756| 0.1306060| 0.1318962| 0.1313270| 0.1326265| 0.146522|
|3  |rowMads(X[cols, rows]) | 0.135581| 0.1367820| 0.1390360| 0.1373495| 0.1402450| 0.184337|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads(X, cols, rows) | 1.024532| 1.017026| 1.018307| 1.018769| 1.020620| 1.066320|
|3  |rowMads(X[cols, rows]) | 1.070526| 1.065119| 1.073429| 1.065489| 1.079248| 1.341521|
_Figure: Benchmarking of colMads_X_S(), colMads(X, rows, cols)() and colMads(X[rows, cols])() on integer+100x100 data  as well as rowMads_X_S(), rowMads(X, cols, rows)() and rowMads(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,integer,100x100,benchmark.png)
![](figures/rowMads_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|   median|       uq|     max|
|:--|:-----------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMads_X_S | 127.144| 128.3100| 128.8563| 128.7910| 129.0815| 134.092|
|2  |rowMads_X_S | 126.649| 128.4195| 129.5251| 128.9075| 129.9470| 137.409|


|   |expr        |       min|       lq|    mean|   median|       uq|      max|
|:--|:-----------|---------:|--------:|-------:|--------:|--------:|--------:|
|1  |colMads_X_S | 1.0000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowMads_X_S | 0.9961068| 1.000853| 1.00519| 1.000905| 1.006705| 1.024737|
_Figure: Benchmarking of colMads_X_S() and rowMads_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_X_S_vs_rowMads_X_S,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3154622 168.5    4823098 257.6  4823098 257.6
Vcells 5714634  43.6   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X, rows, cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows, cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3154616 168.5    4823098 257.6  4823098 257.6
Vcells 5719717  43.7   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X, cols, rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols, rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X, rows, cols)() and colMads(X[rows, cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colMads_X_S            | 0.089747| 0.090665| 0.0932396| 0.0915400| 0.0932610| 0.115452|
|2  |colMads(X, rows, cols) | 0.091974| 0.092837| 0.0963997| 0.0936005| 0.0959490| 0.136996|
|3  |colMads(X[rows, cols]) | 0.097661| 0.098997| 0.1010150| 0.0997945| 0.1020635| 0.118074|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMads(X, rows, cols) | 1.024814| 1.023956| 1.033892| 1.022509| 1.028822| 1.186606|
|3  |colMads(X[rows, cols]) | 1.088181| 1.091899| 1.083392| 1.090174| 1.094386| 1.022711|
_Table: Benchmarking of rowMads_X_S(), rowMads(X, cols, rows)() and rowMads(X[cols, rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMads_X_S            | 0.090185| 0.0913210| 0.0961428| 0.0943825| 0.0966315| 0.161578|
|2  |rowMads(X, cols, rows) | 0.093349| 0.0946630| 0.0984529| 0.0975920| 0.1001765| 0.115743|
|3  |rowMads(X[cols, rows]) | 0.100010| 0.1015225| 0.1045623| 0.1040780| 0.1064165| 0.121928|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMads_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMads(X, cols, rows) | 1.035083| 1.036596| 1.024028| 1.034005| 1.036686| 0.7163290|
|3  |rowMads(X[cols, rows]) | 1.108943| 1.111710| 1.087573| 1.102726| 1.101261| 0.7546077|
_Figure: Benchmarking of colMads_X_S(), colMads(X, rows, cols)() and colMads(X[rows, cols])() on integer+1000x10 data  as well as rowMads_X_S(), rowMads(X, cols, rows)() and rowMads(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,integer,1000x10,benchmark.png)
![](figures/rowMads_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|     lq|     mean|  median|      uq|     max|
|:--|:-----------|------:|------:|--------:|-------:|-------:|-------:|
|1  |colMads_X_S | 89.747| 90.665| 93.23962| 91.5400| 93.2610| 115.452|
|2  |rowMads_X_S | 90.185| 91.321| 96.14279| 94.3825| 96.6315| 161.578|


|   |expr        |     min|       lq|     mean|   median|      uq|      max|
|:--|:-----------|-------:|--------:|--------:|--------:|-------:|--------:|
|1  |colMads_X_S | 1.00000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowMads_X_S | 1.00488| 1.007235| 1.031137| 1.031052| 1.03614| 1.399525|
_Figure: Benchmarking of colMads_X_S() and rowMads_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_X_S_vs_rowMads_X_S,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3154828 168.5    4823098 257.6  4823098 257.6
Vcells 5715444  43.7   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X, rows, cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows, cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3154822 168.5    4823098 257.6  4823098 257.6
Vcells 5720527  43.7   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X, cols, rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols, rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X, rows, cols)() and colMads(X[rows, cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMads_X_S            | 0.074928| 0.0792005| 0.0810948| 0.0805885| 0.0822920| 0.118050|
|2  |colMads(X, rows, cols) | 0.078880| 0.0827135| 0.0853977| 0.0852365| 0.0875690| 0.101143|
|3  |colMads(X[rows, cols]) | 0.083988| 0.0879780| 0.0900485| 0.0903740| 0.0918325| 0.104163|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMads_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMads(X, rows, cols) | 1.052744| 1.044356| 1.053060| 1.057676| 1.064125| 0.8567810|
|3  |colMads(X[rows, cols]) | 1.120916| 1.110826| 1.110409| 1.121425| 1.115935| 0.8823634|
_Table: Benchmarking of rowMads_X_S(), rowMads(X, cols, rows)() and rowMads(X[cols, rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowMads_X_S            | 0.074222| 0.077624| 0.0804327| 0.079822| 0.0818975| 0.124282|
|2  |rowMads(X, cols, rows) | 0.078199| 0.082557| 0.0851471| 0.084540| 0.0873205| 0.102248|
|3  |rowMads(X[cols, rows]) | 0.082533| 0.086032| 0.0887989| 0.088177| 0.0913050| 0.104188|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMads_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMads(X, cols, rows) | 1.053583| 1.063550| 1.058613| 1.059106| 1.066217| 0.8227096|
|3  |rowMads(X[cols, rows]) | 1.111975| 1.108317| 1.104015| 1.104670| 1.114869| 0.8383193|
_Figure: Benchmarking of colMads_X_S(), colMads(X, rows, cols)() and colMads(X[rows, cols])() on integer+10x1000 data  as well as rowMads_X_S(), rowMads(X, cols, rows)() and rowMads(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,integer,10x1000,benchmark.png)
![](figures/rowMads_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|      uq|     max|
|:--|:-----------|------:|-------:|--------:|-------:|-------:|-------:|
|2  |rowMads_X_S | 74.222| 77.6240| 80.43272| 79.8220| 81.8975| 124.282|
|1  |colMads_X_S | 74.928| 79.2005| 81.09485| 80.5885| 82.2920| 118.050|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMads_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMads_X_S | 1.009512| 1.020309| 1.008232| 1.009603| 1.004817| 0.949856|
_Figure: Benchmarking of colMads_X_S() and rowMads_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_X_S_vs_rowMads_X_S,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3155027 168.5    4823098 257.6  4823098 257.6
Vcells 5738096  43.8   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X, rows, cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows, cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3155021 168.5    4823098 257.6  4823098 257.6
Vcells 5788179  44.2   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X, cols, rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols, rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X, rows, cols)() and colMads(X[rows, cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S            | 1.301242| 1.380478| 1.404648| 1.408957| 1.416638| 1.603039|
|2  |colMads(X, rows, cols) | 1.317058| 1.403033| 1.437574| 1.428923| 1.454101| 1.851062|
|3  |colMads(X[rows, cols]) | 1.374508| 1.469299| 1.496713| 1.488743| 1.501643| 2.184893|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMads(X, rows, cols) | 1.012155| 1.016339| 1.023441| 1.014171| 1.026445| 1.154721|
|3  |colMads(X[rows, cols]) | 1.056305| 1.064341| 1.065543| 1.056628| 1.060005| 1.362969|
_Table: Benchmarking of rowMads_X_S(), rowMads(X, cols, rows)() and rowMads(X[cols, rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads_X_S            | 1.307302| 1.406405| 1.420062| 1.412373| 1.425096| 1.732704|
|2  |rowMads(X, cols, rows) | 1.330630| 1.442367| 1.470459| 1.447445| 1.460732| 2.291005|
|3  |rowMads(X[cols, rows]) | 1.425888| 1.477739| 1.491484| 1.484721| 1.496547| 1.791660|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads(X, cols, rows) | 1.017844| 1.025570| 1.035489| 1.024831| 1.025006| 1.322214|
|3  |rowMads(X[cols, rows]) | 1.090710| 1.050721| 1.050295| 1.051224| 1.050137| 1.034025|
_Figure: Benchmarking of colMads_X_S(), colMads(X, rows, cols)() and colMads(X[rows, cols])() on integer+100x1000 data  as well as rowMads_X_S(), rowMads(X, cols, rows)() and rowMads(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,integer,100x1000,benchmark.png)
![](figures/rowMads_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S | 1.301242| 1.380478| 1.404648| 1.408957| 1.416638| 1.603039|
|2  |rowMads_X_S | 1.307302| 1.406405| 1.420062| 1.412373| 1.425096| 1.732704|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads_X_S | 1.004657| 1.018781| 1.010973| 1.002425| 1.005971| 1.080887|
_Figure: Benchmarking of colMads_X_S() and rowMads_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_X_S_vs_rowMads_X_S,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3155239 168.6    4823098 257.6  4823098 257.6
Vcells 5738866  43.8   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X, rows, cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows, cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3155233 168.6    4823098 257.6  4823098 257.6
Vcells 5788949  44.2   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X, cols, rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols, rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X, rows, cols)() and colMads(X[rows, cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S            | 0.985384| 1.068687| 1.074196| 1.072941| 1.085703| 1.154483|
|2  |colMads(X, rows, cols) | 0.999493| 1.082586| 1.084915| 1.086748| 1.091636| 1.140032|
|3  |colMads(X[rows, cols]) | 1.050014| 1.129657| 1.133786| 1.139680| 1.149034| 1.188226|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMads_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMads(X, rows, cols) | 1.014318| 1.013006| 1.009979| 1.012868| 1.005466| 0.9874827|
|3  |colMads(X[rows, cols]) | 1.065589| 1.057052| 1.055475| 1.062201| 1.058332| 1.0292278|
_Table: Benchmarking of rowMads_X_S(), rowMads(X, cols, rows)() and rowMads(X[cols, rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads_X_S            | 0.997794| 1.060928| 1.083682| 1.085539| 1.098364| 1.173639|
|2  |rowMads(X, cols, rows) | 1.022492| 1.106014| 1.116731| 1.111829| 1.126424| 1.431614|
|3  |rowMads(X[cols, rows]) | 1.072729| 1.149476| 1.162108| 1.161931| 1.173524| 1.499210|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads(X, cols, rows) | 1.024753| 1.042497| 1.030497| 1.024218| 1.025547| 1.219808|
|3  |rowMads(X[cols, rows]) | 1.075101| 1.083463| 1.072370| 1.070372| 1.068429| 1.277403|
_Figure: Benchmarking of colMads_X_S(), colMads(X, rows, cols)() and colMads(X[rows, cols])() on integer+1000x100 data  as well as rowMads_X_S(), rowMads(X, cols, rows)() and rowMads(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,integer,1000x100,benchmark.png)
![](figures/rowMads_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S | 985.384| 1068.687| 1074.196| 1072.941| 1085.703| 1154.483|
|2  |rowMads_X_S | 997.794| 1060.928| 1083.682| 1085.539| 1098.364| 1173.639|


|   |expr        |      min|        lq|    mean|   median|       uq|      max|
|:--|:-----------|--------:|---------:|-------:|--------:|--------:|--------:|
|1  |colMads_X_S | 1.000000| 1.0000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowMads_X_S | 1.012594| 0.9927392| 1.00883| 1.011741| 1.011662| 1.016593|
_Figure: Benchmarking of colMads_X_S() and rowMads_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_X_S_vs_rowMads_X_S,integer,1000x100,benchmark.png)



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
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3155463 168.6    4823098 257.6  4823098 257.6
Vcells 5829958  44.5   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X, rows, cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows, cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3155448 168.6    4823098 257.6  4823098 257.6
Vcells 5830126  44.5   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X, cols, rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols, rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X, rows, cols)() and colMads(X[rows, cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMads_X_S            | 0.002135| 0.0021895| 0.0025314| 0.0022210| 0.0023460| 0.027421|
|2  |colMads(X, rows, cols) | 0.002270| 0.0023590| 0.0024882| 0.0024165| 0.0025290| 0.005658|
|3  |colMads(X[rows, cols]) | 0.002838| 0.0030475| 0.0032407| 0.0031230| 0.0032495| 0.010159|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMads_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMads(X, rows, cols) | 1.063232| 1.077415| 0.982954| 1.088023| 1.078005| 0.2063382|
|3  |colMads(X[rows, cols]) | 1.329274| 1.391870| 1.280214| 1.406123| 1.385124| 0.3704825|
_Table: Benchmarking of rowMads_X_S(), rowMads(X, cols, rows)() and rowMads(X[cols, rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowMads_X_S            | 0.002104| 0.0021525| 0.0022678| 0.0022020| 0.002295| 0.004998|
|2  |rowMads(X, cols, rows) | 0.002242| 0.0023280| 0.0026947| 0.0023975| 0.002531| 0.026568|
|3  |rowMads(X[cols, rows]) | 0.002602| 0.0028675| 0.0030484| 0.0029615| 0.003098| 0.007220|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads(X, cols, rows) | 1.065589| 1.081533| 1.188241| 1.088783| 1.102832| 5.315726|
|3  |rowMads(X[cols, rows]) | 1.236692| 1.332172| 1.344209| 1.344914| 1.349891| 1.444578|
_Figure: Benchmarking of colMads_X_S(), colMads(X, rows, cols)() and colMads(X[rows, cols])() on double+10x10 data  as well as rowMads_X_S(), rowMads(X, cols, rows)() and rowMads(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,double,10x10,benchmark.png)
![](figures/rowMads_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|     lq|    mean| median|    uq|    max|
|:--|:-----------|-----:|------:|-------:|------:|-----:|------:|
|2  |rowMads_X_S | 2.104| 2.1525| 2.26778|  2.202| 2.295|  4.998|
|1  |colMads_X_S | 2.135| 2.1895| 2.53139|  2.221| 2.346| 27.421|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMads_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMads_X_S | 1.014734| 1.017189| 1.116241| 1.008628| 1.022222| 5.486395|
_Figure: Benchmarking of colMads_X_S() and rowMads_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_X_S_vs_rowMads_X_S,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3155662 168.6    4823098 257.6  4823098 257.6
Vcells 5835893  44.6   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X, rows, cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows, cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3155656 168.6    4823098 257.6  4823098 257.6
Vcells 5845976  44.7   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X, cols, rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols, rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X, rows, cols)() and colMads(X[rows, cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|       uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |colMads_X_S            | 0.176500| 0.1862150| 0.1884044| 0.187991| 0.192150| 0.210843|
|2  |colMads(X, rows, cols) | 0.178185| 0.1803785| 0.1885360| 0.188721| 0.193907| 0.212716|
|3  |colMads(X[rows, cols]) | 0.192249| 0.1972125| 0.2057436| 0.204257| 0.210230| 0.230701|


|   |expr                   |      min|        lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|---------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S            | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMads(X, rows, cols) | 1.009547| 0.9686572| 1.000699| 1.003883| 1.009144| 1.008883|
|3  |colMads(X[rows, cols]) | 1.089230| 1.0590581| 1.092032| 1.086525| 1.094093| 1.094184|
_Table: Benchmarking of rowMads_X_S(), rowMads(X, cols, rows)() and rowMads(X[cols, rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMads_X_S            | 0.176590| 0.1786075| 0.1885092| 0.1870565| 0.1924350| 0.240427|
|2  |rowMads(X, cols, rows) | 0.178488| 0.1830495| 0.1897129| 0.1884410| 0.1938235| 0.222927|
|3  |rowMads(X[cols, rows]) | 0.184143| 0.1895025| 0.1968053| 0.1957215| 0.2012275| 0.240954|


|   |expr                   |      min|      lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|-------:|--------:|--------:|--------:|---------:|
|1  |rowMads_X_S            | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMads(X, cols, rows) | 1.010748| 1.02487| 1.006386| 1.007402| 1.007215| 0.9272128|
|3  |rowMads(X[cols, rows]) | 1.042771| 1.06100| 1.044009| 1.046323| 1.045691| 1.0021919|
_Figure: Benchmarking of colMads_X_S(), colMads(X, rows, cols)() and colMads(X[rows, cols])() on double+100x100 data  as well as rowMads_X_S(), rowMads(X, cols, rows)() and rowMads(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,double,100x100,benchmark.png)
![](figures/rowMads_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|       lq|     mean|   median|      uq|     max|
|:--|:-----------|------:|--------:|--------:|--------:|-------:|-------:|
|2  |rowMads_X_S | 176.59| 178.6075| 188.5092| 187.0565| 192.435| 240.427|
|1  |colMads_X_S | 176.50| 186.2150| 188.4043| 187.9910| 192.150| 210.843|


|   |expr        |       min|       lq|     mean|   median|       uq|       max|
|:--|:-----------|---------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowMads_X_S | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colMads_X_S | 0.9994903| 1.042593| 0.999444| 1.004996| 0.998519| 0.8769523|
_Figure: Benchmarking of colMads_X_S() and rowMads_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_X_S_vs_rowMads_X_S,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3155872 168.6    4823098 257.6  4823098 257.6
Vcells 5837298  44.6   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X, rows, cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows, cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3155866 168.6    4823098 257.6  4823098 257.6
Vcells 5847381  44.7   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X, cols, rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols, rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X, rows, cols)() and colMads(X[rows, cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMads_X_S            | 0.165222| 0.1742395| 0.1816053| 0.1793845| 0.1853475| 0.259461|
|2  |colMads(X, rows, cols) | 0.166797| 0.1759910| 0.1821485| 0.1815515| 0.1866815| 0.221463|
|3  |colMads(X[rows, cols]) | 0.180904| 0.1890640| 0.1994341| 0.1956800| 0.2013920| 0.361023|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMads_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMads(X, rows, cols) | 1.009533| 1.010052| 1.002991| 1.012080| 1.007197| 0.8535502|
|3  |colMads(X[rows, cols]) | 1.094915| 1.085081| 1.098173| 1.090841| 1.086564| 1.3914346|
_Table: Benchmarking of rowMads_X_S(), rowMads(X, cols, rows)() and rowMads(X[cols, rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowMads_X_S            | 0.165262| 0.170887| 0.1771989| 0.175772| 0.1807995| 0.202376|
|2  |rowMads(X, cols, rows) | 0.167709| 0.173784| 0.1801040| 0.181164| 0.1865685| 0.211720|
|3  |rowMads(X[cols, rows]) | 0.175005| 0.181591| 0.1877666| 0.188995| 0.1924090| 0.213696|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads(X, cols, rows) | 1.014807| 1.016953| 1.016394| 1.030676| 1.031908| 1.046172|
|3  |rowMads(X[cols, rows]) | 1.058955| 1.062638| 1.059638| 1.075228| 1.064212| 1.055935|
_Figure: Benchmarking of colMads_X_S(), colMads(X, rows, cols)() and colMads(X[rows, cols])() on double+1000x10 data  as well as rowMads_X_S(), rowMads(X, cols, rows)() and rowMads(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,double,1000x10,benchmark.png)
![](figures/rowMads_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|   median|       uq|     max|
|:--|:-----------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowMads_X_S | 165.262| 170.8870| 177.1989| 175.7720| 180.7995| 202.376|
|1  |colMads_X_S | 165.222| 174.2395| 181.6053| 179.3845| 185.3475| 259.461|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMads_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMads_X_S | 0.999758| 1.019618| 1.024867| 1.020552| 1.025155| 1.282074|
_Figure: Benchmarking of colMads_X_S() and rowMads_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_X_S_vs_rowMads_X_S,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3156078 168.6    4823098 257.6  4823098 257.6
Vcells 5837435  44.6   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X, rows, cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows, cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3156072 168.6    4823098 257.6  4823098 257.6
Vcells 5847518  44.7   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X, cols, rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols, rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X, rows, cols)() and colMads(X[rows, cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMads_X_S            | 0.136378| 0.1512390| 0.1544472| 0.1536535| 0.1573435| 0.203694|
|2  |colMads(X, rows, cols) | 0.137810| 0.1517110| 0.1592595| 0.1568025| 0.1609870| 0.310525|
|3  |colMads(X[rows, cols]) | 0.146042| 0.1603105| 0.1655092| 0.1637905| 0.1680995| 0.241578|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMads(X, rows, cols) | 1.010500| 1.003121| 1.031158| 1.020494| 1.023156| 1.524468|
|3  |colMads(X[rows, cols]) | 1.070862| 1.059981| 1.071623| 1.065973| 1.068360| 1.185985|
_Table: Benchmarking of rowMads_X_S(), rowMads(X, cols, rows)() and rowMads(X[cols, rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMads_X_S            | 0.135510| 0.1442845| 0.1494568| 0.1509795| 0.1529625| 0.207325|
|2  |rowMads(X, cols, rows) | 0.136947| 0.1493610| 0.1530303| 0.1545455| 0.1579645| 0.175447|
|3  |rowMads(X[cols, rows]) | 0.143652| 0.1523920| 0.1589020| 0.1603615| 0.1627770| 0.214793|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMads_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMads(X, cols, rows) | 1.010604| 1.035184| 1.023910| 1.023619| 1.032701| 0.8462414|
|3  |rowMads(X[cols, rows]) | 1.060084| 1.056191| 1.063196| 1.062141| 1.064163| 1.0360207|
_Figure: Benchmarking of colMads_X_S(), colMads(X, rows, cols)() and colMads(X[rows, cols])() on double+10x1000 data  as well as rowMads_X_S(), rowMads(X, cols, rows)() and rowMads(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,double,10x1000,benchmark.png)
![](figures/rowMads_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|   median|       uq|     max|
|:--|:-----------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowMads_X_S | 135.510| 144.2845| 149.4568| 150.9795| 152.9625| 207.325|
|1  |colMads_X_S | 136.378| 151.2390| 154.4472| 153.6535| 157.3435| 203.694|


|   |expr        |      min|     lq|    mean|   median|       uq|       max|
|:--|:-----------|--------:|------:|-------:|--------:|--------:|---------:|
|2  |rowMads_X_S | 1.000000| 1.0000| 1.00000| 1.000000| 1.000000| 1.0000000|
|1  |colMads_X_S | 1.006405| 1.0482| 1.03339| 1.017711| 1.028641| 0.9824864|
_Figure: Benchmarking of colMads_X_S() and rowMads_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_X_S_vs_rowMads_X_S,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3156277 168.6    4823098 257.6  4823098 257.6
Vcells 5882869  44.9   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X, rows, cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows, cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3156271 168.6    4823098 257.6  4823098 257.6
Vcells 5982952  45.7   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X, cols, rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols, rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X, rows, cols)() and colMads(X[rows, cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S            | 1.824205| 1.981193| 1.989076| 1.983841| 1.988012| 2.360285|
|2  |colMads(X, rows, cols) | 1.839844| 1.999712| 2.010746| 2.002825| 2.009494| 2.335052|
|3  |colMads(X[rows, cols]) | 1.938857| 2.146989| 2.154903| 2.149855| 2.155625| 2.440275|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMads_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMads(X, rows, cols) | 1.008573| 1.009347| 1.010894| 1.009569| 1.010806| 0.9893093|
|3  |colMads(X[rows, cols]) | 1.062850| 1.083685| 1.083369| 1.083683| 1.084312| 1.0338900|
_Table: Benchmarking of rowMads_X_S(), rowMads(X, cols, rows)() and rowMads(X[cols, rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads_X_S            | 1.800011| 1.996711| 2.037256| 2.021202| 2.068961| 2.283812|
|2  |rowMads(X, cols, rows) | 1.916048| 2.031045| 2.068559| 2.040507| 2.088678| 2.589230|
|3  |rowMads(X[cols, rows]) | 2.023450| 2.083076| 2.125905| 2.116388| 2.155793| 2.325187|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads(X, cols, rows) | 1.064465| 1.017195| 1.015365| 1.009551| 1.009530| 1.133732|
|3  |rowMads(X[cols, rows]) | 1.124132| 1.043254| 1.043514| 1.047094| 1.041969| 1.018117|
_Figure: Benchmarking of colMads_X_S(), colMads(X, rows, cols)() and colMads(X[rows, cols])() on double+100x1000 data  as well as rowMads_X_S(), rowMads(X, cols, rows)() and rowMads(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,double,100x1000,benchmark.png)
![](figures/rowMads_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S | 1.824205| 1.981193| 1.989076| 1.983841| 1.988012| 2.360285|
|2  |rowMads_X_S | 1.800011| 1.996711| 2.037256| 2.021202| 2.068961| 2.283812|


|   |expr        |       min|       lq|     mean|   median|       uq|       max|
|:--|:-----------|---------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMads_X_S | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMads_X_S | 0.9867372| 1.007832| 1.024222| 1.018833| 1.040718| 0.9676001|
_Figure: Benchmarking of colMads_X_S() and rowMads_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_X_S_vs_rowMads_X_S,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3156489 168.6    4823098 257.6  4823098 257.6
Vcells 5883012  44.9   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMads_X_S = colMads(X_S, na.rm = FALSE), `colMads(X, rows, cols)` = colMads(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMads(X[rows, cols])` = colMads(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3156483 168.6    4823098 257.6  4823098 257.6
Vcells 5983095  45.7   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMads_X_S = rowMads(X_S, na.rm = FALSE), `rowMads(X, cols, rows)` = rowMads(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMads(X[cols, rows])` = rowMads(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMads_X_S(), colMads(X, rows, cols)() and colMads(X[rows, cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S            | 1.714649| 1.852171| 1.882961| 1.877487| 1.906032| 1.992196|
|2  |colMads(X, rows, cols) | 1.717207| 1.868040| 1.909034| 1.915567| 1.924109| 2.526063|
|3  |colMads(X[rows, cols]) | 1.863364| 1.931040| 1.966742| 1.960093| 1.986081| 2.129381|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMads(X, rows, cols) | 1.001492| 1.008568| 1.013847| 1.020282| 1.009484| 1.267979|
|3  |colMads(X[rows, cols]) | 1.086732| 1.042582| 1.044495| 1.043998| 1.041998| 1.068861|
_Table: Benchmarking of rowMads_X_S(), rowMads(X, cols, rows)() and rowMads(X[cols, rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads_X_S            | 1.752375| 1.863339| 1.897711| 1.890079| 1.919186| 2.200442|
|2  |rowMads(X, cols, rows) | 1.885978| 1.900829| 1.933338| 1.907066| 1.957418| 2.420596|
|3  |rowMads(X[cols, rows]) | 1.897385| 1.954991| 1.981784| 1.971534| 2.010136| 2.090635|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMads_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMads(X, cols, rows) | 1.076241| 1.020119| 1.018774| 1.008987| 1.019921| 1.1000499|
|3  |rowMads(X[cols, rows]) | 1.082751| 1.049187| 1.044302| 1.043095| 1.047390| 0.9500978|
_Figure: Benchmarking of colMads_X_S(), colMads(X, rows, cols)() and colMads(X[rows, cols])() on double+1000x100 data  as well as rowMads_X_S(), rowMads(X, cols, rows)() and rowMads(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads_X_S,double,1000x100,benchmark.png)
![](figures/rowMads_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colMads_X_S() and rowMads_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S | 1.714649| 1.852171| 1.882961| 1.877487| 1.906032| 1.992196|
|2  |rowMads_X_S | 1.752375| 1.863339| 1.897711| 1.890079| 1.919186| 2.200442|


|   |expr        |      min|      lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colMads_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads_X_S | 1.022002| 1.00603| 1.007833| 1.006707| 1.006901| 1.104531|
_Figure: Benchmarking of colMads_X_S() and rowMads_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_X_S_vs_rowMads_X_S,double,1000x100,benchmark.png)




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
Total processing time was 28.21 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowMads_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2019-09-10 15:04:50 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>




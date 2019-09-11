




[matrixStats]: Benchmark report

---------------------------------------



# colProds() and rowProds() benchmarks on subsetted computation

This report benchmark the performance of colProds() and rowProds() on subsetted computation.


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
> data <- rmatrices(mode = "double")
```

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> colStats <- microbenchmark(`colProds_X_S w/ direct` = colProds(X_S, method = "direct", na.rm = FALSE), 
+     `colProds_X_S w/ expSumLog` = colProds(X_S, method = "expSumLog", na.rm = FALSE), `colProds(X, rows, cols) w/ direct` = colProds(X, 
+         rows = rows, cols = cols, method = "direct", na.rm = FALSE), `colProds(X, rows, cols) w/ expSumLog` = colProds(X, 
+         rows = rows, cols = cols, method = "expSumLog", na.rm = FALSE), `colProds(X[rows, cols]) w/ direct` = colProds(X[rows, 
+         cols], method = "direct", na.rm = FALSE), `colProds(X[rows, cols]) w/ expSumLog` = colProds(X[rows, 
+         cols], method = "expSumLog", na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> rowStats <- microbenchmark(`rowProds_X_S w/ direct` = rowProds(X_S, method = "direct", na.rm = FALSE), 
+     `rowProds_X_S w/ expSumLog` = rowProds(X_S, method = "expSumLog", na.rm = FALSE), `rowProds(X, cols, rows) w/ direct` = rowProds(X, 
+         rows = cols, cols = rows, method = "direct", na.rm = FALSE), `rowProds(X, cols, rows) w/ expSumLog` = rowProds(X, 
+         rows = cols, cols = rows, method = "expSumLog", na.rm = FALSE), `rowProds(X[cols, rows]) w/ direct` = rowProds(X[cols, 
+         rows], method = "direct", na.rm = FALSE), `rowProds(X[cols, rows]) w/ expSumLog` = rowProds(X[cols, 
+         rows], method = "expSumLog", na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X, rows, cols) w/ direct(), colProds(X, rows, cols) w/ expSumLog(), colProds(X[rows, cols]) w/ direct() and colProds(X[rows, cols]) w/ expSumLog() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colProds_X_S w/ direct               | 0.008049| 0.0086005| 0.0088470| 0.0088900| 0.0090995| 0.010226|
|3  |colProds(X, rows, cols) w/ direct    | 0.009025| 0.0097680| 0.0100256| 0.0100215| 0.0101895| 0.012185|
|5  |colProds(X[rows, cols]) w/ direct    | 0.009122| 0.0097585| 0.0120264| 0.0100685| 0.0103780| 0.201237|
|2  |colProds_X_S w/ expSumLog            | 0.012092| 0.0128890| 0.0131450| 0.0130675| 0.0132955| 0.019829|
|4  |colProds(X, rows, cols) w/ expSumLog | 0.013196| 0.0140410| 0.0144530| 0.0143065| 0.0145165| 0.027847|
|6  |colProds(X[rows, cols]) w/ expSumLog | 0.013242| 0.0141335| 0.0149023| 0.0143625| 0.0145720| 0.054792|


|   |expr                                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds_X_S w/ direct               | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |colProds(X, rows, cols) w/ direct    | 1.121257| 1.135748| 1.133226| 1.127278| 1.119787|  1.191571|
|5  |colProds(X[rows, cols]) w/ direct    | 1.133309| 1.134643| 1.359378| 1.132565| 1.140502| 19.678956|
|2  |colProds_X_S w/ expSumLog            | 1.502298| 1.498634| 1.485818| 1.469910| 1.461124|  1.939077|
|4  |colProds(X, rows, cols) w/ expSumLog | 1.639458| 1.632580| 1.633658| 1.609280| 1.595307|  2.723157|
|6  |colProds(X[rows, cols]) w/ expSumLog | 1.645173| 1.643335| 1.684444| 1.615579| 1.601407|  5.358107|
_Table: Benchmarking of rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X, cols, rows) w/ direct(), rowProds(X, cols, rows) w/ expSumLog(), rowProds(X[cols, rows]) w/ direct() and rowProds(X[cols, rows]) w/ expSumLog() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowProds_X_S w/ direct               | 0.007998| 0.0085140| 0.0089462| 0.0087105| 0.0089715| 0.022595|
|3  |rowProds(X, cols, rows) w/ direct    | 0.008837| 0.0094370| 0.0098353| 0.0096590| 0.0099005| 0.025059|
|5  |rowProds(X[cols, rows]) w/ direct    | 0.009172| 0.0096140| 0.0099566| 0.0097980| 0.0100165| 0.017069|
|2  |rowProds_X_S w/ expSumLog            | 0.012108| 0.0125730| 0.0128115| 0.0127575| 0.0130605| 0.013552|
|4  |rowProds(X, cols, rows) w/ expSumLog | 0.012891| 0.0134135| 0.0159535| 0.0136735| 0.0139670| 0.219031|
|6  |rowProds(X[cols, rows]) w/ expSumLog | 0.013122| 0.0135810| 0.0139162| 0.0138785| 0.0141515| 0.017416|


|   |expr                                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds_X_S w/ direct               | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |rowProds(X, cols, rows) w/ direct    | 1.104901| 1.108410| 1.099392| 1.108892| 1.103550| 1.1090507|
|5  |rowProds(X[cols, rows]) w/ direct    | 1.146787| 1.129199| 1.112950| 1.124849| 1.116480| 0.7554326|
|2  |rowProds_X_S w/ expSumLog            | 1.513878| 1.476744| 1.432065| 1.464612| 1.455777| 0.5997787|
|4  |rowProds(X, cols, rows) w/ expSumLog | 1.611778| 1.575464| 1.783279| 1.569772| 1.556819| 9.6937818|
|6  |rowProds(X[cols, rows]) w/ expSumLog | 1.640660| 1.595137| 1.555545| 1.593307| 1.577384| 0.7707900|
_Figure: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X, rows, cols) w/ direct(), colProds(X, rows, cols) w/ expSumLog(), colProds(X[rows, cols]) w/ direct() and colProds(X[rows, cols]) w/ expSumLog() on 10x10 data  as well as rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X, cols, rows) w/ direct(), rowProds(X, cols, rows) w/ expSumLog(), rowProds(X[cols, rows]) w/ direct() and rowProds(X[cols, rows]) w/ expSumLog() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds_X_S w/ direct,10x10,benchmark.png)
![](figures/rowProds_X_S w/ direct,10x10,benchmark.png)
_Table: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |   min|     lq|    mean| median|     uq|    max|
|:--|:----------------------|-----:|------:|-------:|------:|------:|------:|
|2  |rowProds_X_S w/ direct | 7.998| 8.5140| 8.94616| 8.7105| 8.9715| 22.595|
|1  |colProds_X_S w/ direct | 8.049| 8.6005| 8.84699| 8.8900| 9.0995| 10.226|


|   |expr                   |      min|      lq|      mean|   median|       uq|      max|
|:--|:----------------------|--------:|-------:|---------:|--------:|--------:|--------:|
|2  |rowProds_X_S w/ direct | 1.000000| 1.00000| 1.0000000| 1.000000| 1.000000| 1.000000|
|1  |colProds_X_S w/ direct | 1.006377| 1.01016| 0.9889148| 1.020607| 1.014267| 0.452578|
_Figure: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds_X_S w/ direct_vs_rowProds_X_S w/ direct,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> colStats <- microbenchmark(`colProds_X_S w/ direct` = colProds(X_S, method = "direct", na.rm = FALSE), 
+     `colProds_X_S w/ expSumLog` = colProds(X_S, method = "expSumLog", na.rm = FALSE), `colProds(X, rows, cols) w/ direct` = colProds(X, 
+         rows = rows, cols = cols, method = "direct", na.rm = FALSE), `colProds(X, rows, cols) w/ expSumLog` = colProds(X, 
+         rows = rows, cols = cols, method = "expSumLog", na.rm = FALSE), `colProds(X[rows, cols]) w/ direct` = colProds(X[rows, 
+         cols], method = "direct", na.rm = FALSE), `colProds(X[rows, cols]) w/ expSumLog` = colProds(X[rows, 
+         cols], method = "expSumLog", na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> rowStats <- microbenchmark(`rowProds_X_S w/ direct` = rowProds(X_S, method = "direct", na.rm = FALSE), 
+     `rowProds_X_S w/ expSumLog` = rowProds(X_S, method = "expSumLog", na.rm = FALSE), `rowProds(X, cols, rows) w/ direct` = rowProds(X, 
+         rows = cols, cols = rows, method = "direct", na.rm = FALSE), `rowProds(X, cols, rows) w/ expSumLog` = rowProds(X, 
+         rows = cols, cols = rows, method = "expSumLog", na.rm = FALSE), `rowProds(X[cols, rows]) w/ direct` = rowProds(X[cols, 
+         rows], method = "direct", na.rm = FALSE), `rowProds(X[cols, rows]) w/ expSumLog` = rowProds(X[cols, 
+         rows], method = "expSumLog", na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X, rows, cols) w/ direct(), colProds(X, rows, cols) w/ expSumLog(), colProds(X[rows, cols]) w/ direct() and colProds(X[rows, cols]) w/ expSumLog() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colProds_X_S w/ direct               | 0.075271| 0.0777185| 0.0791532| 0.0783155| 0.0789880| 0.113809|
|5  |colProds(X[rows, cols]) w/ direct    | 0.093065| 0.0970870| 0.0977952| 0.0977825| 0.0983500| 0.102823|
|3  |colProds(X, rows, cols) w/ direct    | 0.092982| 0.0972360| 0.0984705| 0.0978700| 0.0985200| 0.124427|
|2  |colProds_X_S w/ expSumLog            | 0.224533| 0.2356305| 0.2372399| 0.2375700| 0.2385135| 0.256838|
|4  |colProds(X, rows, cols) w/ expSumLog | 0.242781| 0.2548145| 0.2559961| 0.2568790| 0.2582360| 0.264535|
|6  |colProds(X[rows, cols]) w/ expSumLog | 0.242819| 0.2564785| 0.2594133| 0.2575960| 0.2596185| 0.363786|


|   |expr                                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds_X_S w/ direct               | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|5  |colProds(X[rows, cols]) w/ direct    | 1.236399| 1.249213| 1.235518| 1.248571| 1.245126| 0.9034698|
|3  |colProds(X, rows, cols) w/ direct    | 1.235297| 1.251131| 1.244050| 1.249689| 1.247278| 1.0932967|
|2  |colProds_X_S w/ expSumLog            | 2.982995| 3.031846| 2.997225| 3.033499| 3.019617| 2.2567460|
|4  |colProds(X, rows, cols) w/ expSumLog | 3.225426| 3.278685| 3.234186| 3.280053| 3.269307| 2.3243768|
|6  |colProds(X[rows, cols]) w/ expSumLog | 3.225930| 3.300096| 3.277357| 3.289208| 3.286809| 3.1964607|
_Table: Benchmarking of rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X, cols, rows) w/ direct(), rowProds(X, cols, rows) w/ expSumLog(), rowProds(X[cols, rows]) w/ direct() and rowProds(X[cols, rows]) w/ expSumLog() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowProds_X_S w/ direct               | 0.085903| 0.0889295| 0.0911038| 0.0903060| 0.0909335| 0.135539|
|5  |rowProds(X[cols, rows]) w/ direct    | 0.095078| 0.0983395| 0.1008291| 0.0998945| 0.1006830| 0.140678|
|3  |rowProds(X, cols, rows) w/ direct    | 0.095977| 0.0990400| 0.1006339| 0.0999595| 0.1007610| 0.134087|
|2  |rowProds_X_S w/ expSumLog            | 0.232823| 0.2494675| 0.2517060| 0.2516490| 0.2527015| 0.320471|
|6  |rowProds(X[cols, rows]) w/ expSumLog | 0.242950| 0.2551870| 0.2599580| 0.2610530| 0.2627760| 0.281777|
|4  |rowProds(X, cols, rows) w/ expSumLog | 0.242523| 0.2596545| 0.2616101| 0.2611680| 0.2622305| 0.347484|


|   |expr                                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds_X_S w/ direct               | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|5  |rowProds(X[cols, rows]) w/ direct    | 1.106807| 1.105814| 1.106750| 1.106178| 1.107216| 1.0379153|
|3  |rowProds(X, cols, rows) w/ direct    | 1.117272| 1.113691| 1.104608| 1.106898| 1.108073| 0.9892872|
|2  |rowProds_X_S w/ expSumLog            | 2.710301| 2.805228| 2.762851| 2.786625| 2.778970| 2.3644191|
|6  |rowProds(X[cols, rows]) w/ expSumLog | 2.828190| 2.869543| 2.853428| 2.890760| 2.889760| 2.0789367|
|4  |rowProds(X, cols, rows) w/ expSumLog | 2.823219| 2.919779| 2.871563| 2.892034| 2.883761| 2.5637197|
_Figure: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X, rows, cols) w/ direct(), colProds(X, rows, cols) w/ expSumLog(), colProds(X[rows, cols]) w/ direct() and colProds(X[rows, cols]) w/ expSumLog() on 100x100 data  as well as rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X, cols, rows) w/ direct(), rowProds(X, cols, rows) w/ expSumLog(), rowProds(X[cols, rows]) w/ direct() and rowProds(X[cols, rows]) w/ expSumLog() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds_X_S w/ direct,100x100,benchmark.png)
![](figures/rowProds_X_S w/ direct,100x100,benchmark.png)
_Table: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |    min|      lq|     mean|  median|      uq|     max|
|:--|:----------------------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colProds_X_S w/ direct | 75.271| 77.7185| 79.15319| 78.3155| 78.9880| 113.809|
|2  |rowProds_X_S w/ direct | 85.903| 88.9295| 91.10375| 90.3060| 90.9335| 135.539|


|   |expr                   |     min|       lq|    mean|   median|       uq|      max|
|:--|:----------------------|-------:|--------:|-------:|--------:|--------:|--------:|
|1  |colProds_X_S w/ direct | 1.00000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowProds_X_S w/ direct | 1.14125| 1.144251| 1.15098| 1.153105| 1.151232| 1.190934|
_Figure: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds_X_S w/ direct_vs_rowProds_X_S w/ direct,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> colStats <- microbenchmark(`colProds_X_S w/ direct` = colProds(X_S, method = "direct", na.rm = FALSE), 
+     `colProds_X_S w/ expSumLog` = colProds(X_S, method = "expSumLog", na.rm = FALSE), `colProds(X, rows, cols) w/ direct` = colProds(X, 
+         rows = rows, cols = cols, method = "direct", na.rm = FALSE), `colProds(X, rows, cols) w/ expSumLog` = colProds(X, 
+         rows = rows, cols = cols, method = "expSumLog", na.rm = FALSE), `colProds(X[rows, cols]) w/ direct` = colProds(X[rows, 
+         cols], method = "direct", na.rm = FALSE), `colProds(X[rows, cols]) w/ expSumLog` = colProds(X[rows, 
+         cols], method = "expSumLog", na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> rowStats <- microbenchmark(`rowProds_X_S w/ direct` = rowProds(X_S, method = "direct", na.rm = FALSE), 
+     `rowProds_X_S w/ expSumLog` = rowProds(X_S, method = "expSumLog", na.rm = FALSE), `rowProds(X, cols, rows) w/ direct` = rowProds(X, 
+         rows = cols, cols = rows, method = "direct", na.rm = FALSE), `rowProds(X, cols, rows) w/ expSumLog` = rowProds(X, 
+         rows = cols, cols = rows, method = "expSumLog", na.rm = FALSE), `rowProds(X[cols, rows]) w/ direct` = rowProds(X[cols, 
+         rows], method = "direct", na.rm = FALSE), `rowProds(X[cols, rows]) w/ expSumLog` = rowProds(X[cols, 
+         rows], method = "expSumLog", na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X, rows, cols) w/ direct(), colProds(X, rows, cols) w/ expSumLog(), colProds(X[rows, cols]) w/ direct() and colProds(X[rows, cols]) w/ expSumLog() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colProds_X_S w/ direct               | 0.028110| 0.0293010| 0.0307910| 0.0299690| 0.0309010| 0.045160|
|5  |colProds(X[rows, cols]) w/ direct    | 0.046312| 0.0493435| 0.0508498| 0.0503135| 0.0514360| 0.067522|
|3  |colProds(X, rows, cols) w/ direct    | 0.047237| 0.0495020| 0.0508500| 0.0503820| 0.0513070| 0.082386|
|2  |colProds_X_S w/ expSumLog            | 0.152888| 0.1590185| 0.1634217| 0.1632075| 0.1656150| 0.184079|
|4  |colProds(X, rows, cols) w/ expSumLog | 0.172512| 0.1794760| 0.1844501| 0.1838970| 0.1873345| 0.266068|
|6  |colProds(X[rows, cols]) w/ expSumLog | 0.172889| 0.1794605| 0.1840160| 0.1844835| 0.1874360| 0.235166|


|   |expr                                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colProds_X_S w/ direct               | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|5  |colProds(X[rows, cols]) w/ direct    | 1.647528| 1.684021| 1.651450| 1.678851| 1.664542| 1.495173|
|3  |colProds(X, rows, cols) w/ direct    | 1.680434| 1.689430| 1.651457| 1.681137| 1.660367| 1.824314|
|2  |colProds_X_S w/ expSumLog            | 5.438918| 5.427067| 5.307451| 5.445877| 5.359535| 4.076151|
|4  |colProds(X, rows, cols) w/ expSumLog | 6.137033| 6.125252| 5.990389| 6.136241| 6.062409| 5.891674|
|6  |colProds(X[rows, cols]) w/ expSumLog | 6.150445| 6.124723| 5.976293| 6.155811| 6.065694| 5.207396|
_Table: Benchmarking of rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X, cols, rows) w/ direct(), rowProds(X, cols, rows) w/ expSumLog(), rowProds(X[cols, rows]) w/ direct() and rowProds(X[cols, rows]) w/ expSumLog() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowProds_X_S w/ direct               | 0.038564| 0.0404890| 0.0413657| 0.0411255| 0.0419775| 0.048195|
|5  |rowProds(X[cols, rows]) w/ direct    | 0.049864| 0.0524315| 0.0536833| 0.0535060| 0.0548390| 0.067477|
|3  |rowProds(X, cols, rows) w/ direct    | 0.050223| 0.0528090| 0.0540920| 0.0536935| 0.0550750| 0.064653|
|2  |rowProds_X_S w/ expSumLog            | 0.164825| 0.1717060| 0.1744484| 0.1748815| 0.1768055| 0.193337|
|4  |rowProds(X, cols, rows) w/ expSumLog | 0.177050| 0.1831820| 0.1873552| 0.1866925| 0.1892745| 0.209407|
|6  |rowProds(X[cols, rows]) w/ expSumLog | 0.175946| 0.1834070| 0.1879646| 0.1871960| 0.1898315| 0.274379|


|   |expr                                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowProds_X_S w/ direct               | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|5  |rowProds(X[cols, rows]) w/ direct    | 1.293019| 1.294957| 1.297775| 1.301042| 1.306390| 1.400083|
|3  |rowProds(X, cols, rows) w/ direct    | 1.302329| 1.304280| 1.307653| 1.305601| 1.312012| 1.341488|
|2  |rowProds_X_S w/ expSumLog            | 4.274064| 4.240806| 4.217225| 4.252386| 4.211911| 4.011557|
|4  |rowProds(X, cols, rows) w/ expSumLog | 4.591069| 4.524241| 4.529243| 4.539580| 4.508951| 4.344994|
|6  |rowProds(X[cols, rows]) w/ expSumLog | 4.562442| 4.529798| 4.543975| 4.551823| 4.522220| 5.693101|
_Figure: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X, rows, cols) w/ direct(), colProds(X, rows, cols) w/ expSumLog(), colProds(X[rows, cols]) w/ direct() and colProds(X[rows, cols]) w/ expSumLog() on 1000x10 data  as well as rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X, cols, rows) w/ direct(), rowProds(X, cols, rows) w/ expSumLog(), rowProds(X[cols, rows]) w/ direct() and rowProds(X[cols, rows]) w/ expSumLog() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds_X_S w/ direct,1000x10,benchmark.png)
![](figures/rowProds_X_S w/ direct,1000x10,benchmark.png)
_Table: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |    min|     lq|     mean|  median|      uq|    max|
|:--|:----------------------|------:|------:|--------:|-------:|-------:|------:|
|1  |colProds_X_S w/ direct | 28.110| 29.301| 30.79100| 29.9690| 30.9010| 45.160|
|2  |rowProds_X_S w/ direct | 38.564| 40.489| 41.36568| 41.1255| 41.9775| 48.195|


|   |expr                   |      min|      lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colProds_X_S w/ direct | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowProds_X_S w/ direct | 1.371896| 1.38183| 1.343434| 1.372268| 1.358451| 1.067206|
_Figure: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds_X_S w/ direct_vs_rowProds_X_S w/ direct,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> colStats <- microbenchmark(`colProds_X_S w/ direct` = colProds(X_S, method = "direct", na.rm = FALSE), 
+     `colProds_X_S w/ expSumLog` = colProds(X_S, method = "expSumLog", na.rm = FALSE), `colProds(X, rows, cols) w/ direct` = colProds(X, 
+         rows = rows, cols = cols, method = "direct", na.rm = FALSE), `colProds(X, rows, cols) w/ expSumLog` = colProds(X, 
+         rows = rows, cols = cols, method = "expSumLog", na.rm = FALSE), `colProds(X[rows, cols]) w/ direct` = colProds(X[rows, 
+         cols], method = "direct", na.rm = FALSE), `colProds(X[rows, cols]) w/ expSumLog` = colProds(X[rows, 
+         cols], method = "expSumLog", na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> rowStats <- microbenchmark(`rowProds_X_S w/ direct` = rowProds(X_S, method = "direct", na.rm = FALSE), 
+     `rowProds_X_S w/ expSumLog` = rowProds(X_S, method = "expSumLog", na.rm = FALSE), `rowProds(X, cols, rows) w/ direct` = rowProds(X, 
+         rows = cols, cols = rows, method = "direct", na.rm = FALSE), `rowProds(X, cols, rows) w/ expSumLog` = rowProds(X, 
+         rows = cols, cols = rows, method = "expSumLog", na.rm = FALSE), `rowProds(X[cols, rows]) w/ direct` = rowProds(X[cols, 
+         rows], method = "direct", na.rm = FALSE), `rowProds(X[cols, rows]) w/ expSumLog` = rowProds(X[cols, 
+         rows], method = "expSumLog", na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X, rows, cols) w/ direct(), colProds(X, rows, cols) w/ expSumLog(), colProds(X[rows, cols]) w/ direct() and colProds(X[rows, cols]) w/ expSumLog() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colProds_X_S w/ direct               | 0.533322| 0.5581290| 0.6308494| 0.5731835| 0.5861995| 6.277385|
|3  |colProds(X, rows, cols) w/ direct    | 0.548634| 0.5801805| 0.5894802| 0.5859570| 0.5982065| 0.741646|
|5  |colProds(X[rows, cols]) w/ direct    | 0.539133| 0.5804925| 0.6490078| 0.5872765| 0.5971930| 6.379708|
|2  |colProds_X_S w/ expSumLog            | 0.980793| 1.0220820| 1.1104845| 1.0368760| 1.0592950| 6.813489|
|6  |colProds(X[rows, cols]) w/ expSumLog | 0.988853| 1.0298745| 1.1282068| 1.0479445| 1.0691705| 6.857572|
|4  |colProds(X, rows, cols) w/ expSumLog | 0.988373| 1.0372640| 1.0666437| 1.0525355| 1.0770365| 1.864720|


|   |expr                                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds_X_S w/ direct               | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |colProds(X, rows, cols) w/ direct    | 1.028711| 1.039510| 0.934423| 1.022285| 1.020483| 0.1181457|
|5  |colProds(X[rows, cols]) w/ direct    | 1.010896| 1.040069| 1.028784| 1.024587| 1.018754| 1.0163003|
|2  |colProds_X_S w/ expSumLog            | 1.839026| 1.831265| 1.760301| 1.808977| 1.807055| 1.0854024|
|6  |colProds(X[rows, cols]) w/ expSumLog | 1.854139| 1.845227| 1.788393| 1.828288| 1.823902| 1.0924250|
|4  |colProds(X, rows, cols) w/ expSumLog | 1.853239| 1.858466| 1.690805| 1.836298| 1.837321| 0.2970536|
_Table: Benchmarking of rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X, cols, rows) w/ direct(), rowProds(X, cols, rows) w/ expSumLog(), rowProds(X[cols, rows]) w/ direct() and rowProds(X[cols, rows]) w/ expSumLog() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowProds_X_S w/ direct               | 0.557456| 0.5771740| 0.5936747| 0.5884315| 0.6031170| 0.732594|
|3  |rowProds(X, cols, rows) w/ direct    | 0.567596| 0.5856195| 0.6020734| 0.5959590| 0.6111985| 0.847787|
|5  |rowProds(X[cols, rows]) w/ direct    | 0.553263| 0.5869155| 0.6631264| 0.5983100| 0.6103130| 6.242771|
|2  |rowProds_X_S w/ expSumLog            | 1.007377| 1.0403515| 1.1889090| 1.0582190| 1.0787225| 6.733710|
|4  |rowProds(X, cols, rows) w/ expSumLog | 1.029801| 1.0523455| 1.0807568| 1.0710820| 1.0871480| 1.393182|
|6  |rowProds(X[cols, rows]) w/ expSumLog | 1.024846| 1.0529665| 1.1340193| 1.0719975| 1.0883955| 6.905651|


|   |expr                                 |       min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowProds_X_S w/ direct               | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowProds(X, cols, rows) w/ direct    | 1.0181898| 1.014633| 1.014147| 1.012792| 1.013400| 1.157240|
|5  |rowProds(X[cols, rows]) w/ direct    | 0.9924783| 1.016878| 1.116986| 1.016788| 1.011931| 8.521461|
|2  |rowProds_X_S w/ expSumLog            | 1.8070969| 1.802492| 2.002627| 1.798372| 1.788579| 9.191599|
|4  |rowProds(X, cols, rows) w/ expSumLog | 1.8473225| 1.823273| 1.820453| 1.820232| 1.802549| 1.901711|
|6  |rowProds(X[cols, rows]) w/ expSumLog | 1.8384339| 1.824348| 1.910169| 1.821788| 1.804617| 9.426300|
_Figure: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X, rows, cols) w/ direct(), colProds(X, rows, cols) w/ expSumLog(), colProds(X[rows, cols]) w/ direct() and colProds(X[rows, cols]) w/ expSumLog() on 10x1000 data  as well as rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X, cols, rows) w/ direct(), rowProds(X, cols, rows) w/ expSumLog(), rowProds(X[cols, rows]) w/ direct() and rowProds(X[cols, rows]) w/ expSumLog() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds_X_S w/ direct,10x1000,benchmark.png)
![](figures/rowProds_X_S w/ direct,10x1000,benchmark.png)
_Table: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |     min|      lq|     mean|   median|       uq|      max|
|:--|:----------------------|-------:|-------:|--------:|--------:|--------:|--------:|
|1  |colProds_X_S w/ direct | 533.322| 558.129| 630.8494| 573.1835| 586.1995| 6277.385|
|2  |rowProds_X_S w/ direct | 557.456| 577.174| 593.6747| 588.4315| 603.1170|  732.594|


|   |expr                   |      min|       lq|     mean|   median|      uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|-------:|---------:|
|1  |colProds_X_S w/ direct | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|2  |rowProds_X_S w/ direct | 1.045252| 1.034123| 0.941072| 1.026602| 1.02886| 0.1167037|
_Figure: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds_X_S w/ direct_vs_rowProds_X_S w/ direct,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> colStats <- microbenchmark(`colProds_X_S w/ direct` = colProds(X_S, method = "direct", na.rm = FALSE), 
+     `colProds_X_S w/ expSumLog` = colProds(X_S, method = "expSumLog", na.rm = FALSE), `colProds(X, rows, cols) w/ direct` = colProds(X, 
+         rows = rows, cols = cols, method = "direct", na.rm = FALSE), `colProds(X, rows, cols) w/ expSumLog` = colProds(X, 
+         rows = rows, cols = cols, method = "expSumLog", na.rm = FALSE), `colProds(X[rows, cols]) w/ direct` = colProds(X[rows, 
+         cols], method = "direct", na.rm = FALSE), `colProds(X[rows, cols]) w/ expSumLog` = colProds(X[rows, 
+         cols], method = "expSumLog", na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> rowStats <- microbenchmark(`rowProds_X_S w/ direct` = rowProds(X_S, method = "direct", na.rm = FALSE), 
+     `rowProds_X_S w/ expSumLog` = rowProds(X_S, method = "expSumLog", na.rm = FALSE), `rowProds(X, cols, rows) w/ direct` = rowProds(X, 
+         rows = cols, cols = rows, method = "direct", na.rm = FALSE), `rowProds(X, cols, rows) w/ expSumLog` = rowProds(X, 
+         rows = cols, cols = rows, method = "expSumLog", na.rm = FALSE), `rowProds(X[cols, rows]) w/ direct` = rowProds(X[cols, 
+         rows], method = "direct", na.rm = FALSE), `rowProds(X[cols, rows]) w/ expSumLog` = rowProds(X[cols, 
+         rows], method = "expSumLog", na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X, rows, cols) w/ direct(), colProds(X, rows, cols) w/ expSumLog(), colProds(X[rows, cols]) w/ direct() and colProds(X[rows, cols]) w/ expSumLog() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                 |      min|        lq|     mean|   median|       uq|       max|
|:--|:------------------------------------|--------:|---------:|--------:|--------:|--------:|---------:|
|1  |colProds_X_S w/ direct               | 0.765729| 0.7776555| 1.042771| 0.816915| 0.873170|  2.132058|
|3  |colProds(X, rows, cols) w/ direct    | 0.955952| 0.9843740| 1.400890| 1.052750| 1.130739| 16.836404|
|5  |colProds(X[rows, cols]) w/ direct    | 0.936833| 0.9872345| 1.465709| 1.060685| 1.132263| 19.969369|
|2  |colProds_X_S w/ expSumLog            | 2.300906| 2.4393825| 3.229127| 2.575874| 2.758882| 19.760083|
|6  |colProds(X[rows, cols]) w/ expSumLog | 2.594557| 2.6352540| 3.134147| 2.733211| 2.904708|  6.423202|
|4  |colProds(X, rows, cols) w/ expSumLog | 2.575617| 2.7102605| 3.764377| 2.825855| 3.099480| 23.936243|


|   |expr                                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds_X_S w/ direct               | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |colProds(X, rows, cols) w/ direct    | 1.248421| 1.265823| 1.343430| 1.288689| 1.294981|  7.896785|
|5  |colProds(X[rows, cols]) w/ direct    | 1.223452| 1.269501| 1.405591| 1.298403| 1.296727|  9.366241|
|2  |colProds_X_S w/ expSumLog            | 3.004857| 3.136842| 3.096679| 3.153173| 3.159616|  9.268080|
|6  |colProds(X[rows, cols]) w/ expSumLog | 3.388349| 3.388717| 3.005595| 3.345772| 3.326624|  3.012677|
|4  |colProds(X, rows, cols) w/ expSumLog | 3.363614| 3.485169| 3.609975| 3.459179| 3.549687| 11.226825|
_Table: Benchmarking of rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X, cols, rows) w/ direct(), rowProds(X, cols, rows) w/ expSumLog(), rowProds(X[cols, rows]) w/ direct() and rowProds(X[cols, rows]) w/ expSumLog() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                 |      min|       lq|     mean|    median|       uq|       max|
|:--|:------------------------------------|--------:|--------:|--------:|---------:|--------:|---------:|
|1  |rowProds_X_S w/ direct               | 0.916704| 0.958938| 1.005761| 0.9988685| 1.037101|  1.186676|
|3  |rowProds(X, cols, rows) w/ direct    | 1.108353| 1.125757| 1.147254| 1.1366865| 1.159979|  1.308125|
|5  |rowProds(X[cols, rows]) w/ direct    | 1.104720| 1.124365| 1.156560| 1.1397815| 1.166984|  1.743734|
|2  |rowProds_X_S w/ expSumLog            | 2.615724| 2.677799| 3.058419| 2.7069550| 2.758011| 19.383926|
|4  |rowProds(X, cols, rows) w/ expSumLog | 2.774031| 2.848079| 3.221045| 2.8647485| 2.906573| 19.478905|
|6  |rowProds(X[cols, rows]) w/ expSumLog | 2.803638| 2.855032| 3.064539| 2.8741350| 2.917721| 19.127086|


|   |expr                                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds_X_S w/ direct               | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |rowProds(X, cols, rows) w/ direct    | 1.209063| 1.173962| 1.140683| 1.137974| 1.118482|  1.102344|
|5  |rowProds(X[cols, rows]) w/ direct    | 1.205100| 1.172511| 1.149935| 1.141073| 1.125236|  1.469427|
|2  |rowProds_X_S w/ expSumLog            | 2.853401| 2.792463| 3.040900| 2.710021| 2.659346| 16.334641|
|4  |rowProds(X, cols, rows) w/ expSumLog | 3.026092| 2.970035| 3.202594| 2.867994| 2.802593| 16.414679|
|6  |rowProds(X[cols, rows]) w/ expSumLog | 3.058390| 2.977285| 3.046985| 2.877391| 2.813342| 16.118204|
_Figure: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X, rows, cols) w/ direct(), colProds(X, rows, cols) w/ expSumLog(), colProds(X[rows, cols]) w/ direct() and colProds(X[rows, cols]) w/ expSumLog() on 100x1000 data  as well as rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X, cols, rows) w/ direct(), rowProds(X, cols, rows) w/ expSumLog(), rowProds(X[cols, rows]) w/ direct() and rowProds(X[cols, rows]) w/ expSumLog() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds_X_S w/ direct,100x1000,benchmark.png)
![](figures/rowProds_X_S w/ direct,100x1000,benchmark.png)
_Table: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |     min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colProds_X_S w/ direct | 765.729| 777.6555| 1042.771| 816.9150|  873.170| 2132.058|
|2  |rowProds_X_S w/ direct | 916.704| 958.9380| 1005.761| 998.8685| 1037.101| 1186.676|


|   |expr                   |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colProds_X_S w/ direct | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowProds_X_S w/ direct | 1.197165| 1.233114| 0.9645084| 1.222732| 1.187743| 0.5565871|
_Figure: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds_X_S w/ direct_vs_rowProds_X_S w/ direct,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> colStats <- microbenchmark(`colProds_X_S w/ direct` = colProds(X_S, method = "direct", na.rm = FALSE), 
+     `colProds_X_S w/ expSumLog` = colProds(X_S, method = "expSumLog", na.rm = FALSE), `colProds(X, rows, cols) w/ direct` = colProds(X, 
+         rows = rows, cols = cols, method = "direct", na.rm = FALSE), `colProds(X, rows, cols) w/ expSumLog` = colProds(X, 
+         rows = rows, cols = cols, method = "expSumLog", na.rm = FALSE), `colProds(X[rows, cols]) w/ direct` = colProds(X[rows, 
+         cols], method = "direct", na.rm = FALSE), `colProds(X[rows, cols]) w/ expSumLog` = colProds(X[rows, 
+         cols], method = "expSumLog", na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> rowStats <- microbenchmark(`rowProds_X_S w/ direct` = rowProds(X_S, method = "direct", na.rm = FALSE), 
+     `rowProds_X_S w/ expSumLog` = rowProds(X_S, method = "expSumLog", na.rm = FALSE), `rowProds(X, cols, rows) w/ direct` = rowProds(X, 
+         rows = cols, cols = rows, method = "direct", na.rm = FALSE), `rowProds(X, cols, rows) w/ expSumLog` = rowProds(X, 
+         rows = cols, cols = rows, method = "expSumLog", na.rm = FALSE), `rowProds(X[cols, rows]) w/ direct` = rowProds(X[cols, 
+         rows], method = "direct", na.rm = FALSE), `rowProds(X[cols, rows]) w/ expSumLog` = rowProds(X[cols, 
+         rows], method = "expSumLog", na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X, rows, cols) w/ direct(), colProds(X, rows, cols) w/ expSumLog(), colProds(X[rows, cols]) w/ direct() and colProds(X[rows, cols]) w/ expSumLog() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                 |      min|        lq|      mean|    median|        uq|       max|
|:--|:------------------------------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colProds_X_S w/ direct               | 0.234277| 0.2505945| 0.3528659| 0.2588570| 0.2688170|  7.946885|
|3  |colProds(X, rows, cols) w/ direct    | 0.321382| 0.3374185| 0.5523640| 0.3492965| 0.3714980| 13.784994|
|5  |colProds(X[rows, cols]) w/ direct    | 0.321582| 0.3404135| 0.4061161| 0.3538550| 0.3814475|  0.841044|
|2  |colProds_X_S w/ expSumLog            | 1.496658| 1.5542970| 1.7025144| 1.6064845| 1.6537000|  3.247483|
|4  |colProds(X, rows, cols) w/ expSumLog | 1.583965| 1.6469700| 1.8643463| 1.7024465| 1.7723530|  3.515006|
|6  |colProds(X[rows, cols]) w/ expSumLog | 1.585441| 1.6687195| 2.0842411| 1.7103715| 1.7586880| 10.426096|


|   |expr                                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds_X_S w/ direct               | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |colProds(X, rows, cols) w/ direct    | 1.371803| 1.346472| 1.565365| 1.349380| 1.381974| 1.7346412|
|5  |colProds(X[rows, cols]) w/ direct    | 1.372657| 1.358424| 1.150908| 1.366990| 1.418986| 0.1058332|
|2  |colProds_X_S w/ expSumLog            | 6.388412| 6.202439| 4.824819| 6.206069| 6.151769| 0.4086485|
|4  |colProds(X, rows, cols) w/ expSumLog | 6.761078| 6.572251| 5.283441| 6.576784| 6.593158| 0.4423124|
|6  |colProds(X[rows, cols]) w/ expSumLog | 6.767378| 6.659043| 5.906609| 6.607399| 6.542324| 1.3119727|
_Table: Benchmarking of rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X, cols, rows) w/ direct(), rowProds(X, cols, rows) w/ expSumLog(), rowProds(X[cols, rows]) w/ direct() and rowProds(X[cols, rows]) w/ expSumLog() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                 |      min|        lq|      mean|    median|        uq|       max|
|:--|:------------------------------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowProds_X_S w/ direct               | 0.364092| 0.3732680| 0.4918770| 0.3907805| 0.4931070|  0.915223|
|5  |rowProds(X[cols, rows]) w/ direct    | 0.463879| 0.4827505| 0.8674030| 0.4926185| 0.6389345|  8.508940|
|3  |rowProds(X, cols, rows) w/ direct    | 0.470740| 0.4824115| 0.7326587| 0.4957275| 0.9306595|  8.106621|
|2  |rowProds_X_S w/ expSumLog            | 1.659456| 1.6687605| 2.0933442| 1.6907300| 2.7939420|  3.583250|
|4  |rowProds(X, cols, rows) w/ expSumLog | 1.735433| 1.7749405| 2.1014247| 1.7910670| 1.9079340|  3.735609|
|6  |rowProds(X[cols, rows]) w/ expSumLog | 1.721580| 1.7780970| 2.3296579| 1.8191490| 2.2566550| 16.052808|


|   |expr                                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds_X_S w/ direct               | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|5  |rowProds(X[cols, rows]) w/ direct    | 1.274071| 1.293308| 1.763455| 1.260601| 1.295732|  9.297122|
|3  |rowProds(X, cols, rows) w/ direct    | 1.292915| 1.292400| 1.489516| 1.268557| 1.887338|  8.857536|
|2  |rowProds_X_S w/ expSumLog            | 4.557793| 4.470677| 4.255829| 4.326547| 5.665995|  3.915166|
|4  |rowProds(X, cols, rows) w/ expSumLog | 4.766468| 4.755137| 4.272257| 4.583307| 3.869209|  4.081638|
|6  |rowProds(X[cols, rows]) w/ expSumLog | 4.728420| 4.763593| 4.736262| 4.655168| 4.576400| 17.539778|
_Figure: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X, rows, cols) w/ direct(), colProds(X, rows, cols) w/ expSumLog(), colProds(X[rows, cols]) w/ direct() and colProds(X[rows, cols]) w/ expSumLog() on 1000x100 data  as well as rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X, cols, rows) w/ direct(), rowProds(X, cols, rows) w/ expSumLog(), rowProds(X[cols, rows]) w/ direct() and rowProds(X[cols, rows]) w/ expSumLog() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds_X_S w/ direct,1000x100,benchmark.png)
![](figures/rowProds_X_S w/ direct,1000x100,benchmark.png)
_Table: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |     min|       lq|     mean|   median|      uq|      max|
|:--|:----------------------|-------:|--------:|--------:|--------:|-------:|--------:|
|1  |colProds_X_S w/ direct | 234.277| 250.5945| 352.8659| 258.8570| 268.817| 7946.885|
|2  |rowProds_X_S w/ direct | 364.092| 373.2680| 491.8770| 390.7805| 493.107|  915.223|


|   |expr                   |      min|      lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|-------:|--------:|--------:|--------:|---------:|
|1  |colProds_X_S w/ direct | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowProds_X_S w/ direct | 1.554109| 1.48953| 1.393949| 1.509639| 1.834359| 0.1151675|
_Figure: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds_X_S w/ direct_vs_rowProds_X_S w/ direct,1000x100,benchmark.png)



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
Total processing time was 36.76 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowProds_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2019-09-10 15:12:54 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>




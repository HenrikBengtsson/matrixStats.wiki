





[matrixStats]: Benchmark report

---------------------------------------



# colProds() and rowProds() benchmarks

This report benchmark the performance of colProds() and rowProds() against alternative methods.

## Alternative methods

* colProds()/rowProds() using method="expSumLog"
* apply() + prod()
* apply() + product()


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
> colStats <- microbenchmark(`colProds w/ direct` = colProds(X, 
+     method = "direct", na.rm = FALSE), `colProds w/ expSumLog` = colProds(X, 
+     method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+     MARGIN = 2, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, 
+     MARGIN = 2, FUN = product, na.rm = FALSE), unit = "ms")
> X <- t(X)
> rowStats <- microbenchmark(`rowProds w/ direct` = rowProds(X, 
+     method = "direct", na.rm = FALSE), `rowProds w/ expSumLog` = rowProds(X, 
+     method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+     MARGIN = 1, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, 
+     MARGIN = 1, FUN = product, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colProds w/ direct    | 0.043401| 0.0453090| 0.0465094| 0.0460535| 0.0472480| 0.060888|
|3  |apply+prod            | 0.092162| 0.0955650| 0.0986692| 0.0974050| 0.0988635| 0.182408|
|2  |colProds w/ expSumLog | 0.095273| 0.0979765| 0.1026401| 0.1000885| 0.1016215| 0.277644|
|4  |apply+product         | 0.151992| 0.1534010| 0.1579447| 0.1546285| 0.1572775| 0.318726|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |apply+prod            | 2.123499| 2.109184| 2.121492| 2.115040| 2.092438| 2.995796|
|2  |colProds w/ expSumLog | 2.195180| 2.162407| 2.206870| 2.173309| 2.150811| 4.559913|
|4  |apply+product         | 3.502039| 3.385663| 3.395978| 3.357584| 3.328765| 5.234628|
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowProds w/ direct    | 0.042290| 0.0448905| 0.0486230| 0.0459700| 0.0470100| 0.290175|
|3  |apply+prod            | 0.094462| 0.0963410| 0.0987862| 0.0976345| 0.0995520| 0.112137|
|2  |rowProds w/ expSumLog | 0.095311| 0.0980185| 0.1005429| 0.0996310| 0.1014040| 0.123178|
|4  |apply+product         | 0.151550| 0.1538670| 0.1579730| 0.1548585| 0.1571035| 0.257616|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |apply+prod            | 2.233672| 2.146133| 2.031677| 2.123874| 2.117677| 0.3864461|
|2  |rowProds w/ expSumLog | 2.253748| 2.183502| 2.067806| 2.167305| 2.157073| 0.4244956|
|4  |apply+product         | 3.583589| 3.427607| 3.248938| 3.368686| 3.341917| 0.8877953|
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 10x10 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,10x10,benchmark.png)
![](figures/rowProds w/ direct,10x10,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |    min|      lq|     mean|  median|     uq|     max|
|:--|:------------------|------:|-------:|--------:|-------:|------:|-------:|
|2  |rowProds w/ direct | 42.290| 44.8905| 48.62298| 45.9700| 47.010| 290.175|
|1  |colProds w/ direct | 43.401| 45.3090| 46.50935| 46.0535| 47.248|  60.888|


|   |expr               |      min|       lq|      mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|2  |rowProds w/ direct | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|1  |colProds w/ direct | 1.026271| 1.009323| 0.9565302| 1.001816| 1.005063| 0.209832|
_Figure: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds w/ direct_vs_rowProds w/ direct,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> colStats <- microbenchmark(`colProds w/ direct` = colProds(X, 
+     method = "direct", na.rm = FALSE), `colProds w/ expSumLog` = colProds(X, 
+     method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+     MARGIN = 2, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, 
+     MARGIN = 2, FUN = product, na.rm = FALSE), unit = "ms")
> X <- t(X)
> rowStats <- microbenchmark(`rowProds w/ direct` = rowProds(X, 
+     method = "direct", na.rm = FALSE), `rowProds w/ expSumLog` = rowProds(X, 
+     method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+     MARGIN = 1, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, 
+     MARGIN = 1, FUN = product, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|        uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |colProds w/ direct    | 0.700000| 0.709555| 0.717564| 0.715443| 0.7227765| 0.782343|
|3  |apply+prod            | 1.017458| 1.036957| 1.118459| 1.046828| 1.0572550| 7.830138|
|2  |colProds w/ expSumLog | 1.917807| 1.947420| 2.094094| 1.955950| 1.9699035| 8.583523|
|4  |apply+product         | 2.286303| 2.303826| 2.450116| 2.313032| 2.3235960| 9.214423|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|3  |apply+prod            | 1.453511| 1.461420| 1.558689| 1.463189| 1.462769| 10.00857|
|2  |colProds w/ expSumLog | 2.739724| 2.744566| 2.918338| 2.733901| 2.725467| 10.97156|
|4  |apply+product         | 3.266147| 3.246861| 3.414492| 3.233006| 3.214819| 11.77798|
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowProds w/ direct    | 0.662053| 0.6762545| 0.7601461| 0.6843385| 0.695248| 7.204690|
|3  |apply+prod            | 1.023875| 1.0474630| 1.2042185| 1.0554020| 1.064391| 7.891397|
|2  |rowProds w/ expSumLog | 1.891037| 1.9139030| 1.9386200| 1.9242590| 1.933666| 3.261361|
|4  |apply+product         | 2.292031| 2.3085385| 2.5425270| 2.3190665| 2.330546| 9.057343|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |apply+prod            | 1.546515| 1.548918| 1.584193| 1.542222| 1.530952| 1.0953139|
|2  |rowProds w/ expSumLog | 2.856323| 2.830152| 2.550326| 2.811853| 2.781261| 0.4526719|
|4  |apply+product         | 3.462005| 3.413713| 3.344787| 3.388771| 3.352107| 1.2571454|
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 100x100 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,100x100,benchmark.png)
![](figures/rowProds w/ direct,100x100,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |     min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowProds w/ direct | 662.053| 676.2545| 760.1461| 684.3385| 695.2480| 7204.690|
|1  |colProds w/ direct | 700.000| 709.5550| 717.5640| 715.4430| 722.7765|  782.343|


|   |expr               |      min|       lq|      mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|2  |rowProds w/ direct | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|1  |colProds w/ direct | 1.057317| 1.049243| 0.9439817| 1.045452| 1.039595| 0.108588|
_Figure: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds w/ direct_vs_rowProds w/ direct,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> colStats <- microbenchmark(`colProds w/ direct` = colProds(X, 
+     method = "direct", na.rm = FALSE), `colProds w/ expSumLog` = colProds(X, 
+     method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+     MARGIN = 2, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, 
+     MARGIN = 2, FUN = product, na.rm = FALSE), unit = "ms")
> X <- t(X)
> rowStats <- microbenchmark(`rowProds w/ direct` = rowProds(X, 
+     method = "direct", na.rm = FALSE), `rowProds w/ expSumLog` = rowProds(X, 
+     method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+     MARGIN = 1, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, 
+     MARGIN = 1, FUN = product, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colProds w/ direct    | 0.384612| 0.3904695| 0.4093368| 0.4012670| 0.4210485| 0.500467|
|3  |apply+prod            | 0.638078| 0.6659680| 0.6808666| 0.6812675| 0.6945900| 0.726464|
|2  |colProds w/ expSumLog | 1.203060| 1.2155810| 1.2974032| 1.2211195| 1.2241060| 5.082935|
|4  |apply+product         | 1.455979| 1.4665550| 1.5546268| 1.4731195| 1.4812325| 5.408545|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |apply+prod            | 1.659017| 1.705557| 1.663341| 1.697791| 1.649667|  1.451572|
|2  |colProds w/ expSumLog | 3.127984| 3.113127| 3.169525| 3.043159| 2.907280| 10.156384|
|4  |apply+product         | 3.785579| 3.755876| 3.797916| 3.671170| 3.517962| 10.806996|
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowProds w/ direct    | 0.332475| 0.356962| 0.4066126| 0.3647955| 0.3796115| 4.242866|
|3  |apply+prod            | 0.637347| 0.667048| 0.7948187| 0.6814735| 0.6937550| 4.551283|
|2  |rowProds w/ expSumLog | 1.147927| 1.154928| 1.1617920| 1.1619800| 1.1691455| 1.177590|
|4  |apply+product         | 1.460059| 1.469364| 1.5178973| 1.4760315| 1.4845375| 5.379294|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |apply+prod            | 1.916977| 1.868681| 1.954732| 1.868097| 1.827540| 1.0726907|
|2  |rowProds w/ expSumLog | 3.452672| 3.235435| 2.857245| 3.185291| 3.079847| 0.2775459|
|4  |apply+product         | 4.391485| 4.116305| 3.733030| 4.046189| 3.910676| 1.2678444|
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 1000x10 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,1000x10,benchmark.png)
![](figures/rowProds w/ direct,1000x10,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |     min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowProds w/ direct | 332.475| 356.9620| 406.6126| 364.7955| 379.6115| 4242.866|
|1  |colProds w/ direct | 384.612| 390.4695| 409.3367| 401.2670| 421.0485|  500.467|


|   |expr               |      min|       lq|   mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|------:|--------:|--------:|---------:|
|2  |rowProds w/ direct | 1.000000| 1.000000| 1.0000| 1.000000| 1.000000| 1.0000000|
|1  |colProds w/ direct | 1.156815| 1.093868| 1.0067| 1.099978| 1.109156| 0.1179549|
_Figure: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds w/ direct_vs_rowProds w/ direct,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> colStats <- microbenchmark(`colProds w/ direct` = colProds(X, 
+     method = "direct", na.rm = FALSE), `colProds w/ expSumLog` = colProds(X, 
+     method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+     MARGIN = 2, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, 
+     MARGIN = 2, FUN = product, na.rm = FALSE), unit = "ms")
> X <- t(X)
> rowStats <- microbenchmark(`rowProds w/ direct` = rowProds(X, 
+     method = "direct", na.rm = FALSE), `rowProds w/ expSumLog` = rowProds(X, 
+     method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+     MARGIN = 1, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, 
+     MARGIN = 1, FUN = product, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|        max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|----------:|
|1  |colProds w/ direct    | 3.303000|  3.386943|  3.482321|  3.427121|  3.480727|   6.928534|
|3  |apply+prod            | 4.307637|  4.552236|  6.150795|  4.642616|  4.703449| 146.084779|
|2  |colProds w/ expSumLog | 8.497171|  8.704005|  8.912540|  8.821459|  8.898948|  12.308150|
|4  |apply+product         | 9.874342| 10.075382| 10.285675| 10.182572| 10.262894|  14.029334|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |apply+prod            | 1.304159| 1.344054| 1.766292| 1.354670| 1.351284| 21.084515|
|2  |colProds w/ expSumLog | 2.572562| 2.569871| 2.559368| 2.574015| 2.556635|  1.776444|
|4  |apply+product         | 2.989507| 2.974772| 2.953683| 2.971174| 2.948491|  2.024863|
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowProds w/ direct    |  3.282055|  3.366506|  3.532336|  3.395640|  3.442913|  7.077224|
|3  |apply+prod            |  4.495616|  4.644190|  4.803031|  4.693522|  4.752343|  8.287499|
|2  |rowProds w/ expSumLog |  8.637021|  8.764304|  8.869410|  8.815130|  8.901388| 12.432366|
|4  |apply+product         | 10.092783| 10.185241| 10.391500| 10.238432| 10.297805| 14.143279|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |apply+prod            | 1.369756| 1.379528| 1.359732| 1.382220| 1.380326| 1.171010|
|2  |rowProds w/ expSumLog | 2.631589| 2.603383| 2.510919| 2.596014| 2.585423| 1.756673|
|4  |apply+product         | 3.075141| 3.025463| 2.941821| 3.015170| 2.991015| 1.998422|
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 10x1000 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,10x1000,benchmark.png)
![](figures/rowProds w/ direct,10x1000,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowProds w/ direct | 3.282055| 3.366506| 3.532336| 3.395640| 3.442913| 7.077224|
|1  |colProds w/ direct | 3.303000| 3.386943| 3.482321| 3.427121| 3.480727| 6.928534|


|   |expr               |      min|       lq|      mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |rowProds w/ direct | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colProds w/ direct | 1.006382| 1.006071| 0.9858408| 1.009271| 1.010983| 0.9789903|
_Figure: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds w/ direct_vs_rowProds w/ direct,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> colStats <- microbenchmark(`colProds w/ direct` = colProds(X, 
+     method = "direct", na.rm = FALSE), `colProds w/ expSumLog` = colProds(X, 
+     method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+     MARGIN = 2, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, 
+     MARGIN = 2, FUN = product, na.rm = FALSE), unit = "ms")
> X <- t(X)
> rowStats <- microbenchmark(`rowProds w/ direct` = rowProds(X, 
+     method = "direct", na.rm = FALSE), `rowProds w/ expSumLog` = rowProds(X, 
+     method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+     MARGIN = 1, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, 
+     MARGIN = 1, FUN = product, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |       min|       lq|      mean|    median|        uq|       max|
|:--|:---------------------|---------:|--------:|---------:|---------:|---------:|---------:|
|1  |colProds w/ direct    |  6.951701|  7.04248|  9.095903|  7.084258|  7.145175| 141.21236|
|3  |apply+prod            |  9.933644| 10.02452| 11.237409| 10.070637| 10.322721|  16.94333|
|2  |colProds w/ expSumLog | 19.289027| 19.44015| 20.302030| 19.498569| 19.632506|  26.16796|
|4  |apply+product         | 22.465471| 22.66539| 24.188408| 22.756566| 23.062538|  29.65763|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |apply+prod            | 1.428952| 1.423436| 1.235436| 1.421551| 1.444712| 0.1199847|
|2  |colProds w/ expSumLog | 2.774720| 2.760412| 2.231997| 2.752380| 2.747659| 0.1853093|
|4  |apply+product         | 3.231651| 3.218381| 2.659264| 3.212272| 3.227708| 0.2100215|
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |       min|       lq|      mean|    median|        uq|       max|
|:--|:---------------------|---------:|--------:|---------:|---------:|---------:|---------:|
|1  |rowProds w/ direct    |  6.945223|  7.07798|  9.487916|  7.293259|  7.505929| 142.58388|
|3  |apply+prod            | 10.715677| 10.83318| 12.238361| 10.973737| 12.009056|  18.52576|
|2  |rowProds w/ expSumLog | 19.285936| 19.60373| 20.645042| 19.848264| 20.078626|  26.79820|
|4  |apply+product         | 23.204449| 23.49009| 25.075316| 23.706777| 24.806347|  30.73199|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |apply+prod            | 1.542884| 1.530546| 1.289889| 1.504641| 1.599943| 0.1299288|
|2  |rowProds w/ expSumLog | 2.776864| 2.769678| 2.175930| 2.721453| 2.675035| 0.1879469|
|4  |apply+product         | 3.341066| 3.318756| 2.642869| 3.250505| 3.304900| 0.2155362|
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 100x1000 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,100x1000,benchmark.png)
![](figures/rowProds w/ direct,100x1000,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr               |      min|      lq|     mean|   median|       uq|      max|
|:------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|colProds w/ direct | 6.951701| 7.04248| 9.095903| 7.084258| 7.145175| 141.2124|
|rowProds w/ direct | 6.945223| 7.07798| 9.487916| 7.293259| 7.505929| 142.5839|


|expr               |       min|       lq|     mean|   median|       uq|      max|
|:------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|colProds w/ direct | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowProds w/ direct | 0.9990681| 1.005041| 1.043098| 1.029502| 1.050489| 1.009713|
_Figure: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds w/ direct_vs_rowProds w/ direct,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> colStats <- microbenchmark(`colProds w/ direct` = colProds(X, 
+     method = "direct", na.rm = FALSE), `colProds w/ expSumLog` = colProds(X, 
+     method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+     MARGIN = 2, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, 
+     MARGIN = 2, FUN = product, na.rm = FALSE), unit = "ms")
> X <- t(X)
> rowStats <- microbenchmark(`rowProds w/ direct` = rowProds(X, 
+     method = "direct", na.rm = FALSE), `rowProds w/ expSumLog` = rowProds(X, 
+     method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+     MARGIN = 1, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, 
+     MARGIN = 1, FUN = product, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colProds w/ direct    |  3.810108|  3.871945|  4.540102|  3.916155|  4.046530|   8.266496|
|3  |apply+prod            |  6.248963|  6.343129|  7.409524|  6.415915|  9.680724|  10.502632|
|2  |colProds w/ expSumLog | 11.982078| 12.033953| 12.313650| 12.057916| 12.092157|  15.883164|
|4  |apply+product         | 14.181958| 14.243391| 16.178432| 14.278655| 14.335216| 146.051285|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |apply+prod            | 1.640101| 1.638228| 1.632017| 1.638320| 2.392352|  1.270506|
|2  |colProds w/ expSumLog | 3.144813| 3.107986| 2.712197| 3.079020| 2.988278|  1.921390|
|4  |apply+product         | 3.722193| 3.678613| 3.563451| 3.646091| 3.542595| 17.667859|
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowProds w/ direct    |  3.581611|  3.746759|  4.284121|  3.812683|  3.911484|   7.810631|
|3  |apply+prod            |  6.589682|  6.718585|  9.116150|  6.804472| 10.135279| 138.797418|
|2  |rowProds w/ expSumLog | 11.610389| 11.669871| 12.293216| 11.714173| 11.876069|  15.980477|
|4  |apply+product         | 14.524116| 14.601486| 15.143721| 14.627113| 14.734499|  18.904738|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |apply+prod            | 1.839865| 1.793172| 2.127893| 1.784694| 2.591160| 17.770321|
|2  |rowProds w/ expSumLog | 3.241667| 3.114658| 2.869484| 3.072423| 3.036206|  2.045990|
|4  |apply+product         | 4.055191| 3.897098| 3.534849| 3.836436| 3.766985|  2.420386|
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 1000x100 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,1000x100,benchmark.png)
![](figures/rowProds w/ direct,1000x100,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowProds w/ direct | 3.581611| 3.746759| 4.284121| 3.812683| 3.911484| 7.810631|
|1  |colProds w/ direct | 3.810108| 3.871945| 4.540102| 3.916155| 4.046530| 8.266496|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowProds w/ direct | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colProds w/ direct | 1.063797| 1.033412| 1.059751| 1.027139| 1.034526| 1.058365|
_Figure: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds w/ direct_vs_rowProds w/ direct,1000x100,benchmark.png)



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
Total processing time was 40.18 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colProds')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-10-27 11:47:24 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABI1BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0GBvkHB/gfH+AgIN8hId4iIt0kJNslJdomJtk+PsE/P8BAQL9yco10dIt1dYp2dol9fYJ/f4CAgH+Dg3yVlWqWlmmYmGeZmWacnGOdnWKenmGfn2CgoF+hoV6iol3l5Rrm5hno6Bfy8g3z8wz39wj4+Af5+Qb//wAmJPJOAAAAYXRSTlMAAQMGBwgJCgsMDiUmKD4/QFlaXF1eY2RmaGprbJ+goaWqrK2vsbu8vsTGx8jh5OXm5/Lz+vv/////////////////////////////////////////////////////////hU9TewAAATpJREFUOI29k9daAjEQhYNuUxewgBV7w4KiyFlQFBbsvRdEdt//KZzwLWy2oFf6XyU5J9/MZCaM/TNqNB6Pyt1UJZXOg8inU0qYnsyiw1YyIMtzXCiYtZpZ4KtZX6D+TTos39dton5Xps2GJuo9y3T72rIdrCsDWIoIhgm68mYLPNPBmKtrO8C57eEUyKodQwI4tLyG5gEw3DEs+AJwnoD5ti7lsN/wGxpF5Hodgw6Yft22S4DuGAaB46BBqONXQ3gIKmPgpyQ/i9htJ8nLfPUbHoUy2QhQanr1L89DaTQKZ17DCbDtPjUbp5RfRP2BDkaFbkao3cal2+4Lavei2G7Wt84H5vaDy+83R7RZU5kHaaY1cpVqtWLw1bTE/CQy7tBmhgIyoUyttsZ+b2UydOw5sh6L6V0/zl/xDYw9kI6Afx8rAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>




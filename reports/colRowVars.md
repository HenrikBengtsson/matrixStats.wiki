




[matrixStats]: Benchmark report

---------------------------------------




# colVars() and rowVars() benchmarks

This report benchmark the performance of colVars() and rowVars() against alternative methods.

## Alternative methods

* apply() + var()
* colVarColMeans() and rowVarColMeans()
* genefilter::rowVars(t(.)) and genefilter::rowVars()

where

```r
> colVarColMeans <- function(x, na.rm = TRUE) {
+     if (na.rm) {
+         n <- colSums(!is.na(x))
+     }     else {
+         n <- nrow(x)
+     }
+     var <- colMeans(x * x, na.rm = na.rm) - (colMeans(x, na.rm = na.rm))^2
+     var * n/(n - 1)
+ }
```

and

```r
> rowVarRowMeans <- function(x, na.rm = TRUE) {
+     if (na.rm) {
+         n <- rowSums(!is.na(x))
+     }     else {
+         n <- ncol(x)
+     }
+     mu <- rowMeans(x, na.rm = na.rm)
+     var <- rowMeans(x * x, na.rm = na.rm) - mu^2
+     var * (n/(n - 1))
+ }
```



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
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3052339 163.1    5723390 305.7  5723390 305.7
Vcells 5413219  41.3   10146329  77.5 10146329  77.5
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3051283 163.0    5723390 305.7  5723390 305.7
Vcells 5410542  41.3   10146329  77.5 10146329  77.5
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colVars                   | 0.001649| 0.0021030| 0.0030846| 0.0028735| 0.003309| 0.013765|
|2  |colVarColMeans            | 0.009753| 0.0104295| 0.0132316| 0.0122390| 0.013339| 0.045027|
|4  |genefilter::rowVars(t(.)) | 0.036628| 0.0392095| 0.0528129| 0.0417365| 0.044717| 0.855639|
|3  |apply+var                 | 0.079004| 0.0822490| 0.0890740| 0.0843025| 0.087653| 0.169997|


|   |expr                      |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colVars                   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |colVarColMeans            |  5.914494|  4.959344|  4.289607|  4.259266|  4.031127|  3.271122|
|4  |genefilter::rowVars(t(.)) | 22.212250| 18.644555| 17.121709| 14.524622| 13.513750| 62.160480|
|3  |apply+var                 | 47.910249| 39.110319| 28.877383| 29.337915| 26.489272| 12.349946|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars             | 0.003857| 0.0051165| 0.0077752| 0.0067195| 0.0079420| 0.038191|
|2  |rowVarRowMeans      | 0.025848| 0.0289835| 0.0357865| 0.0313225| 0.0340590| 0.127854|
|4  |genefilter::rowVars | 0.078890| 0.0820350| 0.0963818| 0.0902670| 0.0973720| 0.188602|
|3  |apply+var           | 0.215382| 0.2213415| 0.2527374| 0.2259455| 0.2443795| 0.539522|


|   |expr                |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |rowVarRowMeans      |  6.701581|  5.664712|  4.602619|  4.661433|  4.288466|  3.347752|
|4  |genefilter::rowVars | 20.453720| 16.033421| 12.395995| 13.433589| 12.260388|  4.938389|
|3  |apply+var           | 55.841846| 43.260334| 32.505409| 33.625344| 30.770524| 14.126941|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+10x10 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,10x10,benchmark.png)
![](figures/rowVars,integer,10x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|    uq|    max|
|:--|:-------|-----:|------:|-------:|------:|-----:|------:|
|1  |colVars | 1.649| 2.1030| 3.08456| 2.8735| 3.309| 13.765|
|2  |rowVars | 3.857| 5.1165| 7.77524| 6.7195| 7.942| 38.191|


|   |expr    |      min|       lq|     mean|   median|       uq|    max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|------:|
|1  |colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000|
|2  |rowVars | 2.338993| 2.432953| 2.520697| 2.338437| 2.400121| 2.7745|
_Figure: Benchmarking of colVars() and rowVars() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3050596 163.0    5723390 305.7  5723390 305.7
Vcells 5027582  38.4   10146329  77.5 10146329  77.5
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3050584 163.0    5723390 305.7  5723390 305.7
Vcells 5032615  38.4   10146329  77.5 10146329  77.5
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars                   | 0.030912| 0.0335930| 0.0369366| 0.0362700| 0.0397045| 0.050637|
|2  |colVarColMeans            | 0.052602| 0.0577105| 0.0629748| 0.0615205| 0.0667995| 0.082498|
|4  |genefilter::rowVars(t(.)) | 0.181404| 0.2029210| 0.2718726| 0.2144130| 0.2252405| 5.804831|
|3  |apply+var                 | 0.751570| 0.8368395| 0.9118988| 0.9140560| 0.9557160| 1.408559|


|   |expr                      |       min|        lq|      mean|    median|        uq|        max|
|:--|:-------------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colVars                   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|2  |colVarColMeans            |  1.701669|  1.717932|  1.704942|  1.696181|  1.682416|   1.629204|
|4  |genefilter::rowVars(t(.)) |  5.868401|  6.040574|  7.360515|  5.911580|  5.672921| 114.636155|
|3  |apply+var                 | 24.313212| 24.911127| 24.688205| 25.201434| 24.070722|  27.816794|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars             | 0.030724| 0.0329870| 0.0341804| 0.0341340| 0.0349265| 0.039995|
|2  |rowVarRowMeans      | 0.106912| 0.1173865| 0.1747954| 0.1204315| 0.1229355| 5.565926|
|4  |genefilter::rowVars | 0.163603| 0.1722625| 0.1820855| 0.1785570| 0.1825245| 0.515883|
|3  |apply+var           | 0.744378| 0.7941275| 0.8211632| 0.8208690| 0.8412145| 0.914539|


|   |expr                |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.00000|
|2  |rowVarRowMeans      |  3.479755|  3.558568|  5.113902|  3.528198|  3.519834| 139.16555|
|4  |genefilter::rowVars |  5.324925|  5.222133|  5.327183|  5.231060|  5.225960|  12.89869|
|3  |apply+var           | 24.227900| 24.073953| 24.024361| 24.048427| 24.085279|  22.86633|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+100x100 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,100x100,benchmark.png)
![](figures/rowVars,integer,100x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean| median|      uq|    max|
|:--|:-------|------:|------:|--------:|------:|-------:|------:|
|2  |rowVars | 30.724| 32.987| 34.18044| 34.134| 34.9265| 39.995|
|1  |colVars | 30.912| 33.593| 36.93662| 36.270| 39.7045| 50.637|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colVars | 1.006119| 1.018371| 1.080636| 1.062577| 1.136802| 1.266083|
_Figure: Benchmarking of colVars() and rowVars() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3051360 163.0    5723390 305.7  5723390 305.7
Vcells 5031659  38.4   10146329  77.5 10146329  77.5
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3051348 163.0    5723390 305.7  5723390 305.7
Vcells 5036692  38.5   10146329  77.5 10146329  77.5
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colVars                   | 0.028877| 0.0305240| 0.0354364| 0.0313035| 0.035817| 0.222609|
|2  |colVarColMeans            | 0.047535| 0.0495605| 0.0540314| 0.0507970| 0.055414| 0.112371|
|3  |apply+var                 | 0.162070| 0.1676615| 0.1855818| 0.1714945| 0.195655| 0.331801|
|4  |genefilter::rowVars(t(.)) | 0.360665| 0.3680470| 0.4405649| 0.3721155| 0.429518| 4.630014|


|   |expr                      |       min|        lq|      mean|    median|        uq|        max|
|:--|:-------------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colVars                   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|
|2  |colVarColMeans            |  1.646120|  1.623657|  1.524744|  1.622726|  1.547142|  0.5047909|
|3  |apply+var                 |  5.612425|  5.492776|  5.237038|  5.478445|  5.462630|  1.4905103|
|4  |genefilter::rowVars(t(.)) | 12.489698| 12.057627| 12.432551| 11.887345| 11.992015| 20.7988626|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|       lq|      mean|    median|       uq|      max|
|:--|:-------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |rowVars             | 0.029744| 0.031065| 0.0324457| 0.0318165| 0.032767| 0.050189|
|3  |apply+var           | 0.161635| 0.167132| 0.2135846| 0.1710725| 0.177772| 3.781231|
|2  |rowVarRowMeans      | 0.299966| 0.302136| 0.3190758| 0.3040280| 0.327287| 0.456226|
|4  |genefilter::rowVars | 0.345555| 0.353325| 0.3692476| 0.3568120| 0.371193| 0.591321|


|   |expr                |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |apply+var           |  5.434205|  5.380074|  6.582838|  5.376849|  5.425337| 75.339835|
|2  |rowVarRowMeans      | 10.084925|  9.725929|  9.834156|  9.555671|  9.988311|  9.090159|
|4  |genefilter::rowVars | 11.617637| 11.373732| 11.380488| 11.214684| 11.328257| 11.781885|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+1000x10 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,1000x10,benchmark.png)
![](figures/rowVars,integer,1000x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean|  median|     uq|     max|
|:--|:-------|------:|------:|--------:|-------:|------:|-------:|
|1  |colVars | 28.877| 30.524| 35.43640| 31.3035| 35.817| 222.609|
|2  |rowVars | 29.744| 31.065| 32.44567| 31.8165| 32.767|  50.189|


|   |expr    |      min|       lq|      mean|   median|        uq|       max|
|:--|:-------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |colVars | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowVars | 1.030024| 1.017724| 0.9156029| 1.016388| 0.9148449| 0.2254581|
_Figure: Benchmarking of colVars() and rowVars() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3051585 163.0    5723390 305.7  5723390 305.7
Vcells 5032612  38.4   10146329  77.5 10146329  77.5
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3051573 163.0    5723390 305.7  5723390 305.7
Vcells 5037645  38.5   10146329  77.5 10146329  77.5
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|       uq|       max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|--------:|---------:|
|1  |colVars                   | 0.024931| 0.0270575| 0.0309760| 0.0289100| 0.032992|  0.051115|
|2  |colVarColMeans            | 0.051945| 0.0579910| 0.0668361| 0.0628205| 0.069063|  0.132251|
|4  |genefilter::rowVars(t(.)) | 0.161077| 0.1752355| 0.1975499| 0.1876940| 0.205815|  0.395785|
|3  |apply+var                 | 6.201500| 6.7689130| 7.6970139| 7.4737190| 7.667855| 15.462279|


|   |expr                      |        min|         lq|       mean|     median|         uq|        max|
|:--|:-------------------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |colVars                   |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|2  |colVarColMeans            |   2.083551|   2.143251|   2.157674|   2.172968|   2.093326|   2.587323|
|4  |genefilter::rowVars(t(.)) |   6.460912|   6.476411|   6.377518|   6.492356|   6.238331|   7.743030|
|3  |apply+var                 | 248.746541| 250.167717| 248.483306| 258.516742| 232.415586| 302.499834|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowVars             | 0.024934| 0.0270765| 0.0333688| 0.0303755| 0.0341430|  0.070671|
|2  |rowVarRowMeans      | 0.094011| 0.1016500| 0.1229123| 0.1075640| 0.1185650|  0.341399|
|4  |genefilter::rowVars | 0.148144| 0.1606740| 0.1866104| 0.1720930| 0.1976695|  0.365648|
|3  |apply+var           | 6.271268| 6.6956625| 8.4093710| 7.3307315| 7.8822180| 22.399543|


|   |expr                |        min|         lq|       mean|     median|         uq|        max|
|:--|:-------------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |rowVars             |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|2  |rowVarRowMeans      |   3.770394|   3.754178|   3.683455|   3.541143|   3.472600|   4.830822|
|4  |genefilter::rowVars |   5.941445|   5.934076|   5.592368|   5.665520|   5.789459|   5.173947|
|3  |apply+var           | 251.514719| 247.286854| 252.013291| 241.336982| 230.858976| 316.955229|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+10x1000 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,10x1000,benchmark.png)
![](figures/rowVars,integer,10x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|     uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|------:|------:|
|1  |colVars | 24.931| 27.0575| 30.97598| 28.9100| 32.992| 51.115|
|2  |rowVars | 24.934| 27.0765| 33.36876| 30.3755| 34.143| 70.671|


|   |expr    |     min|       lq|     mean|   median|       uq|      max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars | 1.00012| 1.000702| 1.077246| 1.050692| 1.034887| 1.382588|
_Figure: Benchmarking of colVars() and rowVars() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3051810 163.0    5723390 305.7  5723390 305.7
Vcells 5033279  38.5   10146329  77.5 10146329  77.5
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3051798 163.0    5723390 305.7  5723390 305.7
Vcells 5083312  38.8   10146329  77.5 10146329  77.5
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|       mean|   median|        uq|       max|
|:--|:-------------------------|--------:|---------:|----------:|--------:|---------:|---------:|
|1  |colVars                   | 0.294153| 0.3335545|  0.4248565| 0.351070|  0.383032|  6.790936|
|2  |colVarColMeans            | 0.406003| 0.4726990|  0.5837994| 0.516135|  0.606241|  1.756583|
|4  |genefilter::rowVars(t(.)) | 1.265007| 1.5074110|  2.4074963| 1.633444|  2.134495| 11.833872|
|3  |apply+var                 | 7.832320| 8.9907975| 11.0020104| 9.840590| 11.715191| 28.817506|


|   |expr                      |       min|        lq|     mean|    median|        uq|       max|
|:--|:-------------------------|---------:|---------:|--------:|---------:|---------:|---------:|
|1  |colVars                   |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000| 1.0000000|
|2  |colVarColMeans            |  1.380244|  1.417157|  1.37411|  1.470177|  1.582742| 0.2586658|
|4  |genefilter::rowVars(t(.)) |  4.300507|  4.519234|  5.66661|  4.652760|  5.572627| 1.7425981|
|3  |apply+var                 | 26.626687| 26.954508| 25.89582| 28.030279| 30.585412| 4.2435249|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|       lq|      mean|    median|        uq|       max|
|:--|:-------------------|--------:|--------:|---------:|---------:|---------:|---------:|
|1  |rowVars             | 0.282675| 0.307565| 0.3419911| 0.3242075| 0.3559205|  0.537577|
|2  |rowVarRowMeans      | 0.782774| 0.831022| 1.0715999| 0.8683295| 0.9570385|  7.528676|
|4  |genefilter::rowVars | 1.064326| 1.187666| 1.4545624| 1.2315895| 1.3206020|  6.935467|
|3  |apply+var           | 7.272568| 7.852297| 9.0413719| 8.2398310| 9.1920255| 18.499230|


|   |expr                |       min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |rowVarRowMeans      |  2.769166|  2.701939|  3.133415|  2.678314|  2.688911| 14.00483|
|4  |genefilter::rowVars |  3.765193|  3.861512|  4.253217|  3.798769|  3.710385| 12.90135|
|3  |apply+var           | 25.727666| 25.530528| 26.437447| 25.415300| 25.826064| 34.41224|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+100x1000 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,100x1000,benchmark.png)
![](figures/rowVars,integer,100x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|      max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowVars | 282.675| 307.5650| 341.9911| 324.2075| 355.9205|  537.577|
|1  |colVars | 294.153| 333.5545| 424.8565| 351.0700| 383.0320| 6790.936|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|1  |colVars | 1.040605| 1.084501| 1.242303| 1.082856| 1.076173| 12.63249|
_Figure: Benchmarking of colVars() and rowVars() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3052045 163.0    5723390 305.7  5723390 305.7
Vcells 5034075  38.5   10146329  77.5 10146329  77.5
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3052033 163.0    5723390 305.7  5723390 305.7
Vcells 5084108  38.8   10146329  77.5 10146329  77.5
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars                   | 0.281527| 0.3086990| 0.3298574| 0.3277585| 0.3475940| 0.418567|
|2  |colVarColMeans            | 0.412501| 0.4633165| 0.5342985| 0.4868835| 0.5109505| 4.597212|
|4  |genefilter::rowVars(t(.)) | 1.393603| 1.6324320| 2.1494888| 1.7446195| 1.9008335| 6.129444|
|3  |apply+var                 | 1.535123| 1.7354700| 2.0597205| 1.8575380| 1.9430525| 7.481442|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars                   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |colVarColMeans            | 1.465227| 1.500868| 1.619786| 1.485495| 1.469963| 10.98322|
|4  |genefilter::rowVars(t(.)) | 4.950158| 5.288103| 6.516418| 5.322881| 5.468545| 14.64388|
|3  |apply+var                 | 5.452845| 5.621884| 6.244275| 5.667398| 5.590006| 17.87394|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|   median|       uq|      max|
|:--|:-------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowVars             | 0.289051| 0.3153115| 0.3504269| 0.339908| 0.376135| 0.638715|
|2  |rowVarRowMeans      | 0.976072| 1.0578510| 1.1841405| 1.163130| 1.243688| 4.708439|
|4  |genefilter::rowVars | 1.261544| 1.4132770| 1.8176451| 1.571111| 1.653304| 6.762924|
|3  |apply+var           | 1.522728| 1.6624485| 2.0396838| 1.784431| 1.942545| 6.202088|


|   |expr                |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowVars             | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowVarRowMeans      | 3.376816| 3.354939| 3.379137| 3.421896| 3.306494|  7.371737|
|4  |genefilter::rowVars | 4.364434| 4.482161| 5.186946| 4.622167| 4.395507| 10.588328|
|3  |apply+var           | 5.268025| 5.272400| 5.820569| 5.249746| 5.164489|  9.710259|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+1000x100 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,1000x100,benchmark.png)
![](figures/rowVars,integer,1000x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|      uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|-------:|-------:|
|1  |colVars | 281.527| 308.6990| 329.8574| 327.7585| 347.594| 418.567|
|2  |rowVars | 289.051| 315.3115| 350.4269| 339.9080| 376.135| 638.715|


|   |expr    |      min|       lq|     mean|   median|      uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowVars | 1.026726| 1.021421| 1.062358| 1.037068| 1.08211| 1.525956|
_Figure: Benchmarking of colVars() and rowVars() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,1000x100,benchmark.png)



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
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3052284 163.1    5723390 305.7  5723390 305.7
Vcells 5150047  39.3   10146329  77.5 10146329  77.5
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3052263 163.1    5723390 305.7  5723390 305.7
Vcells 5150165  39.3   10146329  77.5 10146329  77.5
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars                   | 0.001596| 0.0026665| 0.0035629| 0.0030415| 0.0045440| 0.016144|
|2  |colVarColMeans            | 0.009490| 0.0110325| 0.0144512| 0.0124590| 0.0170075| 0.039766|
|4  |genefilter::rowVars(t(.)) | 0.036265| 0.0405150| 0.0537657| 0.0526670| 0.0614985| 0.204320|
|3  |apply+var                 | 0.078583| 0.0822665| 0.1093607| 0.0868605| 0.1389060| 0.200910|


|   |expr                      |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colVars                   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |colVarColMeans            |  5.946115|  4.137446|  4.056044|  4.096334|  3.742848|  2.463206|
|4  |genefilter::rowVars(t(.)) | 22.722431| 15.194075| 15.090466| 17.316127| 13.534001| 12.656095|
|3  |apply+var                 | 49.237469| 30.851866| 30.694372| 28.558442| 30.569102| 12.444871|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars             | 0.001388| 0.0018935| 0.0024304| 0.0023885| 0.0026790| 0.010276|
|2  |rowVarRowMeans      | 0.007722| 0.0087660| 0.0103330| 0.0095725| 0.0106255| 0.047742|
|4  |genefilter::rowVars | 0.029146| 0.0308805| 0.0343878| 0.0334740| 0.0349045| 0.075155|
|3  |apply+var           | 0.076670| 0.0781715| 0.0812569| 0.0792540| 0.0807360| 0.188399|


|   |expr                |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |rowVarRowMeans      |  5.563401|  4.629522|  4.251511|  4.007745|  3.966219|  4.645971|
|4  |genefilter::rowVars | 20.998559| 16.308688| 14.148838| 14.014653| 13.028929|  7.313643|
|3  |apply+var           | 55.237752| 41.284130| 33.433150| 33.181495| 30.136618| 18.333885|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+10x10 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,10x10,benchmark.png)
![](figures/rowVars,double,10x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|    uq|    max|
|:--|:-------|-----:|------:|-------:|------:|-----:|------:|
|2  |rowVars | 1.388| 1.8935| 2.43043| 2.3885| 2.679| 10.276|
|1  |colVars | 1.596| 2.6665| 3.56289| 3.0415| 4.544| 16.144|


|   |expr    |      min|       lq|    mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|-------:|--------:|--------:|--------:|
|2  |rowVars | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|1  |colVars | 1.149856| 1.408239| 1.46595| 1.273393| 1.696155| 1.571039|
_Figure: Benchmarking of colVars() and rowVars() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3052499 163.1    5723390 305.7  5723390 305.7
Vcells 5151086  39.3   10146329  77.5 10146329  77.5
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3052487 163.1    5723390 305.7  5723390 305.7
Vcells 5161119  39.4   10146329  77.5 10146329  77.5
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars                   | 0.029105| 0.0315035| 0.0337242| 0.0326925| 0.0341050| 0.065658|
|2  |colVarColMeans            | 0.029779| 0.0349985| 0.0400716| 0.0386235| 0.0407065| 0.090238|
|4  |genefilter::rowVars(t(.)) | 0.187165| 0.2038330| 0.2764967| 0.2104595| 0.2209125| 5.366517|
|3  |apply+var                 | 0.751757| 0.8059190| 0.8861448| 0.8363250| 0.8663390| 1.953367|


|   |expr                      |       min|       lq|      mean|    median|        uq|       max|
|:--|:-------------------------|---------:|--------:|---------:|---------:|---------:|---------:|
|1  |colVars                   |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |colVarColMeans            |  1.023157|  1.11094|  1.188214|  1.181418|  1.193564|  1.374364|
|4  |genefilter::rowVars(t(.)) |  6.430682|  6.47017|  8.198762|  6.437547|  6.477423| 81.734396|
|3  |apply+var                 | 25.829136| 25.58189| 26.276228| 25.581555| 25.402111| 29.750632|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars             | 0.029912| 0.0321655| 0.0357762| 0.0334535| 0.0366375| 0.107809|
|2  |rowVarRowMeans      | 0.053677| 0.0580925| 0.0660096| 0.0609220| 0.0694850| 0.135531|
|4  |genefilter::rowVars | 0.133734| 0.1461755| 0.1634212| 0.1516105| 0.1634530| 0.397576|
|3  |apply+var           | 0.725387| 0.7652560| 0.8792793| 0.7989025| 0.8734760| 5.931928|


|   |expr                |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |rowVarRowMeans      |  1.794497|  1.806050|  1.845070|  1.821095|  1.896554|  1.257140|
|4  |genefilter::rowVars |  4.470915|  4.544481|  4.567879|  4.531977|  4.461358|  3.687781|
|3  |apply+var           | 24.250702| 23.791205| 24.577233| 23.880984| 23.841037| 55.022568|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+100x100 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,100x100,benchmark.png)
![](figures/rowVars,double,100x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|     max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colVars | 29.105| 31.5035| 33.72420| 32.6925| 34.1050|  65.658|
|2  |rowVars | 29.912| 32.1655| 35.77617| 33.4535| 36.6375| 107.809|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars | 1.027727| 1.021014| 1.060846| 1.023278| 1.074256| 1.641978|
_Figure: Benchmarking of colVars() and rowVars() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3052718 163.1    5723390 305.7  5723390 305.7
Vcells 5152319  39.4   10146329  77.5 10146329  77.5
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3052706 163.1    5723390 305.7  5723390 305.7
Vcells 5162352  39.4   10146329  77.5 10146329  77.5
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars                   | 0.030090| 0.0316080| 0.0350297| 0.0330450| 0.0364675| 0.091769|
|2  |colVarColMeans            | 0.033435| 0.0376150| 0.0433693| 0.0396590| 0.0440790| 0.135698|
|3  |apply+var                 | 0.201113| 0.2094295| 0.2269082| 0.2203805| 0.2341080| 0.456238|
|4  |genefilter::rowVars(t(.)) | 0.289616| 0.3020650| 0.3558260| 0.3140555| 0.3351360| 3.792566|


|   |expr                      |      min|       lq|      mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colVars                   | 1.000000| 1.000000|  1.000000| 1.000000| 1.000000|  1.000000|
|2  |colVarColMeans            | 1.111166| 1.190047|  1.238070| 1.200151| 1.208720|  1.478691|
|3  |apply+var                 | 6.683715| 6.625838|  6.477592| 6.669103| 6.419634|  4.971592|
|4  |genefilter::rowVars(t(.)) | 9.624992| 9.556600| 10.157831| 9.503873| 9.189991| 41.327311|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars             | 0.031272| 0.0330410| 0.0343073| 0.0339010| 0.0353200| 0.048498|
|2  |rowVarRowMeans      | 0.053872| 0.0576800| 0.0978630| 0.0593120| 0.0620115| 3.683127|
|3  |apply+var           | 0.157405| 0.1632675| 0.1711682| 0.1662270| 0.1753010| 0.234549|
|4  |genefilter::rowVars | 0.234532| 0.2394410| 0.2495113| 0.2451345| 0.2554910| 0.338479|


|   |expr                |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowVars             | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowVarRowMeans      | 1.722691| 1.745710| 2.852546| 1.749565| 1.755705| 75.943895|
|3  |apply+var           | 5.033417| 4.941361| 4.989270| 4.903307| 4.963222|  4.836261|
|4  |genefilter::rowVars | 7.499744| 7.246784| 7.272842| 7.230893| 7.233607|  6.979236|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+1000x10 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,1000x10,benchmark.png)
![](figures/rowVars,double,1000x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean| median|      uq|    max|
|:--|:-------|------:|------:|--------:|------:|-------:|------:|
|1  |colVars | 30.090| 31.608| 35.02972| 33.045| 36.4675| 91.769|
|2  |rowVars | 31.272| 33.041| 34.30726| 33.901| 35.3200| 48.498|


|   |expr    |      min|       lq|      mean|   median|        uq|       max|
|:--|:-------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |colVars | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowVars | 1.039282| 1.045337| 0.9793758| 1.025904| 0.9685336| 0.5284791|
_Figure: Benchmarking of colVars() and rowVars() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3052943 163.1    5723390 305.7  5723390 305.7
Vcells 5152469  39.4   10146329  77.5 10146329  77.5
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3052931 163.1    5723390 305.7  5723390 305.7
Vcells 5162502  39.4   10146329  77.5 10146329  77.5
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colVars                   | 0.026227| 0.0296980| 0.0360829| 0.0340020| 0.0391505|  0.070733|
|2  |colVarColMeans            | 0.040813| 0.0457665| 0.0658660| 0.0617940| 0.0745900|  0.260800|
|4  |genefilter::rowVars(t(.)) | 0.161738| 0.1876160| 0.2332686| 0.2334095| 0.2663835|  0.394161|
|3  |apply+var                 | 6.876403| 7.8504365| 8.8660100| 8.3427210| 9.3121065| 15.598509|


|   |expr                      |        min|         lq|       mean|     median|         uq|        max|
|:--|:-------------------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |colVars                   |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|2  |colVarColMeans            |   1.556144|   1.541063|   1.825406|   1.817364|   1.905212|   3.687105|
|4  |genefilter::rowVars(t(.)) |   6.166851|   6.317463|   6.464792|   6.864581|   6.804089|   5.572519|
|3  |apply+var                 | 262.187936| 264.342262| 245.712098| 245.359714| 237.854089| 220.526614|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|   median|        uq|       max|
|:--|:-------------------|--------:|---------:|---------:|--------:|---------:|---------:|
|1  |rowVars             | 0.025535| 0.0279825| 0.0305276| 0.029547| 0.0324960|  0.041213|
|2  |rowVarRowMeans      | 0.062578| 0.0669285| 0.0716421| 0.068567| 0.0743150|  0.118155|
|4  |genefilter::rowVars | 0.141093| 0.1535325| 0.1685131| 0.159288| 0.1707235|  0.493725|
|3  |apply+var           | 6.377527| 7.4485365| 7.9966119| 7.906564| 8.1279875| 11.956922|


|   |expr                |        min|         lq|       mean|     median|         uq|        max|
|:--|:-------------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |rowVars             |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|2  |rowVarRowMeans      |   2.450676|   2.391798|   2.346797|   2.320608|   2.286897|   2.866935|
|4  |genefilter::rowVars |   5.525475|   5.486733|   5.520021|   5.391004|   5.253677|  11.979836|
|3  |apply+var           | 249.756295| 266.185527| 261.946783| 267.592784| 250.122707| 290.125009|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+10x1000 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,10x1000,benchmark.png)
![](figures/rowVars,double,10x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean| median|      uq|    max|
|:--|:-------|------:|-------:|--------:|------:|-------:|------:|
|2  |rowVars | 25.535| 27.9825| 30.52762| 29.547| 32.4960| 41.213|
|1  |colVars | 26.227| 29.6980| 36.08292| 34.002| 39.1505| 70.733|


|   |expr    |    min|       lq|     mean|   median|       uq|      max|
|:--|:-------|------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowVars | 1.0000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colVars | 1.0271| 1.061306| 1.181976| 1.150777| 1.204779| 1.716279|
_Figure: Benchmarking of colVars() and rowVars() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3053169 163.1    5723390 305.7  5723390 305.7
Vcells 5153924  39.4   10146329  77.5 10146329  77.5
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3053157 163.1    5723390 305.7  5723390 305.7
Vcells 5253957  40.1   10146329  77.5 10146329  77.5
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|---------:|
|2  |colVarColMeans            | 0.226584| 0.2538640| 0.4349750| 0.2732465| 0.3089685|  5.303026|
|1  |colVars                   | 0.296339| 0.3272735| 0.3357294| 0.3342275| 0.3424050|  0.384179|
|4  |genefilter::rowVars(t(.)) | 1.609875| 1.7733125| 2.3120779| 1.8397530| 1.9538805|  9.206221|
|3  |apply+var                 | 8.290485| 8.8534125| 9.5624483| 9.0374285| 9.2626740| 14.891349|


|   |expr                      |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |colVarColMeans            |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|1  |colVars                   |  1.307855|  1.289169|  0.771836|  1.223172|  1.108220| 0.0724452|
|4  |genefilter::rowVars(t(.)) |  7.104981|  6.985285|  5.315427|  6.732943|  6.323882| 1.7360317|
|3  |apply+var                 | 36.589013| 34.874628| 21.983902| 33.074270| 29.979347| 2.8080852|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|   median|       uq|        max|
|:--|:-------------------|--------:|---------:|---------:|--------:|--------:|----------:|
|1  |rowVars             | 0.306400| 0.3343170| 0.3632549| 0.351632| 0.383755|   0.532441|
|2  |rowVarRowMeans      | 0.458067| 0.5193085| 0.5529099| 0.537568| 0.557930|   0.838599|
|4  |genefilter::rowVars | 1.034880| 1.1379845| 3.8106719| 1.188566| 1.269030| 221.347437|
|3  |apply+var           | 7.648825| 8.2298580| 8.8996227| 8.467033| 8.801806|  14.395975|


|   |expr                |       min|        lq|      mean|    median|        uq|        max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|2  |rowVarRowMeans      |  1.494997|  1.553342|  1.522099|  1.528780|  1.453870|   1.575008|
|4  |genefilter::rowVars |  3.377546|  3.403909| 10.490351|  3.380142|  3.306874| 415.721999|
|3  |apply+var           | 24.963528| 24.616929| 24.499661| 24.079246| 22.936005|  27.037691|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+100x1000 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,100x1000,benchmark.png)
![](figures/rowVars,double,100x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|      uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|-------:|-------:|
|1  |colVars | 296.339| 327.2735| 335.7294| 334.2275| 342.405| 384.179|
|2  |rowVars | 306.400| 334.3170| 363.2549| 351.6320| 383.755| 532.441|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars | 1.033951| 1.021522| 1.081987| 1.052074| 1.120763| 1.385919|
_Figure: Benchmarking of colVars() and rowVars() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3053393 163.1    5723390 305.7  5723390 305.7
Vcells 5154073  39.4   10147075  77.5 10147075  77.5
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3053381 163.1    5723390 305.7  5723390 305.7
Vcells 5254106  40.1   10147075  77.5 10147075  77.5
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |colVarColMeans            | 0.247989| 0.2800265| 0.4788633| 0.301891| 0.3373485| 4.972826|
|1  |colVars                   | 0.290858| 0.3354635| 0.3595202| 0.350111| 0.3735500| 0.564528|
|4  |genefilter::rowVars(t(.)) | 1.313267| 1.4666695| 2.0195761| 1.578956| 1.9249880| 7.007924|
|3  |apply+var                 | 1.571486| 1.7388715| 2.0990839| 1.841823| 1.9930740| 5.842136|


|   |expr                      |      min|       lq|      mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |colVarColMeans            | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colVars                   | 1.172867| 1.197971| 0.7507783| 1.159727| 1.107312| 0.1135226|
|4  |genefilter::rowVars(t(.)) | 5.295666| 5.237610| 4.2174375| 5.230219| 5.706230| 1.4092438|
|3  |apply+var                 | 6.336918| 6.209668| 4.3834718| 6.100954| 5.908056| 1.1748121|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars             | 0.301941| 0.3754800| 0.4821938| 0.4110125| 0.4599530| 5.068023|
|2  |rowVarRowMeans      | 0.483842| 0.5658395| 0.7614367| 0.5988810| 0.6881595| 5.226157|
|4  |genefilter::rowVars | 1.158235| 1.3575665| 1.9155356| 1.4739575| 1.8657780| 7.547135|
|3  |apply+var           | 1.527113| 1.8081340| 2.2949723| 2.0369730| 2.3781595| 8.287522|


|   |expr                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars             | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVarRowMeans      | 1.602439| 1.506976| 1.579109| 1.457087| 1.496152| 1.031202|
|4  |genefilter::rowVars | 3.835965| 3.615549| 3.972543| 3.586162| 4.056454| 1.489167|
|3  |apply+var           | 5.057654| 4.815527| 4.759440| 4.955988| 5.170440| 1.635257|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+1000x100 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,1000x100,benchmark.png)
![](figures/rowVars,double,1000x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|      uq|      max|
|:--|:-------|-------:|--------:|--------:|--------:|-------:|--------:|
|1  |colVars | 290.858| 335.4635| 359.5202| 350.1110| 373.550|  564.528|
|2  |rowVars | 301.941| 375.4800| 482.1938| 411.0125| 459.953| 5068.023|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars | 1.038104| 1.119287| 1.341215| 1.173949| 1.231302| 8.977452|
_Figure: Benchmarking of colVars() and rowVars() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,1000x100,benchmark.png)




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
[1] stats     graphics  grDevices utils     datasets  methods   base     

other attached packages:
[1] microbenchmark_1.4-6    matrixStats_0.55.0-9000 ggplot2_3.2.1          
[4] knitr_1.24              R.devices_2.16.0        R.utils_2.9.0          
[7] R.oo_1.22.0             R.methodsS3_1.7.1       history_0.0.0-9002     

loaded via a namespace (and not attached):
 [1] Biobase_2.45.0       bit64_0.9-7          splines_3.6.1       
 [4] network_1.15         assertthat_0.2.1     highr_0.8           
 [7] stats4_3.6.1         blob_1.2.0           robustbase_0.93-5   
[10] pillar_1.4.2         RSQLite_2.1.2        backports_1.1.4     
[13] lattice_0.20-38      glue_1.3.1           digest_0.6.20       
[16] colorspace_1.4-1     sandwich_2.5-1       Matrix_1.2-17       
[19] XML_3.98-1.20        lpSolve_5.6.13.3     pkgconfig_2.0.2     
[22] genefilter_1.66.0    purrr_0.3.2          ergm_3.10.4         
[25] xtable_1.8-4         mvtnorm_1.0-11       scales_1.0.0        
[28] tibble_2.1.3         annotate_1.62.0      IRanges_2.18.2      
[31] TH.data_1.0-10       withr_2.1.2          BiocGenerics_0.30.0 
[34] lazyeval_0.2.2       mime_0.7             survival_2.44-1.1   
[37] magrittr_1.5         crayon_1.3.4         statnet.common_4.3.0
[40] memoise_1.1.0        laeken_0.5.0         R.cache_0.13.0      
[43] MASS_7.3-51.4        R.rsp_0.43.1         tools_3.6.1         
[46] multcomp_1.4-10      S4Vectors_0.22.1     trust_0.1-7         
[49] munsell_0.5.0        AnnotationDbi_1.46.1 compiler_3.6.1      
[52] rlang_0.4.0          grid_3.6.1           RCurl_1.95-4.12     
[55] cwhmisc_6.6          rappdirs_0.3.1       labeling_0.3        
[58] bitops_1.0-6         base64enc_0.1-3      boot_1.3-23         
[61] gtable_0.3.0         codetools_0.2-16     DBI_1.0.0           
[64] markdown_1.1         R6_2.4.0             zoo_1.8-6           
[67] dplyr_0.8.3          bit_1.1-14           zeallot_0.1.0       
[70] parallel_3.6.1       Rcpp_1.0.2           vctrs_0.2.0         
[73] DEoptimR_1.0-8       tidyselect_0.2.5     xfun_0.9            
[76] coda_0.19-3         
```
Total processing time was 37.97 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colVars')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2019-09-10 18:35:44 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>




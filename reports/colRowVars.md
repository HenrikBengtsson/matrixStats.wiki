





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
+     }
+     else {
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
+     }
+     else {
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
> data <- rmatrices(mode = mode)
```

### Results

#### 10x10 integer matrix

```r
> X <- data[["10x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1682796 89.9    2637877 140.9  2164898 115.7
Vcells 1587625 12.2    2720218  20.8 46816319 357.2
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), 
+     colVarColMeans = colVarColMeans(X, na.rm = FALSE), `apply+var` = apply(X, 
+         MARGIN = 2, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1682804 89.9    2637877 140.9  2164898 115.7
Vcells 1587932 12.2    2720218  20.8 46816319 357.2
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), 
+     rowVarRowMeans = rowVarRowMeans(X, na.rm = FALSE), `apply+var` = apply(X, 
+         MARGIN = 1, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars                   | 0.012191| 0.0132215| 0.0172820| 0.0139705| 0.0145150| 0.346206|
|2  |colVarColMeans            | 0.042967| 0.0453805| 0.0475547| 0.0472855| 0.0488695| 0.073742|
|4  |genefilter::rowVars(t(.)) | 0.078384| 0.0816765| 0.0848547| 0.0841385| 0.0867940| 0.147912|
|3  |apply+var                 | 0.629112| 0.6370945| 0.6449593| 0.6426805| 0.6485325| 0.795570|


|   |expr                      |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colVars                   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|2  |colVarColMeans            |  3.524485|  3.432326|  2.751691|  3.384668|  3.366827| 0.2130004|
|4  |genefilter::rowVars(t(.)) |  6.429661|  6.177552|  4.910009|  6.022583|  5.979607| 0.4272370|
|3  |apply+var                 | 51.604626| 48.186250| 37.319737| 46.002684| 44.680158| 2.2979671|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars             | 0.011296| 0.0123925| 0.0169515| 0.0133180| 0.0144115| 0.353749|
|2  |rowVarRowMeans      | 0.039828| 0.0425660| 0.0443689| 0.0442485| 0.0460035| 0.053405|
|4  |genefilter::rowVars | 0.062261| 0.0653000| 0.0681830| 0.0670870| 0.0699745| 0.129227|
|3  |apply+var           | 0.626869| 0.6360205| 0.6419433| 0.6403605| 0.6453500| 0.747403|


|   |expr                |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|2  |rowVarRowMeans      |  3.525850|  3.434819|  2.617399|  3.322458|  3.192138| 0.1509686|
|4  |genefilter::rowVars |  5.511774|  5.269316|  4.022240|  5.037318|  4.855463| 0.3653070|
|3  |apply+var           | 55.494777| 51.323018| 37.869386| 48.082332| 44.780210| 2.1128060|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+10x10 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,10x10,benchmark.png)
![](figures/rowVars,integer,10x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|     max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|-------:|
|2  |rowVars | 11.296| 12.3925| 16.95151| 13.3180| 14.4115| 353.749|
|1  |colVars | 12.191| 13.2215| 17.28199| 13.9705| 14.5150| 346.206|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colVars | 1.079232| 1.066895| 1.019496| 1.048994| 1.007182| 0.978677|
_Figure: Benchmarking of colVars() and rowVars() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1683358 90.0    2637877 140.9  2637877 140.9
Vcells 1589748 12.2    2720218  20.8 46816319 357.2
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), 
+     colVarColMeans = colVarColMeans(X, na.rm = FALSE), `apply+var` = apply(X, 
+         MARGIN = 2, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1683352 90.0    2637877 140.9  2637877 140.9
Vcells 1594791 12.2    2720218  20.8 46816319 357.2
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), 
+     rowVarRowMeans = rowVarRowMeans(X, na.rm = FALSE), `apply+var` = apply(X, 
+         MARGIN = 1, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|   median|        uq|       max|
|:--|:-------------------------|--------:|---------:|---------:|--------:|---------:|---------:|
|1  |colVars                   | 0.253773| 0.2587955| 0.2670066| 0.262805| 0.2739430|  0.299040|
|2  |colVarColMeans            | 0.423348| 0.4310600| 0.4484888| 0.446996| 0.4634925|  0.499295|
|4  |genefilter::rowVars(t(.)) | 0.819928| 0.8452430| 1.1511736| 0.861150| 0.9085270|  6.401459|
|3  |apply+var                 | 6.727932| 6.7812280| 6.8695517| 6.813415| 6.8355460| 12.206170|


|   |expr                      |       min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars                   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |colVarColMeans            |  1.668215|  1.665639|  1.679692|  1.700866|  1.691930|  1.66966|
|4  |genefilter::rowVars(t(.)) |  3.230951|  3.266065|  4.311405|  3.276764|  3.316482| 21.40670|
|3  |apply+var                 | 26.511615| 26.203037| 25.728025| 25.925742| 24.952439| 40.81785|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|       lq|      mean|    median|       uq|       max|
|:--|:-------------------|--------:|--------:|---------:|---------:|--------:|---------:|
|1  |rowVars             | 0.256894| 0.259569| 0.2692094| 0.2660670| 0.272852|  0.343763|
|2  |rowVarRowMeans      | 0.421834| 0.425784| 0.4407079| 0.4417830| 0.450420|  0.486583|
|4  |genefilter::rowVars | 0.730943| 0.738739| 0.8558334| 0.7461725| 0.753572|  6.130703|
|3  |apply+var           | 6.724660| 6.776997| 6.9674714| 6.7995385| 6.829986| 12.357139|


|   |expr                |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |rowVarRowMeans      |  1.642055|  1.640350|  1.637045|  1.660420|  1.650785|  1.415461|
|4  |genefilter::rowVars |  2.845310|  2.846022|  3.179061|  2.804453|  2.761834| 17.834098|
|3  |apply+var           | 26.176789| 26.108651| 25.881230| 25.555738| 25.031832| 35.946681|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+100x100 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,100x100,benchmark.png)
![](figures/rowVars,integer,100x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|       lq|     mean|  median|      uq|     max|
|:-------|-------:|--------:|--------:|-------:|-------:|-------:|
|colVars | 253.773| 258.7955| 267.0066| 262.805| 273.943| 299.040|
|rowVars | 256.894| 259.5690| 269.2094| 266.067| 272.852| 343.763|


|expr    |      min|       lq|    mean|   median|        uq|      max|
|:-------|--------:|--------:|-------:|--------:|---------:|--------:|
|colVars | 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000| 1.000000|
|rowVars | 1.012298| 1.002989| 1.00825| 1.012412| 0.9960174| 1.149555|
_Figure: Benchmarking of colVars() and rowVars() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1683394 90.0    2637877 140.9  2637877 140.9
Vcells 1590538 12.2    2720218  20.8 46816319 357.2
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), 
+     colVarColMeans = colVarColMeans(X, na.rm = FALSE), `apply+var` = apply(X, 
+         MARGIN = 2, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1683388 90.0    2637877 140.9  2637877 140.9
Vcells 1595581 12.2    2720218  20.8 46816319 357.2
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), 
+     rowVarRowMeans = rowVarRowMeans(X, na.rm = FALSE), `apply+var` = apply(X, 
+         MARGIN = 1, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars                   | 0.253445| 0.2576560| 0.2609119| 0.2595365| 0.2622640| 0.291753|
|2  |colVarColMeans            | 0.412286| 0.4269520| 0.4394536| 0.4389975| 0.4527315| 0.482130|
|4  |genefilter::rowVars(t(.)) | 0.821200| 0.8433165| 0.9438344| 0.8501460| 0.8597295| 5.382793|
|3  |apply+var                 | 1.628669| 1.6493110| 1.8439862| 1.6617350| 1.6763425| 6.225182|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colVars                   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colVarColMeans            | 1.626728| 1.657062| 1.684299| 1.691467| 1.726243|  1.652528|
|4  |genefilter::rowVars(t(.)) | 3.240151| 3.273033| 3.617445| 3.275632| 3.278107| 18.449829|
|3  |apply+var                 | 6.426124| 6.401213| 7.067467| 6.402703| 6.391813| 21.337165|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars             | 0.265110| 0.2683125| 0.2721618| 0.2705455| 0.2733205| 0.306560|
|2  |rowVarRowMeans      | 0.419381| 0.4244835| 0.4370632| 0.4351285| 0.4485415| 0.482499|
|4  |genefilter::rowVars | 0.732799| 0.7422230| 0.8835177| 0.7456725| 0.7512235| 5.288357|
|3  |apply+var           | 1.654968| 1.6716615| 1.7767892| 1.6812885| 1.6951960| 6.288609|


|   |expr                |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowVars             | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowVarRowMeans      | 1.581913| 1.582049| 1.605895| 1.608338| 1.641082|  1.573914|
|4  |genefilter::rowVars | 2.764132| 2.766263| 3.246296| 2.756181| 2.748508| 17.250643|
|3  |apply+var           | 6.242571| 6.230278| 6.528430| 6.214439| 6.202228| 20.513469|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+1000x10 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,1000x10,benchmark.png)
![](figures/rowVars,integer,1000x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|       lq|     mean|   median|       uq|     max|
|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|colVars | 253.445| 257.6560| 260.9119| 259.5365| 262.2640| 291.753|
|rowVars | 265.110| 268.3125| 272.1618| 270.5455| 273.3205| 306.560|


|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowVars | 1.046026| 1.041359| 1.043117| 1.042418| 1.042158| 1.050752|
_Figure: Benchmarking of colVars() and rowVars() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1683432 90.0    2637877 140.9  2637877 140.9
Vcells 1591360 12.2    2720218  20.8 46816319 357.2
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), 
+     colVarColMeans = colVarColMeans(X, na.rm = FALSE), `apply+var` = apply(X, 
+         MARGIN = 2, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1683426 90.0    2637877 140.9  2637877 140.9
Vcells 1596403 12.2    2720218  20.8 46816319 357.2
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), 
+     rowVarRowMeans = rowVarRowMeans(X, na.rm = FALSE), `apply+var` = apply(X, 
+         MARGIN = 1, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |       min|         lq|       mean|     median|        uq|        max|
|:--|:-------------------------|---------:|----------:|----------:|----------:|---------:|----------:|
|1  |colVars                   |  0.298078|  0.3059400|  0.3243463|  0.3315545|  0.337834|   0.354961|
|2  |colVarColMeans            |  0.489624|  0.5012885|  0.5328498|  0.5276750|  0.559386|   0.614503|
|4  |genefilter::rowVars(t(.)) |  0.874573|  0.8999530|  0.9505151|  0.9550605|  1.000519|   1.049511|
|3  |apply+var                 | 56.978369| 57.4303490| 61.9431912| 57.7337200| 61.088728| 345.586354|


|   |expr                      |        min|         lq|       mean|     median|         uq|        max|
|:--|:-------------------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |colVars                   |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|2  |colVarColMeans            |   1.642604|   1.638519|   1.642842|   1.591518|   1.655801|   1.731185|
|4  |genefilter::rowVars(t(.)) |   2.934041|   2.941600|   2.930557|   2.880554|   2.961568|   2.956694|
|3  |apply+var                 | 191.152547| 187.717687| 190.978589| 174.130407| 180.824689| 973.589645|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |       min|         lq|       mean|     median|         uq|       max|
|:--|:-------------------|---------:|----------:|----------:|----------:|----------:|---------:|
|1  |rowVars             |  0.306089|  0.3156815|  0.3416392|  0.3340185|  0.3769930|  0.412519|
|2  |rowVarRowMeans      |  0.471188|  0.4759970|  0.5038683|  0.4969220|  0.5337535|  0.566287|
|4  |genefilter::rowVars |  0.789763|  0.8002460|  0.8339785|  0.8256540|  0.8678205|  0.915112|
|3  |apply+var           | 57.343698| 57.7014240| 59.3475635| 57.9819305| 61.7699210| 69.110584|


|   |expr                |        min|         lq|       mean|     median|         uq|        max|
|:--|:-------------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |rowVars             |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|2  |rowVarRowMeans      |   1.539382|   1.507839|   1.474855|   1.487708|   1.415818|   1.372754|
|4  |genefilter::rowVars |   2.580174|   2.534979|   2.441109|   2.471881|   2.301954|   2.218351|
|3  |apply+var           | 187.343217| 182.783673| 173.714156| 173.588979| 163.848987| 167.533093|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+10x1000 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,10x1000,benchmark.png)
![](figures/rowVars,integer,10x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|       lq|     mean|   median|      uq|     max|
|:-------|-------:|--------:|--------:|--------:|-------:|-------:|
|colVars | 298.078| 305.9400| 324.3463| 331.5545| 337.834| 354.961|
|rowVars | 306.089| 315.6815| 341.6392| 334.0185| 376.993| 412.519|


|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowVars | 1.026876| 1.031841| 1.053316| 1.007432| 1.115912| 1.162153|
_Figure: Benchmarking of colVars() and rowVars() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1683465 90.0    2637877 140.9  2637877 140.9
Vcells 1591906 12.2    2720218  20.8 46816319 357.2
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), 
+     colVarColMeans = colVarColMeans(X, na.rm = FALSE), `apply+var` = apply(X, 
+         MARGIN = 2, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1683459 90.0    2637877 140.9  2637877 140.9
Vcells 1641949 12.6    3344261  25.6 46816319 357.2
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), 
+     rowVarRowMeans = rowVarRowMeans(X, na.rm = FALSE), `apply+var` = apply(X, 
+         MARGIN = 1, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |       min|        lq|      mean|    median|        uq|        max|
|:--|:-------------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colVars                   |  2.437103|  2.484932|  2.556935|  2.502823|  2.528964|   4.006369|
|2  |colVarColMeans            |  3.866273|  4.009075|  4.159336|  4.056605|  4.116407|   9.868077|
|4  |genefilter::rowVars(t(.)) |  7.962269|  8.192856| 13.439936|  9.126065| 13.397215| 288.292017|
|3  |apply+var                 | 66.824713| 67.517743| 75.279883| 68.077291| 73.060073| 350.899210|


|   |expr                      |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colVars                   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |colVarColMeans            |  1.586422|  1.613355|  1.626688|  1.620812|  1.627705|  2.463097|
|4  |genefilter::rowVars(t(.)) |  3.267104|  3.297015|  5.256267|  3.646308|  5.297510| 71.958428|
|3  |apply+var                 | 27.419733| 27.170867| 29.441447| 27.200196| 28.889323| 87.585345|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowVars             |  2.713443|  2.742770|  2.961176|  2.793266|  3.343165|  3.533632|
|2  |rowVarRowMeans      |  3.886252|  4.019385|  4.279344|  4.067972|  4.148252| 13.258269|
|4  |genefilter::rowVars |  6.887269|  7.059050|  8.611844|  7.193735| 11.640230| 15.562054|
|3  |apply+var           | 67.275303| 68.167213| 70.212964| 68.928671| 72.983514| 78.471673|


|   |expr                |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |rowVarRowMeans      |  1.432222|  1.465447|  1.445150|  1.456350|  1.240816|  3.752023|
|4  |genefilter::rowVars |  2.538203|  2.573693|  2.908251|  2.575385|  3.481799|  4.403983|
|3  |apply+var           | 24.793336| 24.853415| 23.711175| 24.676730| 21.830665| 22.207087|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+100x1000 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,100x1000,benchmark.png)
![](figures/rowVars,integer,100x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colVars | 2.437103| 2.484932| 2.556935| 2.502823| 2.528964| 4.006369|
|rowVars | 2.713443| 2.742770| 2.961176| 2.793266| 3.343165| 3.533632|


|expr    |      min|       lq|     mean|   median|      uq|       max|
|:-------|--------:|--------:|--------:|--------:|-------:|---------:|
|colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|rowVars | 1.113389| 1.103761| 1.158096| 1.116046| 1.32195| 0.8820036|
_Figure: Benchmarking of colVars() and rowVars() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1683494 90.0    2637877 140.9  2637877 140.9
Vcells 1592547 12.2    3344261  25.6 46816319 357.2
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), 
+     colVarColMeans = colVarColMeans(X, na.rm = FALSE), `apply+var` = apply(X, 
+         MARGIN = 2, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1683497 90.0    2637877 140.9  2637877 140.9
Vcells 1642605 12.6    3344261  25.6 46816319 357.2
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), 
+     rowVarRowMeans = rowVarRowMeans(X, na.rm = FALSE), `apply+var` = apply(X, 
+         MARGIN = 1, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |       min|        lq|      mean|    median|        uq|        max|
|:--|:-------------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colVars                   |  2.433838|  2.448051|  2.466099|  2.468347|  2.480297|   2.526191|
|2  |colVarColMeans            |  3.770327|  3.909292|  4.237207|  3.986925|  4.063555|   8.446275|
|4  |genefilter::rowVars(t(.)) |  7.581428|  7.994311| 12.121864|  8.153840| 12.247984| 286.016689|
|3  |apply+var                 | 15.777142| 16.048218| 17.041030| 16.192035| 16.400753|  21.242392|


|   |expr                      |      min|       lq|     mean|   median|       uq|        max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |colVars                   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   1.000000|
|2  |colVarColMeans            | 1.549128| 1.596900| 1.718182| 1.615220| 1.638334|   3.343482|
|4  |genefilter::rowVars(t(.)) | 3.115009| 3.265582| 4.915400| 3.303361| 4.938112| 113.220532|
|3  |apply+var                 | 6.482413| 6.555508| 6.910115| 6.559870| 6.612415|   8.408862|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |       min|        lq|      mean|    median|        uq|        max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowVars             |  2.506310|  2.531646|  2.578270|  2.565863|  2.592789|   2.817061|
|2  |rowVarRowMeans      |  3.836298|  3.984425|  4.153758|  4.045973|  4.101388|   8.634661|
|4  |genefilter::rowVars |  6.910789|  7.036712|  8.107384|  7.181226|  7.426851|  11.987134|
|3  |apply+var           | 15.878386| 16.183765| 20.314848| 16.328606| 16.721826| 295.347427|


|   |expr                |      min|       lq|     mean|   median|       uq|        max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |rowVars             | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   1.000000|
|2  |rowVarRowMeans      | 1.530656| 1.573847| 1.611064| 1.576847| 1.581844|   3.065131|
|4  |genefilter::rowVars | 2.757356| 2.779500| 3.144505| 2.798757| 2.864425|   4.255191|
|3  |apply+var           | 6.335364| 6.392585| 7.879255| 6.363789| 6.449357| 104.842397|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+1000x100 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,1000x100,benchmark.png)
![](figures/rowVars,integer,1000x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colVars | 2.433838| 2.448051| 2.466099| 2.468347| 2.480297| 2.526191|
|rowVars | 2.506310| 2.531646| 2.578270| 2.565863| 2.592789| 2.817061|


|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowVars | 1.029777| 1.034148| 1.045485| 1.039506| 1.045354| 1.115142|
_Figure: Benchmarking of colVars() and rowVars() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,1000x100,benchmark.png)



## Data type "double"

### Data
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
> data <- rmatrices(mode = mode)
```

### Results

#### 10x10 double matrix

```r
> X <- data[["10x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1683545 90.0    2637877 140.9  2637877 140.9
Vcells 1708397 13.1    3344261  25.6 46816319 357.2
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), 
+     colVarColMeans = colVarColMeans(X, na.rm = FALSE), `apply+var` = apply(X, 
+         MARGIN = 2, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1683530 90.0    2637877 140.9  2637877 140.9
Vcells 1708525 13.1    3344261  25.6 46816319 357.2
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), 
+     rowVarRowMeans = rowVarRowMeans(X, na.rm = FALSE), `apply+var` = apply(X, 
+         MARGIN = 1, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars                   | 0.012133| 0.0132320| 0.0143030| 0.0139810| 0.0145300| 0.041866|
|2  |colVarColMeans            | 0.040735| 0.0428900| 0.0452890| 0.0440515| 0.0462250| 0.071560|
|4  |genefilter::rowVars(t(.)) | 0.077317| 0.0798275| 0.0830113| 0.0817935| 0.0841125| 0.143760|
|3  |apply+var                 | 0.620813| 0.6298885| 0.6371786| 0.6338375| 0.6399980| 0.783174|


|   |expr                      |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colVars                   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |colVarColMeans            |  3.357372|  3.241385|  3.166395|  3.150812|  3.181349|  1.709263|
|4  |genefilter::rowVars(t(.)) |  6.372455|  6.032913|  5.803757|  5.850333|  5.788885|  3.433813|
|3  |apply+var                 | 51.167312| 47.603423| 44.548505| 45.335634| 44.046662| 18.706683|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars             | 0.011627| 0.0123345| 0.0137652| 0.0133025| 0.0144160| 0.049709|
|2  |rowVarRowMeans      | 0.037752| 0.0401790| 0.0417280| 0.0413555| 0.0432815| 0.048910|
|4  |genefilter::rowVars | 0.061397| 0.0635310| 0.0658883| 0.0650655| 0.0670710| 0.127873|
|3  |apply+var           | 0.618867| 0.6272025| 0.6322918| 0.6305230| 0.6345485| 0.738793|


|   |expr                |       min|        lq|      mean|    median|        uq|        max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|
|2  |rowVarRowMeans      |  3.246925|  3.257449|  3.031419|  3.108852|  3.002324|  0.9839265|
|4  |genefilter::rowVars |  5.280554|  5.150675|  4.786598|  4.891223|  4.652539|  2.5724316|
|3  |apply+var           | 53.226714| 50.849447| 45.934211| 47.398835| 44.016960| 14.8623589|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+10x10 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,10x10,benchmark.png)
![](figures/rowVars,double,10x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|     uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|------:|------:|
|2  |rowVars | 11.627| 12.3345| 13.76516| 13.3025| 14.416| 49.709|
|1  |colVars | 12.133| 13.2320| 14.30303| 13.9810| 14.530| 41.866|


|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colVars | 1.043519| 1.072763| 1.039075| 1.051006| 1.007908| 0.8422217|
_Figure: Benchmarking of colVars() and rowVars() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1683575 90.0    2637877 140.9  2637877 140.9
Vcells 1709316 13.1    3344261  25.6 46816319 357.2
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), 
+     colVarColMeans = colVarColMeans(X, na.rm = FALSE), `apply+var` = apply(X, 
+         MARGIN = 2, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1683569 90.0    2637877 140.9  2637877 140.9
Vcells 1719359 13.2    3344261  25.6 46816319 357.2
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), 
+     rowVarRowMeans = rowVarRowMeans(X, na.rm = FALSE), `apply+var` = apply(X, 
+         MARGIN = 1, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars                   | 0.264286| 0.2668485| 0.2765858| 0.2711335| 0.2847825| 0.317299|
|2  |colVarColMeans            | 0.289216| 0.2950770| 0.3557162| 0.3007420| 0.3162090| 5.263389|
|4  |genefilter::rowVars(t(.)) | 0.757849| 0.7744880| 1.0008071| 0.7853250| 0.8041695| 6.407794|
|3  |apply+var                 | 6.461160| 6.5248385| 6.5437956| 6.5368640| 6.5586510| 6.656893|


|   |expr                      |       min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars                   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |colVarColMeans            |  1.094330|  1.105785|  1.286097|  1.109203|  1.110353| 16.58810|
|4  |genefilter::rowVars(t(.)) |  2.867534|  2.902351|  3.618432|  2.896451|  2.823802| 20.19481|
|3  |apply+var                 | 24.447606| 24.451472| 23.659184| 24.109393| 23.030386| 20.97987|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|       lq|      mean|    median|        uq|       max|
|:--|:-------------------|--------:|--------:|---------:|---------:|---------:|---------:|
|1  |rowVars             | 0.266207| 0.269547| 0.2780502| 0.2729210| 0.2852325|  0.348988|
|2  |rowVarRowMeans      | 0.278072| 0.282645| 0.2916905| 0.2879190| 0.2930415|  0.337229|
|4  |genefilter::rowVars | 0.684164| 0.695434| 0.7038566| 0.7008465| 0.7072100|  0.770923|
|3  |apply+var           | 6.490060| 6.521770| 6.7559966| 6.5385475| 6.5552860| 11.977707|


|   |expr                |       min|        lq|      mean|    median|        uq|        max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|
|2  |rowVarRowMeans      |  1.044571|  1.048593|  1.049057|  1.054954|  1.027378|  0.9663054|
|4  |genefilter::rowVars |  2.570045|  2.580010|  2.531401|  2.567946|  2.479416|  2.2090244|
|3  |apply+var           | 24.379750| 24.195300| 24.297756| 23.957656| 22.982255| 34.3212575|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+100x100 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,100x100,benchmark.png)
![](figures/rowVars,double,100x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|       lq|     mean|   median|       uq|     max|
|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|colVars | 264.286| 266.8485| 276.5858| 271.1335| 284.7825| 317.299|
|rowVars | 266.207| 269.5470| 278.0502| 272.9210| 285.2325| 348.988|


|expr    |      min|       lq|     mean|   median|      uq|      max|
|:-------|--------:|--------:|--------:|--------:|-------:|--------:|
|colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|rowVars | 1.007269| 1.010112| 1.005294| 1.006593| 1.00158| 1.099871|
_Figure: Benchmarking of colVars() and rowVars() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1683611 90.0    2637877 140.9  2637877 140.9
Vcells 1710419 13.1    3344261  25.6 46816319 357.2
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), 
+     colVarColMeans = colVarColMeans(X, na.rm = FALSE), `apply+var` = apply(X, 
+         MARGIN = 2, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1683605 90.0    2637877 140.9  2637877 140.9
Vcells 1720462 13.2    3344261  25.6 46816319 357.2
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), 
+     rowVarRowMeans = rowVarRowMeans(X, na.rm = FALSE), `apply+var` = apply(X, 
+         MARGIN = 1, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars                   | 0.262822| 0.2668920| 0.2715242| 0.2694450| 0.2741325| 0.296545|
|2  |colVarColMeans            | 0.315894| 0.3578495| 0.3917114| 0.3894285| 0.4258810| 0.538945|
|4  |genefilter::rowVars(t(.)) | 0.762746| 0.7792000| 0.8798288| 0.7853890| 0.7969175| 5.346543|
|3  |apply+var                 | 1.428922| 1.4381270| 1.5396045| 1.4457810| 1.4615145| 5.903275|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colVars                   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colVarColMeans            | 1.201931| 1.340803| 1.442639| 1.445299| 1.553559|  1.817414|
|4  |genefilter::rowVars(t(.)) | 2.902139| 2.919533| 3.240333| 2.914840| 2.907052| 18.029449|
|3  |apply+var                 | 5.436843| 5.388423| 5.670230| 5.365774| 5.331416| 19.906844|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars             | 0.267156| 0.2707315| 0.2754388| 0.2732625| 0.2786195| 0.300814|
|2  |rowVarRowMeans      | 0.277623| 0.2812865| 0.3326185| 0.2837390| 0.2913500| 4.752904|
|4  |genefilter::rowVars | 0.678575| 0.6988765| 0.8407216| 0.7033595| 0.7105325| 5.184591|
|3  |apply+var           | 1.425176| 1.4361455| 1.4492830| 1.4433280| 1.4555205| 1.564652|


|   |expr                |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowVars             | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowVarRowMeans      | 1.039179| 1.038987| 1.207595| 1.038339| 1.045691| 15.800142|
|4  |genefilter::rowVars | 2.539995| 2.581438| 3.052299| 2.573933| 2.550189| 17.235205|
|3  |apply+var           | 5.334621| 5.304686| 5.261724| 5.281837| 5.224044|  5.201394|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+1000x10 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,1000x10,benchmark.png)
![](figures/rowVars,double,1000x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|       lq|     mean|   median|       uq|     max|
|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|colVars | 262.822| 266.8920| 271.5242| 269.4450| 274.1325| 296.545|
|rowVars | 267.156| 270.7315| 275.4388| 273.2625| 278.6195| 300.814|


|expr    |     min|       lq|     mean|   median|       uq|      max|
|:-------|-------:|--------:|--------:|--------:|--------:|--------:|
|colVars | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowVars | 1.01649| 1.014386| 1.014417| 1.014168| 1.016368| 1.014396|
_Figure: Benchmarking of colVars() and rowVars() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1683649 90.0    2637877 140.9  2637877 140.9
Vcells 1710445 13.1    3344261  25.6 46816319 357.2
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), 
+     colVarColMeans = colVarColMeans(X, na.rm = FALSE), `apply+var` = apply(X, 
+         MARGIN = 2, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1683643 90.0    2637877 140.9  2637877 140.9
Vcells 1720488 13.2    3344261  25.6 46816319 357.2
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), 
+     rowVarRowMeans = rowVarRowMeans(X, na.rm = FALSE), `apply+var` = apply(X, 
+         MARGIN = 1, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |       min|        lq|       mean|    median|         uq|       max|
|:--|:-------------------------|---------:|---------:|----------:|---------:|----------:|---------:|
|1  |colVars                   |  0.300413|  0.318266|  0.3345564|  0.337007|  0.3488125|  0.364525|
|2  |colVarColMeans            |  0.434506|  0.527430|  0.5678175|  0.559487|  0.6068740|  0.699219|
|4  |genefilter::rowVars(t(.)) |  0.816919|  0.833577|  0.8823156|  0.892194|  0.9295840|  0.977279|
|3  |apply+var                 | 56.467345| 56.879681| 58.5372403| 57.337133| 59.2767590| 71.816968|


|   |expr                      |        min|         lq|       mean|     median|         uq|        max|
|:--|:-------------------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |colVars                   |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|2  |colVarColMeans            |   1.446362|   1.657199|   1.697225|   1.660164|   1.739829|   1.918165|
|4  |genefilter::rowVars(t(.)) |   2.719320|   2.619121|   2.637270|   2.647405|   2.664996|   2.680966|
|3  |apply+var                 | 187.965717| 178.717428| 174.969727| 170.136326| 169.938747| 197.015206|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |       min|         lq|       mean|     median|         uq|       max|
|:--|:-------------------|---------:|----------:|----------:|----------:|----------:|---------:|
|1  |rowVars             |  0.306460|  0.3180770|  0.3439827|  0.3308430|  0.3778360|  0.401131|
|2  |rowVarRowMeans      |  0.327272|  0.3350455|  0.3558203|  0.3521855|  0.3730035|  0.417412|
|4  |genefilter::rowVars |  0.737963|  0.7527565|  0.7827975|  0.7755455|  0.8103420|  0.972680|
|3  |apply+var           | 56.588895| 56.9622780| 58.4265606| 57.4312140| 58.1164900| 63.892600|


|   |expr                |        min|         lq|       mean|     median|          uq|        max|
|:--|:-------------------|----------:|----------:|----------:|----------:|-----------:|----------:|
|1  |rowVars             |   1.000000|   1.000000|   1.000000|   1.000000|   1.0000000|   1.000000|
|2  |rowVarRowMeans      |   1.067911|   1.053347|   1.034413|   1.064509|   0.9872101|   1.040588|
|4  |genefilter::rowVars |   2.408024|   2.366586|   2.275688|   2.344150|   2.1446924|   2.424844|
|3  |apply+var           | 184.653446| 179.083297| 169.853185| 173.590537| 153.8140622| 159.281133|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+10x1000 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,10x1000,benchmark.png)
![](figures/rowVars,double,10x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|      lq|     mean|  median|       uq|     max|
|:--|:-------|-------:|-------:|--------:|-------:|--------:|-------:|
|2  |rowVars | 306.460| 318.077| 343.9827| 330.843| 377.8360| 401.131|
|1  |colVars | 300.413| 318.266| 334.5564| 337.007| 348.8125| 364.525|


|   |expr    |       min|       lq|      mean|   median|        uq|      max|
|:--|:-------|---------:|--------:|---------:|--------:|---------:|--------:|
|2  |rowVars | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.000000|
|1  |colVars | 0.9802682| 1.000594| 0.9725965| 1.018631| 0.9231849| 0.908743|
_Figure: Benchmarking of colVars() and rowVars() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1683682 90.0    2637877 140.9  2637877 140.9
Vcells 1711767 13.1    3344261  25.6 46816319 357.2
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), 
+     colVarColMeans = colVarColMeans(X, na.rm = FALSE), `apply+var` = apply(X, 
+         MARGIN = 2, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1683676 90.0    2637877 140.9  2637877 140.9
Vcells 1811810 13.9    3344261  25.6 46816319 357.2
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), 
+     rowVarRowMeans = rowVarRowMeans(X, na.rm = FALSE), `apply+var` = apply(X, 
+         MARGIN = 1, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |       min|        lq|      mean|    median|        uq|        max|
|:--|:-------------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colVars                   |  2.544912|  2.590729|  2.683717|  2.631753|  2.823245|   2.917658|
|2  |colVarColMeans            |  2.570969|  2.760489|  3.254146|  2.892754|  3.036849|   8.853895|
|4  |genefilter::rowVars(t(.)) |  7.388533|  7.689793| 12.591826|  7.947419| 12.433093| 285.043003|
|3  |apply+var                 | 64.373335| 64.712620| 68.930443| 65.042531| 65.771432| 349.387976|


|   |expr                      |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colVars                   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.00000|
|2  |colVarColMeans            |  1.010239|  1.065526|  1.212552|  1.099174|  1.075659|   3.03459|
|4  |genefilter::rowVars(t(.)) |  2.903257|  2.968197|  4.691935|  3.019820|  4.403830|  97.69582|
|3  |apply+var                 | 25.294916| 24.978537| 25.684689| 24.714527| 23.296395| 119.74946|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |       min|        lq|      mean|    median|        uq|        max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowVars             |  2.574753|  2.610539|  2.857197|  2.685500|  3.210287|   3.543156|
|2  |rowVarRowMeans      |  2.466800|  2.636343|  3.309263|  2.794611|  2.910073|   8.350134|
|4  |genefilter::rowVars |  6.374206|  6.644796| 10.970637|  6.877090| 11.331425| 288.047599|
|3  |apply+var           | 64.590633| 65.150044| 69.800716| 66.195618| 69.760582| 344.120027|


|   |expr                |        min|        lq|      mean|    median|         uq|       max|
|:--|:-------------------|----------:|---------:|---------:|---------:|----------:|---------:|
|1  |rowVars             |  1.0000000|  1.000000|  1.000000|  1.000000|  1.0000000|  1.000000|
|2  |rowVarRowMeans      |  0.9580725|  1.009885|  1.158220|  1.040629|  0.9064837|  2.356694|
|4  |genefilter::rowVars |  2.4756573|  2.545373|  3.839651|  2.560822|  3.5297237| 81.296900|
|3  |apply+var           | 25.0861473| 24.956549| 24.429790| 24.649267| 21.7303291| 97.122460|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+100x1000 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,100x1000,benchmark.png)
![](figures/rowVars,double,100x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colVars | 2.544912| 2.590729| 2.683717| 2.631753| 2.823245| 2.917658|
|rowVars | 2.574753| 2.610539| 2.857197| 2.685500| 3.210287| 3.543156|


|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowVars | 1.011726| 1.007646| 1.064642| 1.020423| 1.137091| 1.214384|
_Figure: Benchmarking of colVars() and rowVars() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1683719 90.0    2637877 140.9  2637877 140.9
Vcells 1711792 13.1    3344261  25.6 46816319 357.2
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), 
+     colVarColMeans = colVarColMeans(X, na.rm = FALSE), `apply+var` = apply(X, 
+         MARGIN = 2, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1683713 90.0    2637877 140.9  2637877 140.9
Vcells 1811835 13.9    3344261  25.6 46816319 357.2
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), 
+     rowVarRowMeans = rowVarRowMeans(X, na.rm = FALSE), `apply+var` = apply(X, 
+         MARGIN = 1, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |       min|        lq|      mean|    median|        uq|        max|
|:--|:-------------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colVars                   |  2.525535|  2.692230|  2.730049|  2.746904|  2.777963|   2.868670|
|2  |colVarColMeans            |  2.951907|  3.507852|  3.878996|  3.666796|  3.788204|   8.193628|
|4  |genefilter::rowVars(t(.)) |  7.134297|  7.472842| 11.902010|  7.739883| 11.730446| 285.030299|
|3  |apply+var                 | 13.771188| 13.906581| 17.784184| 13.982175| 16.210562| 291.614514|


|   |expr                      |      min|       lq|     mean|   median|       uq|        max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |colVars                   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   1.000000|
|2  |colVarColMeans            | 1.168824| 1.302954| 1.420852| 1.334884| 1.363662|   2.856246|
|4  |genefilter::rowVars(t(.)) | 2.824866| 2.775706| 4.359633| 2.817675| 4.222678|  99.359738|
|3  |apply+var                 | 5.452781| 5.165450| 6.514237| 5.090159| 5.835412| 101.654953|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |rowVarRowMeans      |  2.416331|  2.603369|  5.988141|  2.795854|  2.881438| 280.96931|
|1  |rowVars             |  2.722430|  2.776149|  2.816811|  2.803967|  2.845067|   3.08112|
|4  |genefilter::rowVars |  6.390960|  6.640492|  7.893923|  6.815150| 10.732774|  11.40536|
|3  |apply+var           | 14.161195| 14.291121| 15.233394| 14.341463| 14.490662|  19.45380|


|   |expr                |      min|       lq|      mean|   median|        uq|       max|
|:--|:-------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |rowVarRowMeans      | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |rowVars             | 1.126679| 1.066367| 0.4703983| 1.002902| 0.9873777| 0.0109660|
|4  |genefilter::rowVars | 2.644903| 2.550730| 1.3182593| 2.437592| 3.7247986| 0.0405929|
|3  |apply+var           | 5.860619| 5.489471| 2.5439269| 5.129548| 5.0289699| 0.0692382|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+1000x100 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,1000x100,benchmark.png)
![](figures/rowVars,double,1000x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|     mean|   median|       uq|     max|
|:-------|--------:|--------:|--------:|--------:|--------:|-------:|
|colVars | 2.525535| 2.692230| 2.730049| 2.746904| 2.777963| 2.86867|
|rowVars | 2.722430| 2.776149| 2.816811| 2.803967| 2.845067| 3.08112|


|expr    |      min|      lq|     mean|   median|       uq|      max|
|:-------|--------:|-------:|--------:|--------:|--------:|--------:|
|colVars | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowVars | 1.077962| 1.03117| 1.031781| 1.020774| 1.024156| 1.074059|
_Figure: Benchmarking of colVars() and rowVars() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,1000x100,benchmark.png)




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
 [1] Rcpp_0.12.1          plyr_1.8.3           highr_0.5.1         
 [4] base64enc_0.1-3      tools_3.2.2          digest_0.6.8        
 [7] annotate_1.48.0      RSQLite_1.0.0        gtable_0.1.2        
[10] R.cache_0.11.0       DBI_0.3.1            parallel_3.2.2      
[13] proto_0.3-10         R.rsp_0.20.0         genefilter_1.52.0   
[16] stringr_1.0.0        S4Vectors_0.8.0      IRanges_2.4.1       
[19] stats4_3.2.2         grid_3.2.2           Biobase_2.30.0      
[22] AnnotationDbi_1.32.0 survival_2.38-3      XML_3.98-1.3        
[25] reshape2_1.4.1       magrittr_1.5         splines_3.2.2       
[28] scales_0.3.0         MASS_7.3-44          BiocGenerics_0.16.0 
[31] mime_0.4             colorspace_1.2-6     xtable_1.7-4        
[34] labeling_0.3         stringi_1.0-1        munsell_0.4.2       
```
Total processing time was 3.02 mins.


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
Copyright Henrik Bengtsson. Last updated on 2015-10-27 11:57:53 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABI1BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0GBvkHB/gfH+AgIN8hId4iIt0kJNslJdomJtk+PsE/P8BAQL9yco10dIt1dYp2dol9fYJ/f4CAgH+Dg3yVlWqWlmmYmGeZmWacnGOdnWKenmGfn2CgoF+hoV6iol3l5Rrm5hno6Bfy8g3z8wz39wj4+Af5+Qb//wAmJPJOAAAAYXRSTlMAAQMGBwgJCgsMDiUmKD4/QFlaXF1eY2RmaGprbJ+goaWqrK2vsbu8vsTGx8jh5OXm5/Lz+vv/////////////////////////////////////////////////////////hU9TewAAATpJREFUOI29k9daAjEQhYNuUxewgBV7w4KiyFlQFBbsvRdEdt//KZzwLWy2oFf6XyU5J9/MZCaM/TNqNB6Pyt1UJZXOg8inU0qYnsyiw1YyIMtzXCiYtZpZ4KtZX6D+TTos39dton5Xps2GJuo9y3T72rIdrCsDWIoIhgm68mYLPNPBmKtrO8C57eEUyKodQwI4tLyG5gEw3DEs+AJwnoD5ti7lsN/wGxpF5Hodgw6Yft22S4DuGAaB46BBqONXQ3gIKmPgpyQ/i9htJ8nLfPUbHoUy2QhQanr1L89DaTQKZ17DCbDtPjUbp5RfRP2BDkaFbkao3cal2+4Lavei2G7Wt84H5vaDy+83R7RZU5kHaaY1cpVqtWLw1bTE/CQy7tBmhgIyoUyttsZ+b2UydOw5sh6L6V0/zl/xDYw9kI6Afx8rAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>




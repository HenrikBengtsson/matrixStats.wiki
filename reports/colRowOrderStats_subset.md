




[matrixStats]: Benchmark report

---------------------------------------



# colOrderStats() and rowOrderStats() benchmarks on subsetted computation

This report benchmark the performance of colOrderStats() and rowOrderStats() on subsetted computation.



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
Ncells 3189350 170.4    4823098 257.6  4823098 257.6
Vcells 6267341  47.9   18742341 143.0 61159414 466.7
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X, rows, cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows, cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3187322 170.3    4823098 257.6  4823098 257.6
Vcells 6261449  47.8   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X, cols, rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols, rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X, rows, cols)() and colOrderStats(X[rows, cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats_X_S            | 0.002318| 0.002404| 0.0038321| 0.0024475| 0.0026840| 0.114925|
|2  |colOrderStats(X, rows, cols) | 0.002565| 0.002664| 0.0027952| 0.0026990| 0.0027975| 0.005338|
|3  |colOrderStats(X[rows, cols]) | 0.003026| 0.003456| 0.0036900| 0.0035160| 0.0037520| 0.009969|


|   |expr                         |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colOrderStats_X_S            | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colOrderStats(X, rows, cols) | 1.106557| 1.108153| 0.7294166| 1.102758| 1.042288| 0.0464477|
|3  |colOrderStats(X[rows, cols]) | 1.305436| 1.437604| 0.9629158| 1.436568| 1.397914| 0.0867435|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X, cols, rows)() and rowOrderStats(X[cols, rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats_X_S            | 0.002335| 0.0024635| 0.0026351| 0.0025185| 0.0027080| 0.005390|
|2  |rowOrderStats(X, cols, rows) | 0.002561| 0.0027225| 0.0042571| 0.0027785| 0.0029850| 0.142218|
|3  |rowOrderStats(X[cols, rows]) | 0.003193| 0.0034465| 0.0040632| 0.0035525| 0.0037525| 0.018257|


|   |expr                         |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowOrderStats_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowOrderStats(X, cols, rows) | 1.096788| 1.105135| 1.615536| 1.103236| 1.102289| 26.385529|
|3  |rowOrderStats(X[cols, rows]) | 1.367452| 1.399026| 1.541957| 1.410562| 1.385709|  3.387198|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X, rows, cols)() and colOrderStats(X[rows, cols])() on integer+10x10 data  as well as rowOrderStats_X_S(), rowOrderStats(X, cols, rows)() and rowOrderStats(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,integer,10x10,benchmark.png)
![](figures/rowOrderStats_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |   min|     lq|    mean| median|    uq|     max|
|:--|:-----------------|-----:|------:|-------:|------:|-----:|-------:|
|1  |colOrderStats_X_S | 2.318| 2.4040| 3.83209| 2.4475| 2.684| 114.925|
|2  |rowOrderStats_X_S | 2.335| 2.4635| 2.63510| 2.5185| 2.708|   5.390|


|   |expr              |      min|      lq|      mean|   median|       uq|       max|
|:--|:-----------------|--------:|-------:|---------:|--------:|--------:|---------:|
|1  |colOrderStats_X_S | 1.000000| 1.00000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats_X_S | 1.007334| 1.02475| 0.6876404| 1.029009| 1.008942| 0.0469002|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3186012 170.2    4823098 257.6  4823098 257.6
Vcells 5929809  45.3   18742341 143.0 61159414 466.7
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X, rows, cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows, cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3186005 170.2    4823098 257.6  4823098 257.6
Vcells 5934891  45.3   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X, cols, rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols, rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X, rows, cols)() and colOrderStats(X[rows, cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats_X_S            | 0.058232| 0.0603115| 0.0621588| 0.0611995| 0.0624810| 0.078681|
|2  |colOrderStats(X, rows, cols) | 0.065275| 0.0666655| 0.0691826| 0.0677235| 0.0702180| 0.090640|
|3  |colOrderStats(X[rows, cols]) | 0.070146| 0.0714705| 0.0738222| 0.0725190| 0.0749235| 0.124459|


|   |expr                         |      min|       lq|     mean|   median|      uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colOrderStats_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |colOrderStats(X, rows, cols) | 1.120947| 1.105353| 1.112998| 1.106602| 1.12383| 1.151993|
|3  |colOrderStats(X[rows, cols]) | 1.204595| 1.185023| 1.187640| 1.184961| 1.19914| 1.581818|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X, cols, rows)() and rowOrderStats(X[cols, rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats_X_S            | 0.055521| 0.0592690| 0.0618787| 0.0610995| 0.0631375| 0.091364|
|2  |rowOrderStats(X, cols, rows) | 0.059854| 0.0641750| 0.0667267| 0.0660925| 0.0679695| 0.084496|
|3  |rowOrderStats(X[cols, rows]) | 0.065310| 0.0704225| 0.0729979| 0.0718805| 0.0741805| 0.126076|


|   |expr                         |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowOrderStats_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats(X, cols, rows) | 1.078043| 1.082775| 1.078348| 1.081719| 1.076531| 0.9248282|
|3  |rowOrderStats(X[cols, rows]) | 1.176312| 1.188184| 1.179694| 1.176450| 1.174904| 1.3799308|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X, rows, cols)() and colOrderStats(X[rows, cols])() on integer+100x100 data  as well as rowOrderStats_X_S(), rowOrderStats(X, cols, rows)() and rowOrderStats(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,integer,100x100,benchmark.png)
![](figures/rowOrderStats_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |    min|      lq|     mean|  median|      uq|    max|
|:--|:-----------------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowOrderStats_X_S | 55.521| 59.2690| 61.87869| 61.0995| 63.1375| 91.364|
|1  |colOrderStats_X_S | 58.232| 60.3115| 62.15877| 61.1995| 62.4810| 78.681|


|   |expr              |      min|       lq|     mean|   median|        uq|       max|
|:--|:-----------------|--------:|--------:|--------:|--------:|---------:|---------:|
|2  |rowOrderStats_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|1  |colOrderStats_X_S | 1.048828| 1.017589| 1.004526| 1.001637| 0.9896021| 0.8611816|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3186767 170.2    4823098 257.6  4823098 257.6
Vcells 5934177  45.3   18742341 143.0 61159414 466.7
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X, rows, cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows, cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3186760 170.2    4823098 257.6  4823098 257.6
Vcells 5939259  45.4   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X, cols, rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols, rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X, rows, cols)() and colOrderStats(X[rows, cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats_X_S            | 0.047008| 0.049183| 0.0509565| 0.0501700| 0.0511235| 0.064376|
|2  |colOrderStats(X, rows, cols) | 0.052636| 0.056114| 0.0577510| 0.0571610| 0.0577735| 0.104654|
|3  |colOrderStats(X[rows, cols]) | 0.056788| 0.060074| 0.0616302| 0.0611395| 0.0619225| 0.081178|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colOrderStats(X, rows, cols) | 1.119724| 1.140923| 1.133338| 1.139346| 1.130077| 1.625668|
|3  |colOrderStats(X[rows, cols]) | 1.208050| 1.221438| 1.209466| 1.218647| 1.211234| 1.260998|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X, cols, rows)() and rowOrderStats(X[cols, rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats_X_S            | 0.050693| 0.0515475| 0.0529967| 0.0520570| 0.0531565| 0.094388|
|2  |rowOrderStats(X, cols, rows) | 0.055325| 0.0565070| 0.0580363| 0.0573315| 0.0581705| 0.072710|
|3  |rowOrderStats(X[cols, rows]) | 0.062628| 0.0634585| 0.0650137| 0.0641470| 0.0654400| 0.081044|


|   |expr                         |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowOrderStats_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats(X, cols, rows) | 1.091374| 1.096212| 1.095091| 1.101322| 1.094325| 0.7703310|
|3  |rowOrderStats(X[cols, rows]) | 1.235437| 1.231068| 1.226750| 1.232245| 1.231082| 0.8586261|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X, rows, cols)() and colOrderStats(X[rows, cols])() on integer+1000x10 data  as well as rowOrderStats_X_S(), rowOrderStats(X, cols, rows)() and rowOrderStats(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,integer,1000x10,benchmark.png)
![](figures/rowOrderStats_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |    min|      lq|     mean| median|      uq|    max|
|:--|:-----------------|------:|-------:|--------:|------:|-------:|------:|
|1  |colOrderStats_X_S | 47.008| 49.1830| 50.95653| 50.170| 51.1235| 64.376|
|2  |rowOrderStats_X_S | 50.693| 51.5475| 52.99674| 52.057| 53.1565| 94.388|


|   |expr              |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats_X_S | 1.078391| 1.048076| 1.040038| 1.037612| 1.039766| 1.466199|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3186964 170.3    4823098 257.6  4823098 257.6
Vcells 5935102  45.3   18742341 143.0 61159414 466.7
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X, rows, cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows, cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3186966 170.3    4823098 257.6  4823098 257.6
Vcells 5940199  45.4   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X, cols, rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols, rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X, rows, cols)() and colOrderStats(X[rows, cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|       lq|      mean|   median|        uq|      max|
|:--|:----------------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colOrderStats_X_S            | 0.041447| 0.044248| 0.0466574| 0.045757| 0.0476335| 0.091540|
|2  |colOrderStats(X, rows, cols) | 0.050207| 0.053789| 0.0556455| 0.055199| 0.0565910| 0.071686|
|3  |colOrderStats(X[rows, cols]) | 0.051560| 0.055914| 0.0579430| 0.057629| 0.0595770| 0.073523|


|   |expr                         |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colOrderStats(X, rows, cols) | 1.211354| 1.215626| 1.192640| 1.206351| 1.188050| 0.7831112|
|3  |colOrderStats(X[rows, cols]) | 1.243998| 1.263650| 1.241882| 1.259458| 1.250737| 0.8031789|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X, cols, rows)() and rowOrderStats(X[cols, rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats_X_S            | 0.042912| 0.0456365| 0.0484054| 0.0473755| 0.0493535| 0.087270|
|2  |rowOrderStats(X, cols, rows) | 0.051312| 0.0544205| 0.0557768| 0.0563220| 0.0569165| 0.061350|
|3  |rowOrderStats(X[cols, rows]) | 0.052889| 0.0556760| 0.0581742| 0.0576130| 0.0593480| 0.076543|


|   |expr                         |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowOrderStats_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats(X, cols, rows) | 1.195749| 1.192478| 1.152284| 1.188842| 1.153241| 0.7029907|
|3  |rowOrderStats(X[cols, rows]) | 1.232499| 1.219988| 1.201812| 1.216093| 1.202508| 0.8770826|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X, rows, cols)() and colOrderStats(X[rows, cols])() on integer+10x1000 data  as well as rowOrderStats_X_S(), rowOrderStats(X, cols, rows)() and rowOrderStats(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,integer,10x1000,benchmark.png)
![](figures/rowOrderStats_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |    min|      lq|     mean|  median|      uq|   max|
|:--|:-----------------|------:|-------:|--------:|-------:|-------:|-----:|
|1  |colOrderStats_X_S | 41.447| 44.2480| 46.65744| 45.7570| 47.6335| 91.54|
|2  |rowOrderStats_X_S | 42.912| 45.6365| 48.40540| 47.3755| 49.3535| 87.27|


|   |expr              |      min|      lq|     mean|   median|       uq|       max|
|:--|:-----------------|--------:|-------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats_X_S | 1.035346| 1.03138| 1.037464| 1.035372| 1.036109| 0.9533537|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3187172 170.3    4823098 257.6  4823098 257.6
Vcells 5957853  45.5   18742341 143.0 61159414 466.7
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X, rows, cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows, cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3187165 170.3    4823098 257.6  4823098 257.6
Vcells 6007935  45.9   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X, cols, rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols, rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X, rows, cols)() and colOrderStats(X[rows, cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats_X_S            | 0.600306| 0.6340615| 0.6375449| 0.6358440| 0.6410610| 0.696065|
|2  |colOrderStats(X, rows, cols) | 0.633232| 0.6862610| 0.6891345| 0.6881705| 0.6954470| 0.760380|
|3  |colOrderStats(X[rows, cols]) | 0.683436| 0.7222510| 0.7300149| 0.7245440| 0.7370305| 0.839348|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colOrderStats(X, rows, cols) | 1.054849| 1.082326| 1.080919| 1.082295| 1.084837| 1.092398|
|3  |colOrderStats(X[rows, cols]) | 1.138479| 1.139087| 1.145041| 1.139500| 1.149704| 1.205847|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X, cols, rows)() and rowOrderStats(X[cols, rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats_X_S            | 0.614765| 0.6499925| 0.6543250| 0.6516560| 0.6559860| 0.707571|
|2  |rowOrderStats(X, cols, rows) | 0.657970| 0.6959370| 0.6988960| 0.6977140| 0.7017165| 0.739645|
|3  |rowOrderStats(X[cols, rows]) | 0.709886| 0.7279880| 0.7346902| 0.7307905| 0.7408965| 0.782655|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats(X, cols, rows) | 1.070279| 1.070685| 1.068118| 1.070678| 1.069713| 1.045330|
|3  |rowOrderStats(X[cols, rows]) | 1.154727| 1.119995| 1.122821| 1.121436| 1.129439| 1.106115|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X, rows, cols)() and colOrderStats(X[rows, cols])() on integer+100x1000 data  as well as rowOrderStats_X_S(), rowOrderStats(X, cols, rows)() and rowOrderStats(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,integer,100x1000,benchmark.png)
![](figures/rowOrderStats_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |     min|       lq|     mean|  median|      uq|     max|
|:--|:-----------------|-------:|--------:|--------:|-------:|-------:|-------:|
|1  |colOrderStats_X_S | 600.306| 634.0615| 637.5448| 635.844| 641.061| 696.065|
|2  |rowOrderStats_X_S | 614.765| 649.9925| 654.3250| 651.656| 655.986| 707.571|


|   |expr              |      min|       lq|    mean|   median|       uq|     max|
|:--|:-----------------|--------:|--------:|-------:|--------:|--------:|-------:|
|1  |colOrderStats_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.00000|
|2  |rowOrderStats_X_S | 1.024086| 1.025125| 1.02632| 1.024868| 1.023282| 1.01653|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3187384 170.3    4823098 257.6  4823098 257.6
Vcells 5958634  45.5   18742341 143.0 61159414 466.7
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X, rows, cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows, cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3187377 170.3    4823098 257.6  4823098 257.6
Vcells 6008716  45.9   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X, cols, rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols, rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X, rows, cols)() and colOrderStats(X[rows, cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats_X_S            | 0.521270| 0.5369500| 0.5472350| 0.5387075| 0.5439645| 1.022012|
|2  |colOrderStats(X, rows, cols) | 0.569113| 0.5874555| 0.5989791| 0.5887410| 0.6024675| 1.147248|
|3  |colOrderStats(X[rows, cols]) | 0.596623| 0.6150235| 0.6202581| 0.6166250| 0.6241940| 0.707090|


|   |expr                         |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colOrderStats(X, rows, cols) | 1.091782| 1.094060| 1.094556| 1.092877| 1.107549| 1.1225387|
|3  |colOrderStats(X[rows, cols]) | 1.144557| 1.145402| 1.133440| 1.144638| 1.147490| 0.6918608|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X, cols, rows)() and rowOrderStats(X[cols, rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats_X_S            | 0.534378| 0.5689590| 0.5788366| 0.5731660| 0.5879430| 0.649004|
|2  |rowOrderStats(X, cols, rows) | 0.569600| 0.6066095| 0.6151464| 0.6086560| 0.6262245| 0.682606|
|3  |rowOrderStats(X[cols, rows]) | 0.613618| 0.6514045| 0.6639659| 0.6580415| 0.6762935| 0.731628|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats(X, cols, rows) | 1.065912| 1.066174| 1.062729| 1.061919| 1.065111| 1.051775|
|3  |rowOrderStats(X[cols, rows]) | 1.148284| 1.144906| 1.147069| 1.148082| 1.150270| 1.127309|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X, rows, cols)() and colOrderStats(X[rows, cols])() on integer+1000x100 data  as well as rowOrderStats_X_S(), rowOrderStats(X, cols, rows)() and rowOrderStats(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,integer,1000x100,benchmark.png)
![](figures/rowOrderStats_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |     min|      lq|     mean|   median|       uq|      max|
|:--|:-----------------|-------:|-------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S | 521.270| 536.950| 547.2350| 538.7075| 543.9645| 1022.012|
|2  |rowOrderStats_X_S | 534.378| 568.959| 578.8366| 573.1660| 587.9430|  649.004|


|   |expr              |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats_X_S | 1.025146| 1.059613| 1.057748| 1.063965| 1.080848| 0.6350258|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,integer,1000x100,benchmark.png)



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
Ncells 3187608 170.3    4823098 257.6  4823098 257.6
Vcells 6049777  46.2   18742341 143.0 61159414 466.7
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X, rows, cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows, cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3187592 170.3    4823098 257.6  4823098 257.6
Vcells 6049944  46.2   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X, cols, rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols, rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X, rows, cols)() and colOrderStats(X[rows, cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats_X_S            | 0.002472| 0.0025385| 0.0031299| 0.0025945| 0.0027950| 0.039632|
|2  |colOrderStats(X, rows, cols) | 0.002732| 0.0028275| 0.0030080| 0.0028935| 0.0030745| 0.006783|
|3  |colOrderStats(X[rows, cols]) | 0.003360| 0.0037170| 0.0041273| 0.0038610| 0.0039950| 0.014106|


|   |expr                         |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colOrderStats_X_S            | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colOrderStats(X, rows, cols) | 1.105178| 1.113847| 0.9610472| 1.115244| 1.100000| 0.1711496|
|3  |colOrderStats(X[rows, cols]) | 1.359223| 1.464250| 1.3186387| 1.488148| 1.429338| 0.3559245|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X, cols, rows)() and rowOrderStats(X[cols, rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats_X_S            | 0.002383| 0.0024655| 0.0026250| 0.0025295| 0.0027405| 0.005147|
|2  |rowOrderStats(X, cols, rows) | 0.002620| 0.0027140| 0.0032162| 0.0027905| 0.0029600| 0.037974|
|3  |rowOrderStats(X[cols, rows]) | 0.003194| 0.0035610| 0.0037542| 0.0036530| 0.0037975| 0.010609|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats(X, cols, rows) | 1.099455| 1.100791| 1.225215| 1.103182| 1.080095| 7.377890|
|3  |rowOrderStats(X[cols, rows]) | 1.340327| 1.444332| 1.430164| 1.444159| 1.385696| 2.061201|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X, rows, cols)() and colOrderStats(X[rows, cols])() on double+10x10 data  as well as rowOrderStats_X_S(), rowOrderStats(X, cols, rows)() and rowOrderStats(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,double,10x10,benchmark.png)
![](figures/rowOrderStats_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |   min|     lq|    mean| median|     uq|    max|
|:--|:-----------------|-----:|------:|-------:|------:|------:|------:|
|2  |rowOrderStats_X_S | 2.383| 2.4655| 2.62500| 2.5295| 2.7405|  5.147|
|1  |colOrderStats_X_S | 2.472| 2.5385| 3.12994| 2.5945| 2.7950| 39.632|


|   |expr              |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowOrderStats_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colOrderStats_X_S | 1.037348| 1.029609| 1.192358| 1.025697| 1.019887| 7.700019|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3187807 170.3    4823098 257.6  4823098 257.6
Vcells 6055721  46.3   18742341 143.0 61159414 466.7
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X, rows, cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows, cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3187800 170.3    4823098 257.6  4823098 257.6
Vcells 6065803  46.3   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X, cols, rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols, rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X, rows, cols)() and colOrderStats(X[rows, cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats_X_S            | 0.091656| 0.0948420| 0.0971813| 0.0972585| 0.0977010| 0.114296|
|2  |colOrderStats(X, rows, cols) | 0.096959| 0.1004175| 0.1032447| 0.1030175| 0.1035155| 0.136041|
|3  |colOrderStats(X[rows, cols]) | 0.110548| 0.1147200| 0.1176613| 0.1175990| 0.1181050| 0.178576|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colOrderStats(X, rows, cols) | 1.057858| 1.058787| 1.062392| 1.059213| 1.059513| 1.190252|
|3  |colOrderStats(X[rows, cols]) | 1.206119| 1.209591| 1.210740| 1.209138| 1.208841| 1.562399|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X, cols, rows)() and rowOrderStats(X[cols, rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowOrderStats_X_S            | 0.094223| 0.0979145| 0.1022150| 0.098659| 0.1018525| 0.144317|
|2  |rowOrderStats(X, cols, rows) | 0.099465| 0.1025970| 0.1078506| 0.103393| 0.1066655| 0.176399|
|3  |rowOrderStats(X[cols, rows]) | 0.104521| 0.1078990| 0.1149344| 0.109548| 0.1155625| 0.162952|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats(X, cols, rows) | 1.055634| 1.047822| 1.055135| 1.047983| 1.047255| 1.222302|
|3  |rowOrderStats(X[cols, rows]) | 1.109294| 1.101972| 1.124437| 1.110370| 1.134606| 1.129126|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X, rows, cols)() and colOrderStats(X[rows, cols])() on double+100x100 data  as well as rowOrderStats_X_S(), rowOrderStats(X, cols, rows)() and rowOrderStats(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,double,100x100,benchmark.png)
![](figures/rowOrderStats_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |    min|      lq|      mean|  median|       uq|     max|
|:--|:-----------------|------:|-------:|---------:|-------:|--------:|-------:|
|1  |colOrderStats_X_S | 91.656| 94.8420|  97.18134| 97.2585|  97.7010| 114.296|
|2  |rowOrderStats_X_S | 94.223| 97.9145| 102.21503| 98.6590| 101.8525| 144.317|


|   |expr              |      min|       lq|     mean| median|       uq|     max|
|:--|:-----------------|--------:|--------:|--------:|------:|--------:|-------:|
|1  |colOrderStats_X_S | 1.000000| 1.000000| 1.000000| 1.0000| 1.000000| 1.00000|
|2  |rowOrderStats_X_S | 1.028007| 1.032396| 1.051797| 1.0144| 1.042492| 1.26266|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3188017 170.3    4823098 257.6  4823098 257.6
Vcells 6057234  46.3   18742341 143.0 61159414 466.7
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X, rows, cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows, cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3188010 170.3    4823098 257.6  4823098 257.6
Vcells 6067316  46.3   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X, cols, rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols, rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X, rows, cols)() and colOrderStats(X[rows, cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|   median|       uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S            | 0.101212| 0.1023030| 0.1038127| 0.102857| 0.105429| 0.114598|
|2  |colOrderStats(X, rows, cols) | 0.107479| 0.1083625| 0.1104128| 0.108981| 0.109561| 0.166487|
|3  |colOrderStats(X[rows, cols]) | 0.120878| 0.1217930| 0.1237655| 0.122402| 0.123630| 0.139860|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colOrderStats(X, rows, cols) | 1.061919| 1.059231| 1.063577| 1.059539| 1.039192| 1.452792|
|3  |colOrderStats(X[rows, cols]) | 1.194305| 1.190513| 1.192200| 1.190021| 1.172637| 1.220440|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X, cols, rows)() and rowOrderStats(X[cols, rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats_X_S            | 0.103465| 0.1045695| 0.1067949| 0.1052685| 0.1075580| 0.146706|
|2  |rowOrderStats(X, cols, rows) | 0.108019| 0.1092070| 0.1105006| 0.1098445| 0.1114845| 0.122174|
|3  |rowOrderStats(X[cols, rows]) | 0.114877| 0.1159190| 0.1180828| 0.1165165| 0.1176060| 0.139712|


|   |expr                         |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowOrderStats_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats(X, cols, rows) | 1.044015| 1.044348| 1.034699| 1.043470| 1.036506| 0.8327812|
|3  |rowOrderStats(X[cols, rows]) | 1.110298| 1.108535| 1.105696| 1.106851| 1.093419| 0.9523264|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X, rows, cols)() and colOrderStats(X[rows, cols])() on double+1000x10 data  as well as rowOrderStats_X_S(), rowOrderStats(X, cols, rows)() and rowOrderStats(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,double,1000x10,benchmark.png)
![](figures/rowOrderStats_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |     min|       lq|     mean|   median|      uq|     max|
|:--|:-----------------|-------:|--------:|--------:|--------:|-------:|-------:|
|1  |colOrderStats_X_S | 101.212| 102.3030| 103.8127| 102.8570| 105.429| 114.598|
|2  |rowOrderStats_X_S | 103.465| 104.5695| 106.7949| 105.2685| 107.558| 146.706|


|   |expr              |     min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats_X_S | 1.02226| 1.022155| 1.028727| 1.023445| 1.020194| 1.280179|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3188223 170.3    4823098 257.6  4823098 257.6
Vcells 6057371  46.3   18742341 143.0 61159414 466.7
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X, rows, cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows, cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3188216 170.3    4823098 257.6  4823098 257.6
Vcells 6067453  46.3   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X, cols, rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols, rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X, rows, cols)() and colOrderStats(X[rows, cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats_X_S            | 0.077997| 0.0802950| 0.0829033| 0.0819575| 0.0837835| 0.117310|
|2  |colOrderStats(X, rows, cols) | 0.083887| 0.0871065| 0.0893677| 0.0881545| 0.0908520| 0.111286|
|3  |colOrderStats(X[rows, cols]) | 0.089497| 0.0921665| 0.0942758| 0.0930690| 0.0955115| 0.112783|


|   |expr                         |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colOrderStats(X, rows, cols) | 1.075516| 1.084831| 1.077975| 1.075612| 1.084366| 0.9486489|
|3  |colOrderStats(X[rows, cols]) | 1.147442| 1.147849| 1.137178| 1.135576| 1.139980| 0.9614099|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X, cols, rows)() and rowOrderStats(X[cols, rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|        lq|      mean|    median|       uq|     max|
|:--|:----------------------------|--------:|---------:|---------:|---------:|--------:|-------:|
|1  |rowOrderStats_X_S            | 0.084154| 0.0854270| 0.0869535| 0.0864070| 0.087227| 0.12013|
|2  |rowOrderStats(X, cols, rows) | 0.091206| 0.0926560| 0.0936184| 0.0931115| 0.093583| 0.10688|
|3  |rowOrderStats(X[cols, rows]) | 0.095375| 0.0963435| 0.0975709| 0.0970820| 0.097501| 0.11662|


|   |expr                         |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowOrderStats_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats(X, cols, rows) | 1.083799| 1.084622| 1.076648| 1.077592| 1.072867| 0.8897028|
|3  |rowOrderStats(X[cols, rows]) | 1.133339| 1.127787| 1.122104| 1.123543| 1.117785| 0.9707817|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X, rows, cols)() and colOrderStats(X[rows, cols])() on double+10x1000 data  as well as rowOrderStats_X_S(), rowOrderStats(X, cols, rows)() and rowOrderStats(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,double,10x1000,benchmark.png)
![](figures/rowOrderStats_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |    min|     lq|     mean|  median|      uq|    max|
|:--|:-----------------|------:|------:|--------:|-------:|-------:|------:|
|1  |colOrderStats_X_S | 77.997| 80.295| 82.90328| 81.9575| 83.7835| 117.31|
|2  |rowOrderStats_X_S | 84.154| 85.427| 86.95352| 86.4070| 87.2270| 120.13|


|   |expr              |      min|       lq|     mean|  median|     uq|      max|
|:--|:-----------------|--------:|--------:|--------:|-------:|------:|--------:|
|1  |colOrderStats_X_S | 1.000000| 1.000000| 1.000000| 1.00000| 1.0000| 1.000000|
|2  |rowOrderStats_X_S | 1.078939| 1.063914| 1.048855| 1.05429| 1.0411| 1.024039|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3188422 170.3    4823098 257.6  4823098 257.6
Vcells 6102942  46.6   18742341 143.0 61159414 466.7
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X, rows, cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows, cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3188415 170.3    4823098 257.6  4823098 257.6
Vcells 6203024  47.4   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X, cols, rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols, rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X, rows, cols)() and colOrderStats(X[rows, cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|       lq|      mean|   median|        uq|      max|
|:--|:----------------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colOrderStats_X_S            | 0.933922| 0.961594| 0.9697017| 0.964558| 0.9745155| 1.013605|
|2  |colOrderStats(X, rows, cols) | 0.986694| 1.013216| 1.0220802| 1.015276| 1.0276975| 1.163115|
|3  |colOrderStats(X[rows, cols]) | 1.068690| 1.144326| 1.1666404| 1.149347| 1.1583135| 2.248520|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colOrderStats(X, rows, cols) | 1.056506| 1.053683| 1.054015| 1.052582| 1.054573| 1.147503|
|3  |colOrderStats(X[rows, cols]) | 1.144303| 1.190030| 1.203092| 1.191580| 1.188605| 2.218339|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X, cols, rows)() and rowOrderStats(X[cols, rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|       lq|      mean|   median|        uq|      max|
|:--|:----------------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowOrderStats_X_S            | 0.941419| 0.968243| 0.9772143| 0.970873| 0.9849065| 1.034330|
|2  |rowOrderStats(X, cols, rows) | 1.000300| 1.031914| 1.0356759| 1.034757| 1.0425515| 1.094088|
|3  |rowOrderStats(X[cols, rows]) | 1.025258| 1.055850| 1.0621331| 1.059279| 1.0667230| 1.181101|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats(X, cols, rows) | 1.062545| 1.065759| 1.059825| 1.065801| 1.058528| 1.057775|
|3  |rowOrderStats(X[cols, rows]) | 1.089056| 1.090480| 1.086899| 1.091058| 1.083070| 1.141900|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X, rows, cols)() and colOrderStats(X[rows, cols])() on double+100x1000 data  as well as rowOrderStats_X_S(), rowOrderStats(X, cols, rows)() and rowOrderStats(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,double,100x1000,benchmark.png)
![](figures/rowOrderStats_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |     min|      lq|     mean|  median|       uq|      max|
|:--|:-----------------|-------:|-------:|--------:|-------:|--------:|--------:|
|1  |colOrderStats_X_S | 933.922| 961.594| 969.7017| 964.558| 974.5155| 1013.605|
|2  |rowOrderStats_X_S | 941.419| 968.243| 977.2143| 970.873| 984.9065| 1034.330|


|   |expr              |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats_X_S | 1.008027| 1.006915| 1.007747| 1.006547| 1.010663| 1.020447|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3188634 170.3    4823098 257.6  4823098 257.6
Vcells 6103085  46.6   18742341 143.0 61159414 466.7
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats_X_S = colOrderStats(X_S, which = which, na.rm = FALSE), 
+     `colOrderStats(X, rows, cols)` = colOrderStats(X, rows = rows, cols = cols, which = which, na.rm = FALSE), 
+     `colOrderStats(X[rows, cols])` = colOrderStats(X[rows, cols], which = which, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3188627 170.3    4823098 257.6  4823098 257.6
Vcells 6203167  47.4   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowOrderStats_X_S = rowOrderStats(X_S, which = which, na.rm = FALSE), 
+     `rowOrderStats(X, cols, rows)` = rowOrderStats(X, rows = cols, cols = rows, which = which, na.rm = FALSE), 
+     `rowOrderStats(X[cols, rows])` = rowOrderStats(X[cols, rows], which = which, na.rm = FALSE), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats_X_S(), colOrderStats(X, rows, cols)() and colOrderStats(X[rows, cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats_X_S            | 0.858156| 0.885657| 0.9051171| 0.8991475| 0.9140685| 1.305978|
|2  |colOrderStats(X, rows, cols) | 0.909937| 0.935122| 0.9471918| 0.9381565| 0.9580215| 1.018627|
|3  |colOrderStats(X[rows, cols]) | 0.922084| 0.971954| 0.9878842| 0.9820620| 1.0016875| 1.080420|


|   |expr                         |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colOrderStats(X, rows, cols) | 1.060340| 1.055851| 1.046485| 1.043384| 1.048085| 0.7799726|
|3  |colOrderStats(X[rows, cols]) | 1.074495| 1.097438| 1.091444| 1.092215| 1.095856| 0.8272881|
_Table: Benchmarking of rowOrderStats_X_S(), rowOrderStats(X, cols, rows)() and rowOrderStats(X[cols, rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                         |      min|       lq|      mean|    median|       uq|      max|
|:--|:----------------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |rowOrderStats_X_S            | 0.863174| 0.911373| 0.9156129| 0.9129625| 0.916752| 0.956174|
|2  |rowOrderStats(X, cols, rows) | 0.919449| 0.967299| 0.9719380| 0.9689490| 0.980113| 1.026218|
|3  |rowOrderStats(X[cols, rows]) | 0.951827| 1.004380| 1.0141589| 1.0087380| 1.022663| 1.124685|


|   |expr                         |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats(X, cols, rows) | 1.065195| 1.061365| 1.061516| 1.061324| 1.069115| 1.073254|
|3  |rowOrderStats(X[cols, rows]) | 1.102706| 1.102051| 1.107628| 1.104906| 1.115528| 1.176235|
_Figure: Benchmarking of colOrderStats_X_S(), colOrderStats(X, rows, cols)() and colOrderStats(X[rows, cols])() on double+1000x100 data  as well as rowOrderStats_X_S(), rowOrderStats(X, cols, rows)() and rowOrderStats(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats_X_S,double,1000x100,benchmark.png)
![](figures/rowOrderStats_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr              |     min|      lq|     mean|   median|       uq|      max|
|:--|:-----------------|-------:|-------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats_X_S | 858.156| 885.657| 905.1171| 899.1475| 914.0685| 1305.978|
|2  |rowOrderStats_X_S | 863.174| 911.373| 915.6129| 912.9625| 916.7520|  956.174|


|   |expr              |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats_X_S | 1.005847| 1.029036| 1.011596| 1.015365| 1.002936| 0.7321517|
_Figure: Benchmarking of colOrderStats_X_S() and rowOrderStats_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_X_S_vs_rowOrderStats_X_S,double,1000x100,benchmark.png)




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
Total processing time was 25.74 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowOrderStats_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2019-09-10 15:10:12 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>




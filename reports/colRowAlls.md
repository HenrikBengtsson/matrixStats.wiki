





[matrixStats]: Benchmark report

---------------------------------------



# colAlls() and rowAlls() benchmarks

This report benchmark the performance of colAlls() and rowAlls() against alternative methods.

## Alternative methods

* apply() + all()
* colSums() == n or rowSums() == n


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
> data <- rmatrices(mode = "logical")
```

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609472 32.6    1168576 62.5  1168576  62.5
Vcells 820783  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colAlls = colAlls(X), `apply+all` = apply(X, 
+     MARGIN = 2, FUN = all), `colSums==n` = (colSums(X) == nrow(X)), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 607860 32.5    1168576 62.5  1168576  62.5
Vcells 816346  6.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `apply+all` = apply(X, 
+     MARGIN = 1, FUN = all), `rowSums==n` = (rowSums(X) == ncol(X)), 
+     unit = "ms")
```

_Table: Benchmarking of colAlls(), apply+all() and colSums==n() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAlls    | 0.007939| 0.0087380| 0.0115186| 0.0096380| 0.0100790| 0.211464|
|3  |colSums==n | 0.017181| 0.0184210| 0.0205871| 0.0194215| 0.0199390| 0.128648|
|2  |apply+all  | 0.087276| 0.0896225| 0.0916167| 0.0904250| 0.0917525| 0.156106|


|   |expr       |       min|        lq|     mean|   median|       uq|       max|
|:--|:----------|---------:|---------:|--------:|--------:|--------:|---------:|
|1  |colAlls    |  1.000000|  1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |colSums==n |  2.164127|  2.108148| 1.787287| 2.015096| 1.978272| 0.6083683|
|2  |apply+all  | 10.993324| 10.256638| 7.953792| 9.382133| 9.103334| 0.7382155|
_Table: Benchmarking of rowAlls(), apply+all() and rowSums==n() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAlls    | 0.008556| 0.0096880| 0.0124566| 0.0103575| 0.0107315| 0.220438|
|3  |rowSums==n | 0.015787| 0.0170265| 0.0184383| 0.0180085| 0.0186605| 0.061986|
|2  |apply+all  | 0.086967| 0.0890595| 0.0913092| 0.0902995| 0.0919520| 0.149890|


|   |expr       |       min|       lq|     mean|   median|       uq|       max|
|:--|:----------|---------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAlls    |  1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |rowSums==n |  1.845138| 1.757483| 1.480210| 1.738692| 1.738853| 0.2811947|
|2  |apply+all  | 10.164446| 9.192764| 7.330219| 8.718272| 8.568420| 0.6799644|
_Figure: Benchmarking of colAlls(), apply+all() and colSums==n() on 10x10 data  as well as rowAlls(), apply+all() and rowSums==n() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,10x10,benchmark.png)
![](figures/rowAlls,10x10,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |   min|    lq|     mean|  median|      uq|     max|
|:-------|-----:|-----:|--------:|-------:|-------:|-------:|
|colAlls | 7.939| 8.738| 11.51862|  9.6380| 10.0790| 211.464|
|rowAlls | 8.556| 9.688| 12.45655| 10.3575| 10.7315| 220.438|


|expr    |      min|      lq|     mean|   median|       uq|      max|
|:-------|--------:|-------:|--------:|--------:|--------:|--------:|
|colAlls | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowAlls | 1.077718| 1.10872| 1.081427| 1.074652| 1.064739| 1.042437|
_Figure: Benchmarking of colAlls() and rowAlls() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 608764 32.6    1168576 62.5  1168576  62.5
Vcells 819037  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colAlls = colAlls(X), `apply+all` = apply(X, 
+     MARGIN = 2, FUN = all), `colSums==n` = (colSums(X) == nrow(X)), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 608758 32.6    1168576 62.5  1168576  62.5
Vcells 824080  6.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `apply+all` = apply(X, 
+     MARGIN = 1, FUN = all), `rowSums==n` = (rowSums(X) == ncol(X)), 
+     unit = "ms")
```

_Table: Benchmarking of colAlls(), apply+all() and colSums==n() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAlls    | 0.010882| 0.0117605| 0.0131868| 0.0127115| 0.0136460| 0.053060|
|3  |colSums==n | 0.114753| 0.1174475| 0.1199434| 0.1193175| 0.1222135| 0.137625|
|2  |apply+all  | 0.890675| 0.9007390| 0.9078302| 0.9061820| 0.9122325| 1.014580|


|   |expr       |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAlls    |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums==n | 10.54521|  9.986608|  9.095696|  9.386579|  8.955994|  2.593762|
|2  |apply+all  | 81.84847| 76.590196| 68.843703| 71.288361| 66.849810| 19.121372|
_Table: Benchmarking of rowAlls(), apply+all() and rowSums==n() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowAlls    | 0.049622| 0.0507905| 0.0520142| 0.0515180| 0.052245| 0.080580|
|3  |rowSums==n | 0.122545| 0.1237925| 0.1254615| 0.1252965| 0.126057| 0.138037|
|2  |apply+all  | 0.898337| 0.9059860| 0.9131667| 0.9111015| 0.915437| 1.049602|


|   |expr       |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowAlls    |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowSums==n |  2.46957|  2.437316|  2.412065|  2.432092|  2.412805|  1.713043|
|2  |apply+all  | 18.10360| 17.837706| 17.556121| 17.685110| 17.522002| 13.025590|
_Figure: Benchmarking of colAlls(), apply+all() and colSums==n() on 100x100 data  as well as rowAlls(), apply+all() and rowSums==n() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,100x100,benchmark.png)
![](figures/rowAlls,100x100,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |    min|      lq|     mean|  median|     uq|   max|
|:-------|------:|-------:|--------:|-------:|------:|-----:|
|colAlls | 10.882| 11.7605| 13.18683| 12.7115| 13.646| 53.06|
|rowAlls | 49.622| 50.7905| 52.01415| 51.5180| 52.245| 80.58|


|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colAlls | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowAlls | 4.560007| 4.318736| 3.944401| 4.052866| 3.828594| 1.518658|
_Figure: Benchmarking of colAlls() and rowAlls() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 608787 32.6    1168576 62.5  1168576  62.5
Vcells 819249  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colAlls = colAlls(X), `apply+all` = apply(X, 
+     MARGIN = 2, FUN = all), `colSums==n` = (colSums(X) == nrow(X)), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 608790 32.6    1168576 62.5  1168576  62.5
Vcells 824307  6.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `apply+all` = apply(X, 
+     MARGIN = 1, FUN = all), `rowSums==n` = (rowSums(X) == ncol(X)), 
+     unit = "ms")
```

_Table: Benchmarking of colAlls(), apply+all() and colSums==n() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAlls    | 0.008056| 0.0090945| 0.0101977| 0.0098865| 0.0104965| 0.038544|
|3  |colSums==n | 0.110214| 0.1124255| 0.1310509| 0.1242685| 0.1512120| 0.192520|
|2  |apply+all  | 0.533037| 0.5375670| 0.5425276| 0.5394690| 0.5453225| 0.616617|


|   |expr       |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAlls    |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.000000|
|3  |colSums==n | 13.68098| 12.36192| 12.85100| 12.56951| 14.40594|  4.994811|
|2  |apply+all  | 66.16646| 59.10902| 53.20087| 54.56623| 51.95279| 15.997743|
_Table: Benchmarking of rowAlls(), apply+all() and rowSums==n() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAlls    | 0.053586| 0.0545345| 0.0568347| 0.0555385| 0.0570535| 0.087514|
|3  |rowSums==n | 0.121729| 0.1230810| 0.1250144| 0.1242085| 0.1248470| 0.149681|
|2  |apply+all  | 0.545633| 0.5631360| 0.5687813| 0.5669280| 0.5735025| 0.634593|


|   |expr       |       min|        lq|      mean|   median|        uq|      max|
|:--|:----------|---------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowAlls    |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000| 1.000000|
|3  |rowSums==n |  2.271657|  2.256938|  2.199614|  2.23644|  2.188244| 1.710366|
|2  |apply+all  | 10.182380| 10.326234| 10.007639| 10.20784| 10.052013| 7.251331|
_Figure: Benchmarking of colAlls(), apply+all() and colSums==n() on 1000x10 data  as well as rowAlls(), apply+all() and rowSums==n() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,1000x10,benchmark.png)
![](figures/rowAlls,1000x10,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |    min|      lq|     mean|  median|      uq|    max|
|:-------|------:|-------:|--------:|-------:|-------:|------:|
|colAlls |  8.056|  9.0945| 10.19772|  9.8865| 10.4965| 38.544|
|rowAlls | 53.586| 54.5345| 56.83471| 55.5385| 57.0535| 87.514|


|expr    |      min|       lq|     mean|  median|       uq|      max|
|:-------|--------:|--------:|--------:|-------:|--------:|--------:|
|colAlls | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|rowAlls | 6.651688| 5.996426| 5.573276| 5.61761| 5.435479| 2.270496|
_Figure: Benchmarking of colAlls() and rowAlls() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 608835 32.6    1168576 62.5  1168576  62.5
Vcells 819887  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colAlls = colAlls(X), `apply+all` = apply(X, 
+     MARGIN = 2, FUN = all), `colSums==n` = (colSums(X) == nrow(X)), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 608829 32.6    1168576 62.5  1168576  62.5
Vcells 824930  6.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `apply+all` = apply(X, 
+     MARGIN = 1, FUN = all), `rowSums==n` = (rowSums(X) == ncol(X)), 
+     unit = "ms")
```

_Table: Benchmarking of colAlls(), apply+all() and colSums==n() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colAlls    | 0.040291| 0.0420325| 0.0453044| 0.043710| 0.0463965| 0.072677|
|3  |colSums==n | 0.132863| 0.1358710| 0.1390362| 0.137463| 0.1404300| 0.162378|
|2  |apply+all  | 4.049956| 4.1688380| 4.3712662| 4.237413| 4.4015070| 7.433769|


|   |expr       |        min|        lq|      mean|    median|        uq|        max|
|:--|:----------|----------:|---------:|---------:|---------:|---------:|----------:|
|1  |colAlls    |   1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|3  |colSums==n |   3.297585|  3.232522|  3.068933|  3.144887|  3.026737|   2.234242|
|2  |apply+all  | 100.517634| 99.181300| 96.486572| 96.943789| 94.867221| 102.285028|
_Table: Benchmarking of rowAlls(), apply+all() and rowSums==n() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowAlls    | 0.082714| 0.085016| 0.0890238| 0.087189| 0.0896945| 0.127396|
|3  |rowSums==n | 0.141738| 0.143943| 0.1468454| 0.145501| 0.1482045| 0.176501|
|2  |apply+all  | 4.067173| 4.161566| 4.3480475| 4.237758| 4.3644905| 7.438287|


|   |expr       |       min|        lq|      mean|   median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|--------:|---------:|---------:|
|1  |rowAlls    |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|
|3  |rowSums==n |  1.713591|  1.693128|  1.649506|  1.66880|  1.652325|  1.385452|
|2  |apply+all  | 49.171519| 48.950380| 48.841378| 48.60427| 48.659511| 58.387132|
_Figure: Benchmarking of colAlls(), apply+all() and colSums==n() on 10x1000 data  as well as rowAlls(), apply+all() and rowSums==n() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,10x1000,benchmark.png)
![](figures/rowAlls,10x1000,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |    min|      lq|     mean| median|      uq|     max|
|:-------|------:|-------:|--------:|------:|-------:|-------:|
|colAlls | 40.291| 42.0325| 45.30440| 43.710| 46.3965|  72.677|
|rowAlls | 82.714| 85.0160| 89.02385| 87.189| 89.6945| 127.396|


|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colAlls | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowAlls | 2.052915| 2.022625| 1.965016| 1.994715| 1.933217| 1.752907|
_Figure: Benchmarking of colAlls() and rowAlls() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 608869 32.6    1168576 62.5  1168576  62.5
Vcells 820279  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colAlls = colAlls(X), `apply+all` = apply(X, 
+     MARGIN = 2, FUN = all), `colSums==n` = (colSums(X) == nrow(X)), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 608863 32.6    1168576 62.5  1168576  62.5
Vcells 870322  6.7    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `apply+all` = apply(X, 
+     MARGIN = 1, FUN = all), `rowSums==n` = (rowSums(X) == ncol(X)), 
+     unit = "ms")
```

_Table: Benchmarking of colAlls(), apply+all() and colSums==n() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|        uq|       max|
|:--|:----------|--------:|---------:|---------:|--------:|---------:|---------:|
|1  |colAlls    | 0.038604| 0.0402085| 0.0488399| 0.046558| 0.0539775|  0.090884|
|3  |colSums==n | 1.002248| 1.0135700| 1.0247685| 1.022147| 1.0327785|  1.076070|
|2  |apply+all  | 8.441553| 8.5488370| 9.1194947| 8.593560| 8.6620460| 14.399284|


|   |expr       |       min|        lq|      mean|    median|       uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|--------:|---------:|
|1  |colAlls    |   1.00000|   1.00000|   1.00000|   1.00000|   1.0000|   1.00000|
|3  |colSums==n |  25.96228|  25.20785|  20.98219|  21.95428|  19.1335|  11.84004|
|2  |apply+all  | 218.67042| 212.61268| 186.72218| 184.57752| 160.4751| 158.43585|
_Table: Benchmarking of rowAlls(), apply+all() and rowSums==n() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAlls    | 0.409491| 0.4136075| 0.4230957| 0.4179645| 0.4271095|  0.46215|
|3  |rowSums==n | 1.079010| 1.0813610| 1.0929353| 1.0890860| 1.0995540|  1.15045|
|2  |apply+all  | 8.488459| 8.6050140| 9.1551974| 8.6518025| 8.7258050| 14.68200|


|   |expr       |       min|        lq|      mean|   median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|--------:|---------:|---------:|
|1  |rowAlls    |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|
|3  |rowSums==n |  2.635003|  2.614462|  2.583187|  2.60569|  2.574408|  2.489343|
|2  |apply+all  | 20.729293| 20.804782| 21.638598| 20.69985| 20.429901| 31.768900|
_Figure: Benchmarking of colAlls(), apply+all() and colSums==n() on 100x1000 data  as well as rowAlls(), apply+all() and rowSums==n() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,100x1000,benchmark.png)
![](figures/rowAlls,100x1000,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|       lq|      mean|   median|       uq|     max|
|:-------|-------:|--------:|---------:|--------:|--------:|-------:|
|colAlls |  38.604|  40.2085|  48.83991|  46.5580|  53.9775|  90.884|
|rowAlls | 409.491| 413.6075| 423.09569| 417.9645| 427.1095| 462.150|


|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colAlls |  1.00000|  1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowAlls | 10.60748| 10.28657| 8.662909| 8.977286| 7.912732| 5.085053|
_Figure: Benchmarking of colAlls() and rowAlls() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 608905 32.6    1168576 62.5  1168576  62.5
Vcells 820812  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colAlls = colAlls(X), `apply+all` = apply(X, 
+     MARGIN = 2, FUN = all), `colSums==n` = (colSums(X) == nrow(X)), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 608899 32.6    1168576 62.5  1168576  62.5
Vcells 870855  6.7    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowAlls = rowAlls(X), `apply+all` = apply(X, 
+     MARGIN = 1, FUN = all), `rowSums==n` = (rowSums(X) == ncol(X)), 
+     unit = "ms")
```

_Table: Benchmarking of colAlls(), apply+all() and colSums==n() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|       uq|      max|
|:--|:----------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |colAlls    | 0.011162| 0.012560| 0.0172732| 0.0142020| 0.019225| 0.044183|
|3  |colSums==n | 0.965794| 0.979630| 1.0126025| 0.9967455| 1.037967| 1.269545|
|2  |apply+all  | 4.902765| 4.943756| 5.3318895| 4.9618385| 5.016038| 8.562309|


|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAlls    |   1.00000|   1.00000|   1.00000|   1.00000|   1.00000|   1.00000|
|3  |colSums==n |  86.52517|  77.99602|  58.62262|  70.18346|  53.99048|  28.73379|
|2  |apply+all  | 439.23714| 393.61115| 308.67918| 349.37604| 260.91228| 193.79193|
_Table: Benchmarking of rowAlls(), apply+all() and rowSums==n() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|       uq|      max|
|:--|:----------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |rowAlls    | 0.379895| 0.389136| 0.3950432| 0.3936305| 0.399313| 0.431526|
|3  |rowSums==n | 1.069528| 1.072018| 1.0786980| 1.0761220| 1.081862| 1.117040|
|2  |apply+all  | 4.988218| 5.013232| 5.3556304| 5.0308840| 5.054312| 8.667787|


|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowAlls    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowSums==n |  2.815325|  2.754866|  2.730582|  2.733838|  2.709307|  2.588581|
|2  |apply+all  | 13.130518| 12.882982| 13.557074| 12.780727| 12.657521| 20.086361|
_Figure: Benchmarking of colAlls(), apply+all() and colSums==n() on 1000x100 data  as well as rowAlls(), apply+all() and rowSums==n() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls,1000x100,benchmark.png)
![](figures/rowAlls,1000x100,benchmark.png)
_Table: Benchmarking of colAlls() and rowAlls() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|      lq|      mean|   median|      uq|     max|
|:-------|-------:|-------:|---------:|--------:|-------:|-------:|
|colAlls |  11.162|  12.560|  17.27324|  14.2020|  19.225|  44.183|
|rowAlls | 379.895| 389.136| 395.04325| 393.6305| 399.313| 431.526|


|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colAlls |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|rowAlls | 34.03467| 30.98217| 22.87025| 27.71655| 20.77051| 9.766788|
_Figure: Benchmarking of colAlls() and rowAlls() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_vs_rowAlls,1000x100,benchmark.png)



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
 [1] Rcpp_0.12.1      magrittr_1.5     MASS_7.3-44      munsell_0.4.2   
 [5] colorspace_1.2-6 R.cache_0.11.0   stringr_1.0.0    highr_0.5.1     
 [9] plyr_1.8.3       tools_3.2.2      grid_3.2.2       gtable_0.1.2    
[13] digest_0.6.8     R.rsp_0.20.0     reshape2_1.4.1   base64enc_0.1-3 
[17] mime_0.4         labeling_0.3     stringi_1.0-1    scales_0.3.0    
[21] proto_0.3-10    
```
Total processing time was 14.78 secs.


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
Copyright Henrik Bengtsson. Last updated on 2015-10-27 11:29:00 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABI1BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0GBvkHB/gfH+AgIN8hId4iIt0kJNslJdomJtk+PsE/P8BAQL9yco10dIt1dYp2dol9fYJ/f4CAgH+Dg3yVlWqWlmmYmGeZmWacnGOdnWKenmGfn2CgoF+hoV6iol3l5Rrm5hno6Bfy8g3z8wz39wj4+Af5+Qb//wAmJPJOAAAAYXRSTlMAAQMGBwgJCgsMDiUmKD4/QFlaXF1eY2RmaGprbJ+goaWqrK2vsbu8vsTGx8jh5OXm5/Lz+vv/////////////////////////////////////////////////////////hU9TewAAATpJREFUOI29k9daAjEQhYNuUxewgBV7w4KiyFlQFBbsvRdEdt//KZzwLWy2oFf6XyU5J9/MZCaM/TNqNB6Pyt1UJZXOg8inU0qYnsyiw1YyIMtzXCiYtZpZ4KtZX6D+TTos39dton5Xps2GJuo9y3T72rIdrCsDWIoIhgm68mYLPNPBmKtrO8C57eEUyKodQwI4tLyG5gEw3DEs+AJwnoD5ti7lsN/wGxpF5Hodgw6Yft22S4DuGAaB46BBqONXQ3gIKmPgpyQ/i9htJ8nLfPUbHoUy2QhQanr1L89DaTQKZ17DCbDtPjUbp5RfRP2BDkaFbkao3cal2+4Lavei2G7Wt84H5vaDy+83R7RZU5kHaaY1cpVqtWLw1bTE/CQy7tBmhgIyoUyttsZ+b2UydOw5sh6L6V0/zl/xDYw9kI6Afx8rAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>




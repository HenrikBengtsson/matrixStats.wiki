




[matrixStats]: Benchmark report

---------------------------------------



# colMads() and rowMads() benchmarks

This report benchmark the performance of colMads() and rowMads() against alternative methods.

## Alternative methods

* apply() + mad()
* colMads2() and rowMads2()

where `rowMads2()` and `colMads2()` are:

```r
> rowMads2 <- function(x, const = 1.4826, na.rm = FALSE) {
+     mu <- rowMedians(x, na.rm = na.rm)
+     x <- abs(x - mu)
+     mad <- rowMedians(x, na.rm = FALSE)
+     const * mad
+ }
> colMads2 <- function(x, const = 1.4826, na.rm = FALSE) {
+     mu <- colMedians(x, na.rm = na.rm)
+     x <- abs(x - mu)
+     mad <- colMedians(x, na.rm = FALSE)
+     const * mad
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
Ncells 3161135 168.9    4823098 257.6  4823098 257.6
Vcells 6124822  46.8   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3159623 168.8    4823098 257.6  4823098 257.6
Vcells 6120462  46.7   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colMads   | 0.002934| 0.0036980| 0.0050584| 0.0044175| 0.006260| 0.015507|
|2  |colMads2  | 0.004899| 0.0064975| 0.0091841| 0.0078295| 0.010909| 0.065454|
|3  |apply+mad | 0.515421| 0.5597240| 0.5717204| 0.5717865| 0.587855| 0.806196|


|   |expr      |        min|         lq|       mean|     median|        uq|       max|
|:--|:---------|----------:|----------:|----------:|----------:|---------:|---------:|
|1  |colMads   |   1.000000|   1.000000|   1.000000|   1.000000|  1.000000|  1.000000|
|2  |colMads2  |   1.669734|   1.757031|   1.815634|   1.772383|  1.742652|  4.220932|
|3  |apply+mad | 175.671779| 151.358572| 113.025068| 129.436672| 93.906549| 51.989166|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMads   | 0.002860| 0.0034995| 0.0049862| 0.0046715| 0.0062145| 0.016513|
|2  |rowMads2  | 0.005074| 0.0064990| 0.0092945| 0.0075780| 0.0107920| 0.079948|
|3  |apply+mad | 0.516433| 0.5614480| 0.5724799| 0.5739065| 0.5878890| 0.727064|


|   |expr      |        min|         lq|      mean|     median|        uq|       max|
|:--|:---------|----------:|----------:|---------:|----------:|---------:|---------:|
|1  |rowMads   |   1.000000|   1.000000|   1.00000|   1.000000|  1.000000|  1.000000|
|2  |rowMads2  |   1.774126|   1.857122|   1.86406|   1.622177|  1.736584|  4.841519|
|3  |apply+mad | 180.570979| 160.436634| 114.81332| 122.852724| 94.599565| 44.029795|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+10x10 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,10x10,benchmark.png)
![](figures/rowMads,integer,10x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|     uq|    max|
|:--|:-------|-----:|------:|-------:|------:|------:|------:|
|1  |colMads | 2.934| 3.6980| 5.05835| 4.4175| 6.2600| 15.507|
|2  |rowMads | 2.860| 3.4995| 4.98618| 4.6715| 6.2145| 16.513|


|   |expr    |       min|        lq|      mean|   median|        uq|      max|
|:--|:-------|---------:|---------:|---------:|--------:|---------:|--------:|
|1  |colMads | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.000000|
|2  |rowMads | 0.9747785| 0.9463223| 0.9857325| 1.057499| 0.9927316| 1.064874|
_Figure: Benchmarking of colMads() and rowMads() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3158283 168.7    4823098 257.6  4823098 257.6
Vcells 5737234  43.8   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3158277 168.7    4823098 257.6  4823098 257.6
Vcells 5742277  43.9   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|       max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|---------:|
|1  |colMads   | 0.256438| 0.292942| 0.2958448| 0.2954815| 0.3016960|  0.325925|
|2  |colMads2  | 0.305236| 0.348764| 0.3508837| 0.3517310| 0.3577795|  0.390406|
|3  |apply+mad | 5.879219| 6.327396| 6.6483544| 6.4256740| 6.5260275| 13.963534|


|   |expr      |       min|        lq|     mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|--------:|---------:|---------:|--------:|
|1  |colMads   |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|  1.00000|
|2  |colMads2  |  1.190292|  1.190557|  1.18604|  1.190366|  1.185894|  1.19784|
|3  |apply+mad | 22.926474| 21.599486| 22.47244| 21.746451| 21.631137| 42.84278|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|       max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|---------:|
|1  |rowMads   | 0.256871| 0.2909475| 0.2959822| 0.296229| 0.3016935|  0.318392|
|2  |rowMads2  | 0.307048| 0.3487025| 0.3538589| 0.352878| 0.3598685|  0.399701|
|3  |apply+mad | 5.742476| 6.3604095| 6.6652084| 6.416468| 6.5345970| 14.262658|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |rowMads2  |  1.195339|  1.198507|  1.195541|  1.191234|  1.192828|  1.255374|
|3  |apply+mad | 22.355486| 21.861021| 22.518954| 21.660498| 21.659721| 44.795906|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+100x100 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,100x100,benchmark.png)
![](figures/rowMads,integer,100x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMads | 256.438| 292.9420| 295.8448| 295.4815| 301.6960| 325.925|
|2  |rowMads | 256.871| 290.9475| 295.9821| 296.2290| 301.6935| 318.392|


|   |expr    |      min|        lq|     mean|  median|        uq|       max|
|:--|:-------|--------:|---------:|--------:|-------:|---------:|---------:|
|1  |colMads | 1.000000| 1.0000000| 1.000000| 1.00000| 1.0000000| 1.0000000|
|2  |rowMads | 1.001688| 0.9931915| 1.000464| 1.00253| 0.9999917| 0.9768873|
_Figure: Benchmarking of colMads() and rowMads() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3159044 168.8    4823098 257.6  4823098 257.6
Vcells 5741033  43.9   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3159032 168.8    4823098 257.6  4823098 257.6
Vcells 5746066  43.9   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colMads   | 0.201040| 0.2128490| 0.2156688| 0.2151405| 0.218757| 0.240514|
|2  |colMads2  | 0.300824| 0.3210365| 0.3265976| 0.3264445| 0.331985| 0.372292|
|3  |apply+mad | 1.018164| 1.1056235| 1.1327721| 1.1316180| 1.151053| 1.224442|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMads2  | 1.496339| 1.508283| 1.514348| 1.517355| 1.517597| 1.547902|
|3  |apply+mad | 5.064485| 5.194403| 5.252368| 5.259902| 5.261786| 5.090939|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowMads   | 0.191590| 0.215158| 0.2291683| 0.2224755| 0.2363780| 0.350149|
|2  |rowMads2  | 0.298566| 0.340333| 0.3611815| 0.3484355| 0.3697125| 0.581588|
|3  |apply+mad | 1.020949| 1.133595| 1.2118829| 1.1621560| 1.2249485| 1.941990|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads2  | 1.558359| 1.581782| 1.576054| 1.566175| 1.564073| 1.660973|
|3  |apply+mad | 5.328822| 5.268665| 5.288179| 5.223748| 5.182160| 5.546182|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+1000x10 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,1000x10,benchmark.png)
![](figures/rowMads,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|   median|      uq|     max|
|:--|:-------|------:|-------:|--------:|--------:|-------:|-------:|
|1  |colMads | 201.04| 212.849| 215.6688| 215.1405| 218.757| 240.514|
|2  |rowMads | 191.59| 215.158| 229.1683| 222.4755| 236.378| 350.149|


|   |expr    |       min|       lq|     mean|   median|       uq|      max|
|:--|:-------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads | 0.9529944| 1.010848| 1.062593| 1.034094| 1.080551| 1.455836|
_Figure: Benchmarking of colMads() and rowMads() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3159251 168.8    4823098 257.6  4823098 257.6
Vcells 5741467  43.9   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3159245 168.8    4823098 257.6  4823098 257.6
Vcells 5746510  43.9   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|         lq|       mean|     median|         uq|       max|
|:--|:---------|---------:|----------:|----------:|----------:|----------:|---------:|
|1  |colMads   |  0.285071|  0.3003975|  0.3188778|  0.3180290|  0.3335335|  0.398247|
|2  |colMads2  |  0.336668|  0.3915035|  0.4116761|  0.4080805|  0.4314805|  0.524754|
|3  |apply+mad | 55.080527| 57.7232105| 61.9317451| 60.0844695| 66.2468965| 80.466022|


|   |expr      |        min|         lq|       mean|     median|         uq|       max|
|:--|:---------|----------:|----------:|----------:|----------:|----------:|---------:|
|1  |colMads   |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.00000|
|2  |colMads2  |   1.180997|   1.303285|   1.291015|   1.283155|   1.293665|   1.31766|
|3  |apply+mad | 193.216872| 192.156095| 194.217825| 188.927643| 198.621417| 202.05054|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|       mean|     median|        uq|       max|
|:--|:---------|---------:|---------:|----------:|----------:|---------:|---------:|
|1  |rowMads   |  0.259419|  0.303853|  0.3178247|  0.3129070|  0.333227|  0.407511|
|2  |rowMads2  |  0.348730|  0.396282|  0.4177133|  0.4132595|  0.432645|  0.675310|
|3  |apply+mad | 55.515602| 58.216949| 62.1196250| 60.1928395| 66.343114| 77.374975|


|   |expr      |        min|        lq|       mean|    median|         uq|        max|
|:--|:---------|----------:|---------:|----------:|---------:|----------:|----------:|
|1  |rowMads   |   1.000000|   1.00000|   1.000000|   1.00000|   1.000000|   1.000000|
|2  |rowMads2  |   1.344273|   1.30419|   1.314288|   1.32071|   1.298349|   1.657158|
|3  |apply+mad | 213.999753| 191.59577| 195.452484| 192.36655| 199.092854| 189.872114|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+10x1000 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,10x1000,benchmark.png)
![](figures/rowMads,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|  median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|-------:|--------:|-------:|
|2  |rowMads | 259.419| 303.8530| 317.8247| 312.907| 333.2270| 407.511|
|1  |colMads | 285.071| 300.3975| 318.8778| 318.029| 333.5335| 398.247|


|   |expr    |      min|        lq|     mean|   median|      uq|       max|
|:--|:-------|--------:|---------:|--------:|--------:|-------:|---------:|
|2  |rowMads | 1.000000| 1.0000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|1  |colMads | 1.098882| 0.9886277| 1.003313| 1.016369| 1.00092| 0.9772669|
_Figure: Benchmarking of colMads() and rowMads() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3159450 168.8    4823098 257.6  4823098 257.6
Vcells 5742518  43.9   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3159444 168.8    4823098 257.6  4823098 257.6
Vcells 5792561  44.2   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colMads   |  2.524579|  2.892187|  2.982488|  2.983554|  3.043476|   3.972287|
|2  |colMads2  |  3.030359|  3.466498|  3.559302|  3.552999|  3.601126|   4.957860|
|3  |apply+mad | 61.595670| 64.876642| 72.042940| 67.235924| 74.204688| 344.736695|


|   |expr      |       min|        lq|     mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|--------:|---------:|---------:|---------:|
|1  |colMads   |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|
|2  |colMads2  |  1.200342|  1.198573|  1.19340|  1.190861|  1.183228|  1.248112|
|3  |apply+mad | 24.398393| 22.431694| 24.15532| 22.535511| 24.381563| 86.785445|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMads   |  2.622444|  2.941550|  3.057497|  2.998759|  3.073404|  4.469555|
|2  |rowMads2  |  3.141033|  3.514035|  3.586920|  3.575226|  3.644961|  5.055995|
|3  |apply+mad | 61.923416| 64.551592| 68.395485| 65.412254| 73.339877| 85.792921|


|   |expr      |      min|       lq|      mean|    median|        uq|       max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|---------:|
|1  |rowMads   |  1.00000|  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |rowMads2  |  1.19775|  1.19462|  1.173156|  1.192235|  1.185969|  1.131208|
|3  |apply+mad | 23.61286| 21.94475| 22.369766| 21.813112| 23.862752| 19.194958|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+100x1000 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,100x1000,benchmark.png)
![](figures/rowMads,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 2.524579| 2.892187| 2.982488| 2.983554| 3.043476| 3.972287|
|2  |rowMads | 2.622444| 2.941550| 3.057497| 2.998759| 3.073404| 4.469555|


|   |expr    |      min|       lq|    mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colMads | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowMads | 1.038765| 1.017068| 1.02515| 1.005096| 1.009834| 1.125184|
_Figure: Benchmarking of colMads() and rowMads() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3159659 168.8    4823098 257.6  4823098 257.6
Vcells 5743215  43.9   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3159653 168.8    4823098 257.6  4823098 257.6
Vcells 5793258  44.2   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMads   |  1.998661|  2.259572|  2.270504|  2.267250|  2.278097|  2.377195|
|2  |colMads2  |  2.996664|  3.108440|  3.219901|  3.132372|  3.181713| 10.168445|
|3  |apply+mad | 10.135057| 10.675933| 11.071435| 10.731943| 10.858479| 20.531649|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMads2  | 1.499336| 1.375676| 1.418143| 1.381574| 1.396654| 4.277497|
|3  |apply+mad | 5.070924| 4.724758| 4.876200| 4.733464| 4.766469| 8.636923|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|       max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMads   | 2.007512|  2.294428|  2.297856|  2.302277|  2.315170|  2.444731|
|2  |rowMads2  | 2.931233|  3.191505|  3.216044|  3.214399|  3.252842|  3.352343|
|3  |apply+mad | 9.977911| 10.681769| 11.111314| 10.750677| 10.806817| 18.532456|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads2  | 1.460132| 1.390980| 1.399585| 1.396183| 1.405012| 1.371252|
|3  |apply+mad | 4.970287| 4.655525| 4.835514| 4.669584| 4.667828| 7.580571|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+1000x100 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,1000x100,benchmark.png)
![](figures/rowMads,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 1.998661| 2.259572| 2.270504| 2.267250| 2.278097| 2.377195|
|2  |rowMads | 2.007512| 2.294428| 2.297856| 2.302277| 2.315170| 2.444731|


|   |expr    |      min|       lq|     mean|   median|       uq|     max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMads | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowMads | 1.004428| 1.015426| 1.012046| 1.015449| 1.016274| 1.02841|
_Figure: Benchmarking of colMads() and rowMads() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,1000x100,benchmark.png)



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
Ncells 3159888 168.8    4823098 257.6  4823098 257.6
Vcells 5859087  44.8   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3159873 168.8    4823098 257.6  4823098 257.6
Vcells 5859215  44.8   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colMads   | 0.004211| 0.005148| 0.0065234| 0.0058435| 0.0078650| 0.016696|
|2  |colMads2  | 0.005872| 0.007688| 0.0097398| 0.0088140| 0.0119880| 0.019428|
|3  |apply+mad | 0.520640| 0.566679| 0.5780174| 0.5824040| 0.5912605| 0.708924|


|   |expr      |        min|         lq|      mean|    median|        uq|       max|
|:--|:---------|----------:|----------:|---------:|---------:|---------:|---------:|
|1  |colMads   |   1.000000|   1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |colMads2  |   1.394443|   1.493396|  1.493068|  1.508343|  1.524221|  1.163632|
|3  |apply+mad | 123.638091| 110.077506| 88.607049| 99.666980| 75.176160| 42.460709|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMads   | 0.004047| 0.0048760| 0.0064403| 0.0059540| 0.0077090| 0.019229|
|2  |rowMads2  | 0.006443| 0.0075035| 0.0097191| 0.0084715| 0.0115720| 0.027554|
|3  |apply+mad | 0.512528| 0.5577525| 0.5698117| 0.5747550| 0.5861645| 0.684418|


|   |expr      |        min|         lq|      mean|    median|        uq|      max|
|:--|:---------|----------:|----------:|---------:|---------:|---------:|--------:|
|1  |rowMads   |   1.000000|   1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |rowMads2  |   1.592043|   1.538864|  1.509104|  1.422825|  1.501103|  1.43294|
|3  |apply+mad | 126.643934| 114.387305| 88.476094| 96.532583| 76.036386| 35.59301|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+10x10 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,10x10,benchmark.png)
![](figures/rowMads,double,10x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|    lq|    mean| median|    uq|    max|
|:--|:-------|-----:|-----:|-------:|------:|-----:|------:|
|1  |colMads | 4.211| 5.148| 6.52338| 5.8435| 7.865| 16.696|
|2  |rowMads | 4.047| 4.876| 6.44029| 5.9540| 7.709| 19.229|


|   |expr    |       min|        lq|      mean|  median|        uq|      max|
|:--|:-------|---------:|---------:|---------:|-------:|---------:|--------:|
|1  |colMads | 1.0000000| 1.0000000| 1.0000000| 1.00000| 1.0000000| 1.000000|
|2  |rowMads | 0.9610544| 0.9471639| 0.9872627| 1.01891| 0.9801653| 1.151713|
_Figure: Benchmarking of colMads() and rowMads() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3160077 168.8    4823098 257.6  4823098 257.6
Vcells 5859997  44.8   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3160071 168.8    4823098 257.6  4823098 257.6
Vcells 5870040  44.8   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|       max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMads   | 0.351275| 0.4032095| 0.4238894| 0.4148055| 0.4280300|  0.596509|
|2  |colMads2  | 0.371563| 0.4220190| 0.4406043| 0.4349090| 0.4494545|  0.610599|
|3  |apply+mad | 5.942595| 6.4506735| 6.9382843| 6.6499765| 6.8446745| 14.309662|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |colMads2  |  1.057755|  1.046649|  1.039432|  1.048465|  1.050054|  1.023621|
|3  |apply+mad | 16.917216| 15.998317| 16.368149| 16.031553| 15.991109| 23.989013|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowMads   | 0.352544| 0.403145| 0.4106140| 0.407672| 0.418108|  0.481136|
|2  |rowMads2  | 0.366584| 0.417661| 0.4275962| 0.425703| 0.434554|  0.545447|
|3  |apply+mad | 5.739052| 6.395991| 6.7853589| 6.483144| 6.766760| 14.223763|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |rowMads2  |  1.039825|  1.036007|  1.041358|  1.044229|  1.039334|  1.133665|
|3  |apply+mad | 16.278967| 15.865237| 16.524911| 15.902843| 16.184240| 29.562874|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+100x100 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,100x100,benchmark.png)
![](figures/rowMads,double,100x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|      uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|-------:|-------:|
|2  |rowMads | 352.544| 403.1450| 410.6140| 407.6720| 418.108| 481.136|
|1  |colMads | 351.275| 403.2095| 423.8894| 414.8055| 428.030| 596.509|


|   |expr    |       min|      lq|     mean|   median|       uq|      max|
|:--|:-------|---------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowMads | 1.0000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMads | 0.9964004| 1.00016| 1.032331| 1.017498| 1.023731| 1.239793|
_Figure: Benchmarking of colMads() and rowMads() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3160294 168.8    4823098 257.6  4823098 257.6
Vcells 5860149  44.8   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3160282 168.8    4823098 257.6  4823098 257.6
Vcells 5870182  44.8   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colMads   | 0.357094| 0.370474| 0.3797288| 0.3791565| 0.3836950| 0.510476|
|2  |colMads2  | 0.379887| 0.398600| 0.4080299| 0.4055275| 0.4131315| 0.504393|
|3  |apply+mad | 1.154144| 1.214995| 1.2578787| 1.2478545| 1.2697535| 1.993444|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMads2  | 1.063829| 1.075919| 1.074530| 1.069552| 1.076718| 0.9880837|
|3  |apply+mad | 3.232045| 3.279569| 3.312571| 3.291133| 3.309278| 3.9050690|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowMads   | 0.324817| 0.3694560| 0.3778253| 0.372229| 0.3759665| 0.513987|
|2  |rowMads2  | 0.353375| 0.3995685| 0.4066635| 0.406096| 0.4130890| 0.555093|
|3  |apply+mad | 1.076260| 1.1523760| 1.1873148| 1.168675| 1.1835480| 2.107019|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads2  | 1.087920| 1.081505| 1.076327| 1.090984| 1.098739| 1.079975|
|3  |apply+mad | 3.313435| 3.119116| 3.142497| 3.139668| 3.148014| 4.099362|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+1000x10 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,1000x10,benchmark.png)
![](figures/rowMads,double,1000x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|      lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|-------:|--------:|--------:|--------:|-------:|
|2  |rowMads | 324.817| 369.456| 377.8253| 372.2290| 375.9665| 513.987|
|1  |colMads | 357.094| 370.474| 379.7289| 379.1565| 383.6950| 510.476|


|   |expr    |     min|       lq|     mean|   median|       uq|       max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowMads | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colMads | 1.09937| 1.002755| 1.005038| 1.018611| 1.020556| 0.9931691|
_Figure: Benchmarking of colMads() and rowMads() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3160501 168.8    4823098 257.6  4823098 257.6
Vcells 5861233  44.8   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3160495 168.8    4823098 257.6  4823098 257.6
Vcells 5871276  44.8   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|         lq|       mean|     median|         uq|       max|
|:--|:---------|---------:|----------:|----------:|----------:|----------:|---------:|
|1  |colMads   |  0.378615|  0.4125775|  0.4325381|  0.4266605|  0.4481565|  0.497811|
|2  |colMads2  |  0.398750|  0.4572500|  0.4758270|  0.4703055|  0.4912065|  0.559665|
|3  |apply+mad | 54.291999| 56.2893510| 60.4830705| 58.3850775| 64.6316960| 72.236012|


|   |expr      |        min|         lq|       mean|     median|        uq|        max|
|:--|:---------|----------:|----------:|----------:|----------:|---------:|----------:|
|1  |colMads   |   1.000000|   1.000000|   1.000000|   1.000000|   1.00000|   1.000000|
|2  |colMads2  |   1.053181|   1.108277|   1.100081|   1.102294|   1.09606|   1.124252|
|3  |apply+mad | 143.396323| 136.433400| 139.832919| 136.842003| 144.21680| 145.107304|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|         lq|       mean|    median|         uq|        max|
|:--|:---------|---------:|----------:|----------:|---------:|----------:|----------:|
|1  |rowMads   |  0.359624|  0.4135385|  0.4262262|  0.423564|  0.4335005|   0.503116|
|2  |rowMads2  |  0.431496|  0.4669475|  0.4798536|  0.475192|  0.4915835|   0.635887|
|3  |apply+mad | 51.957402| 57.3104485| 62.7750501| 58.903131| 63.8094200| 310.788647|


|   |expr      |        min|         lq|       mean|     median|         uq|        max|
|:--|:---------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |rowMads   |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|2  |rowMads2  |   1.199853|   1.129151|   1.125819|   1.121889|   1.133986|   1.263897|
|3  |apply+mad | 144.477015| 138.585521| 147.281055| 139.065480| 147.195724| 617.727615|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+10x1000 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,10x1000,benchmark.png)
![](figures/rowMads,double,10x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowMads | 359.624| 413.5385| 426.2262| 423.5640| 433.5005| 503.116|
|1  |colMads | 378.615| 412.5775| 432.5381| 426.6605| 448.1565| 497.811|


|   |expr    |      min|        lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|---------:|--------:|--------:|--------:|---------:|
|2  |rowMads | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colMads | 1.052808| 0.9976762| 1.014809| 1.007311| 1.033808| 0.9894557|
_Figure: Benchmarking of colMads() and rowMads() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3160700 168.8    4823098 257.6  4823098 257.6
Vcells 5861363  44.8   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3160694 168.8    4823098 257.6  4823098 257.6
Vcells 5961406  45.5   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMads   |  3.554465|  3.753118|  3.867520|  3.797849|  3.930380|  4.516411|
|2  |colMads2  |  3.612176|  3.811426|  3.949319|  3.891814|  4.012689|  4.725409|
|3  |apply+mad | 57.034858| 59.270020| 65.047161| 63.651586| 70.427505| 85.820573|


|   |expr      |       min|        lq|     mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|--------:|---------:|---------:|---------:|
|1  |colMads   |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|
|2  |colMads2  |  1.016236|  1.015536|  1.02115|  1.024741|  1.020942|  1.046275|
|3  |apply+mad | 16.045975| 15.792208| 16.81883| 16.759902| 17.918752| 19.001940|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMads   |  3.563368|  3.830380|  3.955103|  3.888069|  4.019574|  4.713441|
|2  |rowMads2  |  3.644027|  3.945504|  4.055314|  4.005687|  4.150600|  4.688170|
|3  |apply+mad | 56.504232| 59.529713| 64.821537| 61.375579| 71.269122| 81.802500|


|   |expr      |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|
|2  |rowMads2  |  1.022636|  1.030056|  1.025337|  1.030251|  1.032597|  0.9946385|
|3  |apply+mad | 15.856974| 15.541464| 16.389341| 15.785618| 17.730516| 17.3551552|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+100x1000 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,100x1000,benchmark.png)
![](figures/rowMads,double,100x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 3.554465| 3.753118| 3.867520| 3.797849| 3.930380| 4.516411|
|2  |rowMads | 3.563368| 3.830380| 3.955103| 3.888069| 4.019574| 4.713441|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads | 1.002505| 1.020586| 1.022646| 1.023756| 1.022693| 1.043625|
_Figure: Benchmarking of colMads() and rowMads() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3160909 168.9    4823098 257.6  4823098 257.6
Vcells 5862643  44.8   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3160903 168.9    4823098 257.6  4823098 257.6
Vcells 5962686  45.5   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMads   |  3.299642|  3.580071|  3.688042|  3.631391|  3.772020|  4.29774|
|2  |colMads2  |  3.459232|  3.699172|  3.932040|  3.782324|  3.899986| 10.74385|
|3  |apply+mad | 10.111819| 10.664613| 11.411727| 10.802172| 11.275542| 19.48296|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMads2  | 1.048366| 1.033268| 1.066159| 1.041563| 1.033925| 2.499885|
|3  |apply+mad | 3.064520| 2.978883| 3.094251| 2.974665| 2.989258| 4.533303|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMads   |  3.340736|  3.564791|  3.691829|  3.647229|  3.728610|  4.799527|
|2  |rowMads2  |  3.506620|  3.738752|  3.874084|  3.803880|  3.874347|  5.463495|
|3  |apply+mad | 10.086669| 10.611700| 11.355579| 10.794861| 11.105387| 19.162696|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads2  | 1.049655| 1.048800| 1.049367| 1.042951| 1.039086| 1.138340|
|3  |apply+mad | 3.019295| 2.976809| 3.075868| 2.959743| 2.978426| 3.992622|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+1000x100 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,1000x100,benchmark.png)
![](figures/rowMads,double,1000x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|      uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colMads | 3.299642| 3.580071| 3.688042| 3.631391| 3.77202| 4.297740|
|2  |rowMads | 3.340736| 3.564791| 3.691829| 3.647229| 3.72861| 4.799527|


|   |expr    |      min|        lq|     mean|   median|        uq|      max|
|:--|:-------|--------:|---------:|--------:|--------:|---------:|--------:|
|1  |colMads | 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |rowMads | 1.012454| 0.9957321| 1.001027| 1.004361| 0.9884916| 1.116756|
_Figure: Benchmarking of colMads() and rowMads() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,1000x100,benchmark.png)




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
Total processing time was 1.5 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colMads')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2019-09-10 15:06:22 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>









[matrixStats]: Benchmark report

---------------------------------------


# colSums2() and rowSums2() benchmarks

This report benchmark the performance of colSums2() and rowSums2() against alternative methods.

## Alternative methods

* apply() + sum()
* colSums() and rowSums()
* .colSums() and .rowSums()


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
Ncells 3229976 172.5    4823098 257.6  4823098 257.6
Vcells 6614519  50.5   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colSums2 = colSums2(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colSums = colSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3228093 172.4    4823098 257.6  4823098 257.6
Vcells 6609259  50.5   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowSums2 = rowSums2(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowSums = rowSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colSums2  | 0.001592| 0.0019935| 0.0031731| 0.0026260| 0.0028545| 0.014345|
|2  |.colSums  | 0.002391| 0.0026875| 0.0039464| 0.0030975| 0.0036325| 0.017225|
|3  |colSums   | 0.004285| 0.0047345| 0.0069987| 0.0055615| 0.0062970| 0.024260|
|4  |apply+sum | 0.027526| 0.0289975| 0.0405247| 0.0299370| 0.0362370| 0.127868|


|   |expr      |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colSums2  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|2  |.colSums  |  1.501884|  1.348131|  1.243693|  1.179551|  1.272552| 1.200767|
|3  |colSums   |  2.691583|  2.374969|  2.205654|  2.117860|  2.205990| 1.691182|
|4  |apply+sum | 17.290201| 14.546025| 12.771377| 11.400229| 12.694693| 8.913768|
_Table: Benchmarking of rowSums2(), .rowSums(), rowSums() and apply+sum() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowSums2  | 0.001612| 0.0018080| 0.0023730| 0.0024235| 0.0026855| 0.011838|
|2  |.rowSums  | 0.003434| 0.0036540| 0.0040148| 0.0038360| 0.0040785| 0.017227|
|3  |rowSums   | 0.004894| 0.0053645| 0.0063409| 0.0058865| 0.0062065| 0.039865|
|4  |apply+sum | 0.027305| 0.0284510| 0.0297947| 0.0289305| 0.0293145| 0.081777|


|   |expr      |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowSums2  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|2  |.rowSums  |  2.130273|  2.021018|  1.691908|  1.582835|  1.518712| 1.455229|
|3  |rowSums   |  3.035980|  2.967091|  2.672144|  2.428925|  2.311115| 3.367545|
|4  |apply+sum | 16.938586| 15.736173| 12.555939| 11.937487| 10.915844| 6.908008|
_Figure: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on integer+10x10 data  as well as rowSums2(), .rowSums(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2,integer,10x10,benchmark.png)
![](figures/rowSums2,integer,10x10,benchmark.png)
_Table: Benchmarking of colSums2() and rowSums2() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |   min|     lq|    mean| median|     uq|    max|
|:--|:--------|-----:|------:|-------:|------:|------:|------:|
|2  |rowSums2 | 1.612| 1.8080| 2.37296| 2.4235| 2.6855| 11.838|
|1  |colSums2 | 1.592| 1.9935| 3.17309| 2.6260| 2.8545| 14.345|


|   |expr     |       min|     lq|     mean|   median|       uq|      max|
|:--|:--------|---------:|------:|--------:|--------:|--------:|--------:|
|2  |rowSums2 | 1.0000000| 1.0000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colSums2 | 0.9875931| 1.1026| 1.337187| 1.083557| 1.062931| 1.211776|
_Figure: Benchmarking of colSums2() and rowSums2() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_vs_rowSums2,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3226732 172.4    4823098 257.6  4823098 257.6
Vcells 6226113  47.6   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colSums2 = colSums2(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colSums = colSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3226726 172.4    4823098 257.6  4823098 257.6
Vcells 6231156  47.6   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowSums2 = rowSums2(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowSums = rowSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colSums  | 0.012257| 0.0132195| 0.0137527| 0.0136370| 0.0140105| 0.018632|
|1  |colSums2  | 0.014242| 0.0154470| 0.0161856| 0.0161150| 0.0165530| 0.024066|
|3  |colSums   | 0.014743| 0.0155685| 0.0170839| 0.0165320| 0.0171335| 0.064020|
|4  |apply+sum | 0.192311| 0.1983860| 0.2029292| 0.2001405| 0.2017495| 0.275801|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |colSums2  |  1.161948|  1.168501|  1.176902|  1.181712|  1.181471|  1.291649|
|3  |colSums   |  1.202823|  1.177692|  1.242219|  1.212290|  1.222904|  3.436024|
|4  |apply+sum | 15.689891| 15.007073| 14.755560| 14.676285| 14.399879| 14.802544|
_Table: Benchmarking of rowSums2(), .rowSums(), rowSums() and apply+sum() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowSums2  | 0.015345| 0.0158250| 0.0165292| 0.0164495| 0.0168115| 0.027327|
|2  |.rowSums  | 0.053428| 0.0540480| 0.0548151| 0.0542835| 0.0544965| 0.075932|
|3  |rowSums   | 0.055394| 0.0561385| 0.0570187| 0.0569010| 0.0573185| 0.065740|
|4  |apply+sum | 0.197752| 0.1997855| 0.2058095| 0.2007795| 0.2045085| 0.330809|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowSums2  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |.rowSums  |  3.481786|  3.415355|  3.316252|  3.300009|  3.241620|  2.778644|
|3  |rowSums   |  3.609905|  3.547457|  3.449565|  3.459132|  3.409482|  2.405679|
|4  |apply+sum | 12.887064| 12.624676| 12.451237| 12.205812| 12.164798| 12.105573|
_Figure: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on integer+100x100 data  as well as rowSums2(), .rowSums(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2,integer,100x100,benchmark.png)
![](figures/rowSums2,integer,100x100,benchmark.png)
_Table: Benchmarking of colSums2() and rowSums2() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|     lq|     mean|  median|      uq|    max|
|:--|:--------|------:|------:|--------:|-------:|-------:|------:|
|1  |colSums2 | 14.242| 15.447| 16.18562| 16.1150| 16.5530| 24.066|
|2  |rowSums2 | 15.345| 15.825| 16.52924| 16.4495| 16.8115| 27.327|


|   |expr     |      min|       lq|    mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colSums2 | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowSums2 | 1.077447| 1.024471| 1.02123| 1.020757| 1.015616| 1.135502|
_Figure: Benchmarking of colSums2() and rowSums2() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_vs_rowSums2,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3227491 172.4    4823098 257.6  4823098 257.6
Vcells 6229915  47.6   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colSums2 = colSums2(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colSums = colSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3227479 172.4    4823098 257.6  4823098 257.6
Vcells 6234948  47.6   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowSums2 = rowSums2(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowSums = rowSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colSums  | 0.012872| 0.0132735| 0.0140796| 0.0136060| 0.0140780| 0.041501|
|3  |colSums   | 0.014713| 0.0152760| 0.0163295| 0.0160930| 0.0167205| 0.038291|
|1  |colSums2  | 0.016484| 0.0169205| 0.0175399| 0.0173920| 0.0177820| 0.035137|
|4  |apply+sum | 0.091597| 0.0942745| 0.0975375| 0.0957285| 0.0979345| 0.168525|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |.colSums  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |colSums   | 1.143024| 1.150864| 1.159793| 1.182787| 1.187704| 0.9226525|
|1  |colSums2  | 1.280609| 1.274758| 1.245760| 1.278260| 1.263106| 0.8466543|
|4  |apply+sum | 7.115988| 7.102460| 6.927552| 7.035756| 6.956563| 4.0607455|
_Table: Benchmarking of rowSums2(), .rowSums(), rowSums() and apply+sum() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowSums2  | 0.016570| 0.0177905| 0.0205524| 0.018406| 0.0205485| 0.047465|
|4  |apply+sum | 0.091002| 0.0967630| 0.1097400| 0.100417| 0.1070325| 0.335512|
|2  |.rowSums  | 0.177338| 0.1842790| 0.1905070| 0.190004| 0.1909480| 0.226953|
|3  |rowSums   | 0.178933| 0.1902045| 0.1968761| 0.192575| 0.1989505| 0.288010|


|   |expr      |       min|        lq|     mean|    median|       uq|      max|
|:--|:---------|---------:|---------:|--------:|---------:|--------:|--------:|
|1  |rowSums2  |  1.000000|  1.000000| 1.000000|  1.000000| 1.000000| 1.000000|
|4  |apply+sum |  5.491973|  5.439026| 5.339519|  5.455667| 5.208774| 7.068619|
|2  |.rowSums  | 10.702354| 10.358281| 9.269327| 10.322938| 9.292552| 4.781481|
|3  |rowSums   | 10.798612| 10.691352| 9.579220| 10.462621| 9.681996| 6.067839|
_Figure: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on integer+1000x10 data  as well as rowSums2(), .rowSums(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2,integer,1000x10,benchmark.png)
![](figures/rowSums2,integer,1000x10,benchmark.png)
_Table: Benchmarking of colSums2() and rowSums2() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean| median|      uq|    max|
|:--|:--------|------:|-------:|--------:|------:|-------:|------:|
|1  |colSums2 | 16.484| 16.9205| 17.53986| 17.392| 17.7820| 35.137|
|2  |rowSums2 | 16.570| 17.7905| 20.55241| 18.406| 20.5485| 47.465|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colSums2 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums2 | 1.005217| 1.051417| 1.171755| 1.058303| 1.155579| 1.350855|
_Figure: Benchmarking of colSums2() and rowSums2() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_vs_rowSums2,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3227709 172.4    4823098 257.6  4823098 257.6
Vcells 6230714  47.6   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colSums2 = colSums2(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colSums = colSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3227703 172.4    4823098 257.6  4823098 257.6
Vcells 6235757  47.6   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowSums2 = rowSums2(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowSums = rowSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |.colSums  | 0.012368| 0.0128715| 0.0141017| 0.0135020| 0.014380| 0.025773|
|1  |colSums2  | 0.013064| 0.0135240| 0.0147977| 0.0141005| 0.014953| 0.049524|
|3  |colSums   | 0.014580| 0.0152780| 0.0166880| 0.0163990| 0.017639| 0.025562|
|4  |apply+sum | 1.039210| 1.1105335| 1.1264561| 1.1221720| 1.139675| 1.226445|


|   |expr      |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|----------:|
|2  |.colSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|
|1  |colSums2  |  1.056274|  1.050693|  1.049359|  1.044327|  1.039847|  1.9215458|
|3  |colSums   |  1.178849|  1.186963|  1.183404|  1.214561|  1.226634|  0.9918131|
|4  |apply+sum | 84.024094| 86.278483| 79.880928| 83.111539| 79.254172| 47.5864277|
_Table: Benchmarking of rowSums2(), .rowSums(), rowSums() and apply+sum() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowSums2  | 0.012995| 0.0136170| 0.0152475| 0.0144395| 0.0155040| 0.039200|
|2  |.rowSums  | 0.039566| 0.0409280| 0.0421329| 0.0414870| 0.0422180| 0.075458|
|3  |rowSums   | 0.041316| 0.0432125| 0.0449204| 0.0440720| 0.0454685| 0.063915|
|4  |apply+sum | 1.046379| 1.1042900| 1.1423223| 1.1220245| 1.1394465| 2.288473|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowSums2  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |.rowSums  |  3.044710|  3.005655|  2.763257|  2.873160|  2.723039|  1.924949|
|3  |rowSums   |  3.179377|  3.173423|  2.946074|  3.052183|  2.932695|  1.630485|
|4  |apply+sum | 80.521662| 81.096424| 74.918468| 77.705218| 73.493711| 58.379413|
_Figure: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on integer+10x1000 data  as well as rowSums2(), .rowSums(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2,integer,10x1000,benchmark.png)
![](figures/rowSums2,integer,10x1000,benchmark.png)
_Table: Benchmarking of colSums2() and rowSums2() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|     lq|     mean|  median|     uq|    max|
|:--|:--------|------:|------:|--------:|-------:|------:|------:|
|1  |colSums2 | 13.064| 13.524| 14.79773| 14.1005| 14.953| 49.524|
|2  |rowSums2 | 12.995| 13.617| 15.24754| 14.4395| 15.504| 39.200|


|   |expr     |       min|       lq|     mean|   median|       uq|       max|
|:--|:--------|---------:|--------:|--------:|--------:|--------:|---------:|
|1  |colSums2 | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowSums2 | 0.9947183| 1.006877| 1.030397| 1.024042| 1.036849| 0.7915354|
_Figure: Benchmarking of colSums2() and rowSums2() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_vs_rowSums2,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3227935 172.4    4823098 257.6  4823098 257.6
Vcells 6231305  47.6   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colSums2 = colSums2(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colSums = colSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3227929 172.4    4823098 257.6  4823098 257.6
Vcells 6281348  48.0   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowSums2 = rowSums2(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowSums = rowSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|       max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|---------:|
|2  |.colSums  | 0.101070| 0.1023915| 0.1066982| 0.105012| 0.1063655|  0.155874|
|3  |colSums   | 0.103343| 0.1062235| 0.1184129| 0.108429| 0.1116030|  0.513588|
|1  |colSums2  | 0.131474| 0.1353575| 0.1397248| 0.136926| 0.1385895|  0.181749|
|4  |apply+sum | 1.714119| 1.7626790| 1.9923273| 1.787583| 1.8285740| 17.912268|


|   |expr      |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|----------:|
|2  |.colSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|3  |colSums   |  1.022489|  1.037425|  1.109793|  1.032539|  1.049241|   3.294892|
|1  |colSums2  |  1.300821|  1.321960|  1.309533|  1.303908|  1.302955|   1.166000|
|4  |apply+sum | 16.959721| 17.215091| 18.672552| 17.022650| 17.191420| 114.915047|
_Table: Benchmarking of rowSums2(), .rowSums(), rowSums() and apply+sum() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|       max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowSums2  | 0.135416| 0.1421075| 0.1503902| 0.1455150| 0.1485310|  0.274543|
|2  |.rowSums  | 0.353035| 0.3667915| 0.3793775| 0.3782105| 0.3810590|  0.531736|
|3  |rowSums   | 0.367293| 0.3707875| 0.3820306| 0.3810035| 0.3849495|  0.482963|
|4  |apply+sum | 1.731783| 1.7735390| 1.9765326| 1.7987670| 1.8395915| 16.945475|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowSums2  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |.rowSums  |  2.607041|  2.581085|  2.522621|  2.599117|  2.565518|  1.936804|
|3  |rowSums   |  2.712331|  2.609204|  2.540262|  2.618311|  2.591712|  1.759152|
|4  |apply+sum | 12.788614| 12.480263| 13.142694| 12.361385| 12.385236| 61.722481|
_Figure: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on integer+100x1000 data  as well as rowSums2(), .rowSums(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2,integer,100x1000,benchmark.png)
![](figures/rowSums2,integer,100x1000,benchmark.png)
_Table: Benchmarking of colSums2() and rowSums2() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|  median|       uq|     max|
|:--|:--------|-------:|--------:|--------:|-------:|--------:|-------:|
|1  |colSums2 | 131.474| 135.3575| 139.7248| 136.926| 138.5895| 181.749|
|2  |rowSums2 | 135.416| 142.1075| 150.3902| 145.515| 148.5310| 274.543|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colSums2 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums2 | 1.029983| 1.049868| 1.076331| 1.062727| 1.071733| 1.510561|
_Figure: Benchmarking of colSums2() and rowSums2() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_vs_rowSums2,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3228168 172.5    4823098 257.6  4823098 257.6
Vcells 6232010  47.6   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colSums2 = colSums2(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colSums = colSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3228162 172.5    4823098 257.6  4823098 257.6
Vcells 6282053  48.0   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowSums2 = rowSums2(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowSums = rowSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|       max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colSums  | 0.103602| 0.1113295| 0.1167698| 0.1152035| 0.1200680|  0.155509|
|3  |colSums   | 0.106847| 0.1144230| 0.1212528| 0.1182120| 0.1242255|  0.183567|
|1  |colSums2  | 0.138649| 0.1461205| 0.1512149| 0.1486675| 0.1575920|  0.174682|
|4  |apply+sum | 0.724421| 0.7804935| 0.9248791| 0.8067795| 0.8379225| 10.387225|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |.colSums  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |colSums   | 1.031322| 1.027787| 1.038392| 1.026115| 1.034626|  1.180427|
|1  |colSums2  | 1.338285| 1.312505| 1.294983| 1.290477| 1.312523|  1.123292|
|4  |apply+sum | 6.992346| 7.010662| 7.920532| 7.003082| 6.978733| 66.795009|
_Table: Benchmarking of rowSums2(), .rowSums(), rowSums() and apply+sum() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowSums2  | 0.142393| 0.1508315| 0.1546483| 0.153071| 0.1558160| 0.186926|
|2  |.rowSums  | 0.471315| 0.5003430| 0.5007516| 0.501211| 0.5034170| 0.534764|
|3  |rowSums   | 0.471896| 0.4902410| 0.5024278| 0.503869| 0.5068305| 0.555952|
|4  |apply+sum | 0.743985| 0.7713595| 0.8764204| 0.779562| 0.8058170| 8.808364|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowSums2  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |.rowSums  | 3.309959| 3.317232| 3.238004| 3.274369| 3.230843|  2.860833|
|3  |rowSums   | 3.314039| 3.250256| 3.248842| 3.291734| 3.252750|  2.974182|
|4  |apply+sum | 5.224871| 5.114048| 5.667186| 5.092813| 5.171593| 47.122198|
_Figure: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on integer+1000x100 data  as well as rowSums2(), .rowSums(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2,integer,1000x100,benchmark.png)
![](figures/rowSums2,integer,1000x100,benchmark.png)
_Table: Benchmarking of colSums2() and rowSums2() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|   median|      uq|     max|
|:--|:--------|-------:|--------:|--------:|--------:|-------:|-------:|
|1  |colSums2 | 138.649| 146.1205| 151.2149| 148.6675| 157.592| 174.682|
|2  |rowSums2 | 142.393| 150.8315| 154.6483| 153.0710| 155.816| 186.926|


|   |expr     |      min|      lq|     mean|  median|        uq|      max|
|:--|:--------|--------:|-------:|--------:|-------:|---------:|--------:|
|1  |colSums2 | 1.000000| 1.00000| 1.000000| 1.00000| 1.0000000| 1.000000|
|2  |rowSums2 | 1.027003| 1.03224| 1.022705| 1.02962| 0.9887304| 1.070093|
_Figure: Benchmarking of colSums2() and rowSums2() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_vs_rowSums2,integer,1000x100,benchmark.png)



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
Ncells 3228408 172.5    4823098 257.6  4823098 257.6
Vcells 6347930  48.5   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colSums2 = colSums2(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colSums = colSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3228393 172.5    4823098 257.6  4823098 257.6
Vcells 6348058  48.5   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowSums2 = rowSums2(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowSums = rowSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colSums2  | 0.001573| 0.0019215| 0.0026512| 0.0024315| 0.0026355| 0.032335|
|2  |.colSums  | 0.002332| 0.0026045| 0.0030995| 0.0029065| 0.0033440| 0.015897|
|3  |colSums   | 0.004110| 0.0045800| 0.0054020| 0.0052435| 0.0057270| 0.015707|
|4  |apply+sum | 0.026518| 0.0279860| 0.0311805| 0.0286995| 0.0298590| 0.148362|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colSums2  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|2  |.colSums  |  1.482517|  1.355452|  1.169091|  1.195353|  1.268829| 0.4916345|
|3  |colSums   |  2.612842|  2.383554|  2.037533|  2.156488|  2.173022| 0.4857585|
|4  |apply+sum | 16.858233| 14.564663| 11.760716| 11.803208| 11.329539| 4.5882790|
_Table: Benchmarking of rowSums2(), .rowSums(), rowSums() and apply+sum() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowSums  | 0.001780| 0.0020455| 0.0023138| 0.0022875| 0.0024390| 0.006911|
|1  |rowSums2  | 0.001582| 0.0018475| 0.0023485| 0.0023235| 0.0026345| 0.011769|
|3  |rowSums   | 0.003278| 0.0037455| 0.0045862| 0.0041565| 0.0045160| 0.039270|
|4  |apply+sum | 0.025933| 0.0269980| 0.0283503| 0.0274435| 0.0279790| 0.083155|


|   |expr      |       min|         lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|----------:|---------:|---------:|---------:|---------:|
|2  |.rowSums  |  1.000000|  1.0000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |rowSums2  |  0.888764|  0.9032022|  1.014975|  1.015738|  1.080156|  1.702937|
|3  |rowSums   |  1.841573|  1.8310926|  1.982082|  1.817049|  1.851579|  5.682246|
|4  |apply+sum | 14.569101| 13.1987289| 12.252661| 11.997158| 11.471505| 12.032267|
_Figure: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on double+10x10 data  as well as rowSums2(), .rowSums(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2,double,10x10,benchmark.png)
![](figures/rowSums2,double,10x10,benchmark.png)
_Table: Benchmarking of colSums2() and rowSums2() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |   min|     lq|    mean| median|     uq|    max|
|:--|:--------|-----:|------:|-------:|------:|------:|------:|
|2  |rowSums2 | 1.582| 1.8475| 2.34846| 2.3235| 2.6345| 11.769|
|1  |colSums2 | 1.573| 1.9215| 2.65124| 2.4315| 2.6355| 32.335|


|   |expr     |      min|       lq|     mean|   median|      uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|-------:|--------:|
|2  |rowSums2 | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|1  |colSums2 | 0.994311| 1.040054| 1.128927| 1.046482| 1.00038| 2.747472|
_Figure: Benchmarking of colSums2() and rowSums2() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_vs_rowSums2,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3228624 172.5    4823098 257.6  4823098 257.6
Vcells 6348941  48.5   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colSums2 = colSums2(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colSums = colSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3228618 172.5    4823098 257.6  4823098 257.6
Vcells 6358984  48.6   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowSums2 = rowSums2(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowSums = rowSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |.colSums  | 0.011493| 0.0121070| 0.0144698| 0.012795| 0.0141570| 0.033015|
|3  |colSums   | 0.013355| 0.0147575| 0.0182823| 0.015770| 0.0185765| 0.067836|
|1  |colSums2  | 0.015061| 0.0158130| 0.0181008| 0.016495| 0.0192425| 0.034395|
|4  |apply+sum | 0.253444| 0.2595080| 0.2836387| 0.267894| 0.2861030| 0.554737|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums   |  1.162012|  1.218923|  1.263475|  1.232513|  1.312178|  2.054702|
|1  |colSums2  |  1.310450|  1.306104|  1.250933|  1.289176|  1.359222|  1.041799|
|4  |apply+sum | 22.052032| 21.434542| 19.602050| 20.937397| 20.209296| 16.802575|
_Table: Benchmarking of rowSums2(), .rowSums(), rowSums() and apply+sum() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowSums2  | 0.015917| 0.0168795| 0.0206166| 0.0188560| 0.0229675| 0.039724|
|2  |.rowSums  | 0.025282| 0.0284470| 0.0331983| 0.0296885| 0.0376770| 0.063840|
|3  |rowSums   | 0.028786| 0.0309760| 0.0361137| 0.0324510| 0.0406320| 0.055223|
|4  |apply+sum | 0.203630| 0.2099430| 0.2554670| 0.2209575| 0.2577400| 0.570577|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowSums2  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |.rowSums  |  1.588365|  1.685299|  1.610270|  1.574486|  1.640448|  1.607089|
|3  |rowSums   |  1.808507|  1.835125|  1.751682|  1.720991|  1.769108|  1.390167|
|4  |apply+sum | 12.793240| 12.437750| 12.391320| 11.718153| 11.221944| 14.363533|
_Figure: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on double+100x100 data  as well as rowSums2(), .rowSums(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2,double,100x100,benchmark.png)
![](figures/rowSums2,double,100x100,benchmark.png)
_Table: Benchmarking of colSums2() and rowSums2() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean| median|      uq|    max|
|:--|:--------|------:|-------:|--------:|------:|-------:|------:|
|1  |colSums2 | 15.061| 15.8130| 18.10082| 16.495| 19.2425| 34.395|
|2  |rowSums2 | 15.917| 16.8795| 20.61661| 18.856| 22.9675| 39.724|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colSums2 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums2 | 1.056836| 1.067444| 1.138988| 1.143134| 1.193582| 1.154935|
_Figure: Benchmarking of colSums2() and rowSums2() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_vs_rowSums2,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3228843 172.5    4823098 257.6  4823098 257.6
Vcells 6350031  48.5   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colSums2 = colSums2(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colSums = colSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3228837 172.5    4823098 257.6  4823098 257.6
Vcells 6360074  48.6   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowSums2 = rowSums2(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowSums = rowSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colSums  | 0.012148| 0.0128400| 0.0148358| 0.0132885| 0.0141935| 0.054689|
|3  |colSums   | 0.014199| 0.0152210| 0.0180778| 0.0160250| 0.0170670| 0.050546|
|1  |colSums2  | 0.015349| 0.0164520| 0.0181510| 0.0168330| 0.0178385| 0.044521|
|4  |apply+sum | 0.144417| 0.1506815| 0.1760491| 0.1536935| 0.1608310| 0.382340|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|3  |colSums   |  1.168834|  1.185436|  1.218523|  1.205930|  1.202452| 0.9242444|
|1  |colSums2  |  1.263500|  1.281308|  1.223454|  1.266734|  1.256808| 0.8140760|
|4  |apply+sum | 11.888130| 11.735319| 11.866468| 11.565903| 11.331314| 6.9911682|
_Table: Benchmarking of rowSums2(), .rowSums(), rowSums() and apply+sum() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowSums2  | 0.015247| 0.0160850| 0.0169416| 0.016566| 0.017089| 0.030695|
|2  |.rowSums  | 0.025000| 0.0258350| 0.0262730| 0.026085| 0.026378| 0.032114|
|3  |rowSums   | 0.026450| 0.0278675| 0.0286912| 0.028517| 0.028805| 0.042015|
|4  |apply+sum | 0.090488| 0.0949630| 0.0983956| 0.096257| 0.098014| 0.209711|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowSums2  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |.rowSums  | 1.639667| 1.606155| 1.550804| 1.574611| 1.543566| 1.046229|
|3  |rowSums   | 1.734768| 1.732515| 1.693542| 1.721417| 1.685587| 1.368790|
|4  |apply+sum | 5.934807| 5.903823| 5.807942| 5.810516| 5.735502| 6.832090|
_Figure: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on double+1000x10 data  as well as rowSums2(), .rowSums(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2,double,1000x10,benchmark.png)
![](figures/rowSums2,double,1000x10,benchmark.png)
_Table: Benchmarking of colSums2() and rowSums2() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|     lq|     mean| median|      uq|    max|
|:--|:--------|------:|------:|--------:|------:|-------:|------:|
|2  |rowSums2 | 15.247| 16.085| 16.94156| 16.566| 17.0890| 30.695|
|1  |colSums2 | 15.349| 16.452| 18.15098| 16.833| 17.8385| 44.521|


|   |expr     |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowSums2 | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colSums2 | 1.00669| 1.022816| 1.071388| 1.016117| 1.043859| 1.450432|
_Figure: Benchmarking of colSums2() and rowSums2() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_vs_rowSums2,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3229067 172.5    4823098 257.6  4823098 257.6
Vcells 6350180  48.5   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colSums2 = colSums2(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colSums = colSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3229061 172.5    4823098 257.6  4823098 257.6
Vcells 6360223  48.6   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowSums2 = rowSums2(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowSums = rowSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colSums  | 0.012628| 0.0133015| 0.0160555| 0.0142175| 0.0157685| 0.067622|
|3  |colSums   | 0.014837| 0.0159330| 0.0209402| 0.0175425| 0.0196850| 0.149822|
|1  |colSums2  | 0.015912| 0.0175560| 0.0212530| 0.0186920| 0.0206910| 0.075122|
|4  |apply+sum | 1.040323| 1.0810995| 1.2354580| 1.1210095| 1.2160890| 2.472880|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colSums  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums   |  1.174929|  1.197835|  1.304235|  1.233867|  1.248375|  2.215581|
|1  |colSums2  |  1.260057|  1.319851|  1.323721|  1.314718|  1.312173|  1.110911|
|4  |apply+sum | 82.382246| 81.276510| 76.949209| 78.847160| 77.121413| 36.569164|
_Table: Benchmarking of rowSums2(), .rowSums(), rowSums() and apply+sum() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowSums2  | 0.015407| 0.0164290| 0.0174836| 0.0170210| 0.0178720| 0.031055|
|2  |.rowSums  | 0.023392| 0.0242505| 0.0252818| 0.0248445| 0.0256135| 0.038056|
|3  |rowSums   | 0.024698| 0.0261375| 0.0275191| 0.0270395| 0.0279945| 0.044590|
|4  |apply+sum | 1.008740| 1.0562705| 1.0764310| 1.0811585| 1.0945220| 1.183795|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowSums2  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |.rowSums  |  1.518271|  1.476079|  1.446029|  1.459638|  1.433164|  1.225439|
|3  |rowSums   |  1.603038|  1.590937|  1.573999|  1.588596|  1.566389|  1.435840|
|4  |apply+sum | 65.472837| 64.293049| 61.568148| 63.519094| 61.242278| 38.119304|
_Figure: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on double+10x1000 data  as well as rowSums2(), .rowSums(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2,double,10x1000,benchmark.png)
![](figures/rowSums2,double,10x1000,benchmark.png)
_Table: Benchmarking of colSums2() and rowSums2() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|     lq|     mean| median|     uq|    max|
|:--|:--------|------:|------:|--------:|------:|------:|------:|
|2  |rowSums2 | 15.407| 16.429| 17.48357| 17.021| 17.872| 31.055|
|1  |colSums2 | 15.912| 17.556| 21.25301| 18.692| 20.691| 75.122|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowSums2 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colSums2 | 1.032777| 1.068598| 1.215599| 1.098173| 1.157733| 2.418999|
_Figure: Benchmarking of colSums2() and rowSums2() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_vs_rowSums2,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3229293 172.5    4823098 257.6  4823098 257.6
Vcells 6351472  48.5   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colSums2 = colSums2(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colSums = colSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3229287 172.5    4823098 257.6  4823098 257.6
Vcells 6451515  49.3   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowSums2 = rowSums2(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowSums = rowSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|       max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|---------:|
|2  |.colSums  | 0.088289| 0.095779| 0.1041843| 0.0997315| 0.1046100|  0.327978|
|3  |colSums   | 0.087420| 0.098849| 0.1225943| 0.1048920| 0.1167910|  0.448507|
|1  |colSums2  | 0.133922| 0.144157| 0.1633626| 0.1498010| 0.1582845|  0.418453|
|4  |apply+sum | 2.318627| 2.525962| 3.0027554| 2.6197280| 2.7411430| 18.059841|


|   |expr      |        min|        lq|      mean|    median|        uq|       max|
|:--|:---------|----------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colSums  |  1.0000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums   |  0.9901573|  1.032053|  1.176706|  1.051744|  1.116442|  1.367491|
|1  |colSums2  |  1.5168594|  1.505100|  1.568016|  1.502043|  1.513092|  1.275857|
|4  |apply+sum | 26.2617880| 26.372811| 28.821570| 26.267809| 26.203451| 55.064184|
_Table: Benchmarking of rowSums2(), .rowSums(), rowSums() and apply+sum() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|       max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|---------:|
|1  |rowSums2  | 0.145482| 0.1524140| 0.1594650| 0.1540050| 0.159219|  0.244443|
|2  |.rowSums  | 0.240348| 0.2537845| 0.2610744| 0.2607295| 0.264773|  0.296027|
|3  |rowSums   | 0.250617| 0.2596495| 0.2654770| 0.2641325| 0.269787|  0.299169|
|4  |apply+sum | 1.820609| 1.9156845| 2.2357388| 1.9471395| 1.987861| 15.676101|


|   |expr      |       min|       lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|--------:|---------:|---------:|---------:|---------:|
|1  |rowSums2  |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |.rowSums  |  1.652081|  1.66510|  1.637190|  1.692994|  1.662948|  1.211027|
|3  |rowSums   |  1.722667|  1.70358|  1.664798|  1.715090|  1.694440|  1.223880|
|4  |apply+sum | 12.514325| 12.56895| 14.020249| 12.643353| 12.485071| 64.129883|
_Figure: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on double+100x1000 data  as well as rowSums2(), .rowSums(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2,double,100x1000,benchmark.png)
![](figures/rowSums2,double,100x1000,benchmark.png)
_Table: Benchmarking of colSums2() and rowSums2() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|      lq|     mean|  median|       uq|     max|
|:--|:--------|-------:|-------:|--------:|-------:|--------:|-------:|
|1  |colSums2 | 133.922| 144.157| 163.3626| 149.801| 158.2845| 418.453|
|2  |rowSums2 | 145.482| 152.414| 159.4650| 154.005| 159.2190| 244.443|


|   |expr     |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colSums2 | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowSums2 | 1.086319| 1.057278| 0.9761412| 1.028064| 1.005904| 0.5841588|
_Figure: Benchmarking of colSums2() and rowSums2() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_vs_rowSums2,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3229515 172.5    4823098 257.6  4823098 257.6
Vcells 6351619  48.5   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colSums2 = colSums2(X, na.rm = FALSE), .colSums = .colSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colSums = colSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3229509 172.5    4823098 257.6  4823098 257.6
Vcells 6451662  49.3   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowSums2 = rowSums2(X, na.rm = FALSE), .rowSums = .rowSums(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowSums = rowSums(X, na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1L, 
+     FUN = sum, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |.colSums  | 0.105567| 0.108316| 0.1114737| 0.1094535| 0.1123680| 0.153814|
|3  |colSums   | 0.109453| 0.111153| 0.1154070| 0.1130235| 0.1163065| 0.167196|
|1  |colSums2  | 0.143455| 0.146769| 0.1506911| 0.1487735| 0.1528065| 0.169400|
|4  |apply+sum | 0.810287| 0.825335| 0.9948875| 0.8455375| 0.8617395| 8.205267|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |.colSums  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |colSums   | 1.036811| 1.026192| 1.035284| 1.032617| 1.035050|  1.087001|
|1  |colSums2  | 1.358900| 1.355008| 1.351808| 1.359239| 1.359876|  1.101330|
|4  |apply+sum | 7.675571| 7.619696| 8.924861| 7.725084| 7.668905| 53.345385|
_Table: Benchmarking of rowSums2(), .rowSums(), rowSums() and apply+sum() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowSums2  | 0.145346| 0.1525745| 0.1577738| 0.1559105| 0.1592050| 0.222492|
|2  |.rowSums  | 0.231137| 0.2631715| 0.2718730| 0.2717335| 0.2730745| 0.439030|
|3  |rowSums   | 0.255505| 0.2660095| 0.2727495| 0.2739465| 0.2762255| 0.307854|
|4  |apply+sum | 0.848995| 0.8709590| 1.0471448| 0.8925565| 0.9189570| 8.536457|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowSums2  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |.rowSums  | 1.590254| 1.724872| 1.723182| 1.742881| 1.715238|  1.973240|
|3  |rowSums   | 1.757909| 1.743473| 1.728738| 1.757075| 1.735030|  1.383663|
|4  |apply+sum | 5.841200| 5.708418| 6.637002| 5.724800| 5.772162| 38.367478|
_Figure: Benchmarking of colSums2(), .colSums(), colSums() and apply+sum() on double+1000x100 data  as well as rowSums2(), .rowSums(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2,double,1000x100,benchmark.png)
![](figures/rowSums2,double,1000x100,benchmark.png)
_Table: Benchmarking of colSums2() and rowSums2() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|   median|       uq|     max|
|:--|:--------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colSums2 | 143.455| 146.7690| 150.6911| 148.7735| 152.8065| 169.400|
|2  |rowSums2 | 145.346| 152.5745| 157.7738| 155.9105| 159.2050| 222.492|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colSums2 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums2 | 1.013182| 1.039555| 1.047001| 1.047972| 1.041873| 1.313412|
_Figure: Benchmarking of colSums2() and rowSums2() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_vs_rowSums2,double,1000x100,benchmark.png)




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
Total processing time was 31.03 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colSums2')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2019-09-10 15:18:23 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>


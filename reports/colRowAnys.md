




[matrixStats]: Benchmark report

---------------------------------------



# colAnys() and rowAnys() benchmarks

This report benchmark the performance of colAnys() and rowAnys() against alternative methods.

## Alternative methods

* apply() + any()
* colSums() > 0 or rowSums() > 0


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
> data <- rmatrices(mode = "logical")
```

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3105951 165.9    4823098 257.6  4823098 257.6
Vcells 5556537  42.4   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, MARGIN = 2L, FUN = any), 
+     `colSums > 0` = (colSums(X) > 0L), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3104473 165.8    4823098 257.6  4823098 257.6
Vcells 5552427  42.4   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, MARGIN = 1L, FUN = any), 
+     `rowSums > 0` = (rowSums(X) > 0L), unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnys     | 0.001390| 0.0016940| 0.0022051| 0.0021140| 0.0023655| 0.015568|
|3  |colSums > 0 | 0.003458| 0.0038020| 0.0049979| 0.0043525| 0.0049425| 0.050144|
|2  |apply+any   | 0.019866| 0.0211005| 0.0221507| 0.0216485| 0.0220590| 0.070821|


|   |expr        |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colAnys     |  1.00000|  1.000000|  1.000000|  1.000000| 1.000000| 1.000000|
|3  |colSums > 0 |  2.48777|  2.244392|  2.266558|  2.058893| 2.089410| 3.220966|
|2  |apply+any   | 14.29209| 12.456021| 10.045350| 10.240539| 9.325301| 4.549139|
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnys     | 0.001402| 0.0016375| 0.0021394| 0.0021125| 0.0022790| 0.015682|
|3  |rowSums > 0 | 0.003741| 0.0041025| 0.0049833| 0.0046390| 0.0050425| 0.043333|
|2  |apply+any   | 0.019352| 0.0201135| 0.0214300| 0.0205615| 0.0209755| 0.069051|


|   |expr        |       min|        lq|      mean|   median|       uq|      max|
|:--|:-----------|---------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowAnys     |  1.000000|  1.000000|  1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowSums > 0 |  2.668331|  2.505343|  2.329326| 2.195976| 2.212593| 2.763232|
|2  |apply+any   | 13.803138| 12.283053| 10.016986| 9.733254| 9.203817| 4.403201|
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 10x10 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,10x10,benchmark.png)
![](figures/rowAnys,10x10,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|     uq|    max|
|:--|:-------|-----:|------:|-------:|------:|------:|------:|
|2  |rowAnys | 1.402| 1.6375| 2.13937| 2.1125| 2.2790| 15.682|
|1  |colAnys | 1.390| 1.6940| 2.20507| 2.1140| 2.3655| 15.568|


|   |expr    |       min|       lq|    mean|  median|       uq|       max|
|:--|:-------|---------:|--------:|-------:|-------:|--------:|---------:|
|2  |rowAnys | 1.0000000| 1.000000| 1.00000| 1.00000| 1.000000| 1.0000000|
|1  |colAnys | 0.9914408| 1.034504| 1.03071| 1.00071| 1.037955| 0.9927305|
_Figure: Benchmarking of colAnys() and rowAnys() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3103089 165.8    4823098 257.6  4823098 257.6
Vcells 5358662  40.9   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, MARGIN = 2L, FUN = any), 
+     `colSums > 0` = (colSums(X) > 0L), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3103083 165.8    4823098 257.6  4823098 257.6
Vcells 5363705  41.0   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, MARGIN = 1L, FUN = any), 
+     `rowSums > 0` = (rowSums(X) > 0L), unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnys     | 0.002094| 0.0028550| 0.0039394| 0.0033985| 0.0039890| 0.042228|
|3  |colSums > 0 | 0.013027| 0.0150870| 0.0162799| 0.0158300| 0.0169345| 0.031250|
|2  |apply+any   | 0.194028| 0.2043845| 0.2124755| 0.2131895| 0.2189605| 0.290466|


|   |expr        |       min|        lq|      mean|    median|       uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|--------:|---------:|
|1  |colAnys     |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000| 1.0000000|
|3  |colSums > 0 |  6.221108|  5.284413|  4.132589|  4.657937|  4.24530| 0.7400303|
|2  |apply+any   | 92.659026| 71.588266| 53.936006| 62.730469| 54.89108| 6.8785166|
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowAnys     | 0.008233| 0.009590| 0.0110765| 0.0103730| 0.0109510| 0.029030|
|3  |rowSums > 0 | 0.038778| 0.041919| 0.0445027| 0.0432555| 0.0445760| 0.091330|
|2  |apply+any   | 0.153717| 0.160728| 0.1751154| 0.1649510| 0.1720935| 0.390584|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowAnys     |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowSums > 0 |  4.710069|  4.371116|  4.017758|  4.170009|  4.070496|  3.146056|
|2  |apply+any   | 18.670837| 16.759958| 15.809620| 15.901957| 15.714866| 13.454495|
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 100x100 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,100x100,benchmark.png)
![](figures/rowAnys,100x100,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|    lq|     mean|  median|     uq|    max|
|:--|:-------|-----:|-----:|--------:|-------:|------:|------:|
|1  |colAnys | 2.094| 2.855|  3.93940|  3.3985|  3.989| 42.228|
|2  |rowAnys | 8.233| 9.590| 11.07651| 10.3730| 10.951| 29.030|


|   |expr    |     min|       lq|     mean|   median|     uq|       max|
|:--|:-------|-------:|--------:|--------:|--------:|------:|---------:|
|1  |colAnys | 1.00000| 1.000000| 1.000000| 1.000000| 1.0000| 1.0000000|
|2  |rowAnys | 3.93171| 3.359019| 2.811725| 3.052229| 2.7453| 0.6874586|
_Figure: Benchmarking of colAnys() and rowAnys() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3103839 165.8    4823098 257.6  4823098 257.6
Vcells 5362188  41.0   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, MARGIN = 2L, FUN = any), 
+     `colSums > 0` = (colSums(X) > 0L), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3103833 165.8    4823098 257.6  4823098 257.6
Vcells 5367231  41.0   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, MARGIN = 1L, FUN = any), 
+     `rowSums > 0` = (rowSums(X) > 0L), unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colAnys     | 0.001448| 0.0020635| 0.0027680| 0.002758| 0.0030760| 0.015448|
|3  |colSums > 0 | 0.012451| 0.0142265| 0.0154602| 0.014696| 0.0156190| 0.057503|
|2  |apply+any   | 0.110107| 0.1234215| 0.1274607| 0.126484| 0.1292025| 0.169070|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAnys     |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums > 0 |  8.598757|  6.894354|  5.585248|  5.328499|  5.077698|  3.722359|
|2  |apply+any   | 76.040746| 59.811728| 46.047272| 45.860769| 42.003414| 10.944459|
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowAnys     | 0.008533| 0.009424| 0.0102760| 0.0099015| 0.0103945| 0.037549|
|2  |apply+any   | 0.070169| 0.072670| 0.0751130| 0.0739815| 0.0753915| 0.143661|
|3  |rowSums > 0 | 0.141424| 0.150549| 0.1525922| 0.1535900| 0.1541930| 0.171339|


|   |expr        |       min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnys     |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|2  |apply+any   |  8.223251|  7.711163|  7.309587|  7.471747|  7.253018| 3.825961|
|3  |rowSums > 0 | 16.573772| 15.975064| 14.849434| 15.511791| 14.834095| 4.563078|
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 1000x10 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,1000x10,benchmark.png)
![](figures/rowAnys,1000x10,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|     mean| median|      uq|    max|
|:--|:-------|-----:|------:|--------:|------:|-------:|------:|
|1  |colAnys | 1.448| 2.0635|  2.76804| 2.7580|  3.0760| 15.448|
|2  |rowAnys | 8.533| 9.4240| 10.27596| 9.9015| 10.3945| 37.549|


|   |expr    |      min|       lq|    mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colAnys | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowAnys | 5.892956| 4.566998| 3.71236| 3.590101| 3.379226| 2.430671|
_Figure: Benchmarking of colAnys() and rowAnys() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3104052 165.8    4823098 257.6  4823098 257.6
Vcells 5362927  41.0   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, MARGIN = 2L, FUN = any), 
+     `colSums > 0` = (colSums(X) > 0L), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3104046 165.8    4823098 257.6  4823098 257.6
Vcells 5367970  41.0   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, MARGIN = 1L, FUN = any), 
+     `rowSums > 0` = (rowSums(X) > 0L), unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnys     | 0.008701| 0.0098240| 0.0118657| 0.0114400| 0.0126275| 0.024271|
|3  |colSums > 0 | 0.016445| 0.0183785| 0.0200063| 0.0193640| 0.0208385| 0.031541|
|2  |apply+any   | 0.828345| 0.9680015| 0.9873126| 0.9863635| 1.0040690| 1.392585|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAnys     |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums > 0 |  1.890013|  1.870776|  1.686054|  1.692657|  1.650248|  1.299534|
|2  |apply+any   | 95.201126| 98.534355| 83.206995| 86.220586| 79.514472| 57.376499|
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnys     | 0.021039| 0.0242720| 0.0267389| 0.0258210| 0.0277865| 0.061353|
|3  |rowSums > 0 | 0.029282| 0.0359305| 0.0372396| 0.0371795| 0.0385665| 0.058936|
|2  |apply+any   | 0.832654| 0.9650990| 0.9934140| 0.9840800| 1.0134865| 1.574410|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowAnys     |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowSums > 0 |  1.391796|  1.480327|  1.392713|  1.439894|  1.387958|  0.960605|
|2  |apply+any   | 39.576691| 39.761824| 37.152400| 38.111615| 36.474061| 25.661500|
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 10x1000 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,10x1000,benchmark.png)
![](figures/rowAnys,10x1000,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean| median|      uq|    max|
|:--|:-------|------:|------:|--------:|------:|-------:|------:|
|1  |colAnys |  8.701|  9.824| 11.86574| 11.440| 12.6275| 24.271|
|2  |rowAnys | 21.039| 24.272| 26.73889| 25.821| 27.7865| 61.353|


|   |expr    |      min|       lq|     mean|  median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colAnys | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowAnys | 2.417998| 2.470684| 2.253453| 2.25708| 2.200475| 2.527832|
_Figure: Benchmarking of colAnys() and rowAnys() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3104248 165.8    4823098 257.6  4823098 257.6
Vcells 5363423  41.0   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, MARGIN = 2L, FUN = any), 
+     `colSums > 0` = (colSums(X) > 0L), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3104245 165.8    4823098 257.6  4823098 257.6
Vcells 5413471  41.4   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, MARGIN = 1L, FUN = any), 
+     `rowSums > 0` = (rowSums(X) > 0L), unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|       uq|       max|
|:--|:-----------|--------:|---------:|---------:|---------:|--------:|---------:|
|1  |colAnys     | 0.008594| 0.0109170| 0.0127505| 0.0122090| 0.014214|  0.025427|
|3  |colSums > 0 | 0.092457| 0.1063925| 0.1093855| 0.1092725| 0.111572|  0.150328|
|2  |apply+any   | 1.856024| 2.0074280| 2.1746888| 2.0410070| 2.083649| 15.781517|


|   |expr        |       min|        lq|       mean|    median|         uq|        max|
|:--|:-----------|---------:|---------:|----------:|---------:|----------:|----------:|
|1  |colAnys     |   1.00000|   1.00000|   1.000000|   1.00000|   1.000000|   1.000000|
|3  |colSums > 0 |  10.75832|   9.74558|   8.578911|   8.95016|   7.849444|   5.912141|
|2  |apply+any   | 215.96742| 183.88092| 170.557004| 167.17233| 146.591318| 620.659810|
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowAnys     | 0.075368| 0.0842505| 0.0868180| 0.0859365| 0.0877440|  0.106501|
|3  |rowSums > 0 | 0.251784| 0.2817685| 0.2860889| 0.2850715| 0.2926555|  0.312002|
|2  |apply+any   | 1.387346| 1.4996610| 1.6651302| 1.5375075| 1.5614525| 15.125532|


|   |expr        |       min|        lq|      mean|    median|        uq|        max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowAnys     |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|3  |rowSums > 0 |  3.340728|  3.344413|  3.295271|  3.317234|  3.335333|   2.929569|
|2  |apply+any   | 18.407627| 17.800025| 19.179541| 17.891205| 17.795547| 142.022441|
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 100x1000 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,100x1000,benchmark.png)
![](figures/rowAnys,100x1000,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|     uq|     max|
|:--|:-------|------:|-------:|--------:|-------:|------:|-------:|
|1  |colAnys |  8.594| 10.9170| 12.75051| 12.2090| 14.214|  25.427|
|2  |rowAnys | 75.368| 84.2505| 86.81804| 85.9365| 87.744| 106.501|


|   |expr    |      min|       lq|     mean|   median|       uq|    max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|------:|
|1  |colAnys | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000|
|2  |rowAnys | 8.769839| 7.717367| 6.808986| 7.038783| 6.173069| 4.1885|
_Figure: Benchmarking of colAnys() and rowAnys() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3104460 165.8    4823098 257.6  4823098 257.6
Vcells 5364095  41.0   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, MARGIN = 2L, FUN = any), 
+     `colSums > 0` = (colSums(X) > 0L), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3104454 165.8    4823098 257.6  4823098 257.6
Vcells 5414138  41.4   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, MARGIN = 1L, FUN = any), 
+     `rowSums > 0` = (rowSums(X) > 0L), unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnys     | 0.002959| 0.0036735| 0.0048742| 0.0045925| 0.0051095| 0.028564|
|3  |colSums > 0 | 0.088567| 0.1036130| 0.1050840| 0.1070805| 0.1082935| 0.123541|
|2  |apply+any   | 0.578631| 0.6156505| 0.6937663| 0.6299350| 0.6347695| 7.460897|


|   |expr        |      min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAnys     |   1.0000|   1.00000|   1.00000|   1.00000|   1.00000|   1.00000|
|3  |colSums > 0 |  29.9314|  28.20553|  21.55942|  23.31639|  21.19454|   4.32506|
|2  |apply+any   | 195.5495| 167.59235| 142.33556| 137.16603| 124.23319| 261.19931|
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnys     | 0.062466| 0.0746920| 0.0771825| 0.0756720| 0.0778760| 0.137124|
|3  |rowSums > 0 | 0.350291| 0.3957535| 0.4046096| 0.4067895| 0.4099785| 0.453041|
|2  |apply+any   | 0.636880| 0.6543340| 0.7361880| 0.6596750| 0.6788600| 7.077827|


|   |expr        |       min|       lq|     mean|   median|       uq|       max|
|:--|:-----------|---------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAnys     |  1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |rowSums > 0 |  5.607707| 5.298472| 5.242247| 5.375694| 5.264504|  3.303878|
|2  |apply+any   | 10.195626| 8.760430| 9.538279| 8.717557| 8.717191| 51.616252|
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 1000x100 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,1000x100,benchmark.png)
![](figures/rowAnys,1000x100,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|     max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colAnys |  2.959|  3.6735|  4.87416|  4.5925|  5.1095|  28.564|
|2  |rowAnys | 62.466| 74.6920| 77.18248| 75.6720| 77.8760| 137.124|


|   |expr    |      min|       lq|     mean|  median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colAnys |  1.00000|  1.00000|  1.00000|  1.0000|  1.00000| 1.000000|
|2  |rowAnys | 21.11051| 20.33265| 15.83503| 16.4773| 15.24141| 4.800588|
_Figure: Benchmarking of colAnys() and rowAnys() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,1000x100,benchmark.png)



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
Total processing time was 13.32 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colAnys')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2019-09-10 14:58:44 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>




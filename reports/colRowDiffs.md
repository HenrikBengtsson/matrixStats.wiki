





[matrixStats]: Benchmark report

---------------------------------------



# colDiffs() and rowDiffs() benchmarks

This report benchmark the performance of colDiffs() and rowDiffs() against alternative methods.

## Alternative methods

* apply() + diff()
* apply() + diff2()
* diff()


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
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1575056 84.2    2637877 140.9  2637877 140.9
Vcells 2888264 22.1    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1574783 84.2    2637877 140.9  2637877 140.9
Vcells 2888321 22.1    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs    | 0.001642| 0.0024685| 0.0037955| 0.0027470| 0.0030240| 0.091189|
|4  |diff        | 0.007837| 0.0092815| 0.0111380| 0.0102505| 0.0111450| 0.036777|
|3  |apply+diff2 | 0.039746| 0.0417545| 0.0466513| 0.0426775| 0.0448670| 0.199648|
|2  |apply+diff  | 0.083255| 0.0854405| 0.0926055| 0.0885440| 0.0932605| 0.178620|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|4  |diff        |  4.772838|  3.759976|  2.934572|  3.731525|  3.685516| 0.4033052|
|3  |apply+diff2 | 24.205846| 16.914928| 12.291335| 15.536039| 14.836971| 2.1893869|
|2  |apply+diff  | 50.703410| 34.612315| 24.399016| 32.232981| 30.840112| 1.9587889|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    | 0.001509| 0.0018620| 0.0033808| 0.0025780| 0.0028595| 0.096061|
|4  |diff + t    | 0.011243| 0.0126060| 0.0149087| 0.0144115| 0.0152710| 0.066056|
|3  |apply+diff2 | 0.040104| 0.0410580| 0.0428427| 0.0416480| 0.0426590| 0.102656|
|2  |apply+diff  | 0.084034| 0.0858275| 0.0885510| 0.0867980| 0.0903110| 0.109230|


|   |expr        |      min|       lq|      mean|    median|        uq|       max|
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|---------:|
|1  |rowDiffs    |  1.00000|  1.00000|  1.000000|  1.000000|  1.000000| 1.0000000|
|4  |diff + t    |  7.45063|  6.77014|  4.409794|  5.590186|  5.340444| 0.6876464|
|3  |apply+diff2 | 26.57654| 22.05048| 12.672278| 16.155159| 14.918342| 1.0686543|
|2  |apply+diff  | 55.68854| 46.09425| 26.192166| 33.668735| 31.582794| 1.1370900|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+10x10 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,10x10,benchmark.png)
![](figures/rowDiffs,integer,10x10,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |   min|     lq|    mean| median|     uq|    max|
|:--|:--------|-----:|------:|-------:|------:|------:|------:|
|2  |rowDiffs | 1.509| 1.8620| 3.38082|  2.578| 2.8595| 96.061|
|1  |colDiffs | 1.642| 2.4685| 3.79546|  2.747| 3.0240| 91.189|


|   |expr     |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowDiffs | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colDiffs | 1.088138| 1.325725| 1.122645| 1.065555| 1.057527| 0.9492822|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1573361 84.1    2637877 140.9  2637877 140.9
Vcells 2505176 19.2    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1573355 84.1    2637877 140.9  2637877 140.9
Vcells 2510219 19.2    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs    | 0.012053| 0.0139490| 0.0163417| 0.0151290| 0.0172600| 0.033765|
|4  |diff        | 0.107134| 0.1196405| 0.1290124| 0.1287275| 0.1354105| 0.164074|
|3  |apply+diff2 | 0.267503| 0.2955045| 0.4766510| 0.3181855| 0.3429415| 5.800350|
|2  |apply+diff  | 0.759715| 0.8487275| 0.9016204| 0.9033485| 0.9458925| 1.295754|


|   |expr        |       min|        lq|      mean|    median|        uq|        max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|4  |diff        |  8.888575|  8.576995|  7.894655|  8.508659|  7.845336|   4.859292|
|3  |apply+diff2 | 22.193894| 21.184637| 29.167704| 21.031496| 19.869148| 171.785873|
|2  |apply+diff  | 63.031196| 60.845043| 55.172854| 59.709730| 54.802578|  38.375655|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    | 0.012293| 0.0142255| 0.0159782| 0.0153670| 0.0170815| 0.027210|
|4  |diff + t    | 0.121264| 0.1363325| 0.1452171| 0.1456965| 0.1523375| 0.180663|
|3  |apply+diff2 | 0.266504| 0.3008980| 0.4227317| 0.3263890| 0.3380635| 5.483586|
|2  |apply+diff  | 0.765936| 0.8466600| 0.9580012| 0.9155030| 0.9473980| 6.059701|


|   |expr        |       min|       lq|      mean|    median|        uq|        max|
|:--|:-----------|---------:|--------:|---------:|---------:|---------:|----------:|
|1  |rowDiffs    |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|   1.000000|
|4  |diff + t    |  9.864476|  9.58367|  9.088461|  9.481128|  8.918274|   6.639581|
|3  |apply+diff2 | 21.679330| 21.15202| 26.456813| 21.239604| 19.791207| 201.528335|
|2  |apply+diff  | 62.306679| 59.51706| 59.956844| 59.575909| 55.463396| 222.701249|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+100x100 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,100x100,benchmark.png)
![](figures/rowDiffs,integer,100x100,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean| median|      uq|    max|
|:--|:--------|------:|-------:|--------:|------:|-------:|------:|
|1  |colDiffs | 12.053| 13.9490| 16.34174| 15.129| 17.2600| 33.765|
|2  |rowDiffs | 12.293| 14.2255| 15.97818| 15.367| 17.0815| 27.210|


|   |expr     |      min|       lq|      mean|   median|        uq|       max|
|:--|:--------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |colDiffs | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowDiffs | 1.019912| 1.019822| 0.9777527| 1.015731| 0.9896582| 0.8058641|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1574753 84.2    2637877 140.9  2637877 140.9
Vcells 2509329 19.2    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1574747 84.2    2637877 140.9  2637877 140.9
Vcells 2514372 19.2    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs    | 0.012641| 0.0140820| 0.0152586| 0.0149185| 0.0155565| 0.027505|
|4  |diff        | 0.122999| 0.1342615| 0.1640837| 0.1360765| 0.1438375| 2.659118|
|3  |apply+diff2 | 0.146453| 0.1569520| 0.1622765| 0.1616190| 0.1651585| 0.197297|
|2  |apply+diff  | 0.317836| 0.3460830| 0.4126864| 0.3563985| 0.3693200| 2.935339|


|   |expr        |       min|        lq|     mean|    median|        uq|        max|
|:--|:-----------|---------:|---------:|--------:|---------:|---------:|----------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|   1.000000|
|4  |diff        |  9.730164|  9.534264| 10.75350|  9.121326|  9.246135|  96.677622|
|3  |apply+diff2 | 11.585555| 11.145576| 10.63506| 10.833462| 10.616688|   7.173132|
|2  |apply+diff  | 25.143264| 24.576268| 27.04610| 23.889701| 23.740559| 106.720196|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    | 0.013757| 0.0148645| 0.0159785| 0.0154400| 0.0161605| 0.026458|
|4  |diff + t    | 0.139129| 0.1487385| 0.1546315| 0.1517545| 0.1587320| 0.216613|
|3  |apply+diff2 | 0.145829| 0.1573915| 0.2161324| 0.1620650| 0.1669935| 2.701350|
|2  |apply+diff  | 0.310452| 0.3446550| 0.3838817| 0.3548865| 0.3649280| 2.878786|


|   |expr        |      min|       lq|     mean|    median|        uq|        max|
|:--|:-----------|--------:|--------:|--------:|---------:|---------:|----------:|
|1  |rowDiffs    |  1.00000|  1.00000|  1.00000|  1.000000|  1.000000|   1.000000|
|4  |diff + t    | 10.11332| 10.00629|  9.67748|  9.828659|  9.822221|   8.187051|
|3  |apply+diff2 | 10.60035| 10.58842| 13.52646| 10.496438| 10.333436| 102.099554|
|2  |apply+diff  | 22.56684| 23.18645| 24.02490| 22.984877| 22.581480| 108.805881|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+1000x10 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,1000x10,benchmark.png)
![](figures/rowDiffs,integer,1000x10,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colDiffs | 12.641| 14.0820| 15.25863| 14.9185| 15.5565| 27.505|
|2  |rowDiffs | 13.757| 14.8645| 15.97849| 15.4400| 16.1605| 26.458|


|   |expr     |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colDiffs | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowDiffs | 1.088284| 1.055567| 1.047177| 1.034957| 1.038826| 0.9619342|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1574867 84.2    2637877 140.9  2637877 140.9
Vcells 2510073 19.2    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1574861 84.2    2637877 140.9  2637877 140.9
Vcells 2515116 19.2    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs    | 0.011752| 0.0134865| 0.0163577| 0.0156615| 0.0180595| 0.036995|
|4  |diff        | 0.098635| 0.1099980| 0.1170851| 0.1157665| 0.1221690| 0.149861|
|3  |apply+diff2 | 1.703132| 1.8232390| 1.9813237| 1.8724185| 2.0264060| 4.221460|
|2  |apply+diff  | 5.389786| 5.6786345| 6.1451722| 5.9517020| 6.2590370| 9.443187|


|   |expr        |       min|         lq|       mean|     median|         uq|        max|
|:--|:-----------|---------:|----------:|----------:|----------:|----------:|----------:|
|1  |colDiffs    |   1.00000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|4  |diff        |   8.39304|   8.156156|   7.157799|   7.391789|   6.764805|   4.050845|
|3  |apply+diff2 | 144.92274| 135.189931| 121.124837| 119.555502| 112.207204| 114.108934|
|2  |apply+diff  | 458.62713| 421.060653| 375.674585| 380.021199| 346.578643| 255.255764|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    | 0.011023| 0.0127365| 0.0159800| 0.0147405| 0.0184230| 0.037237|
|4  |diff + t    | 0.114326| 0.1270880| 0.1423906| 0.1402905| 0.1503165| 0.266999|
|3  |apply+diff2 | 1.728577| 1.8060250| 2.0724214| 1.8856525| 2.0066625| 5.397974|
|2  |apply+diff  | 5.420686| 5.7306460| 6.1244236| 6.0048555| 6.3225490| 8.496835|


|   |expr        |       min|         lq|       mean|    median|         uq|        max|
|:--|:-----------|---------:|----------:|----------:|---------:|----------:|----------:|
|1  |rowDiffs    |   1.00000|   1.000000|   1.000000|   1.00000|   1.000000|   1.000000|
|4  |diff + t    |  10.37159|   9.978252|   8.910566|   9.51735|   8.159176|   7.170261|
|3  |apply+diff2 | 156.81548| 141.799160| 129.688694| 127.92324| 108.921593| 144.962645|
|2  |apply+diff  | 491.76141| 449.938837| 383.256265| 407.37122| 343.187809| 228.182587|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+10x1000 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,10x1000,benchmark.png)
![](figures/rowDiffs,integer,10x1000,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowDiffs | 11.023| 12.7365| 15.97997| 14.7405| 18.4230| 37.237|
|1  |colDiffs | 11.752| 13.4865| 16.35770| 15.6615| 18.0595| 36.995|


|   |expr     |      min|       lq|     mean|   median|        uq|       max|
|:--|:--------|--------:|--------:|--------:|--------:|---------:|---------:|
|2  |rowDiffs | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|1  |colDiffs | 1.066134| 1.058886| 1.023638| 1.062481| 0.9802692| 0.9935011|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1574973 84.2    2637877 140.9  2637877 140.9
Vcells 2510581 19.2    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1574967 84.2    2637877 140.9  2637877 140.9
Vcells 2560624 19.6    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|       mean|   median|        uq|        max|
|:--|:-----------|--------:|--------:|----------:|--------:|---------:|----------:|
|1  |colDiffs    | 0.111244| 0.127941|  0.1824808| 0.133309|  0.138215|   5.024145|
|4  |diff        | 1.207314| 1.349323|  1.4938523| 1.399928|  1.445307|   6.603784|
|3  |apply+diff2 | 2.781036| 3.153710|  3.8441551| 3.236251|  3.414293|  10.063723|
|2  |apply+diff  | 7.966360| 9.044170| 11.8611397| 9.344655| 13.674942| 132.207695|


|   |expr        |      min|       lq|      mean|   median|       uq|       max|
|:--|:-----------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colDiffs    |  1.00000|  1.00000|  1.000000|  1.00000|  1.00000|  1.000000|
|4  |diff        | 10.85285| 10.54645|  8.186354| 10.50138| 10.45695|  1.314410|
|3  |apply+diff2 | 24.99942| 24.64973| 21.066082| 24.27631| 24.70277|  2.003072|
|2  |apply+diff  | 71.61159| 70.69016| 64.999392| 70.09771| 98.93964| 26.314466|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|       mean|   median|         uq|       max|
|:--|:-----------|--------:|--------:|----------:|--------:|----------:|---------:|
|1  |rowDiffs    | 0.107404| 0.121315|  0.2263281| 0.127279|  0.1310515|  5.152930|
|4  |diff + t    | 1.369777| 1.523893|  1.8716919| 1.573469|  1.6321690|  8.006289|
|3  |apply+diff2 | 2.776149| 3.217958|  3.7703847| 3.325209|  3.4719180| 11.682928|
|2  |apply+diff  | 8.247267| 9.289371| 10.9248582| 9.599723| 13.8216545| 16.379315|


|   |expr        |      min|       lq|      mean|   median|        uq|      max|
|:--|:-----------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowDiffs    |  1.00000|  1.00000|  1.000000|  1.00000|   1.00000| 1.000000|
|4  |diff + t    | 12.75350| 12.56146|  8.269816| 12.36236|  12.45441| 1.553735|
|3  |apply+diff2 | 25.84772| 26.52564| 16.658932| 26.12535|  26.49278| 2.267240|
|2  |apply+diff  | 76.78734| 76.57232| 48.269999| 75.42267| 105.46735| 3.178641|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+100x1000 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,100x1000,benchmark.png)
![](figures/rowDiffs,integer,100x1000,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|      lq|     mean|  median|       uq|      max|
|:--|:--------|-------:|-------:|--------:|-------:|--------:|--------:|
|2  |rowDiffs | 107.404| 121.315| 226.3281| 127.279| 131.0515| 5152.930|
|1  |colDiffs | 111.244| 127.941| 182.4808| 133.309| 138.2150| 5024.145|


|   |expr     |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |rowDiffs | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colDiffs | 1.035753| 1.054618| 0.8062665| 1.047376| 1.054662| 0.9750074|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1575069 84.2    2637877 140.9  2637877 140.9
Vcells 2511164 19.2    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1575072 84.2    2637877 140.9  2637877 140.9
Vcells 2561222 19.6    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |colDiffs    | 0.116034| 0.121764| 0.2184599| 0.126733| 0.130933| 2.554809|
|4  |diff        | 1.111631| 1.240187| 1.4133402| 1.277638| 1.394886| 3.992699|
|3  |apply+diff2 | 1.228725| 1.385374| 1.7077387| 1.417839| 1.472067| 5.125823|
|2  |apply+diff  | 2.947357| 3.289188| 3.9272158| 3.359965| 4.725988| 6.276196|


|   |expr        |       min|       lq|      mean|   median|       uq|      max|
|:--|:-----------|---------:|--------:|---------:|--------:|--------:|--------:|
|1  |colDiffs    |  1.000000|  1.00000|  1.000000|  1.00000|  1.00000| 1.000000|
|4  |diff        |  9.580218| 10.18517|  6.469565| 10.08134| 10.65343| 1.562817|
|3  |apply+diff2 | 10.589353| 11.37754|  7.817174| 11.18760| 11.24290| 2.006343|
|2  |apply+diff  | 25.400805| 27.01281| 17.976830| 26.51216| 36.09470| 2.456620|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|       uq|        max|
|:--|:-----------|--------:|--------:|---------:|---------:|--------:|----------:|
|1  |rowDiffs    | 0.126961| 0.131471| 0.2060901| 0.1348115| 0.138858|   2.574706|
|3  |apply+diff2 | 1.397626| 1.436846| 1.7719971| 1.4680225| 1.537907|   3.999722|
|4  |diff + t    | 1.456119| 1.494962| 1.7190359| 1.5329715| 1.584403|   4.243147|
|2  |apply+diff  | 3.179401| 3.352266| 5.1766512| 3.4740410| 4.480517| 121.455684|


|   |expr        |      min|       lq|      mean|   median|       uq|       max|
|:--|:-----------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowDiffs    |  1.00000|  1.00000|  1.000000|  1.00000|  1.00000|  1.000000|
|3  |apply+diff2 | 11.00831| 10.92900|  8.598166| 10.88945| 11.07539|  1.553468|
|4  |diff + t    | 11.46903| 11.37104|  8.341185| 11.37122| 11.41024|  1.648012|
|2  |apply+diff  | 25.04234| 25.49814| 25.118386| 25.76962| 32.26690| 47.172642|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on integer+1000x100 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,integer,1000x100,benchmark.png)
![](figures/rowDiffs,integer,1000x100,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|      lq|     mean|   median|      uq|      max|
|:--|:--------|-------:|-------:|--------:|--------:|-------:|--------:|
|1  |colDiffs | 116.034| 121.764| 218.4599| 126.7330| 130.933| 2554.809|
|2  |rowDiffs | 126.961| 131.471| 206.0901| 134.8115| 138.858| 2574.706|


|   |expr     |      min|      lq|      mean|   median|       uq|      max|
|:--|:--------|--------:|-------:|---------:|--------:|--------:|--------:|
|1  |colDiffs | 1.000000| 1.00000| 1.0000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs | 1.094171| 1.07972| 0.9433775| 1.063744| 1.060527| 1.007788|
_Figure: Benchmarking of colDiffs() and rowDiffs() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,integer,1000x100,benchmark.png)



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
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1575200 84.2    2637877 140.9  2637877 140.9
Vcells 2626977 20.1    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1575185 84.2    2637877 140.9  2637877 140.9
Vcells 2627105 20.1    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colDiffs    | 0.001528| 0.0023500| 0.0025793| 0.002615| 0.0028060| 0.007353|
|4  |diff        | 0.007565| 0.0088015| 0.0100887| 0.009924| 0.0104920| 0.031580|
|3  |apply+diff2 | 0.040022| 0.0416550| 0.0437148| 0.042350| 0.0433810| 0.111575|
|2  |apply+diff  | 0.082632| 0.0845460| 0.0869985| 0.086246| 0.0887355| 0.104087|


|   |expr        |       min|        lq|      mean|    median|       uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|--------:|---------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|
|4  |diff        |  4.950916|  3.745319|  3.911365|  3.795029|  3.73913|  4.294846|
|3  |apply+diff2 | 26.192408| 17.725532| 16.948064| 16.195029| 15.46009| 15.174079|
|2  |apply+diff  | 54.078534| 35.977021| 33.728993| 32.981262| 31.62349| 14.155719|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    | 0.001411| 0.0017855| 0.0025016| 0.0025705| 0.0028445| 0.011789|
|4  |diff + t    | 0.011346| 0.0127045| 0.0147225| 0.0143235| 0.0152695| 0.059674|
|3  |apply+diff2 | 0.039925| 0.0415895| 0.0432064| 0.0425300| 0.0433075| 0.093019|
|2  |apply+diff  | 0.082277| 0.0847465| 0.0868642| 0.0860405| 0.0887200| 0.098505|


|   |expr        |       min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|4  |diff + t    |  8.041106|  7.115374|  5.885186|  5.572262|  5.368079| 5.061837|
|3  |apply+diff2 | 28.295535| 23.292915| 17.271368| 16.545419| 15.224996| 7.890321|
|2  |apply+diff  | 58.311127| 47.463736| 34.723171| 33.472282| 31.190016| 8.355671|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+10x10 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,10x10,benchmark.png)
![](figures/rowDiffs,double,10x10,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |   min|     lq|    mean| median|     uq|    max|
|:--|:--------|-----:|------:|-------:|------:|------:|------:|
|2  |rowDiffs | 1.411| 1.7855| 2.50162| 2.5705| 2.8445| 11.789|
|1  |colDiffs | 1.528| 2.3500| 2.57934| 2.6150| 2.8060|  7.353|


|   |expr     |     min|       lq|     mean|   median|        uq|      max|
|:--|:--------|-------:|--------:|--------:|--------:|---------:|--------:|
|2  |rowDiffs | 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |colDiffs | 1.08292| 1.316158| 1.031068| 1.017312| 0.9864651| 0.623717|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1575296 84.2    2637877 140.9  2637877 140.9
Vcells 2627896 20.1    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1575290 84.2    2637877 140.9  2637877 140.9
Vcells 2637939 20.2    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs    | 0.010242| 0.0115765| 0.0128805| 0.0122020| 0.0134895| 0.019667|
|4  |diff        | 0.070372| 0.0734450| 0.0771269| 0.0750345| 0.0783185| 0.125992|
|3  |apply+diff2 | 0.323517| 0.3335815| 0.4388027| 0.3448420| 0.3553900| 5.026855|
|2  |apply+diff  | 0.869994| 0.8884895| 1.0769330| 0.9168005| 0.9753320| 5.732134|


|   |expr        |       min|        lq|      mean|    median|        uq|        max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|4  |diff        |  6.870924|  6.344318|  5.987874|  6.149361|  5.805886|   6.406264|
|3  |apply+diff2 | 31.587288| 28.815402| 34.067158| 28.261105| 26.345676| 255.598464|
|2  |apply+diff  | 84.943761| 76.749406| 83.609433| 75.135265| 72.303050| 291.459501|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    | 0.010365| 0.0114955| 0.0133381| 0.0123415| 0.0142985| 0.024380|
|4  |diff + t    | 0.085796| 0.0896105| 0.1418435| 0.0931020| 0.1007720| 4.683934|
|3  |apply+diff2 | 0.325210| 0.3330985| 0.4485904| 0.3434395| 0.3570240| 5.635895|
|2  |apply+diff  | 0.872254| 0.8894140| 1.0168058| 0.9124445| 0.9392490| 5.912110|


|   |expr        |       min|        lq|     mean|    median|        uq|      max|
|:--|:-----------|---------:|---------:|--------:|---------:|---------:|--------:|
|1  |rowDiffs    |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|   1.0000|
|4  |diff + t    |  8.277472|  7.795268| 10.63445|  7.543816|  7.047732| 192.1220|
|3  |apply+diff2 | 31.375784| 28.976426| 33.63221| 27.828019| 24.969332| 231.1688|
|2  |apply+diff  | 84.153787| 77.370623| 76.23307| 73.933031| 65.688639| 242.4984|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+100x100 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,100x100,benchmark.png)
![](figures/rowDiffs,double,100x100,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colDiffs | 10.242| 11.5765| 12.88052| 12.2020| 13.4895| 19.667|
|2  |rowDiffs | 10.365| 11.4955| 13.33812| 12.3415| 14.2985| 24.380|


|   |expr     |      min|        lq|     mean|   median|       uq|     max|
|:--|:--------|--------:|---------:|--------:|--------:|--------:|-------:|
|1  |colDiffs | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowDiffs | 1.012009| 0.9930031| 1.035527| 1.011433| 1.059973| 1.23964|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1575401 84.2    2637877 140.9  2637877 140.9
Vcells 2628905 20.1    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1575395 84.2    2637877 140.9  2637877 140.9
Vcells 2638948 20.2    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs    | 0.009491| 0.0110030| 0.0123852| 0.0115525| 0.0124640| 0.026811|
|4  |diff        | 0.074516| 0.0777960| 0.1062764| 0.0795005| 0.0834325| 2.475032|
|3  |apply+diff2 | 0.156653| 0.1615260| 0.2221692| 0.1651060| 0.1718770| 3.245680|
|2  |apply+diff  | 0.298532| 0.3141435| 0.3740140| 0.3201870| 0.3340740| 2.746558|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.00000|
|4  |diff        |  7.851228|  7.070435|  8.580889|  6.881671|  6.693878|  92.31405|
|3  |apply+diff2 | 16.505426| 14.680178| 17.938207| 14.291798| 13.789875| 121.05777|
|2  |apply+diff  | 31.454220| 28.550713| 30.198337| 27.715819| 26.803113| 102.44146|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    | 0.009976| 0.0113405| 0.0132554| 0.0121850| 0.0142120| 0.023817|
|4  |diff + t    | 0.091404| 0.0960215| 0.1356553| 0.1005920| 0.1074735| 3.135715|
|3  |apply+diff2 | 0.154393| 0.1651330| 0.2216397| 0.1691885| 0.1757725| 2.548409|
|2  |apply+diff  | 0.303221| 0.3212555| 0.3999352| 0.3262130| 0.3431760| 3.686566|


|   |expr        |      min|        lq|     mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|--------:|---------:|---------:|--------:|
|1  |rowDiffs    |  1.00000|  1.000000|  1.00000|  1.000000|  1.000000|   1.0000|
|4  |diff + t    |  9.16239|  8.467131| 10.23393|  8.255396|  7.562166| 131.6587|
|3  |apply+diff2 | 15.47644| 14.561351| 16.72066| 13.884982| 12.367893| 106.9996|
|2  |apply+diff  | 30.39505| 28.328160| 30.17140| 26.771687| 24.146918| 154.7872|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+1000x10 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,1000x10,benchmark.png)
![](figures/rowDiffs,double,1000x10,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |   min|      lq|     mean|  median|     uq|    max|
|:--|:--------|-----:|-------:|--------:|-------:|------:|------:|
|1  |colDiffs | 9.491| 11.0030| 12.38525| 11.5525| 12.464| 26.811|
|2  |rowDiffs | 9.976| 11.3405| 13.25544| 12.1850| 14.212| 23.817|


|   |expr     |      min|       lq|    mean|  median|       uq|       max|
|:--|:--------|--------:|--------:|-------:|-------:|--------:|---------:|
|1  |colDiffs | 1.000000| 1.000000| 1.00000| 1.00000| 1.000000| 1.0000000|
|2  |rowDiffs | 1.051101| 1.030674| 1.07026| 1.05475| 1.140244| 0.8883294|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1575515 84.2    2637877 140.9  2637877 140.9
Vcells 2628983 20.1    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1575509 84.2    2637877 140.9  2637877 140.9
Vcells 2639026 20.2    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|       max|
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|---------:|
|1  |colDiffs    | 0.009062| 0.0111025| 0.0142790| 0.013706| 0.0163145|  0.035792|
|4  |diff        | 0.064824| 0.0706460| 0.0776132| 0.074829| 0.0821375|  0.138079|
|3  |apply+diff2 | 1.832917| 1.9523650| 2.1634350| 2.009698| 2.1313450| 10.113651|
|2  |apply+diff  | 5.650321| 5.9831600| 6.4062630| 6.207400| 6.5054245|  8.613083|


|   |expr        |        min|         lq|     mean|    median|         uq|        max|
|:--|:-----------|----------:|----------:|--------:|---------:|----------:|----------:|
|1  |colDiffs    |   1.000000|   1.000000|   1.0000|   1.00000|   1.000000|   1.000000|
|4  |diff        |   7.153388|   6.363071|   5.4355|   5.45958|   5.034632|   3.857817|
|3  |apply+diff2 | 202.264070| 175.849133| 151.5122| 146.62910| 130.641147| 282.567361|
|2  |apply+diff  | 623.518098| 538.902049| 448.6508| 452.89654| 398.751080| 240.642685|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs    | 0.008679| 0.0100810| 0.0134966| 0.0130190| 0.0164905| 0.022229|
|4  |diff + t    | 0.078362| 0.0884315| 0.0976032| 0.0959565| 0.1058840| 0.146437|
|3  |apply+diff2 | 1.814206| 1.9285265| 2.0903102| 2.0067515| 2.0821430| 4.620533|
|2  |apply+diff  | 5.623056| 5.9701210| 6.3483928| 6.2048915| 6.4450270| 8.511921|


|   |expr        |       min|         lq|       mean|     median|         uq|        max|
|:--|:-----------|---------:|----------:|----------:|----------:|----------:|----------:|
|1  |rowDiffs    |   1.00000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|4  |diff + t    |   9.02892|   8.772096|   7.231692|   7.370497|   6.420909|   6.587656|
|3  |apply+diff2 | 209.03399| 191.303095| 154.876802| 154.140218| 126.263182| 207.860588|
|2  |apply+diff  | 647.89215| 592.215157| 470.369780| 476.602773| 390.832722| 382.919654|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+10x1000 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,10x1000,benchmark.png)
![](figures/rowDiffs,double,10x1000,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |   min|      lq|     mean| median|      uq|    max|
|:--|:--------|-----:|-------:|--------:|------:|-------:|------:|
|2  |rowDiffs | 8.679| 10.0810| 13.49660| 13.019| 16.4905| 22.229|
|1  |colDiffs | 9.062| 11.1025| 14.27895| 13.706| 16.3145| 35.792|


|   |expr     |      min|       lq|     mean|   median|        uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|---------:|--------:|
|2  |rowDiffs | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |colDiffs | 1.044129| 1.101329| 1.057967| 1.052769| 0.9893272| 1.610149|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1575621 84.2    2637877 140.9  2637877 140.9
Vcells 2630171 20.1    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1575615 84.2    2637877 140.9  2637877 140.9
Vcells 2730214 20.9    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|       mean|    median|         uq|        max|
|:--|:-----------|--------:|---------:|----------:|---------:|----------:|----------:|
|1  |colDiffs    | 0.089512| 0.1026330|  0.2732995| 0.1167035|  0.1222470|   4.855565|
|4  |diff        | 0.783227| 0.8212675|  1.1865495| 0.8990255|  0.9439875|   5.513866|
|3  |apply+diff2 | 3.171843| 3.3250080|  7.1221049| 3.5439670|  7.1776580| 123.223476|
|2  |apply+diff  | 8.445581| 8.8922110| 10.6149172| 9.2756300| 13.2789140|  16.663715|


|   |expr        |       min|        lq|      mean|    median|         uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|----------:|---------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|  1.000000|
|4  |diff        |  8.749966|  8.001983|  4.341572|  7.703501|   7.721969|  1.135577|
|3  |apply+diff2 | 35.434836| 32.397065| 26.059709| 30.367273|  58.714390| 25.377783|
|2  |apply+diff  | 94.351383| 86.640856| 38.839874| 79.480307| 108.623639|  3.431880|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|       mean|    median|         uq|        max|
|:--|:-----------|--------:|--------:|----------:|---------:|----------:|----------:|
|1  |rowDiffs    | 0.081737| 0.111765|  0.3370163| 0.1175995|  0.1273815|   5.164326|
|4  |diff + t    | 0.967284| 1.065859|  1.6711076| 1.1144360|  1.1752595|   5.483347|
|3  |apply+diff2 | 3.214779| 3.376886|  4.5120707| 3.5381225|  5.2854725|   8.956331|
|2  |apply+diff  | 8.670200| 9.183594| 13.3692970| 9.6372745| 13.2607505| 128.984490|


|   |expr        |       min|        lq|      mean|    median|         uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|----------:|---------:|
|1  |rowDiffs    |   1.00000|  1.000000|  1.000000|  1.000000|   1.000000|  1.000000|
|4  |diff + t    |  11.83410|  9.536608|  4.958537|  9.476537|   9.226297|  1.061774|
|3  |apply+diff2 |  39.33077| 30.214164| 13.388287| 30.086204|  41.493251|  1.734269|
|2  |apply+diff  | 106.07436| 82.168778| 39.669588| 81.949962| 104.102641| 24.976055|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+100x1000 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,100x1000,benchmark.png)
![](figures/rowDiffs,double,100x1000,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|   median|       uq|      max|
|:--|:--------|------:|-------:|--------:|--------:|--------:|--------:|
|1  |colDiffs | 89.512| 102.633| 273.2995| 116.7035| 122.2470| 4855.565|
|2  |rowDiffs | 81.737| 111.765| 337.0163| 117.5995| 127.3815| 5164.326|


|   |expr     |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs | 0.9131401| 1.088977| 1.233139| 1.007678| 1.042001| 1.063589|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1575726 84.2    2637877 140.9  2637877 140.9
Vcells 2630240 20.1    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colDiffs = colDiffs(X), `apply+diff` = apply(X, MARGIN = 2L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 2L, FUN = diff2), diff = diff(X), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1575720 84.2    2637877 140.9  2637877 140.9
Vcells 2730283 20.9    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowDiffs = rowDiffs(X), `apply+diff` = apply(X, MARGIN = 1L, FUN = diff), 
+     `apply+diff2` = apply(X, MARGIN = 1L, FUN = diff2), `diff + t` = diff(t(X)), unit = "ms")
```

_Table: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|       uq|       max|
|:--|:-----------|--------:|---------:|---------:|--------:|--------:|---------:|
|1  |colDiffs    | 0.084397| 0.0988515| 0.1564298| 0.114117| 0.122937|   2.43478|
|4  |diff        | 0.660363| 0.7148855| 0.9755874| 0.880130| 0.944706|   3.52550|
|3  |apply+diff2 | 1.395777| 1.4505875| 1.9233160| 1.478796| 1.577285|   4.83093|
|2  |apply+diff  | 2.922700| 3.0136485| 5.4466595| 5.082889| 5.271274| 123.12856|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colDiffs    |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |diff        |  7.824484|  7.231914|  6.236581|  7.712523|  7.684473|  1.447975|
|3  |apply+diff2 | 16.538230| 14.674411| 12.295070| 12.958595| 12.830027|  1.984134|
|2  |apply+diff  | 34.630378| 30.486624| 34.818543| 44.541028| 42.877852| 50.570714|
_Table: Benchmarking of rowDiffs(), apply+diff(), apply+diff2() and diff + t() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|       uq|        max|
|:--|:-----------|--------:|--------:|---------:|---------:|--------:|----------:|
|1  |rowDiffs    | 0.092061| 0.108027| 0.1796873| 0.1138875| 0.123290|   2.248444|
|4  |diff + t    | 0.975219| 1.104338| 2.5252657| 1.1256905| 1.179034| 116.722863|
|3  |apply+diff2 | 1.485941| 1.560871| 3.2733376| 1.6125870| 2.010508| 118.119164|
|2  |apply+diff  | 3.103107| 3.163814| 4.3279318| 4.0777045| 5.399440|   6.664137|


|   |expr        |      min|       lq|     mean|    median|        uq|       max|
|:--|:-----------|--------:|--------:|--------:|---------:|---------:|---------:|
|1  |rowDiffs    |  1.00000|  1.00000|  1.00000|  1.000000|  1.000000|  1.000000|
|4  |diff + t    | 10.59318| 10.22280| 14.05367|  9.884232|  9.563095| 51.912729|
|3  |apply+diff2 | 16.14083| 14.44889| 18.21686| 14.159473| 16.307150| 52.533736|
|2  |apply+diff  | 33.70707| 29.28725| 24.08591| 35.804671| 43.794630|  2.963888|
_Figure: Benchmarking of colDiffs(), apply+diff(), apply+diff2() and diff() on double+1000x100 data  as well as rowDiffs(), apply+diff(), apply+diff2() and diff + t() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs,double,1000x100,benchmark.png)
![](figures/rowDiffs,double,1000x100,benchmark.png)
_Table: Benchmarking of colDiffs() and rowDiffs() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|       lq|     mean|   median|      uq|      max|
|:--|:--------|------:|--------:|--------:|--------:|-------:|--------:|
|2  |rowDiffs | 92.061| 108.0270| 179.6873| 113.8875| 123.290| 2248.444|
|1  |colDiffs | 84.397|  98.8515| 156.4298| 114.1170| 122.937| 2434.780|


|   |expr     |       min|        lq|      mean|   median|        uq|      max|
|:--|:--------|---------:|---------:|---------:|--------:|---------:|--------:|
|2  |rowDiffs | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.000000|
|1  |colDiffs | 0.9167508| 0.9150629| 0.8705671| 1.002015| 0.9971368| 1.082873|
_Figure: Benchmarking of colDiffs() and rowDiffs() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_vs_rowDiffs,double,1000x100,benchmark.png)



## Appendix

### Session information
```r
R version 3.4.2 (2017-09-28)
Platform: x86_64-pc-linux-gnu (64-bit)
Running under: Ubuntu 16.04.3 LTS

Matrix products: default
BLAS: /usr/lib/atlas-base/atlas/libblas.so.3.0
LAPACK: /usr/lib/atlas-base/atlas/liblapack.so.3.0

locale:
 [1] LC_CTYPE=en_US.UTF-8       LC_NUMERIC=C               LC_TIME=en_US.UTF-8        LC_COLLATE=en_US.UTF-8    
 [5] LC_MONETARY=en_US.UTF-8    LC_MESSAGES=en_US.UTF-8    LC_PAPER=en_US.UTF-8       LC_NAME=C                 
 [9] LC_ADDRESS=C               LC_TELEPHONE=C             LC_MEASUREMENT=en_US.UTF-8 LC_IDENTIFICATION=C       

attached base packages:
[1] stats     graphics  grDevices utils     datasets  methods   base     

other attached packages:
[1] microbenchmark_1.4-2.1  matrixStats_0.52.2-9000 ggplot2_2.2.1           knitr_1.17             
[5] R.devices_2.15.1-9000   R.utils_2.6.0           R.oo_1.21.0             R.methodsS3_1.7.1      

loaded via a namespace (and not attached):
 [1] Rcpp_0.12.13      compiler_3.4.2    plyr_1.8.4        highr_0.6.1       base64enc_0.1-4   tools_3.4.2      
 [7] digest_0.6.12     tibble_1.3.4      gtable_0.2.0      R.cache_0.12.0    lattice_0.20-35   rlang_0.1.2      
[13] Matrix_1.2-11     mvtnorm_1.0-6     R.rsp_0.41.0-9000 grid_3.4.2        prompt_1.0.0      survival_2.41-3  
[19] multcomp_1.4-7    TH.data_1.0-8     scales_0.5.0      clisymbols_1.2.0  codetools_0.2-15  splines_3.4.2    
[25] MASS_7.3-47       mime_0.5.1        memuse_3.0-1      colorspace_1.3-2  labeling_0.3      sandwich_2.4-0   
[31] lazyeval_0.2.1    munsell_0.4.3     markdown_0.8.1    crayon_1.3.4      Cairo_1.5-9       zoo_1.8-0        
```
Total processing time was 30.36 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colDiffs')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2017-11-04 15:08:37 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>




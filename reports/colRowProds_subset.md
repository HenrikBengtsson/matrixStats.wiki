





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
|1  |colProds_X_S w/ direct               | 0.008335| 0.0088345| 0.0093558| 0.0090470| 0.0093725| 0.022381|
|5  |colProds(X[rows, cols]) w/ direct    | 0.009351| 0.0098235| 0.0101026| 0.0100210| 0.0102770| 0.012095|
|3  |colProds(X, rows, cols) w/ direct    | 0.009300| 0.0098780| 0.0103482| 0.0100930| 0.0104395| 0.016860|
|2  |colProds_X_S w/ expSumLog            | 0.013202| 0.0136635| 0.0145206| 0.0139495| 0.0143005| 0.039509|
|4  |colProds(X, rows, cols) w/ expSumLog | 0.014046| 0.0146175| 0.0149409| 0.0148495| 0.0152320| 0.017517|
|6  |colProds(X[rows, cols]) w/ expSumLog | 0.014133| 0.0146515| 0.0150667| 0.0148520| 0.0151730| 0.019879|


|   |expr                                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds_X_S w/ direct               | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|5  |colProds(X[rows, cols]) w/ direct    | 1.121896| 1.111948| 1.079822| 1.107660| 1.096506| 0.5404137|
|3  |colProds(X, rows, cols) w/ direct    | 1.115777| 1.118116| 1.106065| 1.115618| 1.113844| 0.7533175|
|2  |colProds_X_S w/ expSumLog            | 1.583923| 1.546607| 1.552037| 1.541892| 1.525794| 1.7652920|
|4  |colProds(X, rows, cols) w/ expSumLog | 1.685183| 1.654593| 1.596960| 1.641373| 1.625180| 0.7826728|
|6  |colProds(X[rows, cols]) w/ expSumLog | 1.695621| 1.658441| 1.610409| 1.641649| 1.618885| 0.8882087|
_Table: Benchmarking of rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X, cols, rows) w/ direct(), rowProds(X, cols, rows) w/ expSumLog(), rowProds(X[cols, rows]) w/ direct() and rowProds(X[cols, rows]) w/ expSumLog() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                 |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowProds_X_S w/ direct               | 0.008487| 0.008969| 0.0092722| 0.0091545| 0.0094185| 0.012171|
|5  |rowProds(X[cols, rows]) w/ direct    | 0.009420| 0.010016| 0.0104841| 0.0102610| 0.0105845| 0.019641|
|3  |rowProds(X, cols, rows) w/ direct    | 0.009264| 0.010015| 0.0106323| 0.0103050| 0.0106315| 0.018359|
|2  |rowProds_X_S w/ expSumLog            | 0.013276| 0.013745| 0.0148475| 0.0140990| 0.0145495| 0.056850|
|6  |rowProds(X[cols, rows]) w/ expSumLog | 0.014192| 0.014751| 0.0154335| 0.0151180| 0.0155370| 0.028689|
|4  |rowProds(X, cols, rows) w/ expSumLog | 0.014304| 0.014768| 0.0156930| 0.0151930| 0.0156960| 0.028643|


|   |expr                                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowProds_X_S w/ direct               | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|5  |rowProds(X[cols, rows]) w/ direct    | 1.109933| 1.116735| 1.130704| 1.120869| 1.123799| 1.613754|
|3  |rowProds(X, cols, rows) w/ direct    | 1.091552| 1.116624| 1.146687| 1.125676| 1.128789| 1.508422|
|2  |rowProds_X_S w/ expSumLog            | 1.564275| 1.532501| 1.601290| 1.540117| 1.544779| 4.670939|
|6  |rowProds(X[cols, rows]) w/ expSumLog | 1.672205| 1.644665| 1.664487| 1.651428| 1.649626| 2.357160|
|4  |rowProds(X, cols, rows) w/ expSumLog | 1.685401| 1.646560| 1.692473| 1.659621| 1.666507| 2.353381|
_Figure: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X, rows, cols) w/ direct(), colProds(X, rows, cols) w/ expSumLog(), colProds(X[rows, cols]) w/ direct() and colProds(X[rows, cols]) w/ expSumLog() on 10x10 data  as well as rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X, cols, rows) w/ direct(), rowProds(X, cols, rows) w/ expSumLog(), rowProds(X[cols, rows]) w/ direct() and rowProds(X[cols, rows]) w/ expSumLog() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds_X_S w/ direct,10x10,benchmark.png)
![](figures/rowProds_X_S w/ direct,10x10,benchmark.png)
_Table: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |   min|     lq|    mean| median|     uq|    max|
|:--|:----------------------|-----:|------:|-------:|------:|------:|------:|
|1  |colProds_X_S w/ direct | 8.335| 8.8345| 9.35584| 9.0470| 9.3725| 22.381|
|2  |rowProds_X_S w/ direct | 8.487| 8.9690| 9.27222| 9.1545| 9.4185| 12.171|


|   |expr                   |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colProds_X_S w/ direct | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowProds_X_S w/ direct | 1.018236| 1.015224| 0.9910623| 1.011882| 1.004908| 0.5438095|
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
|1  |colProds_X_S w/ direct               | 0.078847| 0.0888980| 0.1495095| 0.0961960| 0.1018475| 5.391311|
|5  |colProds(X[rows, cols]) w/ direct    | 0.091231| 0.1065700| 0.1121261| 0.1120805| 0.1158660| 0.165706|
|3  |colProds(X, rows, cols) w/ direct    | 0.089964| 0.1075230| 0.1122844| 0.1127430| 0.1168115| 0.145939|
|2  |colProds_X_S w/ expSumLog            | 0.231639| 0.2609455| 0.2771716| 0.2797280| 0.2868470| 0.373261|
|4  |colProds(X, rows, cols) w/ expSumLog | 0.242667| 0.2738835| 0.3426618| 0.2946255| 0.3023910| 5.720137|
|6  |colProds(X[rows, cols]) w/ expSumLog | 0.249010| 0.2782340| 0.2926897| 0.2957645| 0.3025780| 0.364064|


|   |expr                                 |      min|       lq|      mean|   median|       uq|       max|
|:--|:------------------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colProds_X_S w/ direct               | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|5  |colProds(X[rows, cols]) w/ direct    | 1.157064| 1.198790| 0.7499597| 1.165126| 1.137642| 0.0307358|
|3  |colProds(X, rows, cols) w/ direct    | 1.140995| 1.209510| 0.7510182| 1.172013| 1.146926| 0.0270693|
|2  |colProds_X_S w/ expSumLog            | 2.937829| 2.935336| 1.8538723| 2.907896| 2.816436| 0.0692338|
|4  |colProds(X, rows, cols) w/ expSumLog | 3.077695| 3.080874| 2.2919060| 3.062762| 2.969057| 1.0609918|
|6  |colProds(X[rows, cols]) w/ expSumLog | 3.158142| 3.129812| 1.9576658| 3.074603| 2.970893| 0.0675279|
_Table: Benchmarking of rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X, cols, rows) w/ direct(), rowProds(X, cols, rows) w/ expSumLog(), rowProds(X[cols, rows]) w/ direct() and rowProds(X[cols, rows]) w/ expSumLog() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowProds_X_S w/ direct               | 0.074954| 0.0866635| 0.0905857| 0.0896255| 0.0948025| 0.119931|
|5  |rowProds(X[cols, rows]) w/ direct    | 0.088848| 0.1031675| 0.1071543| 0.1070055| 0.1107510| 0.169132|
|3  |rowProds(X, cols, rows) w/ direct    | 0.087723| 0.1039870| 0.1083443| 0.1070720| 0.1122005| 0.164150|
|2  |rowProds_X_S w/ expSumLog            | 0.231956| 0.2654785| 0.2743130| 0.2752225| 0.2826560| 0.350915|
|6  |rowProds(X[cols, rows]) w/ expSumLog | 0.247474| 0.2849320| 0.3446842| 0.2910500| 0.2963345| 5.695483|
|4  |rowProds(X, cols, rows) w/ expSumLog | 0.245661| 0.2795900| 0.3421822| 0.2927890| 0.3037635| 5.525505|


|   |expr                                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds_X_S w/ direct               | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|5  |rowProds(X[cols, rows]) w/ direct    | 1.185367| 1.190438| 1.182905| 1.193918| 1.168229|  1.410244|
|3  |rowProds(X, cols, rows) w/ direct    | 1.170358| 1.199894| 1.196041| 1.194660| 1.183518|  1.368704|
|2  |rowProds_X_S w/ expSumLog            | 3.094645| 3.063325| 3.028214| 3.070806| 2.981525|  2.925974|
|6  |rowProds(X[cols, rows]) w/ expSumLog | 3.301678| 3.287797| 3.805060| 3.247402| 3.125809| 47.489665|
|4  |rowProds(X, cols, rows) w/ expSumLog | 3.277490| 3.226156| 3.777440| 3.266805| 3.204172| 46.072367|
_Figure: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X, rows, cols) w/ direct(), colProds(X, rows, cols) w/ expSumLog(), colProds(X[rows, cols]) w/ direct() and colProds(X[rows, cols]) w/ expSumLog() on 100x100 data  as well as rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X, cols, rows) w/ direct(), rowProds(X, cols, rows) w/ expSumLog(), rowProds(X[cols, rows]) w/ direct() and rowProds(X[cols, rows]) w/ expSumLog() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds_X_S w/ direct,100x100,benchmark.png)
![](figures/rowProds_X_S w/ direct,100x100,benchmark.png)
_Table: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |    min|      lq|      mean|  median|       uq|      max|
|:--|:----------------------|------:|-------:|---------:|-------:|--------:|--------:|
|2  |rowProds_X_S w/ direct | 74.954| 86.6635|  90.58574| 89.6255|  94.8025|  119.931|
|1  |colProds_X_S w/ direct | 78.847| 88.8980| 149.50954| 96.1960| 101.8475| 5391.311|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowProds_X_S w/ direct | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|1  |colProds_X_S w/ direct | 1.051939| 1.025784| 1.650475| 1.073311| 1.074312| 44.95344|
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
|1  |colProds_X_S w/ direct               | 0.035999| 0.0416740| 0.0434319| 0.0435775| 0.0456045| 0.052359|
|3  |colProds(X, rows, cols) w/ direct    | 0.050568| 0.0557875| 0.0597002| 0.0597700| 0.0630160| 0.070065|
|5  |colProds(X[rows, cols]) w/ direct    | 0.050738| 0.0563405| 0.0883780| 0.0601530| 0.0627275| 2.865571|
|2  |colProds_X_S w/ expSumLog            | 0.161579| 0.1821680| 0.1895914| 0.1910185| 0.1932385| 0.240377|
|6  |colProds(X[rows, cols]) w/ expSumLog | 0.176098| 0.1954205| 0.2055653| 0.2080420| 0.2154645| 0.253735|
|4  |colProds(X, rows, cols) w/ expSumLog | 0.176059| 0.1949835| 0.2403816| 0.2086575| 0.2153070| 3.613581|


|   |expr                                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds_X_S w/ direct               | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |colProds(X, rows, cols) w/ direct    | 1.404706| 1.338664| 1.374569| 1.371579| 1.381793|  1.338165|
|5  |colProds(X[rows, cols]) w/ direct    | 1.409428| 1.351934| 2.034861| 1.380368| 1.375467| 54.729292|
|2  |colProds_X_S w/ expSumLog            | 4.488430| 4.371263| 4.365252| 4.383420| 4.237268|  4.590940|
|6  |colProds(X[rows, cols]) w/ expSumLog | 4.891747| 4.689267| 4.733043| 4.774069| 4.724632|  4.846063|
|4  |colProds(X, rows, cols) w/ expSumLog | 4.890664| 4.678781| 5.534672| 4.788193| 4.721179| 69.015470|
_Table: Benchmarking of rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X, cols, rows) w/ direct(), rowProds(X, cols, rows) w/ expSumLog(), rowProds(X[cols, rows]) w/ direct() and rowProds(X[cols, rows]) w/ expSumLog() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowProds_X_S w/ direct               | 0.031282| 0.0357080| 0.0375423| 0.0368265| 0.0385375| 0.052434|
|5  |rowProds(X[cols, rows]) w/ direct    | 0.045923| 0.0521985| 0.0565396| 0.0545260| 0.0580890| 0.091628|
|3  |rowProds(X, cols, rows) w/ direct    | 0.045595| 0.0520910| 0.0552199| 0.0550750| 0.0571265| 0.090997|
|2  |rowProds_X_S w/ expSumLog            | 0.162158| 0.1785100| 0.2129547| 0.1849180| 0.1887380| 3.019778|
|6  |rowProds(X[cols, rows]) w/ expSumLog | 0.176443| 0.2012410| 0.2333290| 0.2033025| 0.2100140| 3.120718|
|4  |rowProds(X, cols, rows) w/ expSumLog | 0.178102| 0.1969570| 0.2048952| 0.2034070| 0.2101530| 0.319655|


|   |expr                                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds_X_S w/ direct               | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|5  |rowProds(X[cols, rows]) w/ direct    | 1.468033| 1.461815| 1.506024| 1.480619| 1.507337|  1.747492|
|3  |rowProds(X, cols, rows) w/ direct    | 1.457547| 1.458805| 1.470873| 1.495526| 1.482361|  1.735458|
|2  |rowProds_X_S w/ expSumLog            | 5.183748| 4.999160| 5.672397| 5.021330| 4.897515| 57.591982|
|6  |rowProds(X[cols, rows]) w/ expSumLog | 5.640400| 5.635740| 6.215099| 5.520549| 5.449601| 59.517069|
|4  |rowProds(X, cols, rows) w/ expSumLog | 5.693434| 5.515767| 5.457718| 5.523387| 5.453208|  6.096331|
_Figure: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X, rows, cols) w/ direct(), colProds(X, rows, cols) w/ expSumLog(), colProds(X[rows, cols]) w/ direct() and colProds(X[rows, cols]) w/ expSumLog() on 1000x10 data  as well as rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X, cols, rows) w/ direct(), rowProds(X, cols, rows) w/ expSumLog(), rowProds(X[cols, rows]) w/ direct() and rowProds(X[cols, rows]) w/ expSumLog() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds_X_S w/ direct,1000x10,benchmark.png)
![](figures/rowProds_X_S w/ direct,1000x10,benchmark.png)
_Table: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |    min|     lq|     mean|  median|      uq|    max|
|:--|:----------------------|------:|------:|--------:|-------:|-------:|------:|
|2  |rowProds_X_S w/ direct | 31.282| 35.708| 37.54228| 36.8265| 38.5375| 52.434|
|1  |colProds_X_S w/ direct | 35.999| 41.674| 43.43195| 43.5775| 45.6045| 52.359|


|   |expr                   |     min|       lq|     mean|   median|      uq|       max|
|:--|:----------------------|-------:|--------:|--------:|--------:|-------:|---------:|
|2  |rowProds_X_S w/ direct | 1.00000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|1  |colProds_X_S w/ direct | 1.15079| 1.167077| 1.156881| 1.183319| 1.18338| 0.9985696|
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
|1  |colProds_X_S w/ direct               | 0.514530| 0.5649020| 0.6202710| 0.5897580| 0.6308185| 2.763247|
|3  |colProds(X, rows, cols) w/ direct    | 0.499421| 0.5712325| 0.6104989| 0.6051640| 0.6544305| 0.791035|
|5  |colProds(X[rows, cols]) w/ direct    | 0.506910| 0.5813770| 0.6193024| 0.6194495| 0.6541835| 0.761421|
|2  |colProds_X_S w/ expSumLog            | 0.902327| 1.0018525| 1.0878562| 1.0721580| 1.1309125| 3.060914|
|6  |colProds(X[rows, cols]) w/ expSumLog | 0.919573| 1.0164930| 1.0961625| 1.0777945| 1.1316135| 3.284917|
|4  |colProds(X, rows, cols) w/ expSumLog | 0.912526| 1.0263595| 1.1353198| 1.0885505| 1.1633050| 3.350836|


|   |expr                                 |       min|       lq|      mean|   median|       uq|       max|
|:--|:------------------------------------|---------:|--------:|---------:|--------:|--------:|---------:|
|1  |colProds_X_S w/ direct               | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|3  |colProds(X, rows, cols) w/ direct    | 0.9706353| 1.011206| 0.9842454| 1.026123| 1.037431| 0.2862701|
|5  |colProds(X[rows, cols]) w/ direct    | 0.9851904| 1.029164| 0.9984384| 1.050345| 1.037039| 0.2755530|
|2  |colProds_X_S w/ expSumLog            | 1.7536917| 1.773498| 1.7538401| 1.817963| 1.792770| 1.1077236|
|6  |colProds(X[rows, cols]) w/ expSumLog | 1.7872097| 1.799415| 1.7672315| 1.827520| 1.793881| 1.1887888|
|4  |colProds(X, rows, cols) w/ expSumLog | 1.7735137| 1.816881| 1.8303608| 1.845758| 1.844120| 1.2126444|
_Table: Benchmarking of rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X, cols, rows) w/ direct(), rowProds(X, cols, rows) w/ expSumLog(), rowProds(X[cols, rows]) w/ direct() and rowProds(X[cols, rows]) w/ expSumLog() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                 |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowProds_X_S w/ direct               | 0.490274| 0.5675275| 0.5965003| 0.593961| 0.6243470| 0.957536|
|3  |rowProds(X, cols, rows) w/ direct    | 0.498580| 0.5748240| 0.6004088| 0.596650| 0.6266005| 0.718316|
|5  |rowProds(X[cols, rows]) w/ direct    | 0.511805| 0.5789880| 0.6491467| 0.608633| 0.6410015| 2.787894|
|2  |rowProds_X_S w/ expSumLog            | 0.912129| 1.0224980| 1.0835937| 1.079338| 1.1295550| 1.747471|
|6  |rowProds(X[cols, rows]) w/ expSumLog | 0.912373| 1.0221025| 1.0983393| 1.087847| 1.1200015| 3.303913|
|4  |rowProds(X, cols, rows) w/ expSumLog | 0.931938| 1.0373165| 1.1468969| 1.095376| 1.1410095| 3.929527|


|   |expr                                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds_X_S w/ direct               | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |rowProds(X, cols, rows) w/ direct    | 1.016941| 1.012857| 1.006552| 1.004527| 1.003609| 0.7501713|
|5  |rowProds(X[cols, rows]) w/ direct    | 1.043916| 1.020194| 1.088259| 1.024702| 1.026675| 2.9115292|
|2  |rowProds_X_S w/ expSumLog            | 1.860447| 1.801671| 1.816585| 1.817187| 1.809178| 1.8249664|
|6  |rowProds(X[cols, rows]) w/ expSumLog | 1.860945| 1.800974| 1.841306| 1.831513| 1.793877| 3.4504322|
|4  |rowProds(X, cols, rows) w/ expSumLog | 1.900851| 1.827782| 1.922710| 1.844188| 1.827525| 4.1037904|
_Figure: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X, rows, cols) w/ direct(), colProds(X, rows, cols) w/ expSumLog(), colProds(X[rows, cols]) w/ direct() and colProds(X[rows, cols]) w/ expSumLog() on 10x1000 data  as well as rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X, cols, rows) w/ direct(), rowProds(X, cols, rows) w/ expSumLog(), rowProds(X[cols, rows]) w/ direct() and rowProds(X[cols, rows]) w/ expSumLog() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds_X_S w/ direct,10x1000,benchmark.png)
![](figures/rowProds_X_S w/ direct,10x1000,benchmark.png)
_Table: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |     min|       lq|     mean|  median|       uq|      max|
|:--|:----------------------|-------:|--------:|--------:|-------:|--------:|--------:|
|1  |colProds_X_S w/ direct | 514.530| 564.9020| 620.2710| 589.758| 630.8185| 2763.247|
|2  |rowProds_X_S w/ direct | 490.274| 567.5275| 596.5003| 593.961| 624.3470|  957.536|


|   |expr                   |       min|       lq|      mean|   median|        uq|       max|
|:--|:----------------------|---------:|--------:|---------:|--------:|---------:|---------:|
|1  |colProds_X_S w/ direct | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowProds_X_S w/ direct | 0.9528579| 1.004648| 0.9616769| 1.007127| 0.9897411| 0.3465257|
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



|   |expr                                 |      min|        lq|     mean|   median|        uq|        max|
|:--|:------------------------------------|--------:|---------:|--------:|--------:|---------:|----------:|
|1  |colProds_X_S w/ direct               | 0.768981| 0.8333915| 1.062177| 0.888157| 0.9702655|   6.674414|
|3  |colProds(X, rows, cols) w/ direct    | 0.920571| 0.9765745| 1.174420| 1.038576| 1.1437120|   6.410278|
|5  |colProds(X[rows, cols]) w/ direct    | 0.927027| 1.0037470| 1.385953| 1.075844| 1.1525455|   6.793838|
|2  |colProds_X_S w/ expSumLog            | 2.280018| 2.4990310| 2.711186| 2.653744| 2.8062700|   7.654479|
|4  |colProds(X, rows, cols) w/ expSumLog | 2.487266| 2.6482455| 4.547356| 2.837261| 3.0410060| 145.674266|
|6  |colProds(X[rows, cols]) w/ expSumLog | 2.465007| 2.7004315| 3.346802| 2.957448| 3.1016220|   8.237117|


|   |expr                                 |      min|       lq|     mean|   median|       uq|        max|
|:--|:------------------------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |colProds_X_S w/ direct               | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000000|
|3  |colProds(X, rows, cols) w/ direct    | 1.197131| 1.171808| 1.105672| 1.169361| 1.178762|  0.9604256|
|5  |colProds(X[rows, cols]) w/ direct    | 1.205526| 1.204412| 1.304822| 1.211322| 1.187866|  1.0178928|
|2  |colProds_X_S w/ expSumLog            | 2.964986| 2.998628| 2.552479| 2.987922| 2.892270|  1.1468391|
|4  |colProds(X, rows, cols) w/ expSumLog | 3.234496| 3.177673| 4.281164| 3.194549| 3.134200| 21.8257762|
|6  |colProds(X[rows, cols]) w/ expSumLog | 3.205550| 3.240292| 3.150888| 3.329871| 3.196674|  1.2341334|
_Table: Benchmarking of rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X, cols, rows) w/ direct(), rowProds(X, cols, rows) w/ expSumLog(), rowProds(X[cols, rows]) w/ direct() and rowProds(X[cols, rows]) w/ expSumLog() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                 |      min|        lq|     mean|    median|       uq|      max|
|:--|:------------------------------------|--------:|---------:|--------:|---------:|--------:|--------:|
|1  |rowProds_X_S w/ direct               | 0.786955| 0.9150235| 1.155909| 0.9552575| 1.005359| 6.037389|
|5  |rowProds(X[cols, rows]) w/ direct    | 1.054514| 1.1236850| 1.401411| 1.1660745| 1.224933| 7.464531|
|3  |rowProds(X, cols, rows) w/ direct    | 1.035691| 1.1314655| 1.422349| 1.1678420| 1.209952| 6.866476|
|2  |rowProds_X_S w/ expSumLog            | 2.471921| 2.7179100| 3.042747| 2.8327090| 2.907744| 8.710535|
|6  |rowProds(X[cols, rows]) w/ expSumLog | 2.688698| 2.9113110| 3.332429| 3.0240325| 3.095515| 8.570068|
|4  |rowProds(X, cols, rows) w/ expSumLog | 2.670615| 2.9315320| 3.269209| 3.0334125| 3.095870| 8.672551|


|   |expr                                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowProds_X_S w/ direct               | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|5  |rowProds(X[cols, rows]) w/ direct    | 1.339993| 1.228039| 1.212388| 1.220691| 1.218404| 1.236384|
|3  |rowProds(X, cols, rows) w/ direct    | 1.316074| 1.236543| 1.230503| 1.222542| 1.203502| 1.137325|
|2  |rowProds_X_S w/ expSumLog            | 3.141121| 2.970317| 2.632341| 2.965388| 2.892245| 1.442765|
|6  |rowProds(X[cols, rows]) w/ expSumLog | 3.416584| 3.181679| 2.882950| 3.165673| 3.079016| 1.419499|
|4  |rowProds(X, cols, rows) w/ expSumLog | 3.393606| 3.203778| 2.828257| 3.175492| 3.079369| 1.436474|
_Figure: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X, rows, cols) w/ direct(), colProds(X, rows, cols) w/ expSumLog(), colProds(X[rows, cols]) w/ direct() and colProds(X[rows, cols]) w/ expSumLog() on 100x1000 data  as well as rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X, cols, rows) w/ direct(), rowProds(X, cols, rows) w/ expSumLog(), rowProds(X[cols, rows]) w/ direct() and rowProds(X[cols, rows]) w/ expSumLog() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds_X_S w/ direct,100x1000,benchmark.png)
![](figures/rowProds_X_S w/ direct,100x1000,benchmark.png)
_Table: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |     min|       lq|     mean|   median|        uq|      max|
|:--|:----------------------|-------:|--------:|--------:|--------:|---------:|--------:|
|1  |colProds_X_S w/ direct | 768.981| 833.3915| 1062.177| 888.1570|  970.2655| 6674.414|
|2  |rowProds_X_S w/ direct | 786.955| 915.0235| 1155.909| 955.2575| 1005.3585| 6037.389|


|   |expr                   |      min|       lq|     mean|  median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|-------:|--------:|---------:|
|1  |colProds_X_S w/ direct | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|2  |rowProds_X_S w/ direct | 1.023374| 1.097952| 1.088245| 1.07555| 1.036169| 0.9045572|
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



|   |expr                                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colProds_X_S w/ direct               | 0.326059| 0.3642705| 0.4454814| 0.3829855| 0.3968915| 3.456533|
|3  |colProds(X, rows, cols) w/ direct    | 0.473215| 0.5067430| 0.7234490| 0.5375005| 0.5688800| 3.281389|
|5  |colProds(X[rows, cols]) w/ direct    | 0.467138| 0.5109295| 0.7154070| 0.5381015| 0.5706105| 3.399247|
|2  |colProds_X_S w/ expSumLog            | 1.552593| 1.6657945| 1.8553882| 1.7191570| 1.8194790| 4.472576|
|6  |colProds(X[rows, cols]) w/ expSumLog | 1.699940| 1.8163165| 2.1018521| 1.9264245| 2.0246330| 6.762666|
|4  |colProds(X, rows, cols) w/ expSumLog | 1.697497| 1.8360780| 2.0547800| 1.9406700| 2.0640245| 5.849899|


|   |expr                                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds_X_S w/ direct               | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |colProds(X, rows, cols) w/ direct    | 1.451317| 1.391117| 1.623971| 1.403449| 1.433339| 0.9493296|
|5  |colProds(X[rows, cols]) w/ direct    | 1.432679| 1.402610| 1.605919| 1.405018| 1.437699| 0.9834267|
|2  |colProds_X_S w/ expSumLog            | 4.761693| 4.572960| 4.164906| 4.488830| 4.584323| 1.2939486|
|6  |colProds(X[rows, cols]) w/ expSumLog | 5.213596| 4.986175| 4.718159| 5.030019| 5.101225| 1.9564882|
|4  |colProds(X, rows, cols) w/ expSumLog | 5.206104| 5.040425| 4.612493| 5.067215| 5.200475| 1.6924181|
_Table: Benchmarking of rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X, cols, rows) w/ direct(), rowProds(X, cols, rows) w/ expSumLog(), rowProds(X[cols, rows]) w/ direct() and rowProds(X[cols, rows]) w/ expSumLog() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowProds_X_S w/ direct               | 0.286061| 0.3354755| 0.5043292| 0.3588635| 0.3906895| 3.832265|
|3  |rowProds(X, cols, rows) w/ direct    | 0.444203| 0.4993610| 0.6506186| 0.5277645| 0.5469725| 4.001797|
|5  |rowProds(X[cols, rows]) w/ direct    | 0.445145| 0.5071865| 0.6801010| 0.5312865| 0.5751175| 3.566248|
|2  |rowProds_X_S w/ expSumLog            | 1.550970| 1.7002945| 1.8488664| 1.7828580| 1.8684000| 5.120730|
|6  |rowProds(X[cols, rows]) w/ expSumLog | 1.669389| 1.8318845| 2.1291769| 1.9267000| 2.0242410| 4.828015|
|4  |rowProds(X, cols, rows) w/ expSumLog | 1.760599| 1.8571815| 2.0712968| 1.9362615| 2.0723940| 4.861712|


|   |expr                                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds_X_S w/ direct               | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |rowProds(X, cols, rows) w/ direct    | 1.552826| 1.488517| 1.290067| 1.470655| 1.400018| 1.0442381|
|5  |rowProds(X[cols, rows]) w/ direct    | 1.556119| 1.511844| 1.348526| 1.480470| 1.472058| 0.9305849|
|2  |rowProds_X_S w/ expSumLog            | 5.421816| 5.068312| 3.665991| 4.968067| 4.782314| 1.3362150|
|6  |rowProds(X[cols, rows]) w/ expSumLog | 5.835780| 5.460561| 4.221799| 5.368894| 5.181201| 1.2598333|
|4  |rowProds(X, cols, rows) w/ expSumLog | 6.154628| 5.535968| 4.107033| 5.395538| 5.304453| 1.2686263|
_Figure: Benchmarking of colProds_X_S w/ direct(), colProds_X_S w/ expSumLog(), colProds(X, rows, cols) w/ direct(), colProds(X, rows, cols) w/ expSumLog(), colProds(X[rows, cols]) w/ direct() and colProds(X[rows, cols]) w/ expSumLog() on 1000x100 data  as well as rowProds_X_S w/ direct(), rowProds_X_S w/ expSumLog(), rowProds(X, cols, rows) w/ direct(), rowProds(X, cols, rows) w/ expSumLog(), rowProds(X[cols, rows]) w/ direct() and rowProds(X[cols, rows]) w/ expSumLog() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds_X_S w/ direct,1000x100,benchmark.png)
![](figures/rowProds_X_S w/ direct,1000x100,benchmark.png)
_Table: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |     min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowProds_X_S w/ direct | 286.061| 335.4755| 504.3292| 358.8635| 390.6895| 3832.265|
|1  |colProds_X_S w/ direct | 326.059| 364.2705| 445.4814| 382.9855| 396.8915| 3456.533|


|   |expr                   |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |rowProds_X_S w/ direct | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colProds_X_S w/ direct | 1.139823| 1.085833| 0.8833147| 1.067218| 1.015875| 0.9019556|
_Figure: Benchmarking of colProds_X_S w/ direct() and rowProds_X_S w/ direct() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds_X_S w/ direct_vs_rowProds_X_S w/ direct,1000x100,benchmark.png)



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
 [1] Rcpp_0.12.13        compiler_3.4.2      plyr_1.8.4          highr_0.6.1         base64enc_0.1-4    
 [6] tools_3.4.2         digest_0.6.12       tibble_1.3.4        gtable_0.2.0        R.cache_0.12.0     
[11] lattice_0.20-35     rlang_0.1.2         Matrix_1.2-11       parallel_3.4.2      mvtnorm_1.0-6      
[16] R.rsp_0.41.0-9000   grid_3.4.2          prompt_1.0.0        Biobase_2.36.2      survival_2.41-3    
[21] multcomp_1.4-7      TH.data_1.0-8       BiocGenerics_0.22.1 scales_0.5.0        clisymbols_1.2.0   
[26] codetools_0.2-15    splines_3.4.2       MASS_7.3-47         mime_0.5.1          memuse_3.0-1       
[31] colorspace_1.3-2    labeling_0.3        sandwich_2.4-0      lazyeval_0.2.1      munsell_0.4.3      
[36] markdown_0.8.1      crayon_1.3.4        Cairo_1.5-9         zoo_1.8-0          
```
Total processing time was 32.38 secs.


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
Copyright Dongcan Jiang. Last updated on 2017-11-04 15:16:00 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>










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
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615770 32.9    1168576 62.5  1168576  62.5
Vcells 827154  6.4    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), 
+     colMads2 = colMads2(X, na.rm = FALSE), `apply+mad` = apply(X, 
+         MARGIN = 2, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614708 32.9    1168576 62.5  1168576  62.5
Vcells 824238  6.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), 
+     rowMads2 = rowMads2(X, na.rm = FALSE), `apply+mad` = apply(X, 
+         MARGIN = 1, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|   median|       uq|      max|
|:---------|--------:|---------:|---------:|--------:|--------:|--------:|
|colMads   | 0.023086| 0.0249195| 0.0289936| 0.026757| 0.029204| 0.206992|
|colMads2  | 0.056295| 0.0598960| 0.0659275| 0.065486| 0.069103| 0.152809|
|apply+mad | 1.427085| 1.4540910| 1.5213319| 1.487663| 1.585145| 1.895231|


|expr      |       min|       lq|      mean|    median|        uq|       max|
|:---------|---------:|--------:|---------:|---------:|---------:|---------:|
|colMads   |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000| 1.0000000|
|colMads2  |  2.438491|  2.40358|  2.273867|  2.447434|  2.366217| 0.7382363|
|apply+mad | 61.816036| 58.35153| 52.471356| 55.599002| 54.278352| 9.1560592|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|    median|        uq|      max|
|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|rowMads   | 0.023108| 0.0250975| 0.0295212| 0.0266285| 0.0295235| 0.236476|
|rowMads2  | 0.055814| 0.0596230| 0.0645345| 0.0638645| 0.0675310| 0.123751|
|apply+mad | 1.426362| 1.4501885| 1.5170097| 1.4854490| 1.5826865| 1.653351|


|expr      |       min|        lq|      mean|    median|        uq|       max|
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|rowMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|rowMads2  |  2.415354|  2.375655|  2.186044|  2.398351|  2.287364| 0.5233131|
|apply+mad | 61.725896| 57.782190| 51.387214| 55.784179| 53.607685| 6.9916228|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+10x10 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,10x10,benchmark.png)
![](figures/rowMads,integer,10x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|     max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|-------:|
|2  |rowMads | 23.108| 25.0975| 29.52115| 26.6285| 29.5235| 236.476|
|1  |colMads | 23.086| 24.9195| 28.99357| 26.7570| 29.2040| 206.992|


|   |expr    |       min|        lq|      mean|   median|        uq|       max|
|:--|:-------|---------:|---------:|---------:|--------:|---------:|---------:|
|2  |rowMads | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colMads | 0.9990479| 0.9929077| 0.9821287| 1.004826| 0.9891781| 0.8753193|
_Figure: Benchmarking of colMads() and rowMads() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614895 32.9    1168576 62.5  1168576  62.5
Vcells 825633  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), 
+     colMads2 = colMads2(X, na.rm = FALSE), `apply+mad` = apply(X, 
+         MARGIN = 2, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614889 32.9    1168576 62.5  1168576  62.5
Vcells 830676  6.4    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), 
+     rowMads2 = rowMads2(X, na.rm = FALSE), `apply+mad` = apply(X, 
+         MARGIN = 1, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |       min|        lq|      mean|    median|        uq|       max|
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|colMads   |  1.428287|  1.441096|  1.465137|  1.449528|  1.475237|  1.795594|
|colMads2  |  1.730486|  1.743176|  1.770666|  1.758136|  1.786578|  1.980808|
|apply+mad | 16.339967| 16.474037| 17.045488| 16.560598| 16.705737| 22.323947|


|expr      |       min|        lq|      mean|    median|        uq|       max|
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|colMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|colMads2  |  1.211581|  1.209619|  1.208533|  1.212902|  1.211044|  1.103149|
|apply+mad | 11.440255| 11.431602| 11.634059| 11.424825| 11.324100| 12.432625|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |       min|        lq|      mean|    median|        uq|       max|
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|rowMads   |  1.428530|  1.446238|  1.462173|  1.455804|  1.468927|  1.597550|
|rowMads2  |  1.721373|  1.735795|  1.767491|  1.763159|  1.785869|  1.909095|
|apply+mad | 16.354717| 16.491669| 17.219951| 16.560025| 16.786206| 32.015272|


|expr      |       min|        lq|      mean|    median|        uq|       max|
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|rowMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|rowMads2  |  1.204996|  1.200214|  1.208811|  1.211124|  1.215764|  1.195014|
|apply+mad | 11.448634| 11.403154| 11.776961| 11.375179| 11.427525| 20.040232|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+100x100 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,100x100,benchmark.png)
![](figures/rowMads,integer,100x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colMads | 1.428287| 1.441096| 1.465137| 1.449528| 1.475237| 1.795594|
|rowMads | 1.428530| 1.446238| 1.462173| 1.455804| 1.468927| 1.597550|


|expr    |     min|       lq|      mean|  median|        uq|       max|
|:-------|-------:|--------:|---------:|-------:|---------:|---------:|
|colMads | 1.00000| 1.000000| 1.0000000| 1.00000| 1.0000000| 1.0000000|
|rowMads | 1.00017| 1.003568| 0.9979769| 1.00433| 0.9957227| 0.8897056|
_Figure: Benchmarking of colMads() and rowMads() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614927 32.9    1168576 62.5  1168576  62.5
Vcells 826108  6.4    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), 
+     colMads2 = colMads2(X, na.rm = FALSE), `apply+mad` = apply(X, 
+         MARGIN = 2, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614921 32.9    1168576 62.5  1168576  62.5
Vcells 831151  6.4    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), 
+     rowMads2 = rowMads2(X, na.rm = FALSE), `apply+mad` = apply(X, 
+         MARGIN = 1, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|     mean|   median|       uq|      max|
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|colMads   | 1.165017| 1.178436| 1.226022| 1.186450| 1.193523| 4.964028|
|colMads2  | 1.657056| 1.671510| 1.680576| 1.678527| 1.686276| 1.752005|
|apply+mad | 3.896038| 3.925880| 4.053839| 3.941120| 3.953389| 7.708275|


|expr      |      min|       lq|     mean|   median|       uq|       max|
|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|colMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|colMads2  | 1.422345| 1.418414| 1.370756| 1.414747| 1.412856| 0.3529402|
|apply+mad | 3.344190| 3.331433| 3.306499| 3.321775| 3.312369| 1.5528267|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|     mean|   median|       uq|      max|
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowMads   | 1.172438| 1.186316| 1.195343| 1.193412| 1.198712| 1.289623|
|rowMads2  | 1.702350| 1.717923| 1.727171| 1.726552| 1.733723| 1.782947|
|apply+mad | 3.901833| 3.946516| 4.113016| 3.962598| 3.973396| 7.818930|


|expr      |      min|       lq|     mean|   median|       uq|      max|
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowMads2  | 1.451974| 1.448116| 1.444916| 1.446736| 1.446321| 1.382534|
|apply+mad | 3.327965| 3.326699| 3.440866| 3.320393| 3.314721| 6.062958|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+1000x10 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,1000x10,benchmark.png)
![](figures/rowMads,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colMads | 1.165017| 1.178436| 1.226022| 1.186450| 1.193523| 4.964028|
|rowMads | 1.172438| 1.186316| 1.195343| 1.193412| 1.198712| 1.289623|


|expr    |     min|       lq|      mean|   median|       uq|       max|
|:-------|-------:|--------:|---------:|--------:|--------:|---------:|
|colMads | 1.00000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|rowMads | 1.00637| 1.006687| 0.9749775| 1.005868| 1.004348| 0.2597937|
_Figure: Benchmarking of colMads() and rowMads() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614966 32.9    1168576 62.5  1168576  62.5
Vcells 826433  6.4    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), 
+     colMads2 = colMads2(X, na.rm = FALSE), `apply+mad` = apply(X, 
+         MARGIN = 2, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614960 32.9    1168576 62.5  1168576  62.5
Vcells 831476  6.4    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), 
+     rowMads2 = rowMads2(X, na.rm = FALSE), `apply+mad` = apply(X, 
+         MARGIN = 1, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |        min|         lq|       mean|    median|         uq|        max|
|:---------|----------:|----------:|----------:|---------:|----------:|----------:|
|colMads   |   1.460502|   1.476536|   1.500855|   1.48401|   1.521613|   1.611775|
|colMads2  |   1.825815|   1.842246|   1.881629|   1.87902|   1.917143|   2.005395|
|apply+mad | 138.428481| 142.431780| 145.105111| 143.93451| 145.013279| 258.531799|


|expr      |       min|        lq|      mean|    median|        uq|        max|
|:---------|---------:|---------:|---------:|---------:|---------:|----------:|
|colMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|colMads2  |  1.250128|  1.247681|  1.253704|  1.266177|  1.259941|   1.244215|
|apply+mad | 94.781439| 96.463433| 96.681606| 96.990227| 95.302308| 160.401916|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |        min|         lq|       mean|     median|         uq|       max|
|:---------|----------:|----------:|----------:|----------:|----------:|---------:|
|rowMads   |   1.464326|   1.476596|   1.508494|   1.484082|   1.554157|   1.59794|
|rowMads2  |   1.829152|   1.847966|   1.906363|   1.890578|   1.957785|   2.02666|
|apply+mad | 138.394972| 142.274004| 144.732311| 143.143699| 144.826019| 259.39295|


|expr      |       min|        lq|      mean|    median|        uq|        max|
|:---------|---------:|---------:|---------:|---------:|---------:|----------:|
|rowMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|rowMads2  |  1.249143|  1.251504|  1.263752|  1.273904|  1.259709|   1.268295|
|apply+mad | 94.511039| 96.352695| 95.944880| 96.452689| 93.186222| 162.329594|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+10x1000 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,10x1000,benchmark.png)
![](figures/rowMads,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colMads | 1.460502| 1.476536| 1.500855| 1.484010| 1.521613| 1.611775|
|rowMads | 1.464326| 1.476596| 1.508494| 1.484082| 1.554157| 1.597940|


|expr    |      min|      lq|    mean|   median|       uq|       max|
|:-------|--------:|-------:|-------:|--------:|--------:|---------:|
|colMads | 1.000000| 1.00000| 1.00000| 1.000000| 1.000000| 1.0000000|
|rowMads | 1.002618| 1.00004| 1.00509| 1.000048| 1.021387| 0.9914163|
_Figure: Benchmarking of colMads() and rowMads() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615000 32.9    1168576 62.5  1168576  62.5
Vcells 827344  6.4    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), 
+     colMads2 = colMads2(X, na.rm = FALSE), `apply+mad` = apply(X, 
+         MARGIN = 2, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614994 32.9    1168576 62.5  1168576  62.5
Vcells 877387  6.7    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), 
+     rowMads2 = rowMads2(X, na.rm = FALSE), `apply+mad` = apply(X, 
+         MARGIN = 1, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |       min|        lq|      mean|    median|        uq|       max|
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|colMads   |  14.11016|  14.17614|  14.27263|  14.22067|  14.29435|  14.76640|
|colMads2  |  16.89971|  16.94848|  17.12294|  17.00759|  17.09992|  23.14804|
|apply+mad | 164.64251| 170.99802| 173.91065| 172.96998| 174.29024| 287.75963|


|expr      |       min|        lq|      mean|    median|        uq|       max|
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|colMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|colMads2  |  1.197698|  1.195564|  1.199705|  1.195977|  1.196271|  1.567615|
|apply+mad | 11.668363| 12.062385| 12.184909| 12.163277| 12.192947| 19.487458|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |       min|        lq|      mean|    median|        uq|       max|
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|rowMads   |  14.12685|  14.22209|  14.46186|  14.32709|  14.69789|  15.23980|
|rowMads2  |  16.88323|  17.06393|  17.35108|  17.26450|  17.50378|  22.91537|
|apply+mad | 165.31368| 172.43714| 173.60632| 173.71969| 174.87262| 191.77003|


|expr      |       min|        lq|      mean|    median|        uq|       max|
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|rowMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|rowMads2  |  1.195116|  1.199819|  1.199782|  1.205025|  1.190904|  1.503653|
|apply+mad | 11.702089| 12.124602| 12.004421| 12.125264| 11.897805| 12.583501|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+100x1000 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,100x1000,benchmark.png)
![](figures/rowMads,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|     mean|   median|       uq|     max|
|:-------|--------:|--------:|--------:|--------:|--------:|-------:|
|colMads | 14.11016| 14.17614| 14.27263| 14.22067| 14.29435| 14.7664|
|rowMads | 14.12685| 14.22209| 14.46186| 14.32709| 14.69789| 15.2398|


|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colMads | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowMads | 1.001183| 1.003241| 1.013259| 1.007483| 1.028231| 1.032059|
_Figure: Benchmarking of colMads() and rowMads() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615036 32.9    1168576 62.5  1168576  62.5
Vcells 827913  6.4    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), 
+     colMads2 = colMads2(X, na.rm = FALSE), `apply+mad` = apply(X, 
+         MARGIN = 2, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615030 32.9    1168576 62.5  1168576  62.5
Vcells 877956  6.7    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), 
+     rowMads2 = rowMads2(X, na.rm = FALSE), `apply+mad` = apply(X, 
+         MARGIN = 1, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|     mean|   median|       uq|       max|
|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|colMads   | 12.40798| 12.51757| 12.57746| 12.56293| 12.61890|  12.83029|
|colMads2  | 16.12294| 16.17395| 16.46877| 16.20770| 16.25981|  20.00316|
|apply+mad | 38.59388| 38.75139| 41.54356| 38.97826| 42.47814| 145.43534|


|expr      |      min|      lq|     mean|   median|       uq|       max|
|:---------|--------:|-------:|--------:|--------:|--------:|---------:|
|colMads   | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|  1.000000|
|colMads2  | 1.299401| 1.29210| 1.309388| 1.290121| 1.288529|  1.559058|
|apply+mad | 3.110409| 3.09576| 3.303017| 3.102641| 3.366232| 11.335314|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|     mean|   median|       uq|       max|
|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|rowMads   | 12.46463| 12.54898| 12.69457| 12.60339| 12.88128|  13.42516|
|rowMads2  | 16.30525| 16.35805| 17.87977| 16.40399| 16.71676| 123.26390|
|apply+mad | 38.66757| 38.88298| 40.65813| 39.16127| 42.63777|  45.93120|


|expr      |      min|       lq|     mean|   median|       uq|      max|
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowMads2  | 1.308121| 1.303536| 1.408458| 1.301554| 1.297757| 9.181562|
|apply+mad | 3.102184| 3.098497| 3.202797| 3.107201| 3.310058| 3.421279|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+1000x100 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,1000x100,benchmark.png)
![](figures/rowMads,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colMads | 12.40798| 12.51757| 12.57746| 12.56293| 12.61890| 12.83029|
|rowMads | 12.46463| 12.54898| 12.69457| 12.60339| 12.88128| 13.42516|


|expr    |      min|      lq|     mean|   median|       uq|      max|
|:-------|--------:|-------:|--------:|--------:|--------:|--------:|
|colMads | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowMads | 1.004566| 1.00251| 1.009311| 1.003221| 1.020792| 1.046364|
_Figure: Benchmarking of colMads() and rowMads() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,1000x100,benchmark.png)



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
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615083 32.9    1168576 62.5  1168576  62.5
Vcells 943651  7.2    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), 
+     colMads2 = colMads2(X, na.rm = FALSE), `apply+mad` = apply(X, 
+         MARGIN = 2, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615068 32.9    1168576 62.5  1168576  62.5
Vcells 943779  7.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), 
+     rowMads2 = rowMads2(X, na.rm = FALSE), `apply+mad` = apply(X, 
+         MARGIN = 1, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|      mean|    median|       uq|      max|
|:---------|--------:|--------:|---------:|---------:|--------:|--------:|
|colMads   | 0.028837| 0.030918| 0.0325270| 0.0318465| 0.033924| 0.047393|
|colMads2  | 0.058934| 0.063373| 0.0691433| 0.0688265| 0.072912| 0.125121|
|apply+mad | 1.426298| 1.458795| 1.5235126| 1.4885645| 1.589964| 1.635555|


|expr      |       min|        lq|      mean|    median|        uq|       max|
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|colMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|colMads2  |  2.043694|  2.049712|  2.125717|  2.161195|  2.149275|  2.640073|
|apply+mad | 49.460693| 47.182725| 46.838340| 46.741855| 46.868412| 34.510476|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|   median|       uq|      max|
|:---------|--------:|---------:|---------:|--------:|--------:|--------:|
|rowMads   | 0.028819| 0.0311950| 0.0329899| 0.032184| 0.034320| 0.044339|
|rowMads2  | 0.059327| 0.0628545| 0.0676560| 0.066319| 0.071172| 0.125842|
|apply+mad | 1.435333| 1.4636810| 1.5269874| 1.495475| 1.591255| 1.647643|


|expr      |       min|       lq|      mean|   median|        uq|       max|
|:---------|---------:|--------:|---------:|--------:|---------:|---------:|
|rowMads   |  1.000000|  1.00000|  1.000000|  1.00000|  1.000000|  1.000000|
|rowMads2  |  2.058607|  2.01489|  2.050809|  2.06062|  2.073776|  2.838179|
|apply+mad | 49.805094| 46.92037| 46.286485| 46.46640| 46.365254| 37.160130|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+10x10 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,10x10,benchmark.png)
![](figures/rowMads,double,10x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |    min|     lq|     mean|  median|     uq|    max|
|:-------|------:|------:|--------:|-------:|------:|------:|
|colMads | 28.837| 30.918| 32.52704| 31.8465| 33.924| 47.393|
|rowMads | 28.819| 31.195| 32.98992| 32.1840| 34.320| 44.339|


|expr    |       min|       lq|     mean|   median|       uq|       max|
|:-------|---------:|--------:|--------:|--------:|--------:|---------:|
|colMads | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|rowMads | 0.9993758| 1.008959| 1.014231| 1.010598| 1.011673| 0.9355601|
_Figure: Benchmarking of colMads() and rowMads() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615111 32.9    1168576 62.5  1168576  62.5
Vcells 944434  7.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), 
+     colMads2 = colMads2(X, na.rm = FALSE), `apply+mad` = apply(X, 
+         MARGIN = 2, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615105 32.9    1168576 62.5  1168576  62.5
Vcells 954477  7.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), 
+     rowMads2 = rowMads2(X, na.rm = FALSE), `apply+mad` = apply(X, 
+         MARGIN = 1, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |       min|        lq|      mean|    median|        uq|       max|
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|colMads   |  1.988296|  2.003427|  2.020226|  2.012107|  2.023345|  2.314305|
|colMads2  |  2.089682|  2.107855|  2.139933|  2.123390|  2.141049|  2.482970|
|apply+mad | 16.761048| 16.852352| 17.440566| 16.942857| 17.089368| 22.801609|


|expr      |      min|       lq|     mean|   median|       uq|      max|
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|colMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|colMads2  | 1.050991| 1.052124| 1.059254| 1.055307| 1.058173| 1.072879|
|apply+mad | 8.429856| 8.411760| 8.632979| 8.420455| 8.446097| 9.852465|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |       min|        lq|      mean|    median|        uq|       max|
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|rowMads   |  1.992590|  2.006702|  2.022242|  2.021176|  2.032161|  2.082269|
|rowMads2  |  2.092857|  2.103350|  2.133565|  2.122256|  2.146831|  2.295045|
|apply+mad | 16.737706| 16.888028| 17.478609| 16.987785| 17.174012| 22.831728|


|expr      |      min|       lq|     mean|   median|       uq|       max|
|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|rowMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|rowMads2  | 1.050320| 1.048162| 1.055049| 1.050011| 1.056427|  1.102185|
|apply+mad | 8.399975| 8.415813| 8.643185| 8.404903| 8.451106| 10.964831|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+100x100 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,100x100,benchmark.png)
![](figures/rowMads,double,100x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colMads | 1.988296| 2.003427| 2.020226| 2.012107| 2.023345| 2.314305|
|rowMads | 1.992590| 2.006702| 2.022242| 2.021176| 2.032161| 2.082269|


|expr    |     min|       lq|     mean|   median|       uq|       max|
|:-------|-------:|--------:|--------:|--------:|--------:|---------:|
|colMads | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|rowMads | 1.00216| 1.001634| 1.000998| 1.004507| 1.004357| 0.8997384|
_Figure: Benchmarking of colMads() and rowMads() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615143 32.9    1168576 62.5  1168576  62.5
Vcells 944454  7.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), 
+     colMads2 = colMads2(X, na.rm = FALSE), `apply+mad` = apply(X, 
+         MARGIN = 2, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615137 32.9    1168576 62.5  1168576  62.5
Vcells 954497  7.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), 
+     rowMads2 = rowMads2(X, na.rm = FALSE), `apply+mad` = apply(X, 
+         MARGIN = 1, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |     min|       lq|     mean|   median|       uq|      max|
|:---------|-------:|--------:|--------:|--------:|--------:|--------:|
|colMads   | 1.89500| 1.908667| 1.914101| 1.912783| 1.916900| 2.001116|
|colMads2  | 2.01749| 2.031048| 2.075418| 2.036577| 2.042273| 5.728821|
|apply+mad | 4.15425| 4.181406| 4.344634| 4.192538| 4.203736| 7.930643|


|expr      |      min|       lq|     mean|   median|       uq|      max|
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|colMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|colMads2  | 1.064639| 1.064119| 1.084278| 1.064720| 1.065403| 2.862813|
|apply+mad | 2.192216| 2.190747| 2.269804| 2.191853| 2.192986| 3.963110|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|     mean|   median|       uq|      max|
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowMads   | 1.904045| 1.916676| 1.935665| 1.924998| 1.948313| 2.089815|
|rowMads2  | 2.081031| 2.094328| 2.115761| 2.104980| 2.125954| 2.370506|
|apply+mad | 4.161070| 4.189115| 4.422976| 4.206571| 4.273464| 8.365222|


|expr      |      min|       lq|     mean|   median|       uq|      max|
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowMads2  | 1.092953| 1.092687| 1.093041| 1.093497| 1.091177| 1.134314|
|apply+mad | 2.185384| 2.185614| 2.284990| 2.185234| 2.193418| 4.002853|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+1000x10 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,1000x10,benchmark.png)
![](figures/rowMads,double,1000x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colMads | 1.895000| 1.908667| 1.914101| 1.912783| 1.916900| 2.001116|
|rowMads | 1.904045| 1.916676| 1.935665| 1.924998| 1.948313| 2.089815|


|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colMads | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowMads | 1.004773| 1.004196| 1.011266| 1.006386| 1.016387| 1.044325|
_Figure: Benchmarking of colMads() and rowMads() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615182 32.9    1168576 62.5  1168576  62.5
Vcells 945410  7.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), 
+     colMads2 = colMads2(X, na.rm = FALSE), `apply+mad` = apply(X, 
+         MARGIN = 2, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615176 32.9    1168576 62.5  1168576  62.5
Vcells 955453  7.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), 
+     rowMads2 = rowMads2(X, na.rm = FALSE), `apply+mad` = apply(X, 
+         MARGIN = 1, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |        min|         lq|       mean|     median|         uq|        max|
|:---------|----------:|----------:|----------:|----------:|----------:|----------:|
|colMads   |   1.978929|   1.997121|   2.019523|   2.009520|   2.037352|   2.192205|
|colMads2  |   2.160196|   2.179508|   2.222526|   2.219152|   2.251711|   2.391900|
|apply+mad | 139.164307| 143.198108| 145.865583| 144.661444| 145.684404| 263.564904|


|expr      |       min|        lq|     mean|   median|        uq|        max|
|:---------|---------:|---------:|--------:|--------:|---------:|----------:|
|colMads   |  1.000000|  1.000000|  1.00000|  1.00000|  1.000000|   1.000000|
|colMads2  |  1.091598|  1.091325|  1.10052|  1.10432|  1.105214|   1.091093|
|apply+mad | 70.323042| 71.702252| 72.22774| 71.98808| 71.506760| 120.228219|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |        min|         lq|       mean|     median|         uq|        max|
|:---------|----------:|----------:|----------:|----------:|----------:|----------:|
|rowMads   |   1.983269|   1.995262|   2.036885|   2.011427|   2.086441|   2.171750|
|rowMads2  |   2.162485|   2.183447|   2.249992|   2.226150|   2.307625|   2.427432|
|apply+mad | 139.442063| 143.985397| 145.287781| 145.136025| 146.321843| 161.816228|


|expr      |       min|        lq|      mean|    median|        uq|       max|
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|rowMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|rowMads2  |  1.090364|  1.094316|  1.104624|  1.106751|  1.106011|  1.117731|
|apply+mad | 70.309203| 72.163654| 71.328419| 72.155733| 70.129890| 74.509602|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+10x1000 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,10x1000,benchmark.png)
![](figures/rowMads,double,10x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colMads | 1.978929| 1.997121| 2.019523| 2.009520| 2.037352| 2.192205|
|rowMads | 1.983269| 1.995262| 2.036885| 2.011427| 2.086441| 2.171750|


|expr    |      min|        lq|     mean|   median|       uq|       max|
|:-------|--------:|---------:|--------:|--------:|--------:|---------:|
|colMads | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|rowMads | 1.002193| 0.9990689| 1.008597| 1.000949| 1.024094| 0.9906692|
_Figure: Benchmarking of colMads() and rowMads() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615216 32.9    1168576 62.5  1168576  62.5
Vcells 945432  7.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), 
+     colMads2 = colMads2(X, na.rm = FALSE), `apply+mad` = apply(X, 
+         MARGIN = 2, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615210 32.9    1168576 62.5  1168576  62.5
Vcells 1045475  8.0    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), 
+     rowMads2 = rowMads2(X, na.rm = FALSE), `apply+mad` = apply(X, 
+         MARGIN = 1, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |       min|        lq|      mean|    median|        uq|       max|
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|colMads   |  20.14264|  20.17705|  20.31868|  20.24519|  20.33515|  22.47205|
|colMads2  |  20.37695|  20.43245|  20.95943|  20.51367|  20.63477|  35.29495|
|apply+mad | 167.87931| 174.63988| 178.11053| 175.30400| 176.53088| 291.09236|


|expr      |      min|       lq|     mean|   median|       uq|       max|
|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|colMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|colMads2  | 1.011632| 1.012658| 1.031535| 1.013261| 1.014734|  1.570616|
|apply+mad | 8.334523| 8.655371| 8.765850| 8.659043| 8.681073| 12.953531|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |       min|        lq|      mean|    median|        uq|       max|
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|rowMads   |  20.16030|  20.20823|  20.49138|  20.34451|  20.83858|  21.35189|
|rowMads2  |  20.50999|  20.65305|  21.16980|  20.79702|  21.27285|  26.85633|
|apply+mad | 167.75821| 174.93374| 178.61817| 175.74657| 176.91312| 290.92679|


|expr      |      min|       lq|     mean|   median|       uq|       max|
|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|rowMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|rowMads2  | 1.017346| 1.022012| 1.033107| 1.022242| 1.020840|  1.257796|
|apply+mad | 8.321218| 8.656558| 8.716746| 8.638524| 8.489693| 13.625340|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+100x1000 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,100x1000,benchmark.png)
![](figures/rowMads,double,100x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colMads | 20.14264| 20.17705| 20.31868| 20.24519| 20.33515| 22.47205|
|rowMads | 20.16030| 20.20823| 20.49138| 20.34451| 20.83858| 21.35189|


|expr    |      min|       lq|   mean|   median|       uq|       max|
|:-------|--------:|--------:|------:|--------:|--------:|---------:|
|colMads | 1.000000| 1.000000| 1.0000| 1.000000| 1.000000| 1.0000000|
|rowMads | 1.000876| 1.001545| 1.0085| 1.004906| 1.024757| 0.9501534|
_Figure: Benchmarking of colMads() and rowMads() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615252 32.9    1168576 62.5  1168576  62.5
Vcells 946576  7.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), 
+     colMads2 = colMads2(X, na.rm = FALSE), `apply+mad` = apply(X, 
+         MARGIN = 2, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615246 32.9    1168576 62.5  1168576  62.5
Vcells 1046619  8.0    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), 
+     rowMads2 = rowMads2(X, na.rm = FALSE), `apply+mad` = apply(X, 
+         MARGIN = 1, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|     mean|   median|       uq|       max|
|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|colMads   | 19.58864| 19.62894| 19.69053| 19.66439| 19.71302|  20.25172|
|colMads2  | 19.89882| 19.94949| 20.41854| 19.99942| 20.05334|  23.71581|
|apply+mad | 41.10524| 41.32690| 44.46994| 44.69283| 44.91476| 146.72992|


|expr      |      min|       lq|     mean|   median|       uq|      max|
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|colMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|colMads2  | 1.015835| 1.016331| 1.036973| 1.017038| 1.017264| 1.171052|
|apply+mad | 2.098422| 2.105407| 2.258443| 2.272780| 2.278431| 7.245308|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|     mean|   median|       uq|       max|
|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|rowMads   | 19.83230| 19.87610| 20.14313| 19.93082| 20.45983|  21.30813|
|rowMads2  | 20.05866| 20.10994| 20.47203| 20.15769| 20.72475|  24.23650|
|apply+mad | 41.55006| 42.42910| 46.73008| 45.36094| 45.85983| 147.77433|


|expr      |      min|       lq|     mean|   median|       uq|      max|
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowMads2  | 1.011413| 1.011764| 1.016328| 1.011383| 1.012948| 1.137429|
|apply+mad | 2.095070| 2.134679| 2.319901| 2.275920| 2.241456| 6.935114|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+1000x100 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,1000x100,benchmark.png)
![](figures/rowMads,double,1000x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colMads | 19.58864| 19.62894| 19.69053| 19.66439| 19.71302| 20.25172|
|rowMads | 19.83230| 19.87610| 20.14313| 19.93082| 20.45983| 21.30813|


|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colMads | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowMads | 1.012439| 1.012592| 1.022986| 1.013549| 1.037884| 1.052164|
_Figure: Benchmarking of colMads() and rowMads() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,1000x100,benchmark.png)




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
Total processing time was 3.47 mins.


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
Copyright Henrik Bengtsson. Last updated on 2015-10-27 11:38:29 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABI1BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0GBvkHB/gfH+AgIN8hId4iIt0kJNslJdomJtk+PsE/P8BAQL9yco10dIt1dYp2dol9fYJ/f4CAgH+Dg3yVlWqWlmmYmGeZmWacnGOdnWKenmGfn2CgoF+hoV6iol3l5Rrm5hno6Bfy8g3z8wz39wj4+Af5+Qb//wAmJPJOAAAAYXRSTlMAAQMGBwgJCgsMDiUmKD4/QFlaXF1eY2RmaGprbJ+goaWqrK2vsbu8vsTGx8jh5OXm5/Lz+vv/////////////////////////////////////////////////////////hU9TewAAATpJREFUOI29k9daAjEQhYNuUxewgBV7w4KiyFlQFBbsvRdEdt//KZzwLWy2oFf6XyU5J9/MZCaM/TNqNB6Pyt1UJZXOg8inU0qYnsyiw1YyIMtzXCiYtZpZ4KtZX6D+TTos39dton5Xps2GJuo9y3T72rIdrCsDWIoIhgm68mYLPNPBmKtrO8C57eEUyKodQwI4tLyG5gEw3DEs+AJwnoD5ti7lsN/wGxpF5Hodgw6Yft22S4DuGAaB46BBqONXQ3gIKmPgpyQ/i9htJ8nLfPUbHoUy2QhQanr1L89DaTQKZ17DCbDtPjUbp5RfRP2BDkaFbkao3cal2+4Lavei2G7Wt84H5vaDy+83R7RZU5kHaaY1cpVqtWLw1bTE/CQy7tBmhgIyoUyttsZ+b2UydOw5sh6L6V0/zl/xDYw9kI6Afx8rAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>




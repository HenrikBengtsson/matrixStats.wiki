





[matrixStats]: Benchmark report

---------------------------------------



# colCounts() and rowCounts() benchmarks

This report benchmark the performance of colCounts() and rowCounts() against alternative methods.

## Alternative methods

* colSums() and rowSums()
* apply() + sum()



## Data type "logical"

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

#### 10x10 matrix


```r
> X <- data[["10x10"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, 
+     value = value, na.rm = FALSE), colSums = colSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, 
+     value = value, na.rm = FALSE), rowSums = rowSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on logical+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|   median|       uq|      max|
|:---------|--------:|---------:|---------:|--------:|--------:|--------:|
|colCounts | 0.013512| 0.0149285| 0.0189686| 0.015659| 0.016548| 0.349844|
|colSums   | 0.020510| 0.0217795| 0.0227569| 0.022271| 0.022821| 0.038970|
|apply+sum | 0.115816| 0.1179310| 0.1218612| 0.119459| 0.121157| 0.220807|


|expr      |      min|       lq|     mean|   median|       uq|       max|
|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|colSums   | 1.517910| 1.458921| 1.199716| 1.422249| 1.379079| 0.1113925|
|apply+sum | 8.571344| 7.899722| 6.424378| 7.628776| 7.321549| 0.6311585|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|    median|        uq|      max|
|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|rowCounts | 0.013591| 0.0154115| 0.0196304| 0.0161795| 0.0169145| 0.345454|
|rowSums   | 0.018909| 0.0203665| 0.0212135| 0.0212330| 0.0216645| 0.030257|
|apply+sum | 0.113672| 0.1172300| 0.1201103| 0.1189600| 0.1210595| 0.202829|


|expr      |      min|       lq|     mean|   median|       uq|       max|
|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|rowSums   | 1.391288| 1.321513| 1.080645| 1.312340| 1.280824| 0.0875862|
|apply+sum | 8.363770| 7.606657| 6.118597| 7.352514| 7.157143| 0.5871375|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+10x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,10x10,benchmark.png)
![](figures/rowCounts,logical,10x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|      lq|     mean|  median|      uq|     max|
|:---------|------:|-------:|--------:|-------:|-------:|-------:|
|colCounts | 13.512| 14.9285| 18.96856| 15.6590| 16.5480| 349.844|
|rowCounts | 13.591| 15.4115| 19.63037| 16.1795| 16.9145| 345.454|


|expr      |      min|       lq|    mean|  median|       uq|       max|
|:---------|--------:|--------:|-------:|-------:|--------:|---------:|
|colCounts | 1.000000| 1.000000| 1.00000| 1.00000| 1.000000| 1.0000000|
|rowCounts | 1.005847| 1.032354| 1.03489| 1.03324| 1.022148| 0.9874515|
_Figure: Benchmarking of colCounts() and rowCounts() on logical+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,logical,10x10,benchmark.png)

#### 100x100 matrix


```r
> X <- data[["100x100"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, 
+     value = value, na.rm = FALSE), colSums = colSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, 
+     value = value, na.rm = FALSE), rowSums = rowSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on logical+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|   median|        uq|      max|
|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|colCounts | 0.104339| 0.1063005| 0.1092673| 0.107732| 0.1095900| 0.156395|
|colSums   | 0.380293| 0.3927280| 0.5082013| 0.395873| 0.4005065| 6.169185|
|apply+sum | 1.473424| 1.4952550| 1.5057400| 1.502768| 1.5120580| 1.648146|


|expr      |       min|        lq|      mean|    median|       uq|      max|
|:---------|---------:|---------:|---------:|---------:|--------:|--------:|
|colCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|  1.00000|
|colSums   |  3.644783|  3.694508|  4.650992|  3.674609|  3.65459| 39.44618|
|apply+sum | 14.121508| 14.066303| 13.780337| 13.949133| 13.79741| 10.53835|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|      mean|    median|        uq|      max|
|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|rowCounts | 0.128472| 0.130517| 0.1344078| 0.1325795| 0.1353175| 0.181532|
|rowSums   | 0.387861| 0.398605| 0.4572059| 0.4003560| 0.4025015| 6.035852|
|apply+sum | 1.484574| 1.501682| 1.5672398| 1.5083585| 1.5163590| 7.068843|


|expr      |       min|        lq|      mean|    median|        uq|      max|
|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|rowCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|rowSums   |  3.019031|  3.054047|  3.401632|  3.019743|  2.974497| 33.24952|
|apply+sum | 11.555623| 11.505643| 11.660331| 11.377012| 11.205934| 38.93993|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+100x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,100x100,benchmark.png)
![](figures/rowCounts,logical,100x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |     min|       lq|     mean|   median|       uq|     max|
|:---------|-------:|--------:|--------:|--------:|--------:|-------:|
|colCounts | 104.339| 106.3005| 109.2673| 107.7320| 109.5900| 156.395|
|rowCounts | 128.472| 130.5170| 134.4078| 132.5795| 135.3175| 181.532|


|expr      |      min|       lq|     mean|   median|       uq|      max|
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowCounts | 1.231294| 1.227812| 1.230083| 1.230642| 1.234761| 1.160728|
_Figure: Benchmarking of colCounts() and rowCounts() on logical+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,logical,100x100,benchmark.png)

#### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, 
+     value = value, na.rm = FALSE), colSums = colSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, 
+     value = value, na.rm = FALSE), rowSums = rowSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on logical+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|    median|       uq|      max|
|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|colCounts | 0.103555| 0.1052920| 0.1071828| 0.1063320| 0.107215| 0.140813|
|colSums   | 0.377453| 0.3907305| 0.4770209| 0.4010630| 0.418802| 3.927153|
|apply+sum | 0.885592| 0.8966150| 0.9014332| 0.8994975| 0.903611| 0.964911|


|expr      |      min|       lq|     mean|  median|       uq|       max|
|:---------|--------:|--------:|--------:|-------:|--------:|---------:|
|colCounts | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|  1.000000|
|colSums   | 3.644952| 3.710923| 4.450537| 3.77180| 3.906188| 27.889137|
|apply+sum | 8.551900| 8.515509| 8.410243| 8.45933| 8.428028|  6.852428|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|    median|        uq|      max|
|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|rowCounts | 0.139319| 0.1412420| 0.1439929| 0.1429665| 0.1445705| 0.189122|
|rowSums   | 0.386936| 0.3988110| 0.4015879| 0.4007960| 0.4039230| 0.416484|
|apply+sum | 0.906508| 0.9213875| 0.9965634| 0.9268625| 0.9307190| 4.451152|


|expr      |      min|       lq|     mean|   median|       uq|       max|
|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|rowSums   | 2.777338| 2.823601| 2.788941| 2.803426| 2.793952|  2.202198|
|apply+sum | 6.506708| 6.523467| 6.920919| 6.483075| 6.437821| 23.535876|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+1000x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,1000x10,benchmark.png)
![](figures/rowCounts,logical,1000x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |     min|      lq|     mean|   median|       uq|     max|
|:---------|-------:|-------:|--------:|--------:|--------:|-------:|
|colCounts | 103.555| 105.292| 107.1828| 106.3320| 107.2150| 140.813|
|rowCounts | 139.319| 141.242| 143.9929| 142.9665| 144.5705| 189.122|


|expr      |      min|       lq|     mean|   median|       uq|      max|
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowCounts | 1.345362| 1.341431| 1.343434| 1.344529| 1.348417| 1.343072|
_Figure: Benchmarking of colCounts() and rowCounts() on logical+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,logical,1000x10,benchmark.png)

#### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, 
+     value = value, na.rm = FALSE), colSums = colSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, 
+     value = value, na.rm = FALSE), rowSums = rowSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on logical+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|    median|        uq|       max|
|:---------|--------:|---------:|---------:|---------:|---------:|---------:|
|colCounts | 0.117201| 0.1199910| 0.1265973| 0.1237415| 0.1294190|  0.161555|
|colSums   | 0.387122| 0.3972305| 0.4038226| 0.4015540| 0.4104485|  0.436208|
|apply+sum | 6.691202| 6.7516910| 7.0106739| 6.8203335| 6.9288150| 10.617353|


|expr      |       min|        lq|      mean|    median|       uq|       max|
|:---------|---------:|---------:|---------:|---------:|--------:|---------:|
|colCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|
|colSums   |  3.303061|  3.310503|  3.189819|  3.245104|  3.17147|  2.700059|
|apply+sum | 57.091680| 56.268312| 55.377744| 55.117592| 53.53785| 65.719742|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|    median|        uq|       max|
|:---------|--------:|---------:|---------:|---------:|---------:|---------:|
|rowCounts | 0.133900| 0.1366805| 0.1439980| 0.1422630| 0.1464275|  0.198125|
|rowSums   | 0.394882| 0.4069140| 0.4135051| 0.4115785| 0.4174285|  0.452088|
|apply+sum | 6.667909| 6.7813935| 7.0497931| 6.8690525| 6.9716855| 10.622237|


|expr      |       min|        lq|      mean|    median|        uq|       max|
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|rowCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|rowSums   |  2.949081|  2.977118|  2.871602|  2.893082|  2.850752|  2.281832|
|apply+sum | 49.797677| 49.614930| 48.957566| 48.284181| 47.611859| 53.613814|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+10x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,10x1000,benchmark.png)
![](figures/rowCounts,logical,10x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |     min|       lq|     mean|   median|       uq|     max|
|:---------|-------:|--------:|--------:|--------:|--------:|-------:|
|colCounts | 117.201| 119.9910| 126.5973| 123.7415| 129.4190| 161.555|
|rowCounts | 133.900| 136.6805| 143.9980| 142.2630| 146.4275| 198.125|


|expr      |      min|      lq|     mean|   median|       uq|      max|
|:---------|--------:|-------:|--------:|--------:|--------:|--------:|
|colCounts | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowCounts | 1.142482| 1.13909| 1.137449| 1.149679| 1.131422| 1.226363|
_Figure: Benchmarking of colCounts() and rowCounts() on logical+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,logical,10x1000,benchmark.png)

#### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, 
+     value = value, na.rm = FALSE), colSums = colSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, 
+     value = value, na.rm = FALSE), rowSums = rowSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on logical+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |       min|        lq|       mean|    median|         uq|        max|
|:---------|---------:|---------:|----------:|---------:|----------:|----------:|
|colCounts |  0.940973|  0.947159|  0.9657674|  0.963050|  0.9807465|   1.017744|
|colSums   |  3.695098|  3.760378|  5.4227322|  3.786107|  3.8243750| 110.605896|
|apply+sum | 14.426430| 14.568853| 15.6443250| 14.640730| 14.8291905|  20.873915|


|expr      |       min|        lq|      mean|    median|        uq|       max|
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|colCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.00000|
|colSums   |  3.926891|  3.970165|  5.614946|  3.931371|  3.899453| 108.67752|
|apply+sum | 15.331396| 15.381634| 16.198853| 15.202460| 15.120309|  20.50999|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |       min|        lq|      mean|    median|        uq|       max|
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|rowCounts |  1.190453|  1.198740|  1.216775|  1.214384|  1.236184|  1.260244|
|rowSums   |  3.736888|  3.805843|  4.628648|  3.832951|  3.883161|  9.767253|
|apply+sum | 14.873236| 15.063303| 16.130408| 15.172482| 15.516023| 21.646290|


|expr      |       min|        lq|     mean|    median|       uq|       max|
|:---------|---------:|---------:|--------:|---------:|--------:|---------:|
|rowCounts |  1.000000|  1.000000|  1.00000|  1.000000|  1.00000|  1.000000|
|rowSums   |  3.139047|  3.174871|  3.80403|  3.156292|  3.14125|  7.750287|
|apply+sum | 12.493762| 12.565952| 13.25669| 12.493974| 12.55155| 17.176269|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+100x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,100x1000,benchmark.png)
![](figures/rowCounts,logical,100x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|      mean|   median|        uq|      max|
|:---------|--------:|--------:|---------:|--------:|---------:|--------:|
|colCounts |  940.973|  947.159|  965.7674|  963.050|  980.7465| 1017.744|
|rowCounts | 1190.453| 1198.739| 1216.7748| 1214.384| 1236.1835| 1260.244|


|expr      |     min|       lq|     mean|   median|       uq|      max|
|:---------|-------:|--------:|--------:|--------:|--------:|--------:|
|colCounts | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowCounts | 1.26513| 1.265616| 1.259904| 1.260977| 1.260452| 1.238272|
_Figure: Benchmarking of colCounts() and rowCounts() on logical+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,logical,100x1000,benchmark.png)

#### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, 
+     value = value, na.rm = FALSE), colSums = colSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, 
+     value = value, na.rm = FALSE), rowSums = rowSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on logical+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|     mean|   median|       uq|       max|
|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|colCounts | 0.929659| 0.939703| 0.952772| 0.948532| 0.965487|  1.002698|
|colSums   | 3.642846| 3.740941| 4.080904| 3.774875| 3.841952|  7.276876|
|apply+sum | 8.457577| 8.520243| 9.315866| 8.551346| 8.683722| 12.363608|


|expr      |      min|       lq|     mean|   median|       uq|       max|
|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|colSums   | 3.918476| 3.980983| 4.283191| 3.979702| 3.979289|  7.257296|
|apply+sum | 9.097505| 9.066954| 9.777645| 9.015348| 8.994136| 12.330341|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on logical+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|      mean|   median|       uq|        max|
|:---------|--------:|--------:|---------:|--------:|--------:|----------:|
|rowCounts | 1.175854| 1.185604|  1.218949| 1.199534| 1.252929|   1.376112|
|rowSums   | 3.742991| 3.810627|  4.286721| 3.843173| 3.899935|   7.296985|
|apply+sum | 8.621502| 8.684385| 10.350771| 8.721826| 8.781970| 113.553073|


|expr      |      min|       lq|     mean|   median|       uq|      max|
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|rowSums   | 3.183211| 3.214082| 3.516736| 3.203888| 3.112654|  5.30261|
|apply+sum | 7.332120| 7.324865| 8.491556| 7.271012| 7.009152| 82.51732|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on logical+1000x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,logical,1000x100,benchmark.png)
![](figures/rowCounts,logical,1000x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on logical+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|     mean|   median|       uq|      max|
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCounts |  929.659|  939.703|  952.772|  948.532|  965.487| 1002.698|
|rowCounts | 1175.854| 1185.603| 1218.949| 1199.534| 1252.929| 1376.112|


|expr      |      min|       lq|     mean|   median|       uq|      max|
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowCounts | 1.264823| 1.261679| 1.279371| 1.264622| 1.297717| 1.372409|
_Figure: Benchmarking of colCounts() and rowCounts() on logical+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,logical,1000x100,benchmark.png)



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

#### 10x10 matrix


```r
> X <- data[["10x10"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, 
+     value = value, na.rm = FALSE), colSums = colSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, 
+     value = value, na.rm = FALSE), rowSums = rowSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|   median|       uq|      max|
|:---------|--------:|---------:|---------:|--------:|--------:|--------:|
|colCounts | 0.013430| 0.0146130| 0.0160245| 0.015696| 0.016349| 0.050114|
|colSums   | 0.020456| 0.0219795| 0.0226994| 0.022497| 0.023067| 0.040072|
|apply+sum | 0.116251| 0.1182440| 0.1206789| 0.119510| 0.120815| 0.201974|


|expr      |      min|       lq|     mean|   median|       uq|       max|
|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|colSums   | 1.523157| 1.504106| 1.416545| 1.433295| 1.410912| 0.7996169|
|apply+sum | 8.656068| 8.091699| 7.530915| 7.614042| 7.389749| 4.0302909|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|      mean|    median|        uq|      max|
|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|rowCounts | 0.013711| 0.015143| 0.0163234| 0.0159080| 0.0165020| 0.049594|
|rowSums   | 0.019316| 0.020258| 0.0215261| 0.0212345| 0.0221400| 0.037763|
|apply+sum | 0.113527| 0.116900| 0.1203384| 0.1180255| 0.1198685| 0.207001|


|expr      |      min|       lq|     mean|   median|       uq|       max|
|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|rowSums   | 1.408796| 1.337780| 1.318727| 1.334831| 1.341656| 0.7614429|
|apply+sum | 8.279994| 7.719739| 7.372139| 7.419255| 7.263877| 4.1739122|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+10x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,10x10,benchmark.png)
![](figures/rowCounts,integer,10x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|     lq|     mean| median|     uq|    max|
|:---------|------:|------:|--------:|------:|------:|------:|
|colCounts | 13.430| 14.613| 16.02447| 15.696| 16.349| 50.114|
|rowCounts | 13.711| 15.143| 16.32341| 15.908| 16.502| 49.594|


|expr      |      min|       lq|     mean|   median|       uq|       max|
|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|rowCounts | 1.020923| 1.036269| 1.018655| 1.013507| 1.009358| 0.9896237|
_Figure: Benchmarking of colCounts() and rowCounts() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,integer,10x10,benchmark.png)

#### 100x100 matrix


```r
> X <- data[["100x100"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, 
+     value = value, na.rm = FALSE), colSums = colSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, 
+     value = value, na.rm = FALSE), rowSums = rowSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|    median|       uq|      max|
|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|colCounts | 0.056218| 0.0575885| 0.0603568| 0.0588760| 0.060307| 0.104498|
|colSums   | 0.392011| 0.4129470| 0.5299544| 0.4200225| 0.425101| 6.208937|
|apply+sum | 1.483368| 1.5088860| 1.5185895| 1.5144240| 1.523466| 1.642631|


|expr      |       min|       lq|      mean|    median|        uq|      max|
|:---------|---------:|--------:|---------:|---------:|---------:|--------:|
|colCounts |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.00000|
|colSums   |  6.973051|  7.17065|  8.780355|  7.134019|  7.048949| 59.41680|
|apply+sum | 26.385997| 26.20117| 25.160193| 25.722264| 25.261844| 15.71926|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|    median|        uq|      max|
|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|rowCounts | 0.076248| 0.0781240| 0.0827112| 0.0802805| 0.0840540| 0.117970|
|rowSums   | 0.402861| 0.4225905| 0.4834262| 0.4277195| 0.4315605| 6.117032|
|apply+sum | 1.494928| 1.5159220| 1.5851460| 1.5267875| 1.5368100| 7.151662|


|expr      |       min|        lq|      mean|    median|        uq|      max|
|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|rowCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|rowSums   |  5.283562|  5.409228|  5.844745|  5.327813|  5.134324| 51.85244|
|apply+sum | 19.606127| 19.404050| 19.164818| 19.018161| 18.283603| 60.62272|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+100x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,100x100,benchmark.png)
![](figures/rowCounts,integer,100x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|      lq|     mean|  median|     uq|     max|
|:---------|------:|-------:|--------:|-------:|------:|-------:|
|colCounts | 56.218| 57.5885| 60.35683| 58.8760| 60.307| 104.498|
|rowCounts | 76.248| 78.1240| 82.71125| 80.2805| 84.054| 117.970|


|expr      |      min|      lq|     mean|   median|       uq|      max|
|:---------|--------:|-------:|--------:|--------:|--------:|--------:|
|colCounts | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowCounts | 1.356292| 1.35659| 1.370371| 1.363552| 1.393769| 1.128921|
_Figure: Benchmarking of colCounts() and rowCounts() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,integer,100x100,benchmark.png)

#### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, 
+     value = value, na.rm = FALSE), colSums = colSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, 
+     value = value, na.rm = FALSE), rowSums = rowSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|    median|        uq|      max|
|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|colCounts | 0.054670| 0.0560235| 0.0581486| 0.0573745| 0.0585345| 0.091743|
|colSums   | 0.388697| 0.4120560| 0.4609393| 0.4228415| 0.4360360| 3.950074|
|apply+sum | 0.930923| 0.9393110| 0.9822567| 0.9447890| 0.9503245| 4.459716|


|expr      |       min|        lq|      mean|    median|        uq|      max|
|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|colCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|colSums   |  7.109877|  7.355056|  7.926914|  7.369851|  7.449214| 43.05586|
|apply+sum | 17.028041| 16.766375| 16.892170| 16.467054| 16.235289| 48.61097|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|     mean|    median|        uq|      max|
|:---------|--------:|--------:|--------:|---------:|---------:|--------:|
|rowCounts | 0.083259| 0.085592| 0.091678| 0.0889550| 0.0951145| 0.130819|
|rowSums   | 0.397389| 0.422016| 0.425391| 0.4268730| 0.4300835| 0.456070|
|apply+sum | 0.938327| 0.964266| 1.044451| 0.9696005| 0.9804660| 4.627854|


|expr      |       min|        lq|      mean|    median|        uq|       max|
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|rowCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|rowSums   |  4.772925|  4.930554|  4.640055|  4.798752|  4.521745|  3.486267|
|apply+sum | 11.269977| 11.265843| 11.392599| 10.899899| 10.308271| 35.376008|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+1000x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,1000x10,benchmark.png)
![](figures/rowCounts,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|      lq|     mean|  median|      uq|     max|
|:---------|------:|-------:|--------:|-------:|-------:|-------:|
|colCounts | 54.670| 56.0235| 58.14864| 57.3745| 58.5345|  91.743|
|rowCounts | 83.259| 85.5920| 91.67801| 88.9550| 95.1145| 130.819|


|expr      |      min|       lq|     mean|   median|       uq|      max|
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowCounts | 1.522938| 1.527787| 1.576615| 1.550428| 1.624931| 1.425929|
_Figure: Benchmarking of colCounts() and rowCounts() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,integer,1000x10,benchmark.png)

#### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, 
+     value = value, na.rm = FALSE), colSums = colSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, 
+     value = value, na.rm = FALSE), rowSums = rowSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|    median|        uq|       max|
|:---------|--------:|---------:|---------:|---------:|---------:|---------:|
|colCounts | 0.067344| 0.0708985| 0.0779304| 0.0724655| 0.0810850|  0.118962|
|colSums   | 0.398167| 0.4176050| 0.4244564| 0.4257870| 0.4313195|  0.460706|
|apply+sum | 6.468790| 6.5662310| 6.8093514| 6.6290285| 6.7110840| 10.395844|


|expr      |       min|        lq|      mean|   median|       uq|       max|
|:---------|---------:|---------:|---------:|--------:|--------:|---------:|
|colCounts |  1.000000|  1.000000|  1.000000|  1.00000|  1.00000|  1.000000|
|colSums   |  5.912435|  5.890181|  5.446609|  5.87572|  5.31935|  3.872716|
|apply+sum | 96.055922| 92.614526| 87.377355| 91.47841| 82.76604| 87.387939|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|    median|        uq|       max|
|:---------|--------:|---------:|---------:|---------:|---------:|---------:|
|rowCounts | 0.078986| 0.0818175| 0.0911917| 0.0898790| 0.0956105|  0.125992|
|rowSums   | 0.394313| 0.4226610| 0.4300145| 0.4305475| 0.4377890|  0.465996|
|apply+sum | 6.496940| 6.5850595| 6.8275109| 6.6360140| 6.7303770| 10.458839|


|expr      |       min|       lq|      mean|    median|       uq|       max|
|:---------|---------:|--------:|---------:|---------:|--------:|---------:|
|rowCounts |  1.000000|  1.00000|  1.000000|  1.000000|  1.00000|  1.000000|
|rowSums   |  4.992189|  5.16590|  4.715499|  4.790301|  4.57888|  3.698616|
|apply+sum | 82.254324| 80.48473| 74.869847| 73.832753| 70.39370| 83.011929|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+10x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,10x1000,benchmark.png)
![](figures/rowCounts,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|      lq|     mean|  median|      uq|     max|
|:---------|------:|-------:|--------:|-------:|-------:|-------:|
|colCounts | 67.344| 70.8985| 77.93039| 72.4655| 81.0850| 118.962|
|rowCounts | 78.986| 81.8175| 91.19173| 89.8790| 95.6105| 125.992|


|expr      |      min|       lq|     mean|   median|       uq|      max|
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowCounts | 1.172874| 1.154009| 1.170169| 1.240301| 1.179139| 1.059095|
_Figure: Benchmarking of colCounts() and rowCounts() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,integer,10x1000,benchmark.png)

#### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, 
+     value = value, na.rm = FALSE), colSums = colSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, 
+     value = value, na.rm = FALSE), rowSums = rowSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |       min|        lq|       mean|    median|        uq|       max|
|:---------|---------:|---------:|----------:|---------:|---------:|---------:|
|colCounts |  0.443291|  0.449364|  0.4703181|  0.467662|  0.488751|  0.512847|
|colSums   |  3.730955|  3.830929|  4.3804834|  3.886818|  3.965309| 10.245452|
|apply+sum | 14.501968| 14.643568| 15.8524436| 14.746964| 15.059994| 20.840481|


|expr      |       min|        lq|      mean|    median|        uq|      max|
|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|colCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|colSums   |  8.416492|  8.525225|  9.313874|  8.311169|  8.113148| 19.97760|
|apply+sum | 32.714330| 32.587319| 33.705792| 31.533381| 30.813224| 40.63684|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |       min|        lq|       mean|     median|         uq|        max|
|:---------|---------:|---------:|----------:|----------:|----------:|----------:|
|rowCounts |  0.634390|  0.641017|  0.6616819|  0.6580245|  0.6794595|   0.715343|
|rowSums   |  3.800868|  3.929981|  4.5231720|  4.0029455|  4.0948520|   9.621219|
|apply+sum | 14.594685| 14.812767| 17.2157719| 14.9388115| 17.0470165| 121.246103|


|expr      |       min|        lq|     mean|    median|        uq|      max|
|:---------|---------:|---------:|--------:|---------:|---------:|--------:|
|rowCounts |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|   1.0000|
|rowSums   |  5.991374|  6.130853|  6.83587|  6.083277|  6.026631|  13.4498|
|apply+sum | 23.005856| 23.108227| 26.01820| 22.702516| 25.089084| 169.4937|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+100x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,100x1000,benchmark.png)
![](figures/rowCounts,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |     min|      lq|     mean|   median|       uq|     max|
|:---------|-------:|-------:|--------:|--------:|--------:|-------:|
|colCounts | 443.291| 449.364| 470.3181| 467.6620| 488.7510| 512.847|
|rowCounts | 634.390| 641.017| 661.6819| 658.0245| 679.4595| 715.343|


|expr      |      min|       lq|     mean|   median|       uq|      max|
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowCounts | 1.431091| 1.426498| 1.406882| 1.407051| 1.390196| 1.394847|
_Figure: Benchmarking of colCounts() and rowCounts() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,integer,100x1000,benchmark.png)

#### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, 
+     value = value, na.rm = FALSE), colSums = colSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, 
+     value = value, na.rm = FALSE), rowSums = rowSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|      mean|    median|        uq|       max|
|:---------|--------:|--------:|---------:|---------:|---------:|---------:|
|colCounts | 0.430127| 0.436157| 0.4523415| 0.4489015| 0.4668565|  0.513732|
|colSums   | 3.724147| 3.856377| 4.5087636| 3.9645765| 4.0540325|  7.673057|
|apply+sum | 8.875422| 8.939841| 9.4972205| 8.9674685| 9.0179610| 12.484916|


|expr      |      min|        lq|     mean|    median|       uq|      max|
|:---------|--------:|---------:|--------:|---------:|--------:|--------:|
|colCounts |  1.00000|  1.000000|  1.00000|  1.000000|  1.00000|  1.00000|
|colSums   |  8.65825|  8.841719|  9.96761|  8.831729|  8.68368| 14.93591|
|apply+sum | 20.63442| 20.496843| 20.99569| 19.976473| 19.31634| 24.30239|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|      mean|   median|       uq|       max|
|:---------|--------:|--------:|---------:|--------:|--------:|---------:|
|rowCounts | 0.639519| 0.647840| 0.6627305| 0.658545| 0.678726|  0.698517|
|rowSums   | 3.818943| 3.918101| 4.3568178| 3.971744| 4.010813|  7.480786|
|apply+sum | 9.020981| 9.081765| 9.8080992| 9.114954| 9.226806| 12.714515|


|expr      |       min|        lq|      mean|    median|        uq|      max|
|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|rowCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|rowSums   |  5.971586|  6.047945|  6.574042|  6.031089|  5.909326| 10.70953|
|apply+sum | 14.105884| 14.018530| 14.799529| 13.841050| 13.594302| 18.20216|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on integer+1000x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,integer,1000x100,benchmark.png)
![](figures/rowCounts,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |     min|      lq|     mean|   median|       uq|     max|
|:---------|-------:|-------:|--------:|--------:|--------:|-------:|
|colCounts | 430.127| 436.157| 452.3415| 448.9015| 466.8565| 513.732|
|rowCounts | 639.519| 647.840| 662.7305| 658.5450| 678.7260| 698.517|


|expr      |      min|       lq|     mean|   median|       uq|      max|
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowCounts | 1.486814| 1.485337| 1.465111| 1.467015| 1.453822| 1.359691|
_Figure: Benchmarking of colCounts() and rowCounts() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,integer,1000x100,benchmark.png)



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

#### 10x10 matrix


```r
> X <- data[["10x10"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, 
+     value = value, na.rm = FALSE), colSums = colSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, 
+     value = value, na.rm = FALSE), rowSums = rowSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|    median|        uq|      max|
|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|colCounts | 0.013292| 0.0146790| 0.0159832| 0.0155385| 0.0161675| 0.050315|
|colSums   | 0.017986| 0.0193320| 0.0200724| 0.0199545| 0.0205135| 0.037825|
|apply+sum | 0.109988| 0.1132135| 0.1155872| 0.1144510| 0.1158855| 0.199279|


|expr      |      min|       lq|     mean|   median|       uq|       max|
|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|colSums   | 1.353145| 1.316983| 1.255844| 1.284197| 1.268811| 0.7517639|
|apply+sum | 8.274752| 7.712617| 7.231775| 7.365640| 7.167806| 3.9606280|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|    median|        uq|      max|
|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|rowCounts | 0.013691| 0.0151415| 0.0160949| 0.0157700| 0.0163125| 0.051725|
|rowSums   | 0.016701| 0.0179465| 0.0187959| 0.0188515| 0.0194610| 0.029359|
|apply+sum | 0.111080| 0.1130170| 0.1155583| 0.1141060| 0.1155920| 0.201238|


|expr      |      min|       lq|     mean|   median|       uq|       max|
|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|rowSums   | 1.219853| 1.185253| 1.167817| 1.195403| 1.193011| 0.5675979|
|apply+sum | 8.113359| 7.464056| 7.179793| 7.235637| 7.086100| 3.8905365|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+10x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,10x10,benchmark.png)
![](figures/rowCounts,double,10x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|      lq|     mean|  median|      uq|    max|
|:---------|------:|-------:|--------:|-------:|-------:|------:|
|colCounts | 13.292| 14.6790| 15.98324| 15.5385| 16.1675| 50.315|
|rowCounts | 13.691| 15.1415| 16.09493| 15.7700| 16.3125| 51.725|


|expr      |      min|       lq|     mean|   median|       uq|      max|
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowCounts | 1.030018| 1.031508| 1.006988| 1.014898| 1.008969| 1.028023|
_Figure: Benchmarking of colCounts() and rowCounts() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,double,10x10,benchmark.png)

#### 100x100 matrix


```r
> X <- data[["100x100"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, 
+     value = value, na.rm = FALSE), colSums = colSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, 
+     value = value, na.rm = FALSE), rowSums = rowSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|    median|        uq|      max|
|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|colCounts | 0.083446| 0.0851565| 0.0877326| 0.0865715| 0.0884885| 0.137905|
|colSums   | 0.261532| 0.2661355| 0.2704703| 0.2692500| 0.2719500| 0.305500|
|apply+sum | 1.300485| 1.3201050| 1.4412490| 1.3272355| 1.3350050| 6.950760|


|expr      |       min|        lq|      mean|    median|        uq|       max|
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|colCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|colSums   |  3.134147|  3.125252|  3.082893|  3.110146|  3.073281|  2.215293|
|apply+sum | 15.584749| 15.502105| 16.427747| 15.331091| 15.086763| 50.402524|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|    median|        uq|      max|
|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|rowCounts | 0.112447| 0.1172355| 0.1222538| 0.1204010| 0.1262750| 0.154205|
|rowSums   | 0.269647| 0.2718580| 0.2743470| 0.2730995| 0.2750465| 0.306004|
|apply+sum | 1.302331| 1.3256015| 1.4460049| 1.3325085| 1.3429245| 6.827941|


|expr      |       min|        lq|      mean|    median|        uq|       max|
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|rowCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|rowSums   |  2.397992|  2.318905|  2.244078|  2.268249|  2.178155|  1.984397|
|apply+sum | 11.581732| 11.307168| 11.827896| 11.067254| 10.634920| 44.278337|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+100x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,100x100,benchmark.png)
![](figures/rowCounts,double,100x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |     min|       lq|     mean|   median|       uq|     max|
|:---------|-------:|--------:|--------:|--------:|--------:|-------:|
|colCounts |  83.446|  85.1565|  87.7326|  86.5715|  88.4885| 137.905|
|rowCounts | 112.447| 117.2355| 122.2538| 120.4010| 126.2750| 154.205|


|expr      |      min|       lq|     mean|   median|       uq|      max|
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowCounts | 1.347542| 1.376706| 1.393482| 1.390769| 1.427022| 1.118197|
_Figure: Benchmarking of colCounts() and rowCounts() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,double,100x100,benchmark.png)

#### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, 
+     value = value, na.rm = FALSE), colSums = colSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, 
+     value = value, na.rm = FALSE), rowSums = rowSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|    median|        uq|      max|
|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|colCounts | 0.082228| 0.0834425| 0.0852274| 0.0844285| 0.0856025| 0.119068|
|colSums   | 0.258964| 0.2627855| 0.2797468| 0.2747285| 0.2874915| 0.365830|
|apply+sum | 0.756555| 0.7644325| 0.8045478| 0.7676965| 0.7722225| 4.267336|


|expr      |      min|       lq|     mean|   median|       uq|       max|
|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|colSums   | 3.149341| 3.149300| 3.282355| 3.253978| 3.358448|  3.072446|
|apply+sum | 9.200698| 9.161189| 9.440008| 9.092860| 9.021027| 35.839487|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|      mean|    median|        uq|      max|
|:---------|--------:|--------:|---------:|---------:|---------:|--------:|
|rowCounts | 0.113029| 0.118408| 0.1224541| 0.1202850| 0.1261435| 0.165825|
|rowSums   | 0.269886| 0.271711| 0.2743119| 0.2729640| 0.2760820| 0.291255|
|apply+sum | 0.760910| 0.767641| 0.8075307| 0.7710175| 0.7750285| 4.247812|


|expr      |      min|       lq|     mean|   median|       uq|      max|
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|rowSums   | 2.387759| 2.294701| 2.240120| 2.269310| 2.188634|  1.75640|
|apply+sum | 6.731989| 6.483016| 6.594558| 6.409922| 6.144023| 25.61623|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+1000x10 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,1000x10,benchmark.png)
![](figures/rowCounts,double,1000x10,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |     min|       lq|      mean|   median|       uq|     max|
|:---------|-------:|--------:|---------:|--------:|--------:|-------:|
|colCounts |  82.228|  83.4425|  85.22745|  84.4285|  85.6025| 119.068|
|rowCounts | 113.029| 118.4080| 122.45410| 120.2850| 126.1435| 165.825|


|expr      |     min|       lq|     mean|   median|       uq|      max|
|:---------|-------:|--------:|--------:|--------:|--------:|--------:|
|colCounts | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowCounts | 1.37458| 1.419037| 1.436792| 1.424697| 1.473596| 1.392692|
_Figure: Benchmarking of colCounts() and rowCounts() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,double,1000x10,benchmark.png)

#### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, 
+     value = value, na.rm = FALSE), colSums = colSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, 
+     value = value, na.rm = FALSE), rowSums = rowSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|        lq|      mean|   median|        uq|       max|
|:---------|--------:|---------:|---------:|--------:|---------:|---------:|
|colCounts | 0.085700| 0.0879000| 0.0943673| 0.091814| 0.0967635|  0.125667|
|colSums   | 0.266588| 0.2700025| 0.2751010| 0.273481| 0.2773435|  0.312619|
|apply+sum | 6.203842| 6.3467515| 6.5714451| 6.401018| 6.4592690| 10.103794|


|expr      |       min|        lq|      mean|    median|       uq|       max|
|:---------|---------:|---------:|---------:|---------:|--------:|---------:|
|colCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|
|colSums   |  3.110712|  3.071701|  2.915217|  2.978642|  2.86620|  2.487678|
|apply+sum | 72.390222| 72.204226| 69.636917| 69.717227| 66.75316| 80.401331|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|      mean|    median|        uq|       max|
|:---------|--------:|--------:|---------:|---------:|---------:|---------:|
|rowCounts | 0.115840| 0.125263| 0.1318867| 0.1302845| 0.1376695|  0.171309|
|rowSums   | 0.275460| 0.277701| 0.2824353| 0.2806065| 0.2847715|  0.305736|
|apply+sum | 6.278495| 6.368537| 6.5949657| 6.4135435| 6.4858795| 10.111218|


|expr      |       min|        lq|     mean|    median|        uq|       max|
|:---------|---------:|---------:|--------:|---------:|---------:|---------:|
|rowCounts |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|
|rowSums   |  2.377935|  2.216944|  2.14150|  2.153798|  2.068516|  1.784705|
|apply+sum | 54.199715| 50.841322| 50.00479| 49.227218| 47.111956| 59.023274|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+10x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,10x1000,benchmark.png)
![](figures/rowCounts,double,10x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|      lq|      mean|   median|       uq|     max|
|:---------|------:|-------:|---------:|--------:|--------:|-------:|
|colCounts |  85.70|  87.900|  94.36726|  91.8140|  96.7635| 125.667|
|rowCounts | 115.84| 125.263| 131.88668| 130.2845| 137.6695| 171.309|


|expr      |      min|       lq|     mean|   median|       uq|      max|
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowCounts | 1.351692| 1.425063| 1.397589| 1.419005| 1.422742| 1.363198|
_Figure: Benchmarking of colCounts() and rowCounts() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,double,10x1000,benchmark.png)

#### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, 
+     value = value, na.rm = FALSE), colSums = colSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, 
+     value = value, na.rm = FALSE), rowSums = rowSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |       min|         lq|       mean|     median|        uq|        max|
|:---------|---------:|----------:|----------:|----------:|---------:|----------:|
|colCounts |  0.719576|  0.7476005|  0.7626428|  0.7567085|  0.778226|   0.829040|
|colSums   |  2.486849|  2.5105870|  2.7627133|  2.5362270|  2.551420|   8.113797|
|apply+sum | 12.716162| 12.8320410| 15.0730648| 12.9002320| 13.280068| 118.753269|


|expr      |       min|        lq|      mean|    median|        uq|        max|
|:---------|---------:|---------:|---------:|---------:|---------:|----------:|
|colCounts |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|colSums   |  3.455992|  3.358193|  3.622552|  3.351656|  3.278507|   9.786979|
|apply+sum | 17.671743| 17.164302| 19.764253| 17.047822| 17.064539| 143.241905|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |       min|        lq|      mean|    median|        uq|       max|
|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|rowCounts |  0.997124|  1.010166|  1.042886|  1.041500|  1.064003|  1.200395|
|rowSums   |  2.557638|  2.571479|  2.691943|  2.591833|  2.612440|  7.708655|
|apply+sum | 12.815997| 12.985812| 14.659429| 13.376328| 17.417348| 19.804637|


|expr      |       min|        lq|      mean|   median|        uq|       max|
|:---------|---------:|---------:|---------:|--------:|---------:|---------:|
|rowCounts |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|
|rowSums   |  2.565015|  2.545601|  2.581244|  2.48856|  2.455294|  6.421765|
|apply+sum | 12.852962| 12.855134| 14.056600| 12.84334| 16.369641| 16.498433|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+100x1000 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,100x1000,benchmark.png)
![](figures/rowCounts,double,100x1000,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |     min|        lq|      mean|    median|       uq|      max|
|:---------|-------:|---------:|---------:|---------:|--------:|--------:|
|colCounts | 719.576|  747.6005|  762.6428|  756.7085|  778.226|  829.040|
|rowCounts | 997.124| 1010.1655| 1042.8859| 1041.4995| 1064.003| 1200.395|


|expr      |      min|      lq|     mean|   median|       uq|      max|
|:---------|--------:|-------:|--------:|--------:|--------:|--------:|
|colCounts | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowCounts | 1.385711| 1.35121| 1.367463| 1.376355| 1.367216| 1.447934|
_Figure: Benchmarking of colCounts() and rowCounts() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,double,100x1000,benchmark.png)

#### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> value <- 42
```


```r
> colStats <- microbenchmark(colCounts = colCounts(X, 
+     value = value, na.rm = FALSE), colSums = colSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 2, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

```r
> X <- t(X)
```


```r
> rowStats <- microbenchmark(rowCounts = rowCounts(X, 
+     value = value, na.rm = FALSE), rowSums = rowSums(X == value, 
+     na.rm = FALSE), `apply+sum` = apply(X, MARGIN = 1, FUN = function(x) sum(x == 
+     value, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colCounts(), colSums() and apply+sum() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|      mean|   median|        uq|        max|
|:---------|--------:|--------:|---------:|--------:|---------:|----------:|
|colCounts | 0.707258| 0.714141| 0.7314532| 0.726671| 0.7466315|   0.797129|
|colSums   | 2.457138| 2.504184| 2.6346075| 2.528472| 2.5697660|   6.024488|
|apply+sum | 7.175114| 7.223005| 9.1164124| 7.260740| 9.8999795| 111.716724|


|expr      |       min|        lq|      mean|   median|        uq|        max|
|:---------|---------:|---------:|---------:|--------:|---------:|----------:|
|colCounts |  1.000000|  1.000000|  1.000000| 1.000000|  1.000000|   1.000000|
|colSums   |  3.474175|  3.506568|  3.601881| 3.479529|  3.441813|   7.557733|
|apply+sum | 10.144974| 10.114256| 12.463426| 9.991785| 13.259526| 140.148864|
_Table: Benchmarking of rowCounts(), rowSums() and apply+sum() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|     mean|   median|        uq|       max|
|:---------|--------:|--------:|--------:|--------:|---------:|---------:|
|rowCounts | 0.991604| 1.009708| 1.027100| 1.024766|  1.040549|  1.072341|
|rowSums   | 2.560217| 2.579890| 2.685193| 2.588526|  2.607579|  5.950003|
|apply+sum | 7.521564| 7.581071| 8.500225| 7.621933| 10.493612| 11.137198|


|expr      |      min|       lq|     mean|   median|        uq|       max|
|:---------|--------:|--------:|--------:|--------:|---------:|---------:|
|rowCounts | 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|  1.000000|
|rowSums   | 2.581895| 2.555084| 2.614346| 2.525967|  2.505966|  5.548611|
|apply+sum | 7.585250| 7.508178| 8.275951| 7.437727| 10.084692| 10.385874|
_Figure: Benchmarking of colCounts(), colSums() and apply+sum() on double+1000x100 data  as well as rowCounts(), rowSums() and apply+sum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCounts,double,1000x100,benchmark.png)
![](figures/rowCounts,double,1000x100,benchmark.png)
_Table: Benchmarking of colCounts() and rowCounts() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |     min|       lq|      mean|   median|        uq|      max|
|:---------|-------:|--------:|---------:|--------:|---------:|--------:|
|colCounts | 707.258|  714.141|  731.4532|  726.671|  746.6315|  797.129|
|rowCounts | 991.604| 1009.708| 1027.0995| 1024.766| 1040.5485| 1072.341|


|expr      |     min|       lq|    mean|   median|       uq|      max|
|:---------|-------:|--------:|-------:|--------:|--------:|--------:|
|colCounts | 1.00000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|rowCounts | 1.40204| 1.413878| 1.40419| 1.410221| 1.393657| 1.345254|
_Figure: Benchmarking of colCounts() and rowCounts() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCounts_vs_rowCounts,double,1000x100,benchmark.png)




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
Total processing time was 57.42 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colCounts')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-10-27 11:30:55 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABI1BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0GBvkHB/gfH+AgIN8hId4iIt0kJNslJdomJtk+PsE/P8BAQL9yco10dIt1dYp2dol9fYJ/f4CAgH+Dg3yVlWqWlmmYmGeZmWacnGOdnWKenmGfn2CgoF+hoV6iol3l5Rrm5hno6Bfy8g3z8wz39wj4+Af5+Qb//wAmJPJOAAAAYXRSTlMAAQMGBwgJCgsMDiUmKD4/QFlaXF1eY2RmaGprbJ+goaWqrK2vsbu8vsTGx8jh5OXm5/Lz+vv/////////////////////////////////////////////////////////hU9TewAAATpJREFUOI29k9daAjEQhYNuUxewgBV7w4KiyFlQFBbsvRdEdt//KZzwLWy2oFf6XyU5J9/MZCaM/TNqNB6Pyt1UJZXOg8inU0qYnsyiw1YyIMtzXCiYtZpZ4KtZX6D+TTos39dton5Xps2GJuo9y3T72rIdrCsDWIoIhgm68mYLPNPBmKtrO8C57eEUyKodQwI4tLyG5gEw3DEs+AJwnoD5ti7lsN/wGxpF5Hodgw6Yft22S4DuGAaB46BBqONXQ3gIKmPgpyQ/i9htJ8nLfPUbHoUy2QhQanr1L89DaTQKZ17DCbDtPjUbp5RfRP2BDkaFbkao3cal2+4Lavei2G7Wt84H5vaDy+83R7RZU5kHaaY1cpVqtWLw1bTE/CQy7tBmhgIyoUyttsZ+b2UydOw5sh6L6V0/zl/xDYw9kI6Afx8rAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>




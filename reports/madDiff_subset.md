





[matrixStats]: Benchmark report

---------------------------------------



# madDiff() benchmarks on subsetted computation

This report benchmark the performance of madDiff() on subsetted computation.



## Data type "integer"
### Data
```r
> rvector <- function(n, mode = c("logical", "double", "integer"), range = c(-100, +100), na_prob = 0) {
+     mode <- match.arg(mode)
+     if (mode == "logical") {
+         x <- sample(c(FALSE, TRUE), size = n, replace = TRUE)
+     }     else {
+         x <- runif(n, min = range[1], max = range[2])
+     }
+     storage.mode(x) <- mode
+     if (na_prob > 0) 
+         x[sample(n, size = na_prob * n)] <- NA
+     x
+ }
> rvectors <- function(scale = 10, seed = 1, ...) {
+     set.seed(seed)
+     data <- list()
+     data[[1]] <- rvector(n = scale * 100, ...)
+     data[[2]] <- rvector(n = scale * 1000, ...)
+     data[[3]] <- rvector(n = scale * 10000, ...)
+     data[[4]] <- rvector(n = scale * 1e+05, ...)
+     data[[5]] <- rvector(n = scale * 1e+06, ...)
+     names(data) <- sprintf("n = %d", sapply(data, FUN = length))
+     data
+ }
> data <- rvectors(mode = mode)
```

### Results

### n = 1000 vector


```r
> x <- data[["n = 1000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2758110 147.3    4703850 251.3  4703850 251.3
Vcells 9848312  75.2   24085634 183.8 59754670 455.9
> stats <- microbenchmark(madDiff_x_S = madDiff(x_S), `madDiff(x, idxs)` = madDiff(x, idxs = idxs), 
+     `madDiff(x[idxs])` = madDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of madDiff_x_S(), madDiff(x, idxs)() and madDiff(x[idxs])() on integer+n = 1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |madDiff_x_S      | 0.062099| 0.0645965| 0.0667227| 0.0655770| 0.0675255| 0.094823|
|2  |madDiff(x, idxs) | 0.065745| 0.0682790| 0.0706065| 0.0696195| 0.0707400| 0.088748|
|3  |madDiff(x[idxs]) | 0.065119| 0.0684575| 0.0716158| 0.0696290| 0.0724030| 0.181349|


|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |madDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |madDiff(x, idxs) | 1.058713| 1.057008| 1.058208| 1.061645| 1.047604| 0.9359333|
|3  |madDiff(x[idxs]) | 1.048632| 1.059771| 1.073335| 1.061790| 1.072232| 1.9125001|
_Figure: Benchmarking of madDiff_x_S(), madDiff(x, idxs)() and madDiff(x[idxs])() on integer+n = 1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff_x_S,integer,n = 1000,benchmark.png)

### n = 10000 vector


```r
> x <- data[["n = 10000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2755922 147.2    4703850 251.3  4703850 251.3
Vcells 8720313  66.6   24085634 183.8 59754670 455.9
> stats <- microbenchmark(madDiff_x_S = madDiff(x_S), `madDiff(x, idxs)` = madDiff(x, idxs = idxs), 
+     `madDiff(x[idxs])` = madDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of madDiff_x_S(), madDiff(x, idxs)() and madDiff(x[idxs])() on integer+n = 10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |madDiff_x_S      | 0.252460| 0.2767070| 0.3025358| 0.3029365| 0.3201915| 0.430373|
|2  |madDiff(x, idxs) | 0.274991| 0.3029230| 0.3280070| 0.3224360| 0.3461735| 0.407133|
|3  |madDiff(x[idxs]) | 0.275103| 0.3022155| 0.3272980| 0.3258495| 0.3428625| 0.400198|


|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |madDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |madDiff(x, idxs) | 1.089246| 1.094743| 1.084192| 1.064368| 1.081145| 0.9460003|
|3  |madDiff(x[idxs]) | 1.089689| 1.092186| 1.081849| 1.075636| 1.070804| 0.9298864|
_Figure: Benchmarking of madDiff_x_S(), madDiff(x, idxs)() and madDiff(x[idxs])() on integer+n = 10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff_x_S,integer,n = 10000,benchmark.png)

### n = 100000 vector


```r
> x <- data[["n = 100000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2755958 147.2    4703850 251.3  4703850 251.3
Vcells 8783849  67.1   24085634 183.8 59754670 455.9
> stats <- microbenchmark(madDiff_x_S = madDiff(x_S), `madDiff(x, idxs)` = madDiff(x, idxs = idxs), 
+     `madDiff(x[idxs])` = madDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of madDiff_x_S(), madDiff(x, idxs)() and madDiff(x[idxs])() on integer+n = 100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |madDiff_x_S      | 2.373809| 2.403502| 2.562655| 2.443005| 2.557201| 4.636704|
|3  |madDiff(x[idxs]) | 2.642752| 2.715454| 2.878976| 2.773439| 2.843857| 4.735787|
|2  |madDiff(x, idxs) | 2.654725| 2.723567| 2.896543| 2.774693| 2.906298| 4.703653|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |madDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |madDiff(x[idxs]) | 1.113296| 1.129790| 1.123435| 1.135257| 1.112098| 1.021369|
|2  |madDiff(x, idxs) | 1.118340| 1.133166| 1.130290| 1.135770| 1.136515| 1.014439|
_Figure: Benchmarking of madDiff_x_S(), madDiff(x, idxs)() and madDiff(x[idxs])() on integer+n = 100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff_x_S,integer,n = 100000,benchmark.png)

### n = 1000000 vector


```r
> x <- data[["n = 1000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2755994 147.2    4703850 251.3  4703850 251.3
Vcells 9413873  71.9   24085634 183.8 59754670 455.9
> stats <- microbenchmark(madDiff_x_S = madDiff(x_S), `madDiff(x, idxs)` = madDiff(x, idxs = idxs), 
+     `madDiff(x[idxs])` = madDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of madDiff_x_S(), madDiff(x, idxs)() and madDiff(x[idxs])() on integer+n = 1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |madDiff_x_S      | 19.77184| 20.92731| 22.52473| 21.73374| 23.72329|  33.83776|
|2  |madDiff(x, idxs) | 29.66892| 30.89552| 32.36944| 31.40602| 33.19441|  42.12012|
|3  |madDiff(x[idxs]) | 29.79550| 31.11404| 36.50384| 32.08247| 33.37583| 223.96187|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |madDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |madDiff(x, idxs) | 1.500564| 1.476325| 1.437062| 1.445035| 1.399233| 1.244767|
|3  |madDiff(x[idxs]) | 1.506967| 1.486767| 1.620612| 1.476159| 1.406880| 6.618696|
_Figure: Benchmarking of madDiff_x_S(), madDiff(x, idxs)() and madDiff(x[idxs])() on integer+n = 1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff_x_S,integer,n = 1000000,benchmark.png)

### n = 10000000 vector


```r
> x <- data[["n = 10000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2756024 147.2    4703850 251.3  4703850 251.3
Vcells 15713887 119.9   24085634 183.8 59754670 455.9
> stats <- microbenchmark(madDiff_x_S = madDiff(x_S), `madDiff(x, idxs)` = madDiff(x, idxs = idxs), 
+     `madDiff(x[idxs])` = madDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of madDiff_x_S(), madDiff(x, idxs)() and madDiff(x[idxs])() on integer+n = 10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |madDiff_x_S      | 201.5962| 206.7503| 272.4778| 238.8351| 290.9262| 546.7347|
|2  |madDiff(x, idxs) | 371.3863| 386.6578| 455.2854| 405.6143| 494.5338| 723.5687|
|3  |madDiff(x[idxs]) | 372.6901| 384.5151| 468.7433| 421.1099| 520.8211| 806.5245|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |madDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |madDiff(x, idxs) | 1.842228| 1.870168| 1.670908| 1.698303| 1.699860| 1.323437|
|3  |madDiff(x[idxs]) | 1.848696| 1.859805| 1.720299| 1.763183| 1.790217| 1.475166|
_Figure: Benchmarking of madDiff_x_S(), madDiff(x, idxs)() and madDiff(x[idxs])() on integer+n = 10000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff_x_S,integer,n = 10000000,benchmark.png)



## Data type "double"
### Data
```r
> rvector <- function(n, mode = c("logical", "double", "integer"), range = c(-100, +100), na_prob = 0) {
+     mode <- match.arg(mode)
+     if (mode == "logical") {
+         x <- sample(c(FALSE, TRUE), size = n, replace = TRUE)
+     }     else {
+         x <- runif(n, min = range[1], max = range[2])
+     }
+     storage.mode(x) <- mode
+     if (na_prob > 0) 
+         x[sample(n, size = na_prob * n)] <- NA
+     x
+ }
> rvectors <- function(scale = 10, seed = 1, ...) {
+     set.seed(seed)
+     data <- list()
+     data[[1]] <- rvector(n = scale * 100, ...)
+     data[[2]] <- rvector(n = scale * 1000, ...)
+     data[[3]] <- rvector(n = scale * 10000, ...)
+     data[[4]] <- rvector(n = scale * 1e+05, ...)
+     data[[5]] <- rvector(n = scale * 1e+06, ...)
+     names(data) <- sprintf("n = %d", sapply(data, FUN = length))
+     data
+ }
> data <- rvectors(mode = mode)
```

### Results

### n = 1000 vector


```r
> x <- data[["n = 1000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2756069 147.2    4703850 251.3  4703850 251.3
Vcells 14271073 108.9   44092050 336.4 59754670 455.9
> stats <- microbenchmark(madDiff_x_S = madDiff(x_S), `madDiff(x, idxs)` = madDiff(x, idxs = idxs), 
+     `madDiff(x[idxs])` = madDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of madDiff_x_S(), madDiff(x, idxs)() and madDiff(x[idxs])() on double+n = 1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |madDiff_x_S      | 0.079221| 0.0822430| 0.0858671| 0.0843265| 0.0870240| 0.113013|
|2  |madDiff(x, idxs) | 0.083729| 0.0866165| 0.0898231| 0.0882840| 0.0909645| 0.109400|
|3  |madDiff(x[idxs]) | 0.082549| 0.0864595| 0.0918149| 0.0893375| 0.0939725| 0.198168|


|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |madDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |madDiff(x, idxs) | 1.056904| 1.053178| 1.046071| 1.046931| 1.045281| 0.9680302|
|3  |madDiff(x[idxs]) | 1.042009| 1.051269| 1.069267| 1.059424| 1.079846| 1.7534974|
_Figure: Benchmarking of madDiff_x_S(), madDiff(x, idxs)() and madDiff(x[idxs])() on double+n = 1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff_x_S,double,n = 1000,benchmark.png)

### n = 10000 vector


```r
> x <- data[["n = 10000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2756102 147.2    4703850 251.3  4703850 251.3
Vcells 14280542 109.0   44092050 336.4 59754670 455.9
> stats <- microbenchmark(madDiff_x_S = madDiff(x_S), `madDiff(x, idxs)` = madDiff(x, idxs = idxs), 
+     `madDiff(x[idxs])` = madDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of madDiff_x_S(), madDiff(x, idxs)() and madDiff(x[idxs])() on double+n = 10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |madDiff_x_S      | 0.322554| 0.3620625| 0.3806393| 0.3722755| 0.3958210| 0.547928|
|3  |madDiff(x[idxs]) | 0.350148| 0.4002130| 0.4218623| 0.4178905| 0.4435410| 0.544256|
|2  |madDiff(x, idxs) | 0.349569| 0.4027010| 0.4247414| 0.4194575| 0.4443855| 0.518166|


|   |expr             |      min|       lq|     mean|  median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|-------:|--------:|---------:|
|1  |madDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|3  |madDiff(x[idxs]) | 1.085549| 1.105370| 1.108299| 1.12253| 1.120559| 0.9932984|
|2  |madDiff(x, idxs) | 1.083753| 1.112242| 1.115863| 1.12674| 1.122693| 0.9456826|
_Figure: Benchmarking of madDiff_x_S(), madDiff(x, idxs)() and madDiff(x[idxs])() on double+n = 10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff_x_S,double,n = 10000,benchmark.png)

### n = 100000 vector


```r
> x <- data[["n = 100000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2756138 147.2    4703850 251.3  4703850 251.3
Vcells 14375400 109.7   44092050 336.4 59754670 455.9
> stats <- microbenchmark(madDiff_x_S = madDiff(x_S), `madDiff(x, idxs)` = madDiff(x, idxs = idxs), 
+     `madDiff(x[idxs])` = madDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of madDiff_x_S(), madDiff(x, idxs)() and madDiff(x[idxs])() on double+n = 100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |madDiff_x_S      | 3.098772| 3.185578| 3.500310| 3.325196| 3.748756| 5.145187|
|2  |madDiff(x, idxs) | 3.499100| 3.710366| 4.135970| 4.020244| 4.381074| 6.320648|
|3  |madDiff(x[idxs]) | 3.522720| 3.688835| 4.136307| 4.028582| 4.434187| 6.368648|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |madDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |madDiff(x, idxs) | 1.129189| 1.164739| 1.181601| 1.209025| 1.168674| 1.228458|
|3  |madDiff(x[idxs]) | 1.136812| 1.157980| 1.181698| 1.211532| 1.182842| 1.237788|
_Figure: Benchmarking of madDiff_x_S(), madDiff(x, idxs)() and madDiff(x[idxs])() on double+n = 100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff_x_S,double,n = 100000,benchmark.png)

### n = 1000000 vector


```r
> x <- data[["n = 1000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2756168 147.2    4703850 251.3  4703850 251.3
Vcells 15320808 116.9   44092050 336.4 59754670 455.9
> stats <- microbenchmark(madDiff_x_S = madDiff(x_S), `madDiff(x, idxs)` = madDiff(x, idxs = idxs), 
+     `madDiff(x[idxs])` = madDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of madDiff_x_S(), madDiff(x, idxs)() and madDiff(x[idxs])() on double+n = 1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |madDiff_x_S      | 30.00975| 31.16331| 33.55006| 32.14022| 34.24055|  50.86704|
|3  |madDiff(x[idxs]) | 46.27235| 47.18197| 51.34394| 47.70943| 49.14857| 244.44434|
|2  |madDiff(x, idxs) | 46.39068| 47.21167| 50.21371| 48.10067| 50.07095|  69.95914|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |madDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |madDiff(x[idxs]) | 1.541910| 1.514023| 1.530368| 1.484415| 1.435391| 4.805555|
|2  |madDiff(x, idxs) | 1.545854| 1.514976| 1.496680| 1.496588| 1.462329| 1.375333|
_Figure: Benchmarking of madDiff_x_S(), madDiff(x, idxs)() and madDiff(x[idxs])() on double+n = 1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff_x_S,double,n = 1000000,benchmark.png)

### n = 10000000 vector


```r
> x <- data[["n = 10000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2756210 147.2    4703850 251.3  4703850 251.3
Vcells 24770842 189.0   44092050 336.4 59754670 455.9
> stats <- microbenchmark(madDiff_x_S = madDiff(x_S), `madDiff(x, idxs)` = madDiff(x, idxs = idxs), 
+     `madDiff(x[idxs])` = madDiff(x[idxs]), unit = "ms")
```

_Table: Benchmarking of madDiff_x_S(), madDiff(x, idxs)() and madDiff(x[idxs])() on double+n = 10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |madDiff_x_S      | 382.8166| 453.6437| 534.2563| 493.3311| 623.9982|  908.6605|
|3  |madDiff(x[idxs]) | 622.2299| 694.8927| 769.3482| 728.4478| 863.7009| 1111.5669|
|2  |madDiff(x, idxs) | 579.1531| 699.1957| 765.8665| 735.8139| 815.7466| 1081.9816|


|   |expr             |      min|       lq|     mean|   median|      uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |madDiff_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|3  |madDiff(x[idxs]) | 1.625399| 1.531803| 1.440036| 1.476590| 1.38414| 1.223303|
|2  |madDiff(x, idxs) | 1.512873| 1.541288| 1.433519| 1.491522| 1.30729| 1.190744|
_Figure: Benchmarking of madDiff_x_S(), madDiff(x, idxs)() and madDiff(x[idxs])() on double+n = 10000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/madDiff_x_S,double,n = 10000000,benchmark.png)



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
 [1] genefilter_1.58.1    zoo_1.8-0            clisymbols_1.2.0     memuse_3.0-1         splines_3.4.2       
 [6] lattice_0.20-35      colorspace_1.3-2     stats4_3.4.2         base64enc_0.1-4      blob_1.1.0          
[11] XML_3.98-1.9         survival_2.41-3      rlang_0.1.2          DBI_0.7              BiocGenerics_0.22.1 
[16] bit64_0.9-7          multcomp_1.4-7       prompt_1.0.0         R.cache_0.12.0       plyr_1.8.4          
[21] munsell_0.4.3        gtable_0.2.0         mvtnorm_1.0-6        codetools_0.2-15     memoise_1.1.0       
[26] labeling_0.3         Biobase_2.36.2       IRanges_2.10.5       Cairo_1.5-9          parallel_3.4.2      
[31] markdown_0.8.1       AnnotationDbi_1.38.2 highr_0.6.1          TH.data_1.0-8        Rcpp_0.12.13        
[36] xtable_1.8-2         scales_0.5.0         S4Vectors_0.14.7     annotate_1.54.0      mime_0.5.1          
[41] R.rsp_0.41.0-9000    bit_1.1-12           digest_0.6.12        grid_3.4.2           tools_3.4.2         
[46] bitops_1.0-6         sandwich_2.4-0       lazyeval_0.2.1       RCurl_1.95-4.8       tibble_1.3.4        
[51] RSQLite_2.0          crayon_1.3.4         MASS_7.3-47          Matrix_1.2-11        compiler_3.4.2      
```
Total processing time was 6 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('madDiff_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2017-11-04 15:38:59 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>




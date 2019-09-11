




[matrixStats]: Benchmark report

---------------------------------------



# colProds() and rowProds() benchmarks

This report benchmark the performance of colProds() and rowProds() against alternative methods.

## Alternative methods

* colProds()/rowProds() using method="expSumLog"
* apply() + prod()
* apply() + product()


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
> colStats <- microbenchmark(`colProds w/ direct` = colProds(X, method = "direct", na.rm = FALSE), 
+     `colProds w/ expSumLog` = colProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 2L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 2L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> rowStats <- microbenchmark(`rowProds w/ direct` = rowProds(X, method = "direct", na.rm = FALSE), 
+     `rowProds w/ expSumLog` = rowProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 1L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 1L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colProds w/ direct    | 0.011580| 0.0123890| 0.0129830| 0.0127700| 0.0133310| 0.026124|
|2  |colProds w/ expSumLog | 0.017994| 0.0191000| 0.0200286| 0.0199255| 0.0205345| 0.033816|
|3  |apply+prod            | 0.026367| 0.0274665| 0.0282898| 0.0280730| 0.0285525| 0.041478|
|4  |apply+product         | 0.035423| 0.0364395| 0.0383012| 0.0369070| 0.0374720| 0.146698|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colProds w/ expSumLog | 1.553886| 1.541690| 1.542677| 1.560337| 1.540357| 1.294442|
|3  |apply+prod            | 2.276943| 2.217007| 2.178987| 2.198355| 2.141812| 1.587735|
|4  |apply+product         | 3.058981| 2.941279| 2.950099| 2.890133| 2.810892| 5.615449|
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowProds w/ direct    | 0.011341| 0.0120015| 0.0128090| 0.0126380| 0.0131600| 0.027273|
|2  |rowProds w/ expSumLog | 0.017949| 0.0189985| 0.0202432| 0.0196790| 0.0202780| 0.045778|
|3  |apply+prod            | 0.024980| 0.0266040| 0.0283616| 0.0270825| 0.0280355| 0.115458|
|4  |apply+product         | 0.033081| 0.0348485| 0.0358798| 0.0354975| 0.0363525| 0.049513|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowProds w/ expSumLog | 1.582665| 1.583011| 1.580386| 1.557129| 1.540882| 1.678510|
|3  |apply+prod            | 2.202628| 2.216723| 2.214189| 2.142942| 2.130357| 4.233418|
|4  |apply+product         | 2.916939| 2.903679| 2.801136| 2.808791| 2.762348| 1.815459|
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 10x10 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,10x10,benchmark.png)
![](figures/rowProds w/ direct,10x10,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |    min|      lq|     mean| median|     uq|    max|
|:--|:------------------|------:|-------:|--------:|------:|------:|------:|
|2  |rowProds w/ direct | 11.341| 12.0015| 12.80903| 12.638| 13.160| 27.273|
|1  |colProds w/ direct | 11.580| 12.3890| 12.98302| 12.770| 13.331| 26.124|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowProds w/ direct | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colProds w/ direct | 1.021074| 1.032288| 1.013583| 1.010445| 1.012994| 0.9578704|
_Figure: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds w/ direct_vs_rowProds w/ direct,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> colStats <- microbenchmark(`colProds w/ direct` = colProds(X, method = "direct", na.rm = FALSE), 
+     `colProds w/ expSumLog` = colProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 2L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 2L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> rowStats <- microbenchmark(`rowProds w/ direct` = rowProds(X, method = "direct", na.rm = FALSE), 
+     `rowProds w/ expSumLog` = rowProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 1L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 1L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colProds w/ direct    | 0.144457| 0.1517085| 0.1561607| 0.1542685| 0.158864| 0.208104|
|3  |apply+prod            | 0.237178| 0.2434030| 0.2543854| 0.2467595| 0.250258| 0.774029|
|2  |colProds w/ expSumLog | 0.447135| 0.4643810| 0.4772094| 0.4778550| 0.485078| 0.525856|
|4  |apply+product         | 0.547862| 0.5763525| 0.5835711| 0.5827490| 0.590990| 0.621619|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |apply+prod            | 1.641859| 1.604412| 1.628998| 1.599546| 1.575297| 3.719434|
|2  |colProds w/ expSumLog | 3.095281| 3.061008| 3.055888| 3.097554| 3.053417| 2.526890|
|4  |apply+product         | 3.792561| 3.799078| 3.736992| 3.777498| 3.720100| 2.987059|
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowProds w/ direct    | 0.148423| 0.1551140| 0.1575459| 0.1560250| 0.1591120| 0.207531|
|3  |apply+prod            | 0.184647| 0.1914855| 0.1961683| 0.1949540| 0.2005480| 0.229503|
|2  |rowProds w/ expSumLog | 0.467267| 0.4835790| 0.4883996| 0.4861520| 0.4919035| 0.599971|
|4  |apply+product         | 0.506804| 0.5257405| 0.5312498| 0.5307215| 0.5358670| 0.648763|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |apply+prod            | 1.244059| 1.234482| 1.245150| 1.249505| 1.260420| 1.105873|
|2  |rowProds w/ expSumLog | 3.148211| 3.117572| 3.100046| 3.115860| 3.091555| 2.890995|
|4  |apply+product         | 3.414592| 3.389381| 3.372031| 3.401516| 3.367860| 3.126102|
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 100x100 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,100x100,benchmark.png)
![](figures/rowProds w/ direct,100x100,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |     min|       lq|     mean|   median|      uq|     max|
|:--|:------------------|-------:|--------:|--------:|--------:|-------:|-------:|
|1  |colProds w/ direct | 144.457| 151.7085| 156.1607| 154.2685| 158.864| 208.104|
|2  |rowProds w/ direct | 148.423| 155.1140| 157.5459| 156.0250| 159.112| 207.531|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds w/ direct | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowProds w/ direct | 1.027454| 1.022448| 1.008871| 1.011386| 1.001561| 0.9972466|
_Figure: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds w/ direct_vs_rowProds w/ direct,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> colStats <- microbenchmark(`colProds w/ direct` = colProds(X, method = "direct", na.rm = FALSE), 
+     `colProds w/ expSumLog` = colProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 2L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 2L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> rowStats <- microbenchmark(`rowProds w/ direct` = rowProds(X, method = "direct", na.rm = FALSE), 
+     `rowProds w/ expSumLog` = rowProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 1L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 1L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colProds w/ direct    | 0.071227| 0.0758050| 0.0781151| 0.0778195| 0.0802080| 0.087604|
|3  |apply+prod            | 0.152899| 0.1561275| 0.1617193| 0.1596530| 0.1636710| 0.221858|
|2  |colProds w/ expSumLog | 0.335082| 0.3467560| 0.3548080| 0.3492510| 0.3608060| 0.437048|
|4  |apply+product         | 0.416043| 0.4282750| 0.4344690| 0.4304135| 0.4415745| 0.473978|


|   |expr                  |      min|       lq|    mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|3  |apply+prod            | 2.146644| 2.059594| 2.07027| 2.051581| 2.040582| 2.532510|
|2  |colProds w/ expSumLog | 4.704424| 4.574316| 4.54212| 4.487963| 4.498379| 4.988905|
|4  |apply+product         | 5.841086| 5.649693| 5.56191| 5.530921| 5.505367| 5.410461|
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowProds w/ direct    | 0.072361| 0.0752125| 0.0777777| 0.0773245| 0.0792525| 0.091042|
|3  |apply+prod            | 0.097746| 0.1004010| 0.1039457| 0.1033385| 0.1059100| 0.125514|
|2  |rowProds w/ expSumLog | 0.337296| 0.3401770| 0.3481055| 0.3441930| 0.3545125| 0.377152|
|4  |apply+product         | 0.353202| 0.3639075| 0.3731708| 0.3676055| 0.3782410| 0.511843|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |apply+prod            | 1.350810| 1.334898| 1.336445| 1.336426| 1.336362| 1.378638|
|2  |rowProds w/ expSumLog | 4.661295| 4.522879| 4.475645| 4.451280| 4.473203| 4.142615|
|4  |apply+product         | 4.881110| 4.838391| 4.797913| 4.754062| 4.772607| 5.622054|
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 1000x10 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,1000x10,benchmark.png)
![](figures/rowProds w/ direct,1000x10,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |    min|      lq|     mean|  median|      uq|    max|
|:--|:------------------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowProds w/ direct | 72.361| 75.2125| 77.77773| 77.3245| 79.2525| 91.042|
|1  |colProds w/ direct | 71.227| 75.8050| 78.11506| 77.8195| 80.2080| 87.604|


|   |expr               |       min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|---------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowProds w/ direct | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colProds w/ direct | 0.9843286| 1.007878| 1.004337| 1.006402| 1.012056| 0.9622372|
_Figure: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds w/ direct_vs_rowProds w/ direct,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> colStats <- microbenchmark(`colProds w/ direct` = colProds(X, method = "direct", na.rm = FALSE), 
+     `colProds w/ expSumLog` = colProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 2L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 2L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> rowStats <- microbenchmark(`rowProds w/ direct` = rowProds(X, method = "direct", na.rm = FALSE), 
+     `rowProds w/ expSumLog` = rowProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 1L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 1L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|    median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|---------:|--------:|--------:|
|1  |colProds w/ direct    | 0.793746| 0.846609| 0.864520| 0.8618525| 0.883462| 1.089579|
|3  |apply+prod            | 0.985625| 1.032306| 1.123774| 1.0498770| 1.071220| 6.994573|
|2  |colProds w/ expSumLog | 1.521531| 1.601827| 1.693098| 1.6331930| 1.667916| 7.532610|
|4  |apply+product         | 1.765920| 1.861376| 2.008674| 1.8939210| 1.923426| 7.893731|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |apply+prod            | 1.241739| 1.219342| 1.299882| 1.218163| 1.212525| 6.419519|
|2  |colProds w/ expSumLog | 1.916899| 1.892051| 1.958425| 1.894980| 1.887932| 6.913322|
|4  |apply+product         | 2.224792| 2.198626| 2.323456| 2.197500| 2.177146| 7.244753|
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|        uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |rowProds w/ direct    | 0.823357| 0.861854| 1.007845| 0.887466| 0.9049255| 6.755950|
|3  |apply+prod            | 0.979123| 1.022115| 1.046247| 1.044337| 1.0629590| 1.216595|
|2  |rowProds w/ expSumLog | 1.569049| 1.633989| 1.669869| 1.660291| 1.6837045| 2.757016|
|4  |apply+product         | 1.772447| 1.852231| 2.020288| 1.896884| 1.9324130| 7.904463|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |apply+prod            | 1.189184| 1.185949| 1.038102| 1.176763| 1.174637| 0.1800776|
|2  |rowProds w/ expSumLog | 1.905673| 1.895900| 1.656871| 1.870822| 1.860600| 0.4080871|
|4  |apply+product         | 2.152708| 2.149124| 2.004562| 2.137416| 2.135439| 1.1700002|
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 10x1000 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,10x1000,benchmark.png)
![](figures/rowProds w/ direct,10x1000,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |     min|      lq|     mean|   median|       uq|      max|
|:--|:------------------|-------:|-------:|--------:|--------:|--------:|--------:|
|1  |colProds w/ direct | 793.746| 846.609|  864.520| 861.8525| 883.4620| 1089.579|
|2  |rowProds w/ direct | 823.357| 861.854| 1007.845| 887.4660| 904.9255| 6755.950|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colProds w/ direct | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowProds w/ direct | 1.037305| 1.018007| 1.165786| 1.029719| 1.024295| 6.200514|
_Figure: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds w/ direct_vs_rowProds w/ direct,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> colStats <- microbenchmark(`colProds w/ direct` = colProds(X, method = "direct", na.rm = FALSE), 
+     `colProds w/ expSumLog` = colProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 2L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 2L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> rowStats <- microbenchmark(`rowProds w/ direct` = rowProds(X, method = "direct", na.rm = FALSE), 
+     `rowProds w/ expSumLog` = rowProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 1L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 1L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds w/ direct    | 1.382421| 1.445062| 1.503662| 1.481961| 1.507575|  2.410023|
|3  |apply+prod            | 2.179705| 2.237043| 2.874432| 2.290452| 2.325414| 17.434783|
|2  |colProds w/ expSumLog | 4.506021| 4.587329| 5.013091| 4.695589| 4.743687| 19.345692|
|4  |apply+product         | 5.385012| 5.509932| 5.637535| 5.582332| 5.660633|  8.651782|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |apply+prod            | 1.576730| 1.548060| 1.911621| 1.545555| 1.542487| 7.234281|
|2  |colProds w/ expSumLog | 3.259514| 3.174485| 3.333921| 3.168497| 3.146568| 8.027181|
|4  |apply+product         | 3.895349| 3.812937| 3.749203| 3.766855| 3.754794| 3.589917|
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds w/ direct    | 1.441119| 1.500498| 1.974362| 1.516586| 1.554762| 17.107592|
|3  |apply+prod            | 1.643519| 1.714677| 1.761180| 1.743112| 1.784027|  2.017509|
|2  |rowProds w/ expSumLog | 4.532434| 4.678865| 4.885496| 4.713509| 4.815735| 19.200093|
|4  |apply+product         | 4.778292| 4.944946| 5.326163| 4.987954| 5.108877| 19.998070|


|   |expr                  |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|3  |apply+prod            | 1.140446| 1.142739| 0.8920248| 1.149366| 1.147460| 0.1179306|
|2  |rowProds w/ expSumLog | 3.145080| 3.118208| 2.4744685| 3.107973| 3.097410| 1.1223142|
|4  |apply+product         | 3.315682| 3.295536| 2.6976633| 3.288936| 3.285954| 1.1689588|
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 100x1000 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,100x1000,benchmark.png)
![](figures/rowProds w/ direct,100x1000,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds w/ direct | 1.382421| 1.445062| 1.503662| 1.481961| 1.507575|  2.410023|
|2  |rowProds w/ direct | 1.441119| 1.500498| 1.974362| 1.516586| 1.554762| 17.107592|


|   |expr               |     min|       lq|     mean|   median|     uq|      max|
|:--|:------------------|-------:|--------:|--------:|--------:|------:|--------:|
|1  |colProds w/ direct | 1.00000| 1.000000| 1.000000| 1.000000| 1.0000| 1.000000|
|2  |rowProds w/ direct | 1.04246| 1.038362| 1.313035| 1.023364| 1.0313| 7.098518|
_Figure: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds w/ direct_vs_rowProds w/ direct,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> colStats <- microbenchmark(`colProds w/ direct` = colProds(X, method = "direct", na.rm = FALSE), 
+     `colProds w/ expSumLog` = colProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 2L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 2L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> rowStats <- microbenchmark(`rowProds w/ direct` = rowProds(X, method = "direct", na.rm = FALSE), 
+     `rowProds w/ expSumLog` = rowProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 1L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 1L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|       max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colProds w/ direct    | 0.443366| 0.4607050| 0.5434018| 0.4721725| 0.4802065|  7.581787|
|3  |apply+prod            | 0.777977| 0.8077215| 1.0274542| 0.8278900| 0.8390170|  7.702359|
|2  |colProds w/ expSumLog | 2.903982| 3.0380775| 3.0819089| 3.0966760| 3.1192765|  3.478762|
|4  |apply+product         | 3.247608| 3.4021055| 3.5802682| 3.4483070| 3.4834035| 10.475362|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |apply+prod            | 1.754706| 1.753229| 1.890782| 1.753363| 1.747200| 1.0159028|
|2  |colProds w/ expSumLog | 6.549853| 6.594410| 5.671510| 6.558357| 6.495698| 0.4588314|
|4  |apply+product         | 7.324892| 7.384564| 6.588620| 7.303066| 7.253970| 1.3816482|
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|       uq|       max|
|:--|:---------------------|--------:|---------:|---------:|---------:|--------:|---------:|
|1  |rowProds w/ direct    | 0.718788| 0.7506545| 0.9107702| 0.7654630| 0.780381|  8.024124|
|3  |apply+prod            | 0.808927| 0.8447730| 1.0374082| 0.8598105| 0.876453| 11.534645|
|2  |rowProds w/ expSumLog | 3.272519| 3.3899500| 3.4358792| 3.4575070| 3.472935|  3.617563|
|4  |apply+product         | 3.324643| 3.4441795| 3.6384971| 3.5031020| 3.529917| 10.749708|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |apply+prod            | 1.125404| 1.125382| 1.139045| 1.123255| 1.123109| 1.4374959|
|2  |rowProds w/ expSumLog | 4.552829| 4.515992| 3.772498| 4.516883| 4.450306| 0.4508359|
|4  |apply+product         | 4.625346| 4.588235| 3.994967| 4.576448| 4.523325| 1.3396737|
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 1000x100 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,1000x100,benchmark.png)
![](figures/rowProds w/ direct,1000x100,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |     min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colProds w/ direct | 443.366| 460.7050| 543.4018| 472.1725| 480.2065| 7581.787|
|2  |rowProds w/ direct | 718.788| 750.6545| 910.7703| 765.4630| 780.3810| 8024.124|


|   |expr               |      min|      lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colProds w/ direct | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowProds w/ direct | 1.621207| 1.62936| 1.676053| 1.621151| 1.625095| 1.058342|
_Figure: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds w/ direct_vs_rowProds w/ direct,1000x100,benchmark.png)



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
Total processing time was 19.45 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colProds')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2019-09-10 15:13:15 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>




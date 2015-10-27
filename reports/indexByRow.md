





[matrixStats]: Benchmark report

---------------------------------------



# indexByRow() benchmarks

This report benchmark the performance of `indexByRow()` against alternative methods:

* `indexByRow_R1()` based in `matrix(..., byrow=TRUE)`
* `indexByRow_R2()` is a modified version of `indexByRow_R1()`

where `indexByRow_R1()` and `indexByRow_R2()` are defined as in the Appendix.



## Data

```r
> data <- rmatrices(mode = "index")
```
where `rmatrices()` is defined in the Appendix.


## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> dim <- dim(X)
> idxsList <- list(`all-by-NULL` = NULL, all = seq_len(prod(dim)), 
+     odd = seq(from = 1, to = prod(dim), by = 2))
> str(idxsList)
List of 3
 $ all-by-NULL: NULL
 $ all        : int [1:100] 1 2 3 4 5 6 7 8 9 10 ...
 $ odd        : num [1:50] 1 3 5 7 9 11 13 15 17 19 ...
```


#### Index set 'all-by-NULL'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, 
+     idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, idxs = idxs), 
+     indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 10x10+all-by-NULL data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |indexByRow    | 0.012905| 0.0135100| 0.0141776| 0.0137800| 0.014000| 0.053622|
|3  |indexByRow_R2 | 0.015498| 0.0160535| 0.0165662| 0.0164165| 0.016866| 0.023055|
|2  |indexByRow_R1 | 0.015729| 0.0161520| 0.0169293| 0.0165760| 0.016959| 0.041708|


|   |expr          |     min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|---------:|
|1  |indexByRow    | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |indexByRow_R2 | 1.20093| 1.188268| 1.168479| 1.191328| 1.204714| 0.4299541|
|2  |indexByRow_R1 | 1.21883| 1.195559| 1.194089| 1.202903| 1.211357| 0.7778151|
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 10x10+all-by-NULL data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,10x10,all-by-NULL,benchmark.png)


#### Index set 'all'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, 
+     idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, idxs = idxs), 
+     indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 10x10+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|    median|       uq|      max|
|:-------------|--------:|---------:|---------:|---------:|--------:|--------:|
|indexByRow    | 0.015550| 0.0163950| 0.0172011| 0.0167960| 0.017203| 0.055708|
|indexByRow_R1 | 0.019639| 0.0205100| 0.0213436| 0.0209940| 0.021754| 0.043641|
|indexByRow_R2 | 0.029695| 0.0310305| 0.0316688| 0.0314245| 0.031875| 0.045407|


|expr          |      min|       lq|     mean|   median|       uq|       max|
|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|indexByRow    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|indexByRow_R1 | 1.262958| 1.250991| 1.240825| 1.249940| 1.264547| 0.7833884|
|indexByRow_R2 | 1.909646| 1.892681| 1.841090| 1.870951| 1.852874| 0.8150894|
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 10x10+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,10x10,all,benchmark.png)


#### Index set 'odd'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, 
+     idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, idxs = idxs), 
+     indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 10x10+odd data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |indexByRow    | 0.014713| 0.0158915| 0.0167561| 0.0163000| 0.0166990| 0.056887|
|3  |indexByRow_R2 | 0.019939| 0.0208865| 0.0217443| 0.0213305| 0.0216975| 0.046443|
|2  |indexByRow_R1 | 0.019653| 0.0208165| 0.0215667| 0.0213920| 0.0221150| 0.032359|


|   |expr          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |indexByRow    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |indexByRow_R2 | 1.355196| 1.314319| 1.297696| 1.308620| 1.299329| 0.8164080|
|2  |indexByRow_R1 | 1.335757| 1.309914| 1.287095| 1.312393| 1.324331| 0.5688294|
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 10x10+odd data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,10x10,odd,benchmark.png)


### 100x100 matrix


```r
> X <- data[["100x100"]]
> dim <- dim(X)
> idxsList <- list(`all-by-NULL` = NULL, all = seq_len(prod(dim)), 
+     odd = seq(from = 1, to = prod(dim), by = 2))
> str(idxsList)
List of 3
 $ all-by-NULL: NULL
 $ all        : int [1:10000] 1 2 3 4 5 6 7 8 9 10 ...
 $ odd        : num [1:5000] 1 3 5 7 9 11 13 15 17 19 ...
```


#### Index set 'all-by-NULL'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, 
+     idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, idxs = idxs), 
+     indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 100x100+all-by-NULL data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |indexByRow    | 0.092193| 0.0989165| 0.1085408| 0.1008065| 0.1241185| 0.139912|
|3  |indexByRow_R2 | 0.201469| 0.2052095| 0.2239435| 0.2073430| 0.2513525| 0.291649|
|2  |indexByRow_R1 | 0.201144| 0.2082765| 0.2264954| 0.2109230| 0.2657220| 0.278011|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |indexByRow    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |indexByRow_R2 | 2.185296| 2.074573| 2.063220| 2.056842| 2.025101| 2.084517|
|2  |indexByRow_R1 | 2.181771| 2.105579| 2.086731| 2.092355| 2.140873| 1.987042|
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 100x100+all-by-NULL data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,100x100,all-by-NULL,benchmark.png)


#### Index set 'all'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, 
+     idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, idxs = idxs), 
+     indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 100x100+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|    median|        uq|      max|
|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|
|indexByRow    | 0.307011| 0.3095240| 0.3202099| 0.3117095| 0.3358010| 0.364654|
|indexByRow_R1 | 0.410163| 0.4220565| 0.5061191| 0.4415900| 0.5099845| 4.918668|
|indexByRow_R2 | 1.749518| 1.7652825| 1.8526038| 1.7880105| 1.9771630| 2.055288|


|expr          |      min|       lq|     mean|   median|       uq|       max|
|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|indexByRow    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|indexByRow_R1 | 1.335988| 1.363566| 1.580585| 1.416672| 1.518711| 13.488589|
|indexByRow_R2 | 5.698551| 5.703217| 5.785592| 5.736144| 5.887901|  5.636269|
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 100x100+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,100x100,all,benchmark.png)


#### Index set 'odd'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, 
+     idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, idxs = idxs), 
+     indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 100x100+odd data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|    median|        uq|      max|
|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|
|indexByRow    | 0.217472| 0.2201185| 0.2331401| 0.2230445| 0.2475345| 0.267551|
|indexByRow_R1 | 0.420752| 0.4293785| 0.4794924| 0.5113615| 0.5196910| 0.532569|
|indexByRow_R2 | 0.853541| 0.8674930| 1.0025553| 0.9045710| 0.9840630| 8.451378|


|expr          |      min|       lq|     mean|   median|       uq|       max|
|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|indexByRow    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|indexByRow_R1 | 1.934741| 1.950670| 2.056671| 2.292643| 2.099469|  1.990533|
|indexByRow_R2 | 3.924832| 3.941027| 4.300227| 4.055563| 3.975458| 31.587914|
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 100x100+odd data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,100x100,odd,benchmark.png)


### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> dim <- dim(X)
> idxsList <- list(`all-by-NULL` = NULL, all = seq_len(prod(dim)), 
+     odd = seq(from = 1, to = prod(dim), by = 2))
> str(idxsList)
List of 3
 $ all-by-NULL: NULL
 $ all        : int [1:10000] 1 2 3 4 5 6 7 8 9 10 ...
 $ odd        : num [1:5000] 1 3 5 7 9 11 13 15 17 19 ...
```


#### Index set 'all-by-NULL'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, 
+     idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, idxs = idxs), 
+     indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 1000x10+all-by-NULL data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |indexByRow    | 0.085760| 0.0966050| 0.1102091| 0.1145890| 0.124034| 0.150924|
|3  |indexByRow_R2 | 0.194501| 0.2095855| 0.2393061| 0.2500740| 0.270031| 0.291381|
|2  |indexByRow_R1 | 0.200553| 0.2110055| 0.2471843| 0.2680225| 0.270961| 0.304346|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |indexByRow    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |indexByRow_R2 | 2.267969| 2.169510| 2.171383| 2.182356| 2.177072| 1.930647|
|2  |indexByRow_R1 | 2.338538| 2.184209| 2.242866| 2.338990| 2.184570| 2.016551|
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 1000x10+all-by-NULL data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,1000x10,all-by-NULL,benchmark.png)


#### Index set 'all'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, 
+     idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, idxs = idxs), 
+     indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 1000x10+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|   median|        uq|      max|
|:-------------|--------:|---------:|---------:|--------:|---------:|--------:|
|indexByRow    | 0.307571| 0.3102205| 0.3221315| 0.313068| 0.3371335| 0.359321|
|indexByRow_R1 | 0.410599| 0.4222980| 0.4530750| 0.429186| 0.5090790| 0.523481|
|indexByRow_R2 | 1.755951| 1.7705650| 1.9139067| 1.816389| 1.9795235| 6.441705|


|expr          |      min|       lq|     mean|   median|       uq|       max|
|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|indexByRow    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|indexByRow_R1 | 1.334973| 1.361283| 1.406491| 1.370903| 1.510022|  1.456862|
|indexByRow_R2 | 5.709092| 5.707440| 5.941383| 5.801899| 5.871631| 17.927438|
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 1000x10+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,1000x10,all,benchmark.png)


#### Index set 'odd'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, 
+     idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, idxs = idxs), 
+     indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 1000x10+odd data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|    median|        uq|      max|
|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|
|indexByRow    | 0.217754| 0.2204835| 0.2345017| 0.2266360| 0.2480445| 0.266124|
|indexByRow_R1 | 0.409865| 0.4310285| 0.5507582| 0.5082565| 0.5185735| 8.060093|
|indexByRow_R2 | 0.857730| 0.8652820| 0.9256463| 0.9637950| 0.9739330| 1.021915|


|expr          |      min|       lq|     mean|   median|       uq|       max|
|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|indexByRow    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|indexByRow_R1 | 1.882239| 1.954924| 2.348632| 2.242612| 2.090647| 30.286983|
|indexByRow_R2 | 3.938986| 3.924475| 3.947290| 4.252612| 3.926445|  3.839996|
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 1000x10+odd data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,1000x10,odd,benchmark.png)


### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> dim <- dim(X)
> idxsList <- list(`all-by-NULL` = NULL, all = seq_len(prod(dim)), 
+     odd = seq(from = 1, to = prod(dim), by = 2))
> str(idxsList)
List of 3
 $ all-by-NULL: NULL
 $ all        : int [1:10000] 1 2 3 4 5 6 7 8 9 10 ...
 $ odd        : num [1:5000] 1 3 5 7 9 11 13 15 17 19 ...
```


#### Index set 'all-by-NULL'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, 
+     idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, idxs = idxs), 
+     indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 10x1000+all-by-NULL data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|    median|        uq|      max|
|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|
|indexByRow    | 0.093342| 0.1001440| 0.1152223| 0.1224765| 0.1268250| 0.140523|
|indexByRow_R1 | 0.207409| 0.2102180| 0.2419634| 0.2631090| 0.2697970| 0.291834|
|indexByRow_R2 | 0.204833| 0.2084755| 0.2432717| 0.2673355| 0.2707615| 0.280605|


|expr          |      min|       lq|     mean|   median|       uq|      max|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|indexByRow    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|indexByRow_R1 | 2.222033| 2.099157| 2.099970| 2.148241| 2.127317| 2.076770|
|indexByRow_R2 | 2.194435| 2.081757| 2.111325| 2.182749| 2.134922| 1.996862|
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 10x1000+all-by-NULL data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,10x1000,all-by-NULL,benchmark.png)


#### Index set 'all'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, 
+     idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, idxs = idxs), 
+     indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 10x1000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|   median|        uq|      max|
|:-------------|--------:|---------:|---------:|--------:|---------:|--------:|
|indexByRow    | 0.307295| 0.3092105| 0.3192560| 0.311293| 0.3351675| 0.354473|
|indexByRow_R1 | 0.409683| 0.4236450| 0.4617746| 0.427561| 0.5117275| 0.528436|
|indexByRow_R2 | 1.733620| 1.7441350| 1.8765319| 1.754121| 1.9629365| 6.500164|


|expr          |      min|       lq|     mean|   median|       uq|       max|
|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|indexByRow    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|indexByRow_R1 | 1.333191| 1.370086| 1.446409| 1.373500| 1.526781|  1.490765|
|indexByRow_R2 | 5.641550| 5.640607| 5.877829| 5.634952| 5.856584| 18.337543|
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 10x1000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,10x1000,all,benchmark.png)


#### Index set 'odd'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, 
+     idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, idxs = idxs), 
+     indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 10x1000+odd data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|    median|        uq|      max|
|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|
|indexByRow    | 0.217842| 0.2211190| 0.2373126| 0.2441335| 0.2487930| 0.269613|
|indexByRow_R1 | 0.418499| 0.4317630| 0.4741606| 0.4479300| 0.5174380| 0.537270|
|indexByRow_R2 | 0.841024| 0.8505335| 0.9580651| 0.9490745| 0.9674495| 5.454079|


|expr          |      min|       lq|     mean|   median|       uq|       max|
|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|indexByRow    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|indexByRow_R1 | 1.921113| 1.952627| 1.998043| 1.834775| 2.079793|  1.992745|
|indexByRow_R2 | 3.860706| 3.846497| 4.037145| 3.887523| 3.888572| 20.229288|
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 10x1000+odd data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,10x1000,odd,benchmark.png)


### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> dim <- dim(X)
> idxsList <- list(`all-by-NULL` = NULL, all = seq_len(prod(dim)), 
+     odd = seq(from = 1, to = prod(dim), by = 2))
> str(idxsList)
List of 3
 $ all-by-NULL: NULL
 $ all        : int [1:100000] 1 2 3 4 5 6 7 8 9 10 ...
 $ odd        : num [1:50000] 1 3 5 7 9 11 13 15 17 19 ...
```


#### Index set 'all-by-NULL'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, 
+     idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, idxs = idxs), 
+     indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 100x1000+all-by-NULL data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|      mean|    median|       uq|       max|
|:-------------|--------:|--------:|---------:|---------:|--------:|---------:|
|indexByRow    | 0.856274| 0.881796| 0.9171356| 0.8897315| 0.907364|  1.192551|
|indexByRow_R1 | 1.935460| 2.005286| 2.2937016| 2.0115375| 2.073892| 10.363293|
|indexByRow_R2 | 1.992812| 2.009631| 2.3876211| 2.0163150| 2.071406|  6.695911|


|expr          |      min|       lq|     mean|   median|       uq|      max|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|indexByRow    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|indexByRow_R1 | 2.260328| 2.274093| 2.500940| 2.260837| 2.285623| 8.690021|
|indexByRow_R2 | 2.327306| 2.279020| 2.603346| 2.266206| 2.282883| 5.614780|
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 100x1000+all-by-NULL data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,100x1000,all-by-NULL,benchmark.png)


#### Index set 'all'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, 
+     idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, idxs = idxs), 
+     indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 100x1000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |       min|        lq|      mean|    median|        uq|       max|
|:-------------|---------:|---------:|---------:|---------:|---------:|---------:|
|indexByRow    |  3.002779|  3.074432|  3.223426|  3.093390|  3.113274|  7.411431|
|indexByRow_R1 |  4.121906|  4.152014|  4.528878|  4.165123|  4.204694|  8.784172|
|indexByRow_R2 | 17.446366| 17.504229| 18.143675| 17.566627| 17.802438| 22.709923|


|expr          |      min|       lq|     mean|   median|       uq|      max|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|indexByRow    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|indexByRow_R1 | 1.372697| 1.350498| 1.404989| 1.346459| 1.350570| 1.185219|
|indexByRow_R2 | 5.810073| 5.693485| 5.628692| 5.678762| 5.718238| 3.064175|
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 100x1000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,100x1000,all,benchmark.png)


#### Index set 'odd'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, 
+     idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, idxs = idxs), 
+     indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 100x1000+odd data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|     mean|   median|       uq|       max|
|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|indexByRow    | 2.085418| 2.110145| 2.239433| 2.127625| 2.153741|  6.471555|
|indexByRow_R1 | 4.150584| 4.189329| 4.447737| 4.200309| 4.238561|  8.679396|
|indexByRow_R2 | 8.403746| 8.425937| 8.873121| 8.443464| 8.562314| 13.754624|


|expr          |      min|       lq|     mean|   median|       uq|      max|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|indexByRow    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|indexByRow_R1 | 1.990289| 1.985327| 1.986100| 1.974177| 1.968000| 1.341161|
|indexByRow_R2 | 4.029766| 3.993060| 3.962219| 3.968493| 3.975555| 2.125397|
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 100x1000+odd data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,100x1000,odd,benchmark.png)


### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> dim <- dim(X)
> idxsList <- list(`all-by-NULL` = NULL, all = seq_len(prod(dim)), 
+     odd = seq(from = 1, to = prod(dim), by = 2))
> str(idxsList)
List of 3
 $ all-by-NULL: NULL
 $ all        : int [1:100000] 1 2 3 4 5 6 7 8 9 10 ...
 $ odd        : num [1:50000] 1 3 5 7 9 11 13 15 17 19 ...
```


#### Index set 'all-by-NULL'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, 
+     idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, idxs = idxs), 
+     indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 1000x100+all-by-NULL data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|   median|       uq|        max|
|:--|:-------------|--------:|---------:|---------:|--------:|--------:|----------:|
|1  |indexByRow    | 0.724227| 0.8704325| 0.8814953| 0.884311| 0.890464|   0.932780|
|3  |indexByRow_R2 | 2.045786| 2.1410360| 5.1456749| 2.145105| 2.150447| 282.359198|
|2  |indexByRow_R1 | 2.054916| 2.1115210| 2.3052320| 2.148048| 2.156042|   6.513098|


|   |expr          |      min|       lq|     mean|   median|       uq|        max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |indexByRow    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   1.000000|
|3  |indexByRow_R2 | 2.824786| 2.459738| 5.837439| 2.425736| 2.414974| 302.707174|
|2  |indexByRow_R1 | 2.837392| 2.425830| 2.615138| 2.429063| 2.421257|   6.982459|
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 1000x100+all-by-NULL data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,1000x100,all-by-NULL,benchmark.png)


#### Index set 'all'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, 
+     idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, idxs = idxs), 
+     indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 1000x100+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |       min|        lq|      mean|    median|        uq|       max|
|:-------------|---------:|---------:|---------:|---------:|---------:|---------:|
|indexByRow    |  3.003412|  3.076392|  3.135391|  3.089837|  3.108763|  7.391038|
|indexByRow_R1 |  4.189486|  4.235952|  4.670323|  4.293029|  4.313589|  8.792910|
|indexByRow_R2 | 17.473176| 17.513018| 18.352176| 17.590276| 17.898260| 22.466005|


|expr          |      min|       lq|     mean|   median|       uq|      max|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|indexByRow    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|indexByRow_R1 | 1.394909| 1.376922| 1.489551| 1.389403| 1.387558| 1.189672|
|indexByRow_R2 | 5.817775| 5.692712| 5.853234| 5.692947| 5.757358| 3.039628|
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 1000x100+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,1000x100,all,benchmark.png)


#### Index set 'odd'

```r
> stats <- microbenchmark(indexByRow = indexByRow(dim, 
+     idxs = idxs), indexByRow_R1 = indexByRow_R1(dim, idxs = idxs), 
+     indexByRow_R2 = indexByRow_R2(dim, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 1000x100+odd data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|     mean|   median|       uq|       max|
|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|indexByRow    | 2.081257| 2.098391| 2.127617| 2.125488| 2.136890|  2.424506|
|indexByRow_R1 | 4.218611| 4.318849| 4.674734| 4.329720| 4.355664|  9.025237|
|indexByRow_R2 | 8.409065| 8.450909| 8.798582| 8.484042| 8.570533| 13.900756|


|expr          |      min|       lq|     mean|   median|       uq|      max|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|indexByRow    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|indexByRow_R1 | 2.026953| 2.058172| 2.197169| 2.037047| 2.038320| 3.722506|
|indexByRow_R2 | 4.040378| 4.027328| 4.135416| 3.991574| 4.010752| 5.733439|
_Figure: Benchmarking of indexByRow(), indexByRow_R1() and indexByRow_R2() on 1000x100+odd data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/indexByRow,1000x100,odd,benchmark.png)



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
 [1] Rcpp_0.12.1          plyr_1.8.3           highr_0.5.1         
 [4] base64enc_0.1-3      tools_3.2.2          digest_0.6.8        
 [7] annotate_1.48.0      RSQLite_1.0.0        gtable_0.1.2        
[10] R.cache_0.11.0       DBI_0.3.1            parallel_3.2.2      
[13] proto_0.3-10         R.rsp_0.20.0         genefilter_1.52.0   
[16] stringr_1.0.0        S4Vectors_0.8.0      IRanges_2.4.1       
[19] stats4_3.2.2         grid_3.2.2           Biobase_2.30.0      
[22] AnnotationDbi_1.32.0 survival_2.38-3      XML_3.98-1.3        
[25] reshape2_1.4.1       magrittr_1.5         splines_3.2.2       
[28] scales_0.3.0         MASS_7.3-44          BiocGenerics_0.16.0 
[31] mime_0.4             colorspace_1.2-6     xtable_1.7-4        
[34] labeling_0.3         stringi_1.0-1        munsell_0.4.2       
```
Total processing time was 29.82 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('indexByRow')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-10-27 12:01:41 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABI1BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0GBvkHB/gfH+AgIN8hId4iIt0kJNslJdomJtk+PsE/P8BAQL9yco10dIt1dYp2dol9fYJ/f4CAgH+Dg3yVlWqWlmmYmGeZmWacnGOdnWKenmGfn2CgoF+hoV6iol3l5Rrm5hno6Bfy8g3z8wz39wj4+Af5+Qb//wAmJPJOAAAAYXRSTlMAAQMGBwgJCgsMDiUmKD4/QFlaXF1eY2RmaGprbJ+goaWqrK2vsbu8vsTGx8jh5OXm5/Lz+vv/////////////////////////////////////////////////////////hU9TewAAATpJREFUOI29k9daAjEQhYNuUxewgBV7w4KiyFlQFBbsvRdEdt//KZzwLWy2oFf6XyU5J9/MZCaM/TNqNB6Pyt1UJZXOg8inU0qYnsyiw1YyIMtzXCiYtZpZ4KtZX6D+TTos39dton5Xps2GJuo9y3T72rIdrCsDWIoIhgm68mYLPNPBmKtrO8C57eEUyKodQwI4tLyG5gEw3DEs+AJwnoD5ti7lsN/wGxpF5Hodgw6Yft22S4DuGAaB46BBqONXQ3gIKmPgpyQ/i9htJ8nLfPUbHoUy2QhQanr1L89DaTQKZ17DCbDtPjUbp5RfRP2BDkaFbkao3cal2+4Lavei2G7Wt84H5vaDy+83R7RZU5kHaaY1cpVqtWLw1bTE/CQy7tBmhgIyoUyttsZ+b2UydOw5sh6L6V0/zl/xDYw9kI6Afx8rAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>


### Local functions
```r
> indexByRow_R1 <- function(dim, idxs = NULL, ...) {
+     n <- prod(dim)
+     x <- matrix(seq_len(n), nrow = dim[2], ncol = dim[1], byrow = TRUE)
+     if (!is.null(idxs)) 
+         x <- x[idxs]
+     as.vector(x)
+ }
```
```r
> indexByRow_R2 <- function(dim, idxs = NULL, ...) {
+     n <- prod(dim)
+     if (is.null(idxs)) {
+         x <- matrix(seq_len(n), nrow = dim[2], ncol = dim[1], 
+             byrow = TRUE)
+         as.vector(x)
+     }
+     else {
+         idxs <- idxs - 1
+         cols <- idxs%/%dim[2]
+         rows <- idxs%%dim[2]
+         cols + dim[1] * rows + 1
+     }
+ }
```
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
```



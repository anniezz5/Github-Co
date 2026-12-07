# Class 7: Machine Learning 1
Alondra Mariscal A17977955

## Background

Today we will explore some core machine learning methods that are very
popular in bioinformatics. These include **clustering** and
**dimensionallity reduction**.

## K-means

The main function in “base R” for K-mans clustering is called `kmeans()`

Before we go too deep lets make up some “simple” data that we can
cluster and know if we are getting good results or not. To do this we
can use `rnorm()` function

``` r
rnorm(10)
```

     [1]  0.4059941 -1.5617587  0.6759509  0.5014163 -0.3724039  0.4368197
     [7]  0.4161403  0.2407000 -1.0867302 -1.4382958

``` r
rnorm(1)
```

    [1] 0.4828899

``` r
hist( rnorm(1000))
```

![](Class-7--Machine-Learning-1_files/figure-commonmark/unnamed-chunk-3-1.png)

Give me 30 points centered at -3

``` r
rnorm(30, mean=-3)
```

     [1] -2.6303257 -2.9494433 -1.7846318 -4.1764311 -3.6813067 -0.6946348
     [7] -3.5071796 -3.0879681 -3.7414465 -2.2494063 -1.5606574 -2.8041903
    [13] -3.7311489 -2.6559607 -2.8115904 -4.0411146 -2.7407505 -2.7620499
    [19] -2.1457344 -2.5643016 -2.2022337 -3.1130082 -3.9516482 -2.5861536
    [25] -1.8961742 -2.5947745 -2.6695594 -3.4019792 -2.4918496 -2.8223315

``` r
rnorm(30, mean=+3)
```

     [1] 1.465905 3.273882 3.968122 2.332376 3.593203 4.368895 2.875805 3.320833
     [9] 2.915717 2.812260 1.344526 5.115213 3.419787 3.061331 4.150106 4.118182
    [17] 3.713520 2.441867 5.459182 3.421528 2.304505 1.520513 1.799771 3.301923
    [25] 4.437526 2.575548 2.965671 3.450480 2.897844 1.488149

``` r
tmp <- c( rnorm(30, mean=-3), rnorm(30, mean=+3))

x <- cbind(x=tmp, y=rev(tmp)) 
x
```

                   x          y
     [1,] -1.9273452  3.7703563
     [2,] -3.7121114  2.6157456
     [3,] -1.9893956  1.5391304
     [4,] -4.2071640  0.5001924
     [5,] -2.2818774  3.2645821
     [6,] -2.7139218  3.9327683
     [7,] -3.1132339  4.0737014
     [8,] -3.4135952  3.7340450
     [9,] -3.6090859  2.8565527
    [10,] -2.8400142  2.2077471
    [11,] -1.3918910  3.9383500
    [12,] -2.5074466  4.0856019
    [13,] -1.3466932  3.2841773
    [14,] -4.0858907  2.9356033
    [15,] -3.5739350  1.4232003
    [16,] -3.2989945  3.8438246
    [17,] -4.2785379  3.4246682
    [18,] -4.8244847  3.5380934
    [19,] -3.5949572  3.3377684
    [20,] -3.3030646  2.9946709
    [21,] -3.8305155  1.7008472
    [22,] -3.9435816  3.1273641
    [23,] -2.2233727  3.8170189
    [24,] -3.2457138  4.3836192
    [25,] -2.8609310  4.7531422
    [26,] -3.9876970  2.5549002
    [27,] -2.4084868  3.1742482
    [28,] -2.2688014  1.9235519
    [29,] -3.2304620  2.7356570
    [30,] -1.0750184  2.2556977
    [31,]  2.2556977 -1.0750184
    [32,]  2.7356570 -3.2304620
    [33,]  1.9235519 -2.2688014
    [34,]  3.1742482 -2.4084868
    [35,]  2.5549002 -3.9876970
    [36,]  4.7531422 -2.8609310
    [37,]  4.3836192 -3.2457138
    [38,]  3.8170189 -2.2233727
    [39,]  3.1273641 -3.9435816
    [40,]  1.7008472 -3.8305155
    [41,]  2.9946709 -3.3030646
    [42,]  3.3377684 -3.5949572
    [43,]  3.5380934 -4.8244847
    [44,]  3.4246682 -4.2785379
    [45,]  3.8438246 -3.2989945
    [46,]  1.4232003 -3.5739350
    [47,]  2.9356033 -4.0858907
    [48,]  3.2841773 -1.3466932
    [49,]  4.0856019 -2.5074466
    [50,]  3.9383500 -1.3918910
    [51,]  2.2077471 -2.8400142
    [52,]  2.8565527 -3.6090859
    [53,]  3.7340450 -3.4135952
    [54,]  4.0737014 -3.1132339
    [55,]  3.9327683 -2.7139218
    [56,]  3.2645821 -2.2818774
    [57,]  0.5001924 -4.2071640
    [58,]  1.5391304 -1.9893956
    [59,]  2.6157456 -3.7121114
    [60,]  3.7703563 -1.9273452

``` r
plot(x)
```

![](Class-7--Machine-Learning-1_files/figure-commonmark/unnamed-chunk-6-1.png)

Now try `kmeans()` on this input data `x`

``` r
kmeans(x,centers=2)
```

    K-means clustering with 2 clusters of sizes 30, 30

    Cluster means:
              x         y
    1 -3.036274  3.057561
    2  3.057561 -3.036274

    Clustering vector:
     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

    Within cluster sum of squares by cluster:
    [1] 53.32738 53.32738
     (between_SS / total_SS =  91.3 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

``` r
k <- kmeans(x, centers =2)
k
```

    K-means clustering with 2 clusters of sizes 30, 30

    Cluster means:
              x         y
    1 -3.036274  3.057561
    2  3.057561 -3.036274

    Clustering vector:
     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

    Within cluster sum of squares by cluster:
    [1] 53.32738 53.32738
     (between_SS / total_SS =  91.3 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

To get the results we can use `k$size` etc. to acess each component
result:

> Q. How many points are in each cluster?

``` r
k$size
```

    [1] 30 30

> Q. What “component” of your results obhect details for cluster
> membership?

> Q. “component” of your results object details cluster centers?

``` r
k$cluster
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

> Q. Make a results figure of our data with points colored by cluster
> along with cluster centers?

``` r
plot(x, col=c(1,2))
```

![](Class-7--Machine-Learning-1_files/figure-commonmark/unnamed-chunk-11-1.png)

``` r
plot(x, col=k$cluster)
points(k$centers, col="blue", pch=15)
```

![](Class-7--Machine-Learning-1_files/figure-commonmark/unnamed-chunk-12-1.png)

> Q. Run means again and cluster into 4 clusters producing a results
> fugure with points colored by cluster and showing the clsuter centers

``` r
k4 <- kmeans(x, centers=4)
 plot(x, col=k4$cluster)+
points(k4$centers, pch=15)
```

![](Class-7--Machine-Learning-1_files/figure-commonmark/unnamed-chunk-13-1.png)

    integer(0)

> **NB** You need to tell K-means the number of clusters (i.e set
> `centers=2`)!!

One approach is to try different values for `centers` and then pick the
best one:

``` r
ans <- NULL

for( i in 1:10) {
  cat(i, "\n")
  km <- kmeans(x, centers=i)
  ans <- c(ans, km$tot.withinss)
}
```

    1 
    2 
    3 
    4 
    5 
    6 
    7 
    8 
    9 
    10 

``` r
plot(ans, typ="o")
```

![](Class-7--Machine-Learning-1_files/figure-commonmark/unnamed-chunk-15-1.png)

``` r
plot(ans,typ="o",
     xlab="Number of Clusters",
     ylab="Total sum of Squares Distance")
```

![](Class-7--Machine-Learning-1_files/figure-commonmark/unnamed-chunk-16-1.png)

## Hierarchial Clustering

The main function in “base” R for Hierarchial Clustering is called
`hclust()`

This function does not take your “raw” data for clustering. You must
first build a “distance matrix” from your data and pass this as input
for `hclust()`.

``` r
d <- dist(x)
hc <- hclust(d)
hc
```

    Call:
    hclust(d = d)

    Cluster method   : complete 
    Distance         : euclidean 
    Number of objects: 60 

``` r
plot(hc)
abline(h=8, col="red")
```

![](Class-7--Machine-Learning-1_files/figure-commonmark/unnamed-chunk-18-1.png)

Once we have our `hclust` object (our “tree” or “custer dendrogam”) we
can “cut” the tree to reveal the clustering pattern:

``` r
cutree(hc,h=8)
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

You can use either `h=`, `k=` arguemnts to `cutree()`

``` r
cutree(hc, k=4)
```

     [1] 1 2 1 2 1 1 1 2 2 1 1 1 1 2 2 2 2 2 2 2 2 2 1 1 1 2 1 1 2 1 3 4 3 3 4 3 3 3
    [39] 4 4 4 4 4 4 4 4 4 3 3 3 3 4 4 3 3 3 4 3 4 3

> Q. Make a plot of input data `x` with your clusters from `hclust()`
> (ie. colored by cluster membership from cutting the tree)?

``` r
grps <- cutree(hc, h=8)
grps
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

``` r
plot(x, col=grps)
```

![](Class-7--Machine-Learning-1_files/figure-commonmark/unnamed-chunk-22-1.png)

## Principal Component Analysis (PCA)

PCA is a dimensionality reduction method that is popular for revealing
patters in complex datasets.

### Analysis of UK Food Data

Lets look at some data on eating habits of folks from the UK to see if
there are patterns and trends that have some regiosn being distinct from
others.

### Data import

The data is made available in CSV format so we can use `read.csv()`:

``` r
x <-read.csv("https://tinyurl.com/UK-foods" , row.names=1)
head(x)
```

                   England Wales Scotland N.Ireland
    Cheese             105   103      103        66
    Carcass_meat       245   227      242       267
    Other_meat         685   803      750       586
    Fish               147   160      122        93
    Fats_and_oils      193   235      184       209
    Sugars             156   175      147       139

``` r
nrow(x)
```

    [1] 17

``` r
ncol(x)
```

    [1] 4

Some plots:

``` r
barplot(as.matrix(x), beside=T, col=rainbow(nrow(x)))
```

![](Class-7--Machine-Learning-1_files/figure-commonmark/unnamed-chunk-25-1.png)

> Q3 Changing what optional argument in the above barplot() function
> results in the following plot?

\###Pairs plots and heatmaps

One plot that can be useful for relatively small datasets is a `pairs()`

``` r
pairs(x, col=rainbow(nrow(x)), pch=16)
```

![](Class-7--Machine-Learning-1_files/figure-commonmark/unnamed-chunk-26-1.png)

> **Key-Point**: Even realitively small dataets can prove challenging
> interpret:

Given that it is quite difficult to make sense of even this relatively
small data set. Hopefully, we can clearly see that a powerful analytical
method is absolutely necessary if we wish to observe trends and patterns
in larger datasets.

\##PCA to the rescue!

The main function in “base” R for PCA is called `prcomp()`

This function will require the transpose of our dataset

``` r
pca <- prcomp( t(x) )
```

We can see how well our PCA results are doing in terms of the *varance
captured* from the original data in each PC.

``` r
summary(pca)
```

    Importance of components:
                                PC1      PC2      PC3       PC4
    Standard deviation     324.1502 212.7478 73.87622 2.921e-14
    Proportion of Variance   0.6744   0.2905  0.03503 0.000e+00
    Cumulative Proportion    0.6744   0.9650  1.00000 1.000e+00

I can see what is in my `pca` result object by:

``` r
attributes(pca)
```

    $names
    [1] "sdev"     "rotation" "center"   "scale"    "x"       

    $class
    [1] "prcomp"

Of these `pca$x` is our main result. We can use it to make a results
figure often called a PCA plot (or score-plot).

``` r
pca$x
```

                     PC1         PC2        PC3           PC4
    England   -144.99315   -2.532999 105.768945 -9.152022e-15
    Wales     -240.52915 -224.646925 -56.475555  5.560040e-13
    Scotland   -91.86934  286.081786 -44.415495 -6.638419e-13
    N.Ireland  477.39164  -58.901862  -4.877895  1.329771e-13

``` r
library(ggplot2)

ggplot(pca$x) + 
  aes(PC1, PC2) +
  geom_point(col=c("orange", "red", "blue", "darkgreen"))
```

![](Class-7--Machine-Learning-1_files/figure-commonmark/unnamed-chunk-31-1.png)

A “loadings” plot can show us how the original dimesnions/variables
contriubute to our new PC axis. This is detailed in the `pca$rotation`
component of our result object.

``` r
ggplot(pca$rotation) +
  aes(x = PC1, 
      y = reorder(rownames(pca$rotation), PC1)) +
  geom_col(fill = "steelblue") +
  xlab("PC1 Loading Score") +
  ylab("") +
  theme_bw() +
  theme(axis.text.y = element_text(size = 9))
```

![](Class-7--Machine-Learning-1_files/figure-commonmark/unnamed-chunk-32-1.png)

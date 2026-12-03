# class07
pooja banerjee A18212262

## Background

Today we will explore some core machine learning methods that are very
popular in bioinformatics. These include **clustering** and
**dimensionallity reduction**

## K-means

the main function in “base R” from K-means clustering 9is called
`kmeans()` before we go too deep lets make up some simple data that we
can cluster and know oif we are getting good results or not. to do this
we can use `rnorm()`

``` r
library(tidyverse)
```

    ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ✔ dplyr     1.2.1     ✔ readr     2.2.0
    ✔ forcats   1.0.1     ✔ stringr   1.6.0
    ✔ ggplot2   4.0.3     ✔ tibble    3.3.1
    ✔ lubridate 1.9.5     ✔ tidyr     1.3.2
    ✔ purrr     1.2.2     
    ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ✖ dplyr::filter() masks stats::filter()
    ✖ dplyr::lag()    masks stats::lag()
    ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

``` r
rnorm(10)
```

     [1]  2.497205393 -0.178923277  1.987594804  0.451919352  0.001534551
     [6]  0.781315119  0.030541163  0.872380106 -0.798046386 -0.626199668

``` r
hist(rnorm(1000))
```

![](class07_files/figure-commonmark/unnamed-chunk-1-1.png)

Give me 30 points centered at -3 and +3

``` r
tmp <- c(rnorm(30, mean = -3), rnorm(30, mean =+3))
tmp
```

     [1] -1.54654350 -2.61874978 -4.27449947 -2.77784853 -1.67231658 -2.99946087
     [7] -2.55735444 -3.02755485 -4.17682600 -4.43431317 -2.63619227 -4.89094028
    [13] -3.20343869 -5.00607345 -3.66589669 -2.94494069 -3.79479699 -2.81673462
    [19] -3.07110423  0.04655468 -4.30665016 -4.18200676 -3.27220092 -1.75026394
    [25] -2.12304820 -0.81339100 -2.43335660 -1.76350996 -3.22249570 -2.40410118
    [31]  3.90093657  1.39384047  1.66617786  4.45148303  5.03504703  2.38864371
    [37]  1.26358089  2.87105452  4.40413535  2.70649430  4.11538320  1.84227110
    [43]  3.27707641  3.58555007  2.96063302  2.57873896  2.27968797  4.92948632
    [49]  2.99830896  3.19608146  4.52506362  4.48554207  3.20179121  2.06558555
    [55]  3.74172400  3.74518378  3.09196805  2.80809090  3.02956237  2.87619967

``` r
x <- cbind(x = tmp, y = rev(tmp))
x
```

                    x           y
     [1,] -1.54654350  2.87619967
     [2,] -2.61874978  3.02956237
     [3,] -4.27449947  2.80809090
     [4,] -2.77784853  3.09196805
     [5,] -1.67231658  3.74518378
     [6,] -2.99946087  3.74172400
     [7,] -2.55735444  2.06558555
     [8,] -3.02755485  3.20179121
     [9,] -4.17682600  4.48554207
    [10,] -4.43431317  4.52506362
    [11,] -2.63619227  3.19608146
    [12,] -4.89094028  2.99830896
    [13,] -3.20343869  4.92948632
    [14,] -5.00607345  2.27968797
    [15,] -3.66589669  2.57873896
    [16,] -2.94494069  2.96063302
    [17,] -3.79479699  3.58555007
    [18,] -2.81673462  3.27707641
    [19,] -3.07110423  1.84227110
    [20,]  0.04655468  4.11538320
    [21,] -4.30665016  2.70649430
    [22,] -4.18200676  4.40413535
    [23,] -3.27220092  2.87105452
    [24,] -1.75026394  1.26358089
    [25,] -2.12304820  2.38864371
    [26,] -0.81339100  5.03504703
    [27,] -2.43335660  4.45148303
    [28,] -1.76350996  1.66617786
    [29,] -3.22249570  1.39384047
    [30,] -2.40410118  3.90093657
    [31,]  3.90093657 -2.40410118
    [32,]  1.39384047 -3.22249570
    [33,]  1.66617786 -1.76350996
    [34,]  4.45148303 -2.43335660
    [35,]  5.03504703 -0.81339100
    [36,]  2.38864371 -2.12304820
    [37,]  1.26358089 -1.75026394
    [38,]  2.87105452 -3.27220092
    [39,]  4.40413535 -4.18200676
    [40,]  2.70649430 -4.30665016
    [41,]  4.11538320  0.04655468
    [42,]  1.84227110 -3.07110423
    [43,]  3.27707641 -2.81673462
    [44,]  3.58555007 -3.79479699
    [45,]  2.96063302 -2.94494069
    [46,]  2.57873896 -3.66589669
    [47,]  2.27968797 -5.00607345
    [48,]  4.92948632 -3.20343869
    [49,]  2.99830896 -4.89094028
    [50,]  3.19608146 -2.63619227
    [51,]  4.52506362 -4.43431317
    [52,]  4.48554207 -4.17682600
    [53,]  3.20179121 -3.02755485
    [54,]  2.06558555 -2.55735444
    [55,]  3.74172400 -2.99946087
    [56,]  3.74518378 -1.67231658
    [57,]  3.09196805 -2.77784853
    [58,]  2.80809090 -4.27449947
    [59,]  3.02956237 -2.61874978
    [60,]  2.87619967 -1.54654350

Now try `kmeans()` on this input data `x`\##

``` r
k <- kmeans(x, centers = 2)
k
```

    K-means clustering with 2 clusters of sizes 30, 30

    Cluster means:
              x         y
    1  3.180511 -2.944668
    2 -2.944668  3.180511

    Clustering vector:
     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

    Within cluster sum of squares by cluster:
    [1] 69.93989 69.93989
     (between_SS / total_SS =  88.9 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

to get to the results we can us `k$size` etc. to access each component
result:

``` r
k$size
```

    [1] 30 30

Q. what “component” of your results object details cluster membership?

``` r
k$cluster
```

     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

Q what “component’ of your results object details cluster centers?

``` r
k$centers
```

              x         y
    1  3.180511 -2.944668
    2 -2.944668  3.180511

Make a results figure of our data with points colored by cluser along
with cluster centers

``` r
plot(x, col = k$cluster)
points(k$centers, col = "blue", pch = 15)
```

![](class07_files/figure-commonmark/unnamed-chunk-7-1.png)

Run kmeans again and cluster into 4 clusters producing a results figure
with points colored by cluster and and showing the cluster centers?

``` r
k2 <- kmeans(x, centers = 4)
k2
```

    K-means clustering with 4 clusters of sizes 10, 12, 18, 20

    Cluster means:
              x         y
    1 -4.193544  3.530110
    2  3.039898 -4.024817
    3  3.274252 -2.224570
    4 -2.320231  3.005711

    Clustering vector:
     [1] 4 4 1 4 4 4 4 4 1 1 4 1 1 1 1 4 1 4 4 4 1 1 4 4 4 4 4 4 4 4 3 2 3 3 3 3 3 2
    [39] 2 2 3 2 3 2 3 2 2 3 2 3 2 2 3 3 3 3 3 2 3 3

    Within cluster sum of squares by cluster:
    [1] 11.22117 15.95578 30.25426 33.49007
     (between_SS / total_SS =  92.8 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

``` r
k2$cluster
```

     [1] 4 4 1 4 4 4 4 4 1 1 4 1 1 1 1 4 1 4 4 4 1 1 4 4 4 4 4 4 4 4 3 2 3 3 3 3 3 2
    [39] 2 2 3 2 3 2 3 2 2 3 2 3 2 2 3 3 3 3 3 2 3 3

``` r
k2$centers
```

              x         y
    1 -4.193544  3.530110
    2  3.039898 -4.024817
    3  3.274252 -2.224570
    4 -2.320231  3.005711

``` r
plot(x, col = k2$cluster)
points(k2$centers, col = "red", pch = 15)
```

![](class07_files/figure-commonmark/unnamed-chunk-8-1.png)

you need to tell K-means the number of clusters (i.e set
`centers = 2`)!!

Once approach is to try different values for `centers` and then pick the
best one

``` r
ans <- NULL

for(i in 1:10) {
  cat(i, "\n")
km <- kmeans(x, centers = i)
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
plot(ans, type = "o",
     xlab = "Number of clusters",
     ylab = "Total number of squares distance")
```

![](class07_files/figure-commonmark/unnamed-chunk-10-1.png)

## Hierarchal Clustering

the main function in “base” R for hieracrhal clustering is called
`hclust()` this function dpes not take your “raw” data for clustering.
you must fiorst build a “distance matrix” from your data and pass this
as inout for `hclust()`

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
abline(h=8, col = "red")
```

![](class07_files/figure-commonmark/unnamed-chunk-11-1.png)

once we have our `hclust` object (our “tree” or “cluster dendogram”) we
can “cut” the tree to reveal the clustering patter

``` r
cutree(hc, h =8)
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

you can use either `h =` or `k=` arguments to `cutree()`

Q. make a plot of input data `x` with your clusters from `hclust()` (ie
colored by cluster membership from cutting the tree)?

``` r
grps <- cutree(hc, h =8)
plot(x, col = grps)
points(grps, col = "red", pch = 15)
```

![](class07_files/figure-commonmark/unnamed-chunk-13-1.png)

## Principal Component Analaysis (PCA)

lets look at some eating habits of folks from the UK to see if there are
patterns and trends that have some regions being distinct frpm others.

## Data import

``` r
url <- "https://tinyurl.com/UK-foods"
x <- read.csv(url)
nrow(x)
```

    [1] 17

``` r
ncol(x)
```

    [1] 5

Q1 How many rows and columns are in your new data frame named x? What R
functions could you use to answer this questions?

rows = 17 columns = 5 preview the first 6 rows

``` r
head(x)
```

                   X England Wales Scotland N.Ireland
    1         Cheese     105   103      103        66
    2  Carcass_meat      245   227      242       267
    3    Other_meat      685   803      750       586
    4           Fish     147   160      122        93
    5 Fats_and_oils      193   235      184       209
    6         Sugars     156   175      147       139

``` r
rownames(x) <- x[,1]
x <- x[,-1]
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
dim(x)
```

    [1] 17  4

``` r
x <- read.csv(url, row.names = 1)
head(x)
```

                   England Wales Scotland N.Ireland
    Cheese             105   103      103        66
    Carcass_meat       245   227      242       267
    Other_meat         685   803      750       586
    Fish               147   160      122        93
    Fats_and_oils      193   235      184       209
    Sugars             156   175      147       139

Q2. Which approach to solving the ‘row-names problem’ mentioned above do
you prefer and why? Is one approach more robust than another under
certain circumstances?

the second one because it is more compact and concise

``` r
barplot(as.matrix(x), beside=T, col=rainbow(nrow(x)))
```

![](class07_files/figure-commonmark/unnamed-chunk-17-1.png)

Changing what optional argument in the above barplot() function results
in the following plot? changing beside to beside =F

``` r
barplot(as.matrix(x), beside=F, col=rainbow(nrow(x)))
```

![](class07_files/figure-commonmark/unnamed-chunk-18-1.png)

time to tidy our data

``` r
library(tidyr)

x_long <- x |> 
  tibble :: rownames_to_column("Food") |> 
          pivot_longer(cols = -Food, 
                       names_to = "Country", 
                       values_to = "Consumption")
dim(x_long)
```

    [1] 68  3

``` r
head(x_long)
```

    # A tibble: 6 × 3
      Food            Country   Consumption
      <chr>           <chr>           <int>
    1 "Cheese"        England           105
    2 "Cheese"        Wales             103
    3 "Cheese"        Scotland          103
    4 "Cheese"        N.Ireland          66
    5 "Carcass_meat " England           245
    6 "Carcass_meat " Wales             227

``` r
library(ggplot2)
ggplot(x_long) +
  aes(x = Country, y = Consumption, fill = Food) +
  geom_col(position = "dodge") +
  theme_bw()
```

![](class07_files/figure-commonmark/unnamed-chunk-20-1.png)

Q4: Changing what optional argument in the above ggplot() code results
in a stacked barplot figure?

changing position = “dodge” to “stack” would change to stacked barplot
figure

``` r
ggplot(x_long) +
  aes(x = Country, y = Consumption, fill = Food) +
  geom_col(position = "stack" ) +
  theme_bw()
```

![](class07_files/figure-commonmark/unnamed-chunk-21-1.png)

## Pairs plots and heatmaps

**Key-point!** Even relatively small datasets can prove challenging to
interpret Given that it is quite difficult to make sense of even this
relatively small data set. Hopefully, we can clearly see that a powerful
analytical method is absolutely necessary if we wish to observe trends
and patterns in larger datasets.

``` r
pairs(x, col=rainbow(nrow(x)), pch=16)
```

![](class07_files/figure-commonmark/unnamed-chunk-22-1.png)

``` r
#heatmap is another visual rep of data
```

Q5: We can use the pairs() function to generate all pairwise plots for
our countries. Can you make sense of the following code and resulting
figure? What does it mean if a given point lies on the diagonal for a
given plot?

each point represents a food item, and its position shows how much of
that food is consumed in the two countries being compared. If a point
lies on the diagonal (y = x), it means both countries consume the same
amount of that food. Points farther from the diagonal indicate greater
differences in consumption between the two countries.

``` r
library(pheatmap)
pheatmap(as.matrix(x))
```

![](class07_files/figure-commonmark/unnamed-chunk-23-1.png)

Q6. Based on the pairs and heatmap figures, which countries cluster
together and what does this suggest about their food consumption
patterns? Can you easily tell what the main differences between N.
Ireland and the other countries of the UK in terms of this data-set?

England, Wales, and Scotland cluster closely together, suggesting they
have similar food consumption patterns. Northern Ireland appears more
distinct, indicating differences in its dietary habits.

**PCA**

the main function in “base” R for PCA is called `prcomp()`

this function will require the transpose of our dataset

``` r
pca <- prcomp(  t(x)  )
pca
```

    Standard deviations (1, .., p=4):
    [1] 3.241502e+02 2.127478e+02 7.387622e+01 2.921348e-14

    Rotation (n x k) = (17 x 4):
                                 PC1          PC2         PC3          PC4
    Cheese              -0.056955380  0.016012850  0.02394295 -0.409382587
    Carcass_meat         0.047927628  0.013915823  0.06367111  0.729481922
    Other_meat          -0.258916658 -0.015331138 -0.55384854  0.331001134
    Fish                -0.084414983 -0.050754947  0.03906481  0.022375878
    Fats_and_oils       -0.005193623 -0.095388656 -0.12522257  0.034512161
    Sugars              -0.037620983 -0.043021699 -0.03605745  0.024943337
    Fresh_potatoes       0.401402060 -0.715017078 -0.20668248  0.021396007
    Fresh_Veg           -0.151849942 -0.144900268  0.21382237  0.001606882
    Other_Veg           -0.243593729 -0.225450923 -0.05332841  0.031153231
    Processed_potatoes  -0.026886233  0.042850761 -0.07364902 -0.017379680
    Processed_Veg       -0.036488269 -0.045451802  0.05289191  0.021250980
    Fresh_fruit         -0.632640898 -0.177740743  0.40012865  0.227657348
    Cereals             -0.047702858 -0.212599678 -0.35884921  0.100043319
    Beverages           -0.026187756 -0.030560542 -0.04135860 -0.018382072
    Soft_drinks          0.232244140  0.555124311 -0.16942648  0.222319484
    Alcoholic_drinks    -0.463968168  0.113536523 -0.49858320 -0.273126013
    Confectionery       -0.029650201  0.005949921 -0.05232164  0.001890737

we can see how well our PCA results are doing in terms of the *variance
captured* from the original data in each PC

``` r
summary(pca)
```

    Importance of components:
                                PC1      PC2      PC3       PC4
    Standard deviation     324.1502 212.7478 73.87622 2.921e-14
    Proportion of Variance   0.6744   0.2905  0.03503 0.000e+00
    Cumulative Proportion    0.6744   0.9650  1.00000 1.000e+00

we can see what is in my `pca` result object by:

``` r
attributes(pca)
```

    $names
    [1] "sdev"     "rotation" "center"   "scale"    "x"       

    $class
    [1] "prcomp"

of these `pca$x` is our main result. We can use it to make a results
figure often called a PCA plot or score-plot

``` r
pca$x
```

                     PC1         PC2        PC3           PC4
    England   -144.99315   -2.532999 105.768945 -9.152022e-15
    Wales     -240.52915 -224.646925 -56.475555  5.560040e-13
    Scotland   -91.86934  286.081786 -44.415495 -6.638419e-13
    N.Ireland  477.39164  -58.901862  -4.877895  1.329771e-13

``` r
ggplot(pca$x) +
  aes(PC1, PC2) +
  geom_point(col = c("orange", "red", "blue", "darkgreen"))
```

![](class07_files/figure-commonmark/unnamed-chunk-28-1.png)

A “loadings” plot can show us how the original dimensions/variables
contribute to our new PC axis. This is detailed in the `pca$rotation`
component of our result objective:

``` r
pca$rotation
```

                                 PC1          PC2         PC3          PC4
    Cheese              -0.056955380  0.016012850  0.02394295 -0.409382587
    Carcass_meat         0.047927628  0.013915823  0.06367111  0.729481922
    Other_meat          -0.258916658 -0.015331138 -0.55384854  0.331001134
    Fish                -0.084414983 -0.050754947  0.03906481  0.022375878
    Fats_and_oils       -0.005193623 -0.095388656 -0.12522257  0.034512161
    Sugars              -0.037620983 -0.043021699 -0.03605745  0.024943337
    Fresh_potatoes       0.401402060 -0.715017078 -0.20668248  0.021396007
    Fresh_Veg           -0.151849942 -0.144900268  0.21382237  0.001606882
    Other_Veg           -0.243593729 -0.225450923 -0.05332841  0.031153231
    Processed_potatoes  -0.026886233  0.042850761 -0.07364902 -0.017379680
    Processed_Veg       -0.036488269 -0.045451802  0.05289191  0.021250980
    Fresh_fruit         -0.632640898 -0.177740743  0.40012865  0.227657348
    Cereals             -0.047702858 -0.212599678 -0.35884921  0.100043319
    Beverages           -0.026187756 -0.030560542 -0.04135860 -0.018382072
    Soft_drinks          0.232244140  0.555124311 -0.16942648  0.222319484
    Alcoholic_drinks    -0.463968168  0.113536523 -0.49858320 -0.273126013
    Confectionery       -0.029650201  0.005949921 -0.05232164  0.001890737

``` r
v <- round(pca$sdev^2/sum(pca$sdev^2) * 100)
v
```

    [1] 67 29  4  0

``` r
z <- summary(pca)
z$importance
```

                                 PC1       PC2      PC3          PC4
    Standard deviation     324.15019 212.74780 73.87622 2.921348e-14
    Proportion of Variance   0.67444   0.29052  0.03503 0.000000e+00
    Cumulative Proportion    0.67444   0.96497  1.00000 1.000000e+00

``` r
variance_df <- data.frame(
  PC = factor(paste0("PC", 1:length(v)), levels = paste0("PC", 1:length(v))),
  Variance = v
)

ggplot(variance_df) +
  aes(x = PC, y = Variance) +
  geom_col(fill = "steelblue") +
  xlab("Principal Component") +
  ylab("Percent Variation") +
  theme_bw() +
  theme(axis.text.x = element_text(angle = 0))
```

![](class07_files/figure-commonmark/unnamed-chunk-31-1.png)

``` r
ggplot(pca$rotation) + 
  aes(PC1, row.names(pca$rotation)) +
  geom_col()
```

![](class07_files/figure-commonmark/unnamed-chunk-32-1.png)

Q9: Generate a similar ‘loadings plot’ for PC2. What two food groups
feature prominantely and what does PC2 maninly tell us about?

## PCA of RNA seq data

``` r
url2 <- "https://tinyurl.com/expression-CSV"
rna.data <- read.csv(url2, row.names=1)
head(rna.data)
```

           wt1 wt2  wt3  wt4 wt5 ko1 ko2 ko3 ko4 ko5
    gene1  439 458  408  429 420  90  88  86  90  93
    gene2  219 200  204  210 187 427 423 434 433 426
    gene3 1006 989 1030 1017 973 252 237 238 226 210
    gene4  783 792  829  856 760 849 856 835 885 894
    gene5  181 249  204  244 225 277 305 272 270 279
    gene6  460 502  491  491 493 612 594 577 618 638

``` r
dim(rna.data)
```

    [1] 100  10

Q10: How many genes and samples are in this data set? How many PCs do
you think it will take to have a useful overview of this data set (see
below)? 100 genes and 10 samples

``` r
## Again we have to take the transpose of our data 
pca <- prcomp(t(rna.data), scale=TRUE)

# Create data frame for plotting
df <- as.data.frame(pca$x)
df$Sample <- rownames(df)

## Plot with ggplot
ggplot(df) +
  aes(x = PC1, y = PC2, label = Sample) +
  geom_point(size = 3) +
  geom_text(vjust = -0.5, size = 3) +
  xlab("PC1") +
  ylab("PC2") +
  theme_bw()
```

![](class07_files/figure-commonmark/unnamed-chunk-34-1.png)

``` r
summary(pca)
```

    Importance of components:
                              PC1    PC2     PC3     PC4     PC5     PC6     PC7
    Standard deviation     9.6237 1.5198 1.05787 1.05203 0.88062 0.82545 0.80111
    Proportion of Variance 0.9262 0.0231 0.01119 0.01107 0.00775 0.00681 0.00642
    Cumulative Proportion  0.9262 0.9493 0.96045 0.97152 0.97928 0.98609 0.99251
                               PC8     PC9    PC10
    Standard deviation     0.62065 0.60342 3.3e-15
    Proportion of Variance 0.00385 0.00364 0.0e+00
    Cumulative Proportion  0.99636 1.00000 1.0e+00

``` r
# Calculate variance explained
pca.var <- pca$sdev^2
pca.var.per <- round(pca.var/sum(pca.var)*100, 1)

# Create scree plot data
scree_df <- data.frame(
  PC = factor(paste0("PC", 1:10), levels = paste0("PC", 1:10)),
  Variance = pca.var[1:10]
)

ggplot(scree_df) +
  aes(x = PC, y = Variance) +
  geom_col(fill = "steelblue") +
  ggtitle("Quick scree plot") +
  xlab("Principal Component") +
  ylab("Variance") +
  theme_bw()
```

![](class07_files/figure-commonmark/unnamed-chunk-36-1.png)

``` r
pca.var.per
```

     [1] 92.6  2.3  1.1  1.1  0.8  0.7  0.6  0.4  0.4  0.0

``` r
# Create percent variance scree plot
scree_pct_df <- data.frame(
  PC = factor(paste0("PC", 1:10), levels = paste0("PC", 1:10)),
  PercentVariation = pca.var.per[1:10]
)

ggplot(scree_pct_df) +
  aes(x = PC, y = PercentVariation) +
  geom_col(fill = "steelblue") +
  ggtitle("Scree Plot") +
  xlab("Principal Component") +
  ylab("Percent Variation") +
  theme_bw()
```

![](class07_files/figure-commonmark/unnamed-chunk-38-1.png)

``` r
colvec <- colnames(rna.data)
colvec[grep("wt", colvec)] <- "red"
colvec[grep("ko", colvec)] <- "blue"

# Add condition to data frame
df$condition <- substr(df$Sample, 1, 2)
df$color <- colvec

ggplot(df) +
  aes(x = PC1, y = PC2, color = color, label = Sample) +
  geom_point(size = 3) +
  geom_text(vjust = -0.5, hjust = 0.5, show.legend = FALSE) +
  scale_color_identity() +
  xlab(paste0("PC1 (", pca.var.per[1], "%)")) +
  ylab(paste0("PC2 (", pca.var.per[2], "%)")) +
  theme_bw()
```

![](class07_files/figure-commonmark/unnamed-chunk-39-1.png)

``` r
loading_scores <- pca$rotation[,1]

## Find the top 10 measurements (genes) that contribute
## most to PC1 in either direction (+ or -)
gene_scores <- abs(loading_scores) 
gene_score_ranked <- sort(gene_scores, decreasing=TRUE)

## show the names of the top 10 genes
top_10_genes <- names(gene_score_ranked[1:10])
top_10_genes 
```

     [1] "gene100" "gene66"  "gene45"  "gene68"  "gene98"  "gene60"  "gene21" 
     [8] "gene56"  "gene10"  "gene90" 

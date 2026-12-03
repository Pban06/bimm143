# Class 5: Data viz with ggplot
Pooja (PID: A18212262)

- [Background](#background)
- [Lets add some features (more
  layers)](#lets-add-some-features-more-layers)
- [Gene Expression Plot](#gene-expression-plot)
- [Going Further](#going-further)
  - [limit to 1977 and 2007](#limit-to-1977-and-2007)

## Background

There are many *graphic systems* in R for making plots and figures.
These include **“base R graphics”** like the `plot()` and add on
packages like **ggplot2**

Let’s compare how we make a simple graph with these two systems:

We can use the in-built `cars` dataset:

``` r
head(cars)
```

      speed dist
    1     4    2
    2     4   10
    3     7    4
    4     7   22
    5     8   16
    6     9   10

a base R plot:

``` r
plot(cars)
```

![](class05-2_files/figure-commonmark/unnamed-chunk-2-1.png)

Now for **ggplot2** Before I can use ggplot2 I need to install it on my
computer.To do this we can use t function `install.packages("ggplot2)`

**Note** We never run an `install.packages()` in our quarto doc ( we run
it in our R console) as it would re-install the package every time I
render my document

Once installed we still need to load up the package into our R session.
We do this with a `library()` call

``` r
library(ggplot2)
ggplot(cars)
```

![](class05-2_files/figure-commonmark/unnamed-chunk-3-1.png)

Every ggplot needs at least 3 inputs:

- the **data** (a data.frame of the stuff we want to plot)
- the **aesthetics** (how the data maps to the plot)
- the **geom** layer (how you want the plot drawn)

``` r
ggplot(cars) + 
  aes(x = speed, y = dist) +
  geom_point()
```

![](class05-2_files/figure-commonmark/unnamed-chunk-4-1.png)

## Lets add some features (more layers)

Let’s add a trend line that shows the relationship between `speed` and
`distance`

``` r
ggplot(cars) +
  aes(x = speed, y = dist)+
  geom_point() + 
  geom_smooth(method = "lm", se = FALSE) +
  theme_bw() +
  labs(x = "Speed (MPH)", y = "Stopping distance (FT)", title = "Stopping distance of some old cars")
```

    `geom_smooth()` using formula = 'y ~ x'

![](class05-2_files/figure-commonmark/unnamed-chunk-5-1.png)

## Gene Expression Plot

First we will read some expression data for the effects of a GLP-1 drug

``` r
url <- "https://bioboot.github.io/bimm143_S20/class-material/up_down_expression.txt"
genes <- read.delim(url)
head(genes)
```

            Gene Condition1 Condition2      State
    1      A4GNT -3.6808610 -3.4401355 unchanging
    2       AAAS  4.5479580  4.3864126 unchanging
    3      AASDH  3.7190695  3.4787276 unchanging
    4       AATF  5.0784720  5.0151916 unchanging
    5       AATK  0.4711421  0.5598642 unchanging
    6 AB015752.4 -3.6808610 -3.5921390 unchanging

``` r
p <- ggplot(genes) + 
  aes(x = Condition1, y = Condition2, col = State) +
  geom_point() 
p
```

![](class05-2_files/figure-commonmark/unnamed-chunk-7-1.png)

``` r
p + scale_colour_manual( values=c("blue","gray","red") ) +
  labs(x = "Control", y = "Drug Treatment", title = "GLP-1 inhibitor effects on gene expression")
```

![](class05-2_files/figure-commonmark/unnamed-chunk-7-2.png)

Q. Use the colnames() function and the ncol() function on the genes data
frame to find out what the column names are (we will need these later)
and how many columns there are. How many columns did you find?

``` r
colnames(genes)
```

    [1] "Gene"       "Condition1" "Condition2" "State"     

``` r
ncol(genes)
```

    [1] 4

Q. Use the table() function on the State column of this data.frame to
find out how many ‘up’ regulated genes there are. What is your answer?

``` r
table(genes$State)
```

          down unchanging         up 
            72       4997        127 

Q. Using your values above and 2 significant figures. What fraction of
total genes is up-regulated in this dataset?

``` r
n.total <- nrow(genes)
n.up <- genes$State == "up"
UP <- sum(n.up)
Total <- sum(n.total)
fraction <- UP/Total
fraction
```

    [1] 0.02444188

``` r
round(fraction, 2)
```

    [1] 0.02

## Going Further

``` r
url <- "https://raw.githubusercontent.com/jennybc/gapminder/master/inst/extdata/gapminder.tsv"
gapminder <- read.delim(url)
#install.packages("dplyr")
head(gapminder)
```

          country continent year lifeExp      pop gdpPercap
    1 Afghanistan      Asia 1952  28.801  8425333  779.4453
    2 Afghanistan      Asia 1957  30.332  9240934  820.8530
    3 Afghanistan      Asia 1962  31.997 10267083  853.1007
    4 Afghanistan      Asia 1967  34.020 11537966  836.1971
    5 Afghanistan      Asia 1972  36.088 13079460  739.9811
    6 Afghanistan      Asia 1977  38.438 14880372  786.1134

Q: how many entries in this dataset

``` r
nrow(gapminder)
```

    [1] 1704

Q: how many different country values?

``` r
length(table(gapminder$country))
```

    [1] 142

``` r
unique(gapminder$country)
```

      [1] "Afghanistan"              "Albania"                 
      [3] "Algeria"                  "Angola"                  
      [5] "Argentina"                "Australia"               
      [7] "Austria"                  "Bahrain"                 
      [9] "Bangladesh"               "Belgium"                 
     [11] "Benin"                    "Bolivia"                 
     [13] "Bosnia and Herzegovina"   "Botswana"                
     [15] "Brazil"                   "Bulgaria"                
     [17] "Burkina Faso"             "Burundi"                 
     [19] "Cambodia"                 "Cameroon"                
     [21] "Canada"                   "Central African Republic"
     [23] "Chad"                     "Chile"                   
     [25] "China"                    "Colombia"                
     [27] "Comoros"                  "Congo, Dem. Rep."        
     [29] "Congo, Rep."              "Costa Rica"              
     [31] "Cote d'Ivoire"            "Croatia"                 
     [33] "Cuba"                     "Czech Republic"          
     [35] "Denmark"                  "Djibouti"                
     [37] "Dominican Republic"       "Ecuador"                 
     [39] "Egypt"                    "El Salvador"             
     [41] "Equatorial Guinea"        "Eritrea"                 
     [43] "Ethiopia"                 "Finland"                 
     [45] "France"                   "Gabon"                   
     [47] "Gambia"                   "Germany"                 
     [49] "Ghana"                    "Greece"                  
     [51] "Guatemala"                "Guinea"                  
     [53] "Guinea-Bissau"            "Haiti"                   
     [55] "Honduras"                 "Hong Kong, China"        
     [57] "Hungary"                  "Iceland"                 
     [59] "India"                    "Indonesia"               
     [61] "Iran"                     "Iraq"                    
     [63] "Ireland"                  "Israel"                  
     [65] "Italy"                    "Jamaica"                 
     [67] "Japan"                    "Jordan"                  
     [69] "Kenya"                    "Korea, Dem. Rep."        
     [71] "Korea, Rep."              "Kuwait"                  
     [73] "Lebanon"                  "Lesotho"                 
     [75] "Liberia"                  "Libya"                   
     [77] "Madagascar"               "Malawi"                  
     [79] "Malaysia"                 "Mali"                    
     [81] "Mauritania"               "Mauritius"               
     [83] "Mexico"                   "Mongolia"                
     [85] "Montenegro"               "Morocco"                 
     [87] "Mozambique"               "Myanmar"                 
     [89] "Namibia"                  "Nepal"                   
     [91] "Netherlands"              "New Zealand"             
     [93] "Nicaragua"                "Niger"                   
     [95] "Nigeria"                  "Norway"                  
     [97] "Oman"                     "Pakistan"                
     [99] "Panama"                   "Paraguay"                
    [101] "Peru"                     "Philippines"             
    [103] "Poland"                   "Portugal"                
    [105] "Puerto Rico"              "Reunion"                 
    [107] "Romania"                  "Rwanda"                  
    [109] "Sao Tome and Principe"    "Saudi Arabia"            
    [111] "Senegal"                  "Serbia"                  
    [113] "Sierra Leone"             "Singapore"               
    [115] "Slovak Republic"          "Slovenia"                
    [117] "Somalia"                  "South Africa"            
    [119] "Spain"                    "Sri Lanka"               
    [121] "Sudan"                    "Swaziland"               
    [123] "Sweden"                   "Switzerland"             
    [125] "Syria"                    "Taiwan"                  
    [127] "Tanzania"                 "Thailand"                
    [129] "Togo"                     "Trinidad and Tobago"     
    [131] "Tunisia"                  "Turkey"                  
    [133] "Uganda"                   "United Kingdom"          
    [135] "United States"            "Uruguay"                 
    [137] "Venezuela"                "Vietnam"                 
    [139] "West Bank and Gaza"       "Yemen, Rep."             
    [141] "Zambia"                   "Zimbabwe"                

First Plot of `gdpPercap` vs `lifeExp`:

``` r
ggplot(gapminder) +
  geom_point()+
  aes(x = gdpPercap, y = lifeExp, col = continent)+
  labs( x= "GDP Per Capita", y = "Life Expectancy", Title = "Relationship between GDP Per Capita and Life Expectancy")
```

    Ignoring unknown labels:
    • Title : "Relationship between GDP Per Capita and Life Expectancy"

![](class05-2_files/figure-commonmark/unnamed-chunk-15-1.png)

One useful layer we can add to explore big datasets like this is called
“facetting”

``` r
ggplot(gapminder) +
  geom_point()+
  facet_wrap(~continent)+
  aes(x = gdpPercap, y = lifeExp, col = continent)+
  labs( x= "GDP Per Capita", y = "Life Expectancy", Title = "Relationship between GDP Per Capita and Life Expectancy")
```

    Ignoring unknown labels:
    • Title : "Relationship between GDP Per Capita and Life Expectancy"

![](class05-2_files/figure-commonmark/unnamed-chunk-16-1.png)

### limit to 1977 and 2007

we can install **dplyr** package to help us “filter” the full dataset
down to a smaller subset that only includes the years we want

``` r
#gapminder$year
library(dplyr)
```

    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

``` r
filter(gapminder, year == 2007, country == "India")
```

      country continent year lifeExp        pop gdpPercap
    1   India      Asia 2007  64.698 1110396331   2452.21

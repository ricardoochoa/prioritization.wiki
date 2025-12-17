Non-spatial prioritization
================

## Introduction

In the following examples, we will order a set of elements by priority
and we will summarize all outputs in a table.

## Packages

Load the packages…

``` r
# install.packages(devtools); library(devtools)
# install_github("ricardoochoa/prioritization")
library(prioritization)
library(sf)
```

    ## Warning: package 'sf' was built under R version 4.5.2

``` r
library(ggplot2)
library(tidyr)
library(dplyr)
library(RColorBrewer)
```

## Data

For this example, we will use the **mtcars** data frame. The data set
contains…

``` r
knitr::kable(head(mtcars))
```

|                   |  mpg | cyl | disp |  hp | drat |    wt |  qsec |  vs |  am | gear | carb |
|:------------------|-----:|----:|-----:|----:|-----:|------:|------:|----:|----:|-----:|-----:|
| Mazda RX4         | 21.0 |   6 |  160 | 110 | 3.90 | 2.620 | 16.46 |   0 |   1 |    4 |    4 |
| Mazda RX4 Wag     | 21.0 |   6 |  160 | 110 | 3.90 | 2.875 | 17.02 |   0 |   1 |    4 |    4 |
| Datsun 710        | 22.8 |   4 |  108 |  93 | 3.85 | 2.320 | 18.61 |   1 |   1 |    4 |    1 |
| Hornet 4 Drive    | 21.4 |   6 |  258 | 110 | 3.08 | 3.215 | 19.44 |   1 |   0 |    3 |    1 |
| Hornet Sportabout | 18.7 |   8 |  360 | 175 | 3.15 | 3.440 | 17.02 |   0 |   0 |    3 |    2 |
| Valiant           | 18.1 |   6 |  225 | 105 | 2.76 | 3.460 | 20.22 |   1 |   0 |    3 |    1 |

In this example, we will select four variables: - mpg: Miles per gallon
(a *larger* number represents higher efficiency) - hp: Horse power (a
*larger* number represents more power) - wt: Weight (a *smaller* number
represents a lighter vehicle) - qsec: Time to cover 1/4 mile (a
*smaller* number represents a faster vehicle)

``` r
cars_df <- mtcars[c("mpg", "hp", "wt", "qsec")]
knitr::kable(head(cars_df))
```

|                   |  mpg |  hp |    wt |  qsec |
|:------------------|-----:|----:|------:|------:|
| Mazda RX4         | 21.0 | 110 | 2.620 | 16.46 |
| Mazda RX4 Wag     | 21.0 | 110 | 2.875 | 17.02 |
| Datsun 710        | 22.8 |  93 | 2.320 | 18.61 |
| Hornet 4 Drive    | 21.4 | 110 | 3.215 | 19.44 |
| Hornet Sportabout | 18.7 | 175 | 3.440 | 17.02 |
| Valiant           | 18.1 | 105 | 3.460 | 20.22 |

Next, we will prepare a **config** data frame for the assessment. The
config df contains…

``` r
cars_config <- s_config(x = cars_df, direction = c("larger is better", 
                                                   "larger is better", 
                                                   "smaller is better", 
                                                   "smaller is better"))
knitr::kable(cars_config)
```

|      | id   | name | weight | direction         | method  |    min |     max |
|:-----|:-----|:-----|-------:|:------------------|:--------|-------:|--------:|
| mpg  | mpg  | mpg  |      1 | larger is better  | observe | 10.400 |  33.900 |
| hp   | hp   | hp   |      1 | larger is better  | observe | 52.000 | 335.000 |
| wt   | wt   | wt   |      1 | smaller is better | observe |  1.513 |   5.424 |
| qsec | qsec | qsec |      1 | smaller is better | observe | 14.500 |  22.900 |

As can be seen from the table, the data frame contains basic information
for each layer (**id** and **name**) in the first two variables
(columns).

The **weight** column describes how relevant is a layer as compared to
others. The **prioritization** function will compute the weighted mean
to aggregate all layers in a single index. Please note that in the
**male_config** table all layers have equal weights, except for
**hospitals** and **clinics**. In this example…

The **direction** variable describes whether the index should increase
(or decrease) with higher (or lower) values in a layer. Please note that
in this example…

The **method** variable describes how data in different units is
transformed into a dimensionless index with values in the range 0 to
100. Options include: **benchmark** and **observe**.

The **benchmark** method standardizes data according to the definition
of minimum and maximum references Such standards are described in the
**min** and **max** variables in the table. Users can modify such
columns according to their specific needs. Values below the **min**
benchmark are treated as zeros and values above the **max** benchmark
are treated as 100. All the rest are normalized linearly in a scale from
0 to 100.

The **observe** method standardizes data according to the minimum and
maximum observed values. The minimum observed value in the data frame is
treated as zero, the maximum is treated as 100. Again, all the rest are
standardized linearly. If the observe method is selected, **variables**
min and **max** will be ignored.

## Prioritization

Now, we will integrate a single index from all variables in the
**cars_df** data frame, using the **observe** method. We will also order
the data frame to highlight just the highest scores.

``` r
cars_index <- prioritization(x = cars_df, config = cars_config)
cars_index <- cars_index[order(cars_index$Index, decreasing = T),]
knitr::kable(head(cars_index), digits = 2)
```

|                |   mpg |     hp |     wt |   qsec | Index |
|:---------------|------:|-------:|-------:|-------:|------:|
| Lotus Europa   | 85.11 |  21.55 | 100.00 |  71.43 | 69.52 |
| Maserati Bora  | 19.57 | 100.00 |  47.40 |  98.81 | 66.45 |
| Ford Pantera L | 22.98 |  74.91 |  57.63 | 100.00 | 63.88 |
| Ferrari Dino   | 39.57 |  43.46 |  67.86 |  88.10 | 59.75 |
| Porsche 914-2  | 66.38 |  13.78 |  83.97 |  73.81 | 59.49 |
| Honda Civic    | 85.11 |   0.00 |  97.39 |  52.14 | 58.66 |

Finally we will create a visual representation of the full table with
**ggplot2**…

``` r
# Add cars names to the data frame and order factor levels
cars_index$name <- row.names(cars_index)
cars_index$name <- factor(cars_index$name, levels = cars_index$name)

# Numeric
cars_numeric <- cars_index %>% gather(key = variable, 
                              value = value, 
                              mpg, hp, wt, qsec, Index)

# Colors
cars_numeric[cars_numeric$variable == "Index", "value"] <- 
  s_standardize(cars_numeric[cars_numeric$variable == "Index", "value"])

# Order  factor levels
cars_colours <- cars_numeric
cars_colours$variable <- factor(cars_colours$variable,
                                levels = c("mpg", "hp", "wt", "qsec", "Index"))

cars_numeric$variable <- factor(cars_numeric$variable, 
                                levels = c("mpg", "hp", "wt", "qsec", "Index"))


ggplot() +
  geom_tile(data = cars_colours, aes(x = variable, y = name, fill = value)) +
  scale_fill_gradientn(colours = brewer.pal(n = 5, name = "Spectral"), name = "Index") + 
  geom_text(data = cars_numeric, aes(x = variable, 
                                     y = name, 
                                     label = round(value, 2)), 
            size = 3) +
  scale_x_discrete(position = "top") +
      scale_y_discrete(limits=rev) +
  xlab(NULL) + ylab(NULL) +
  labs(title = "Cars prioritization", 
       subtitle = "Motor Trend Car Road Tests (1973-74 models)", 
       caption = "Source: data was extracted from the 1974 Motor Trend US magazine.")
```

![](Non-spatial-prioritization_files/figure-gfm/plot-1.png)<!-- -->
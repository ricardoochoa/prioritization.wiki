---
title: "Spatial prioritization"
output: github_document
---

```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = TRUE)
```

## Introduction

This package was developed to assist in spatial and non-spatial prioritization. We have used these tools to support spatial planning or for investment prioritization.

## Installation
You can install the package via devtools. Once that it is installed, just call the package.


```{r installation, message=FALSE}
# install.packages(devtools); library(devtools)
# install_github("ricardoochoa/prioritization")
library(prioritization)
library(sf)
```

## Data
You can load your own spatial or tabular data, but in this example we will use one of the package data frames for Male, Maldives. The **male_spatial** data frame contains isochrones and isodistances for Male, Maldives for selected urban services. With the following lines we will load and plot all spatial layers in the data frame. 

```{r male_spatial}
data("male_spatial")
plot(male_spatial)
```

As can be seen from the figure, the data frame contains isochrones (in minutes) to schools, hospitals, clinics, cultural (centers), government (offices), and financial services (ATMs and banks); and isodistances (in meters) to public transit stations.

Next, we will import the configuration (config) file for Male. 

```{r male_config}
data("male_config")
knitr::kable(male_config)
```

As can be seen from the table, the data frame contains basic information for each layer (**id** and **name**) in the first two variables (columns).

The **weight** column describes how relevant is a layer as compared to others. The **prioritization** function will compute the weighted mean to aggregate all layers in a single index. Please note that in the **male_config** table all layers have equal weights, except for **hospitals** and **clinics**. In this example, we will consider that both layers are part of the same category: "health facilities", and therefore, together, they have the same weight as other categories such as "education facilities" (schools) or "mobility" (transit). 

The **direction** variable describes whether the index should increase (or decrease) with higher (or lower) values in a layer. For example, if a user is mapping locations for a housing project, which minimize commuting time, it will be natural to expect that shorter distances to schools are better than longer distances. In this example, smaller numbers are better, or in therms of the tool the **direction** is "smaller better". 

The **method** variable describes how data in different units is transformed into a dimensionless index with values in the range 0 to 100. Options include: **benchmark** and **observe**.

The **benchmark** method standardizes data according to the definition of minimum and maximum references Such standards are described in the **min** and **max** variables in the table. Users can modify such columns according to their specific needs. Values below the **min** benchmark are treated as zeros and values above the **max** benchmark are treated as 100. All the rest are normalized linearly in a scale from 0 to 100.

The **observe** method standardizes data according to the minimum and maximum observed values. The minimum observed value in the data frame is treated as zero, the maximum is treated as 100. Again, all the rest are standardized linearly. If the observe method is selected, **variables** min and **max** will be ignored.

## Spatial prioritization

Now, we will integrate a single index from all variables in the **male_spatial** data frame, using the **observe** method.

```{r plot_observe}
male <- prioritization(x = male_spatial, config = male_config)
plot(male["Index"])
```

The map highlights, in yellow, areas that have overall better accessibility to urban services. That's it. In just  10 lines of code you have developed a spatial prioritization exercise for Male.

#Non-spatial prioritization

```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = TRUE)
```

## Introduction

In the following examples, we will order a set of elements by priority and we will summarize all outputs in a table. 

## Packages
Load the packages...

```{r installation, message=FALSE}
# install.packages(devtools); library(devtools)
# install_github("ricardoochoa/prioritization")
library(prioritization)
library(sf)
library(ggplot2)
library(tidyr)
library(dplyr)
library(RColorBrewer)
```

## Data
For this example, we will use the **mtcars** data frame. The data set contains...
```{r male_spatial}
knitr::kable(head(mtcars))
```

In this example, we will select four variables:
- mpg: Miles per gallon (a *larger* number represents higher efficiency)
- hp: Horse power (a *larger* number represents more power)
- wt: Weight (a *smaller* number represents a lighter vehicle)
- qsec: Time to cover 1/4 mile (a *smaller* number represents a faster vehicle)

```{r cars_config}
cars_df <- mtcars[c("mpg", "hp", "wt", "qsec")]
knitr::kable(head(cars_df))
```


Next, we will prepare a **config** data frame for the assessment. The config df contains...

```{r cars_config}
cars_config <- s_config(x = cars_df, direction = c("larger is better", 
                                                   "larger is better", 
                                                   "smaller is better", 
                                                   "smaller is better"))
knitr::kable(cars_config)
```

As can be seen from the table, the data frame contains basic information for each layer (**id** and **name**) in the first two variables (columns).

The **weight** column describes how relevant is a layer as compared to others. The **prioritization** function will compute the weighted mean to aggregate all layers in a single index. Please note that in the **male_config** table all layers have equal weights, except for **hospitals** and **clinics**. In this example...

The **direction** variable describes whether the index should increase (or decrease) with higher (or lower) values in a layer. Please note that in this example... 

The **method** variable describes how data in different units is transformed into a dimensionless index with values in the range 0 to 100. Options include: **benchmark** and **observe**.

The **benchmark** method standardizes data according to the definition of minimum and maximum references Such standards are described in the **min** and **max** variables in the table. Users can modify such columns according to their specific needs. Values below the **min** benchmark are treated as zeros and values above the **max** benchmark are treated as 100. All the rest are normalized linearly in a scale from 0 to 100.

The **observe** method standardizes data according to the minimum and maximum observed values. The minimum observed value in the data frame is treated as zero, the maximum is treated as 100. Again, all the rest are standardized linearly. If the observe method is selected, **variables** min and **max** will be ignored.

## Prioritization

Now, we will integrate a single index from all variables in the **cars_df** data frame, using the **observe** method. We will also order the data frame to highlight just the highest scores. 

```{r prioritization}
cars_index <- prioritization(x = cars_df, config = cars_config)
cars_index <- cars_index[order(cars_index$Index, decreasing = T),]
knitr::kable(head(cars_index), digits = 2)
```

Finally we will create a visual representation of the full table with **ggplot2**...
```{r plot}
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

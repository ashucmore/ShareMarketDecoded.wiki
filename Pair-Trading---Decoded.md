---
title: "Share Price Comparison - Pairs Traiding"
author: "Ashutosh More"
date: "April 10, 2017"
output: html_document
---

```{r setup, include=FALSE}
knitr::opts_chunk$set(
	echo = TRUE,
	message = TRUE,
	warning = TRUE
)
```

<h2>
Pairs Trading: Correlation
</h2>

Correlation is a term from linear regression analysis that describes the strength of the relationship between a dependent variable and an independent variable. Central to pairs trading is the idea that if the two stocks (or other instruments) are correlated enough, any changes in correlation may be followed by a reversion to the pair’s mean trend, creating a profit opportunity. For example, stock A and stock B are highly correlated. If the correlation weakens temporarily – stock A moves up and stock B moves down – a pairs trader might exploit this divergence by shorting stock A (the over-performing issue) and going long on stock B (the under-performing issue). If the stocks revert to the statistical mean, the trader can profit.

<h3>The importance of Co-Rrelation and Co-Integration</h3>
Correlation measures the relationship between two instruments. We can see from Figure 1 that the HPCL NSE (in red) and BPCL NSE  (in green) futures contracts have prices that tend to move together, or that are correlated.

<b>NOTE:</b> Data file which is used to load this contains share prices of these two skocks and also contains 1, 2, and -1, -2 standard deviations as attributes. This data file also contains price difference between these two share prices.



```
```{r}
library(dplyr)
library(plyr)
library(plotly)

HPCL_Data=read.csv("D:\\Ashutosh\\Personal\\study\\R-Language\\Share-Prices\\OIL-GAS\\01-04-2013-TO-31-03-2014HINDPETROALLN.csv")
str(HPCL_Data)
HPCL_Data$Date2 <- as.Date(as.character(HPCL_Data$Date), "%d-%b-%y")

plot_ly(HPCL_Data) %>%
  add_lines(alpha = 1, x = ~Date2, y = ~HPCL, name = "HPCL", line=list (color='Green')) %>%
  add_lines(alpha = 1,x = ~Date2, y = ~BPCL, name = "BPCL", line=list (color='Red'))  %>%
  layout(title = "HPCL BPCL Historical Price Comparison Showing Co-Relation",
         xaxis = list(title = "Date"),
         yaxis = list(title = "Price"))

```

<H2>Are these stocks co-integrated</H2>
Using Engle Granger test, we can determine are these stocks are statistically co-integrated or not. Also using various plots one can determine the pattern in the data.

```
```{r}
#install.packages("TTR")  
#install.packages("egcm")  
library(TTR)
library(egcm)

summary(egcm(HPCL_Data$HPCL, HPCL_Data$BPCL))   # Beta: 0.05
plot(egcm(HPCL_Data$HPCL, HPCL_Data$BPCL))   # Beta: 0.05
```


<h2>Convergence Detection</h2>
Now from below figure it is clearly evident that share price difference between these two stocks has converged beyound -1 standard deviation since Jul 1, which is a trading opportunity to make some profit. 

Here we could have sold HPCL and buy more of BPCL stocks as we know that they are going to converge together 

From attached data, also it is evident that, from Jul 1, 2016 there is this convergence which started forming and continued till towards the end of Sep 2016.


```{r}

plot_ly(HPCL_Data) %>%
  add_lines(alpha = 1, x = ~Date2, y = ~X_2_STD, name = "-2 STD Dev", line=list (color='Blue')) %>%
  add_lines(alpha = 1,x = ~Date2, y = ~X_1_STD, name = "-1 STD Dev", line=list (color='Green')) %>%
  add_lines(alpha = 1,x = ~Date2, y = ~Price_Difference, name = "Price Difference", line=list (color='Pink')) %>%
  add_lines(alpha = .50,x = ~Date2, y = ~X1_STD, name = "1 STD Dev", line=list (color='Red')) %>%
  add_lines(alpha = .50, x = ~Date2, y = ~X2_STD, name = "2 STD Dev", line=list (color='Orange')) %>%
  layout(title = "HPCL BPCL Convergence Detection",
         xaxis = list(title = "Date"),
         yaxis = list(title = "Price"))

```

<h2>Next Questions we should try to answer is that</h2>
<b>1.</b> How long after this convergence we should put our money back into that stock which was over performer during this period, in this case it was HPCL? <br>
<b>2.</b> How statistically determine which is a over performer and which is a under performer?<br>
<b>3.</b> Does NSE allows us to download this data through Data API's?
<b>4.</b> Can we detect this convergence automatically to benefit in our trade?



Note that the `echo = FALSE` parameter was added to the code chunk to prevent printing of the R code that generated the plot.

<H1>Resources</H1>
This document is produced using R-Studio.<br>
In R-Studio - R-Markdown is used to form this HTML<br>
Using R and various packages used which are listed here to do all these statistical tests and plots<br>
NSE Site for collecting the data for this analysis<br>



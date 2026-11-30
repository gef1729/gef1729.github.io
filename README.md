# DAT 2002 Portfolio Page

## Visualization 1
![Scatterplot showing wind speed versus air pressure for two Colorado locations](/Wind_Speed_vs_Pressure.png "Scatterplot of wind speed versus air pressure for two Colorado locations")

**About this visualization:** This visualization shows the relationship between wind speed and air pressure at two Colorado locations. The visualization is a standard scatter plot using distinct glyphs to show data for the different locations. 

At both locations, there appears to be a negative correlation: as one of these variables increases the other decreases. The relationship appears slightly stronger for Alamosa compared to Denver. This graphic is illustrating a standard meteorological result that higher windspeeds are associated with low-pressure systems.

**Software:** This visualization was created using Python/Matplotlib.

**Data:** The data for this visualization were taken from [meteostat.net](https://meteostat.net).

## Visualization 2
![Visualization 2](/US_World_Gini.png)

**About this visualization:** This visualization shows the trend in the Gini coefficient for the United States and all countries since 1963. The Gini coefficient is a measure of economic inequality, with 0% representing total equality and 100% representing total inequality (one person has all the wealth). 

The graphic combines several visual elements: a red line showing the trend in the Gini coefficient for the US; a blue line for the global trend; and grey dots to represent individual countries' coefficients for specific years. 

The trend shows that US inequality increased from around 35% in 1980 to over 40% in the 2020s, while average inequality for all countries increased in the 1980s and 1990s but then declined in recent decades. Apart from a period between 1980 and 2000, inequality has been higher in the US than in other countries, on average.

**Software:** This visualization was created using ggplot in RStudio. 

**Data:** The data for this visualization were taken from [World Bank Open Data](https://data.worldbank.org/indicator/SI.POV.GINI).

**Code:** The R code to create this visualization is shown below.
```
ggplot(long_gini, aes(x = Year_Numerical, y = Gini_Coeff))  +
geom_point(aes(Year_Numerical, Gini_Coeff, color="Line One")) +
geom_line(data = us_gini, aes(x = Year_Numerical, y = Gini_Coeff, color="Line Two"), size = 1) +
theme_minimal() +
labs(title='Gini Coefficients for All Countries by Year', x='Year', y='Gini Coefficient (%)')+
theme(plot.title=element_text(hjust=0.5, family='Tahoma', face='bold'),     legend.background = element_rect(color = "black", linewidth = 0.5, fill = "white")) +
geom_smooth(aes(color='Global Trend Line')) +
scale_color_manual(name=NULL, values=c('Line One'='grey80', 'Line Two'='red', 'Global Trend Line'='blue'), labels=c('Global trend line', 'Individual countries', 'United States'))
```
## Visualization 3
![Visualization 3](Wifi_Signal_Strength_Viz.png)

**About this visualization:** This visualization shows the Wifi signal strength according to the Raspberry Pi on my home network. I created a simple shell script to record the signal strength every minute. The recorded signal strength is a whole percentage from 0-100. The data appear to have a lot of noise, with and average around 85-90, but with occasional spikes up to 100, which may or may not be artifacts of the software rather that meaningful data points. To smooth out these spikes, I used the `geom_smooth()` function which creates a smoothed curve (red line). I also changed the background color to light blue.

**Software:** This graphic was created in RStudio.

**Code:** The R code to create this visualization is shown below.
```
# Read in and create graph of wifi signal data
library(dplyr)
library(ggplot2)
library(lubridate)

wifi <- read.csv("~/Random_Projects/wifi.csv", header=FALSE)
wifi <- wifi %>% rename(datetime = V1, signal = V2)
wifi <- wifi %>% mutate(datetime = ymd_hms(datetime))

plot1 <- ggplot(wifi, aes(x=datetime, y=signal))+geom_line()+geom_smooth(color='darkred')
```

## Visualization 4
[![Static Image of Net Migration - Click to View Animation](Plotly_Net_Migration_Static.png)](Net_Migration_Web_Page.html)
Click the following link to view the [raw markdown for this page](https://raw.githubusercontent.com/gef1729/gef1729.github.io/refs/heads/main/README.md).


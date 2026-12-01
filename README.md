# DAT 2002 Portfolio Page

## Visualization 1
![Scatterplot showing wind speed versus air pressure for two Colorado locations](/Wind_Speed_vs_Pressure.png "Scatterplot of wind speed versus air pressure for two Colorado locations")

**About this visualization:** This visualization shows the relationship between wind speed and air pressure at two Colorado locations. The visualization is a standard scatter plot using distinct glyphs to show data for the different locations. The glyphs different in both color and shape, making the visualization more accessible. 

At both locations, there appears to be a negative correlation: as one of these variables increases the other decreases. The relationship appears slightly stronger for Alamosa compared to Denver. This graphic is illustrating a standard meteorological result that higher windspeeds are associated with low-pressure systems.

**Software:** This visualization was created using Python/Matplotlib.

**Data Source:** The data for this visualization were taken from [meteostat.net](https://meteostat.net).

## Visualization 2
![Visualization 2](/US_World_Gini.png)

**About this visualization:** This visualization shows the trend in the Gini coefficient for the United States and all countries since 1963. The Gini coefficient is a measure of economic inequality, with 0% representing total equality and 100% representing total inequality (one person has all the wealth). 

The graphic combines several visual elements: a red line showing the trend in the Gini coefficient for the US; a blue line for the global trend; and grey dots to represent individual countries' coefficients for specific years. The use of a light grey for other countries' allows the viewer to see the US trend in the context of Gini coefficients around the world, without creating too much visual clutter.

The trend shows that US inequality increased from around 35% in 1980 to over 40% in the 2020s, while average inequality for all countries increased in the 1980s and 1990s but then declined in recent decades. Apart from a period between 1980 and 2000, inequality has been higher in the US than in other countries, on average.

**Software:** This visualization was created using ggplot in RStudio. 

**Data Source:** The data for this visualization were taken from [World Bank Open Data](https://data.worldbank.org/indicator/SI.POV.GINI).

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

**About this visualization:** This visualization shows the Wifi signal strength according to the Raspberry Pi on my home network. I created a simple shell script to record the signal strength every minute. The recorded signal strength is a whole percentage from 0-100. The data appear to have a lot of noise, with and average around 85-90, but with occasional spikes up to 100, which may be artifacts of the software/hardware rather that meaningful data points. To smooth out these spikes, I used the `geom_smooth()` function which creates a smoothed curve (red line). I also changed the background color to light blue.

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

**About this visualization:** The image above is a static PNG of a `plotly` animation created in R. Click on the image to see the animation in a separate webpage. The animation shows the net migration into and out of states for the years 2005-2024. Positive values, represented by brighter/yellow colors, indicate migration into the state. Negative values, shown as darker/bluer colors, indicate migration out of the state. Some consistent patterns emerge: Texas has had large numbers of net migration into the state for every year in the time period. In contrast, California has had consistently negative migration flows. Some states, such as Colorado, have had periods of net immigration followed by net emigration.

**Data source:** The data for these visualization were taken from the US Census Bureau American Community Survey 2005-2024.

**Software:** This visualization was created using `plotly`, an RStudio package.

**Code:** 
<details markdown="1">
<summary>Click here to see the R code</summary>

```r
# Load required libraries
library(plotly)
library(dplyr)
library(tidyr)
library(ggplot2)

# Load the migration data set
migration_data <- read.csv('~/shared/State_Migration_Master_With_Regions.csv')

all_states_in <- migration_data %>% group_by(year, to_state, to_state_population, to_state_code) %>% summarize(total_in=sum(estimate, na.rm=TRUE))
all_states_out <- migration_data %>% group_by(year, from_state, from_state_population, from_state_code) %>% summarize(total_out=sum(estimate, na.rm=TRUE))
all_states_mig <- inner_join(all_states_in, all_states_out, by = join_by('to_state'=='from_state', 'year'=='year'))

all_states_mig <- all_states_mig %>% select(c(year, to_state, to_state_population, to_state_code, total_in, total_out))
all_states_mig <- all_states_mig %>% rename(state=to_state, state_population = to_state_population, state_code=to_state_code)

all_states_mig <- all_states_mig %>% filter(year!=2020)
all_states_mig <- all_states_mig %>% mutate(net=total_in-total_out)

fig1 <- plot_ly(
  data = all_states_mig,
  type = "choropleth",
  locationmode = "USA-states",   # Uses built-in US state boundaries
  locations = ~state_code,            # Must be 2-letter abbreviations
  z = ~net,                     # Numeric variable for color shading
  frame = ~year,                 # Variable driving the animation slider
  text = ~paste(state, "<br>Net inflow:", net),
  hoverinfo = "text",
  # colorscale = "Blues",
  zmin = -10000,                    # Lock color scale min across frames
  zmax = 20000,                     # Lock color scale max across frames
  colorbar = list(title = "Number of People")
  ) %>%
  layout(
    title = "Net Migration For All US States",
    geo = list(
      scope = "usa",             # Focuses map on the US (includes AK & HI)
      projection = list(type = "albers usa"),
      showlakes = TRUE,
      lakecolor = toRGB("white")
    )
  )
```

</details>

## Visualization 5
[![Static Tree Map with Link to Tableau](Immigration_to_Colorado_Tree_Map.png)](https://public.tableau.com/app/profile/guy.francis/viz/ImmigrationtoColorado2024WithUSCensusRegionsandDivisions/Sheet1)

**About this visualization:** The image above is a static PNG which links to an interactive treemap that I created using the free public version of Tableau. The treemap shows immigration into Colorado from other US States for the year 2024, grouping states by US Census region and division. As you can see, most immigration came from the South and West of the US, with the South being the Census region with the largest number of immigrants into Colorado. The interactive treemap allows you to hover over each state to see the region, division and the numerical estimate of immigration from that state. You can also click and select multiple states: for example, if you click and select CA and TX (using CTRL-click) you can see that immigration from these two states totaled 47,291 in the year 2024.

**Data source:** This visualization is based on the 2024 US Census Bureau American Community Survey.

**Software:** This visualization was created using [Tableau](https://public.tableau.com/app/discover).

## Visualization 6
[![Static Sankey Diagram - Click for Interactive Version](Sankey_Migration.png)](Sankey_Migration.html)

**About this visualization:** The image above is a static PNG of a Sankey Diagram. Click on the image to view the interactive Sankey diagram. The diagram shows the total migration flows between US Census regions for the years 2005-2024. The most interesting feature of this diagram is the net positive flow to the South region from other US Census regions. All other regions saw more people migrating to the South than from the South. As a result the South's share of the total US population has increased, while other regions such as the Northeast have declined.

Sankey diagrams are a useful tool for visualization migration data as the can be used to represent flows between groups.

**Data source:** This visualization is based on the 2024 US Census Bureau American Community Survey.

**Software:** This visualization was created using the NetworkD3 package in R.

**Code:**
<details markdown="1">
<summary>Click here for the R code</summary>

```
# Migration Sankey Diagram - Create a Sankey Diagram to show flows between US Census Regions

# Load required libraries
library(plotly)
library(dplyr)
library(tidyr)
library(ggplot2)
library(networkD3)

# Load the migration data set
mig_data <- read.csv('~/shared/State_Migration_Master_With_Regions.csv')

# Create a summary of migration between regions for the year 2024
mig_region <- mig_data %>% group_by(from_state_region, to_state_region) %>% summarize(total=sum(estimate,na.rm=TRUE))
mig_region <- mig_region %>% mutate(to_state_region=paste("to", to_state_region))

# Let's eliminate the loops so flows are from left to right
# To do this, we need to have separate from and to nodes
from_nodes <- mig_region %>% pull(from_state_region) %>% unique() %>% sort()
to_nodes <- paste("to", from_nodes)
nodes = c(from_nodes, to_nodes)

region_id <- data.frame(id = c(0, 1, 2, 3, 4, 5, 6, 7), name=c(from_nodes, to_nodes))
nodes <- data.frame(nodes)

mig_region <- merge(mig_region, region_id, by.x='from_state_region', by.y='name')
mig_region <- mig_region %>% rename(from_id=id)
mig_region <- merge(mig_region, region_id, by.x='to_state_region', by.y='name')
mig_region <- mig_region %>% rename(to_id=id)

links <- mig_region %>% select(c(from_id, to_id, total))

# First example
sankey1 <- sankeyNetwork(Links = links, Nodes = nodes, Source = "from_id", Target = "to_id", Value = "total", NodeID = "nodes", fontSize = 14, nodeWidth = 30)
```

---

Click the following link to view the [raw markdown for this page](https://raw.githubusercontent.com/gef1729/gef1729.github.io/refs/heads/main/README.md).


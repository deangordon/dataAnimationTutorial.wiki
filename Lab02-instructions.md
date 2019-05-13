# Lab 02- The Population Hose
In this lab we will be using the `gganimate` function `transition_reveal` to draw time-series data one at a time. Unlike the last exercise, the data isn’t in quite the right format and we have a lot more work to do with the plot to get the appearance correct.
We’re going to import population estimates from the past and for the future and merge these 2 datasets into 1 dataset.
## Section 1
1.	Open Script Lab02.R. Run the Library statements at the top
2.	There are 4 lines creating and preparing the `projections` variable. Execute each line, then in the console execute `head(projections)` to see what these lines are doing
3.	Execute the next lines to create a variable called `allData`
4.	Use the ggplot code provided to plot the data: this will not be an animation
5.	We’re going to remove the legend and instead plot the estimate variant names at the end of the lines: add the line `theme(legend.position="none")` to remove the legend.
(In Lab01, we added `show.legend=FALSE` to the geom_point())
6.	There are a number of ways to add annotations to a chart. As we want to add 14 of them, we need a fairly automatic way. We are going to create a dataset for just the last points in the line. Add, above the ggplot, the following: 
```
    dLast <- allData %>%
    filter(Year == max(Year))
``` 
and run it

7.	Now within the ggplot, add: `geom_text(data=dLast,aes(x=Year,y=Population, label=Variant, group=Variant), hjust=0)`
(hjust is horizontal justification. 0 will align the text at the left of the data point)
8.	Since the labels are not on the chart, we’re going to expand the x-axis scale. Within the ggplot add `scale_x_continuous(expand = expand_scale(add=c(0,28)))`

## Section 2
1.	Add `transition_reveal(Year)` to the end of the ggplot
2.	We know how to make it stop at the end, so we’ll do that first: put the ggplot into a variable and call `animate(g, fps=3, renderer = gifski_renderer(loop=FALSE), height = 800, width = 800)`. 
(I have increased the height to reduce the overlapping of the variant names)
3.	I think the animation would work better if it drew one line at a time. To do this, we will need to create a new variable to define the order of each point to be plotted, and use that in the `transition_reveal` function instead of Year.
4.	Add the following lines before the variable dLast is set: 
```
allData <- allData %>%  arrange(Variant, Year) 
allData$order <- seq(1:nrow(allData))
```
5.	Update the animation to use the new property, `order`.
## Section 3
Now we mainly want to change the appearance of the chart, rather than the animation. 
1.	To save time when making changes to the animation, set `fps=1` in the animate command. Also, add the parameter `duration = 2`
2.	Add the following parameters to the `scale_x_continuous` function: `minor_breaks=seq(2001,2061,10), breaks=seq(2006,2066,10)`
3.	Add the following line to update the y-axis: `scale_y_continuous(breaks=c(1500000,1750000, 2000000,2250000,2500000), labels = c("1.5M","1.75M","2M","2.25M","2.5M"))`
4.	Add a theme, such as `theme_light()`. 
(This must be added before the theme is amended with theme(legend.position="none"))
5.	We’re going to change the colour scheme of the line. Before the ggplot, add the lines:
`pal <- c("#000000", "#000000",brewer.pal(12,"Paired"),"#DDDDDD") # Add in black colour for recent estiamtes and principle projection. Grey for zero net migration, as it is not paired with another`
6.	Run the new line. To use this new palette, `pal`, add to the ggplot: 
` scale_colour_manual(values = pal)`
## Section 4
We have our animation largely working, but let’s control the order the lines are shown and rename the lines with shorter names. There’s a lot of code for this, all to be run immediately after `allData <- rbind(pastData, projections)`:
```
allData$Variant <- ordered(allData$Variant, levels = c("Starting population",
                                                  "Principal projection",
                                                 "Moderately high life expectancy variant", "Moderately low life expectancy variant",
                                                 "High life expectancy variant", "Low life expectancy variant", 
                                                 "High fertility variant", "Low fertility variant", 
                                                 "Northern Ireland medium high migration", "Northern ireland medium low migration",
                                                 "High migration variant", "Low migration variant",
                                                 "High population variant", "Low population variant",
                                                 "Zero net migration variant"))

levels(allData$Variant) <- c("Recent Estimates",
                          "Principal projection",
                          "Moderately high life expectancy", "Moderately low life expectancy",
                          "High life expectancy", "Low life expectancy", 
                          "High fertility", "Low fertility", 
                          "Medium/high migration","Medium/low migration",
                          "High migration", "Low migration",
                          "High population","Low population", 
                          "Zero net migration")
```

Let’s make the line for historical data a bit thicker. After the aes is declared in the geom_line(), add in a size parameter as follows:
`size=ifelse(allData$Variant=="Recent Estimates",2.5,1)`
Reset you `fps` and `duration` parameters in the animate command. Set it to last 20 seconds with 10 frames per second.
Finally, use `anim_save` to save your gif file.













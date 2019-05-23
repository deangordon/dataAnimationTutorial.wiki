# Lab03 – Time to do it yourself
The solution is provided, but at the very least try to do this exercise step by step so that you can see what is going on. Even better, make a few of your own changes to understand how it could be different. This lab is based on answers to [this stack overflow question](https://stackoverflow.com/questions/53162821/animated-sorted-bar-chart-with-bars-overtaking-each-other/53163549#53163549)

We will create a moving bar chart based on Gross Value Added measure of industrial sectors in Northern Ireland. Basically, we’ll show which industrial sectors are most important to the economy.
# Section 1
1.	Create a new R script in the correct folder and name it Lab03.R
2.	Include libraries `tidyverse` and `gganimate`
3.	Create a variable, `gva` from the data in `gva.csv` (see read.csv in [Lab02](https://github.com/deangordon/dataAnimationTutorial/blob/master/lab02/Lab02.solution.R) line 8)
4.	Use the `gather` function to gather all of the variables other than `SIC07.description`. Name the key `Year` and the value `value` (Lab02 line 9)
5.	Convert the `Year` and `value` variable to numbers (rather than character or factor):
```
gva$Year <- parse_number(gva$Year)
gva$value <- parse_number(gva$value)
```
6.	use the R code below (notice that we are taking the top 20 SIC codes for each year) to add a rank to gva:
```
gva <- gva %>%
  group_by(Year) %>%
  # The * 1.0 makes it possible to have non-integer ranks while sliding
  mutate(rank = rank(-value, ties.method="random") * 1.0 ) %>%
  filter(rank <= 20)
```
7.	So that we can design the plot more easily, create a variable, `gva14` as follows:
`gva14 <- gva %>% filter(Year==2014)`
## Section 2
1.	Create a static graph. We’re going to create this chart by flipping the axis at some point, so start by creating a `ggplot` with the `gva14` dataset. In the aesthetic, put rank on the x axis and also in the aesthetic specify `fill = as.factor(SIC07.description)`. (Colour refers to line or text, fill to shapes)
2.	Add a `geom_col()` to display the columns. It will need `y = value` in the aesthetic
3.	Use `coord_flip()` to flip the coordinates. Set the expand parameter to `FALSE` and `clip` to `“off”`
4.	Use `scale_x_reverse()` so that the largest value is at the top
5.	`scale_y_continuous(labels = scales::comma)` will add commas to the numbers and make the x-axis (flipped from y) more readable
6.	Add a theme, such as `theme_classic()`
7.	Make some changes to the theme with the following code: 
```
theme(plot.title = element_text(hjust = 0, size = 22),
        plot.margin = margin(1,1,1,9, "cm"),
        legend.position="none",
        axis.ticks.y = element_blank(),  # These relate to the axes post-flip
        axis.text.y  = element_blank())  # These relate to the axes post-flip) +
```
8.	We’ve created room for the labels, which we’re going to add with: 
```
geom_text(aes(y = 0, label = paste(SIC07.description, " ")), vjust = 0.2, hjust=1, color = "black")
```
9.	Use `labs()` to add labels to the x and y axis. The y-axis should be labelled “Chained volume in 2016 £million”, and the x-axis should have a blank string, “”.
## Section 3
1.	Update your `ggplot` to use `gva` rather than `gva14`
2.	Use `transition_states()` to add an animation based on the `Year` property of `gva`
3.	In groups of 2 or 3, experiment with `transition_length` and `state_length` parameters of `transition_states`. The default values are 1 and 1. Also try 4 and 1, and 1 and 4.
4.	In `transition_states`, set `wrap = FALSE` so that it is clear when the animation loops back around to the start.
5.	Use `?transition_states` to find the name of the label variable that you would like to use for this animation (you might not all agree). Add this variable into the `labs` line as the title, quoting it in curly brackets as follows: `‘{variable}’` (must be single quotes)
6.	Use the `unique()` command in the console to list all of the unique SIC07 descriptions in the `gva` variable
7.	Create a variable before the ggplot, `interesting`, that contains a vector of 2 or 3 of the descriptions from above. Remember, vectors are created as follows: `v <- c(1,2,3)`
8.	To highlight some the more interesting movers in this animation, we’re going to colour all of the labels grey, except for the interesting ones. Replace 
`color = “black”`
With 
`color = ifelse(gva$SIC07.description %in% interesting,"black","grey")`
in geom_text
9.	Use `animate` to specify a longer duration for the animation, for example 25 seconds.
10.	Use `anim_save()` to save your animation.

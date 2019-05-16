# Lab 01- Animation using Gapminder
## Setting up your machine
This lab assumes you have R Studio installed and are running R version 3.1 or greater (tested on 3.4.3, documentation indicates should work on 3.1). Packages referred to below need to be reasonably up-to-date, for example, ggplot2 (part of tidyverse) needs to be version 3.0.0 or greater.
## Section 1
1.	Download lab01.R and place it in your Documents folder. (Subsequent tutorials assume you'll do this for lab02 and lab03). To download lab01.R, you will need to download the whole project as a zip file from the [home page](https://github.com/deangordon/dataAnimationTutorial), using the green button.
2.	Open R Studio
3.	Find the panel that has tabs _File, Plots, Packages, Help_ and _Viewer_

![](https://github.com/deangordon/dataAnimationTutorial/blob/master/lab01packages.png)

4.	Select the _Packages_ tab and click the _install_ button, near the top.
5.	Enter _gganimate_ in the Packages dialogue

![](https://github.com/deangordon/dataAnimationTutorial/blob/master/lab01packages.png)

6.	Click _Install_. Also install _gapminder, gifski, png, tidyverse_ and _RColorBrewer_ in the same way (pay attention to the case of these packages)
7.	Set your working directory to the Training folder you downloaded. Use the `setwd()` command, and put the directory name in double quotes. Anywhere there is a / replace with //. E.g. `setwd(“C://users//123456//Documents//Training”)`
8.	Open the file Lab01.R with R Studio. It will be in the Training folder you unzipped earlier.

## Section 2
Lab01.R contains partial code to create an animation of a bubble chart of GDP versus Life Expectancy over time. 
1.	Select all of the code in the file and run it
  * There is a run button above the code, or you can press Crtl + Enter
  * You might get some warning messages related to your version of R – ignore these

![](https://github.com/deangordon/dataAnimationTutorial/blob/master/lab01run.png)
 
2.	Congratulations, in about 30 seconds you should have your first data animation
3.	Enter the command `head(gapminder)` in the Console window
4.	Observe the column titles (top line) and data types (2nd line)
## Section 3
We’re going to make some changes to the chart appearance and see some of the options we have with animations.
1.	The bubbles are all a bit too small. Add a new line within the ggplot (line 11) with the function `scale_size(range = c(2, 12)) +`
2.	As the bubbles overlap, we’re going to make them slightly see-through. Set `alpha = 0.7` in the geom_point() function
3.	Add a title and axis labels with the line 
`labs(title = 'Year: {frame_time}', x = 'GDP per capita', y = 'life expectancy') +`
4.	Apply a theme, for example `theme_dark() +`
5.	This animation is using the default linear easing function. Try out the command `ease_aes('cubic-in-out')`
6.	We’re going to look at some of the animation options, so set the whole ggplot definition to a variable: enter `g <-` before the first line of the ggplot, `ggplot(gapminder, aes(x=gdpPercap, y=lifeExp, size = pop, colour = country)) +`
7.	Now in order to create the animation, we need to use the animate function. After the ggplot definition, enter the command `animate(g)`
8.	Enter ?animate into the console. Use this information to set the animation to 3 frames per second
9.	Within animate, enter the parameter 
`renderer = gifski_renderer(loop=FALSE)` so that the animation stops when it gets to the end
10.	Enter `?anim_save` into the console. Save your gif file


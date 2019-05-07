# R

## Using R
R is a many-faceted language. Most people "use R" - to analyze data, create graphics, and so on. The objectives when "using R" are something like the following:

* do what you need to do quickly
* write code that works on your computer
* create scripts that you know how to run
* comment and format code so you know what it does

There are many resources for learning how to use R. Some free examples are the official [Introduction to R](https://cran.r-project.org/doc/manuals/r-release/R-intro.html), and the book [R for Data Science](https://r4ds.had.co.nz/), by Garrett Grolemund and Hadley Wickham.

## Developing in R

However, this page lists some resources for learning how to develop in R, which is something of a different animal. We want to:* [Style](http://adv-r.had.co.nz/Style.html). `dampack` uses the package `lintr` to enforce a version of this style guide.

* do what you need to do well 
* write portable code that works on everyone's/most people's computers
* create functions and objects that other people will know how to use
* comment and format code so that many people can understand it and collaborate with you

# Topics for R development

A great resource for learning how to develop in R is Hadley Wickham's book [Advanced R](http://adv-r.had.co.nz/) - I have some specific links in the following sections.

## Building Blocks

There are some fundamental building blocks of R development that are important to understand. 

Particularly important topics are:

* [Functions](http://adv-r.had.co.nz/Functions.html). The building block of R packages.
* [Object oriented programming in R](http://adv-r.had.co.nz/OO-essentials.html). `dampack` uses basic functionality of the S3 system of OO programming.
* [Environments](http://adv-r.had.co.nz/Environments.html). This isn't as essential as the other 3 topics, but can be useful to understand how objects are stored and accessed within functions - see [this section](http://adv-r.had.co.nz/Environments.html#function-envs)

## R Packages

For using R, it's fine in many cases to just have one script, an [R Markdown document](https://rmarkdown.rstudio.com/), or a few scripts that are linked together in some way. However, in many cases, that's a bad way to share your code with other people for them to use and build on. Most R developers release their code in *packages*, which are collections of code that you are surely familiar with if you've used R - when you write `library(ggplot2)` or `library(MASS)`, you're loading those packages to make their contents available.

There are many great things about packages:

* if you develop the package well, anyone with a macOS, Windows, or Linux computer should be able to run it
* the package installation machinery automatically installs any other packages your package uses
* documenting the functions and objects within the package is pretty easy - which makes it a lot easier for your users!

Hadley Wickham's book [R packages](http://r-pkgs.had.co.nz/) is an excellent introduction to nearly all of the topics you'll need to contribute to `dampack`. I'd recommend reading through it.

## Comprehensive R Archive Network (CRAN)

There are several ways that R packages are distributed. The most official is the Comprehensive R Archive Network, or CRAN. When a user types `install.packages('ggplot2')`, R goes to CRAN and looks for ggplot2. The easy access is why we'll be submitting `dampack` to CRAN.

However, there are some differences between distributing on CRAN and distributing via Github, for example. When you first submit your package, CRAN runs many tests on the package to make sure that it can be installed and contains all the necessary package files. If the package fails even one test, CRAN won't accept it! The "R packages" book has [a good chapter](http://r-pkgs.had.co.nz/check.html) on running the CRAN check on your computer.

# Playing nice with others

* [Style](http://adv-r.had.co.nz/Style.html). `dampack` uses the package `lintr` to enforce a version of this style guide.

## Git

## Github

## Continuous Integration

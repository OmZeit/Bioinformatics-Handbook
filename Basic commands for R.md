# R Basics

R has a wide range of basic commands for various different things you may need such as importing and inspecting data, working with the data, with finally plotting and saving it.

## Basics for Importing and Inspecting

read.csv() = Imports a csv file

read.delim() = Imports a tab-delimited file

head() = Displays the first 6 rows

tail() = Displays the last 6 rows

dim() = Shows the number of rows and columns

str() = Displays the structure of the data set

summary() = Provides summary statistics

colnames() = Displays column names

## Basics for Working with the Data

data$column = Accesses a specific column

data[1, ] = Selects the first row

data[ ,1] = Selects the first column

s.na() = Identifies missing values

sum() = Calculates a total

subset() = Filters rows based on a condition

## Installing and Enabling Packages

It is super important to remember to install and enable your packages before you get started

A useful package we can use for data analysis is "ggplot2"

To install the package we will simply do install.packages("ggplot2")

To enable the packages you would simply do library("ggplot2")

## Working Directories & File Paths

Before loading count data or saving figures in R, make sure your session is pointing to the right folder so relative file paths work reliably.

### Check where you currently are

getwd()

### How to set your working directory

setwd("/path/to/your/directory")

### How to verify your files are in the directory

list.files()

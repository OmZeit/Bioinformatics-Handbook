# Tips while using R

We will start off by introducing what are some things you can do to avoid further issues while working with R

For beginners, I would suggest using RStudio, which is a very beginner friendly tool while working with R. If you are searching for a specific command and are unsure about what it was exactly, RStudio will give suggestions similar to what you are typing in.

## Preventing data loss when closing RStudio

When you have done a ton of work on RStudio, you want to make sure you don't lose any of that data accidentally when closing the window. Your work isn't always automatically saved when closing the window

To save your R Scripts you would have to use cmd + S (Mac) or Ctrl + S (Windows). This will save the scripts you have written down to observe your data

## Example: Saving an R Object

saveRDS(gene_data, gene_data.rds), This command will help save your R object into a file

## Loading saved Object

gene_data <- readRDS("gene_data.rds")

## Recognizing errors and how to fix them 

Errors may pop up when attempting to install packages, and here are some of the errors that will possibly appear and their fix to it. 

"package not found", would need you to check the spelling and name of the package to see if it's correct

"missing dependencies", would require you to install required dependencies first. 

"package unavailable for your R version", you would have to update your version of R studio

## How to Install and Load a package

An example we will start off with to install and load will be "ggplot2"

To install the package you will need to type out: Install.packages("ggplot2")

To load it in would be: library("ggplot2")

## Using a Bioconductor for Bioinformatics packages

It is important to have a bioconductor as they help provide you with the tools you'll need when analyzing biological data. The bioconductor that is generally used for Differential Gene Expression analysis is "DESeq2".

To install the bioconductor, you would need to install BiocManager: Install.packages("BiocManager")

You will then install the bioconductor using BiocManager: BiocManager::install("DESeq2")

Then finally load up the package using: library("DESeq2").

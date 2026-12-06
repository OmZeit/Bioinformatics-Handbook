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

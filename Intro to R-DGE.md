# Introduction

R is a coding language that we use in bioinformatics as a way to analyze large quantities of data that we are given. While DGE (Differential Gene Expression) is a type of analysis performed using R. Biological research often includes complex data sets including genomic data, which involves DNA sequences and genetic information, and transcriptomic data, which focuses on RNA expression levels.


## Understanding why we use Gene Count Tables

Gene count tables are commonly used in RNA sequencing to organize gene expression data. They allow researchers to see how a specific gene is expressed across different samples and conditions.


## Reading a gene count table

Each row represents a gene, and each column represents one sample. The number in each cell is the number of sequencing reads assigned to that gene in the sample.

Here is an example:

| Gene  | control_1| control_2 | treated_1| treated_2 |
|-------|--------:|-----------:|---------:|------------:|
| GeneA |      10 |          12|       40 |           38|
| GeneB |      25 |          24|       26 |          25 |

Try it:

How many reads were assigned to GeneA in the first treated sample?

Hint: trace the GeneA row and follow it to treated_1 column

Answer:
40

GeneA has higher counts in treated samples than in either control sample, GeneB has similar counts across all four samples.

So if we want to test whether a gene is differentially expressed, the anaylsis account for sequencing depth and variation between samples

## Statistics!!

Statistics is also very important for R since as mentioned above, R is a language we use to analyze large quantities of data that we are given, that even includes large amount of numbers and what exactly to do with them.

### What are the commands for statistics in R?

Mean: mean(x)

Median: median(x)

Measures of Dispersion (Spread)

Standard deviation: sd(x)

Variance: var(x)

Range (minimum and maximum values): range(x)

Minimum and maximum: min(x) and max(x)

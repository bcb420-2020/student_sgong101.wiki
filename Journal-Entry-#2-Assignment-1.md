## Objective
* Follow the instruction of A1.
  * Choose a RNA-seq Data set.
  * Filter the data.
  * Map the data to HUGO gene symbols.
  * Normalize the data. 

## Process
* Choosing a data set.
  * I used the same process in the lecture slides to choose my dataset.
  * I chose the GSE106169 which is linked to a study on polyol pathway link with glucose metabolism of cancer cells.
* Filtering the data.
  ** Filtered out low counts from the data set. The threshold was set to 3 as the edgeR recommends the threshold to be the number of replications in our dataset.
* Mapping the Data.
  * Mapping was successful, but there were 1012 missing identifiers.
  * I decided to map them to gene names instead of symbols.
    * I really don't know what to do with these missing symbols, but I do have a record of which ones are missing, so I could possibly chuck these out later on / try other solutions. But for now, I thought using gene names was a sufficient solution to the problem.
* Normalizing the data.
  * Used the TMM method outlined in lecture notes.
  * Pre-normalization vs post-normalization does not seem to differ in a significant way by checking the density plots.

## Conclusion
The assignment seemed to be straightforward. However, there were times where I had no idea what to do such as the missing identifiers where I had to further think about how to fix these problems. I tried my best to find the best solution possible where I do not damage the dataset in a significant way. Maybe I made the right choice or maybe not, I will definitely ask an instructor for some help later on.
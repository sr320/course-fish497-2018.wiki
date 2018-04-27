Welcome to the course-fish497-2018 wiki!

This will serve as a communal knowledge base for the course.

A course specific cheatsheet. Please edit at will!! 😄 (yes you can use emoticons)

---

## Reading in Data

example using remote data

```
acacia <- read.csv("http://www.esapubs.org/archive/ecol/E095/064/ACACIA_DREPANOLOBIUM_SURVEY.txt", sep="\t", na.strings = "dead")
```




## Loading a package
This would need to be done each time you need the package

```
library(dplyr)
```
You could also load `library(tidyverse)` since tidyverse contains both dplyr and ggplot.



## ggplot basic template

`ggplot(data = <DATASET>) + 
     <geom_FUNCTION>(mapping = aes(<MAPPINGS>))`


## `data.frame` Inspections
### Size:

#####to determine the number of rows and columns

`nrow(DATASET)`

`ncol(DATASET)`

### Content:

#####to determine either the first six rows (head) or the last six rows (tail)

`head(DATASET)`

`tail(DATASET)`

### Summary

##### to examine the structure of your table: class, length, content

`str(DATASET)` 

##### summary statistics for each column/variable

`summary(DATASET)` 








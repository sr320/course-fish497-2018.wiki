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



## Here is something that is cool
tjakdfa adfkajdfa

```
large_n_families <- avian %>%
  filter(!is.na(M_mass), !is.na(F_mass)) %>%
  group_by(Family) %>%
  summarize(num_species = n())  %>%
  filter(num_species > 25)
```


### Core set up environment:

```
# CLEAR environment --------------------

# clear workspace
# clear memory

library(freshr)
freshr()

rm(list=ls(all.names = TRUE))
gc()


# LOAD packages --------------------

packages <- c("tidyverse", "pipeR", "readxl", "hablar", "purrr", "janitor", "DT", "Hmisc")
suppressMessages(invisible(lapply(packages, library, character.only = TRUE)))


# SET directory --------------------

cloudwd <- "C:/Users/smithda/OneDrive - NYC O365 HOSTED/r-posit"
localwd <- "~/00-OneDrive-mirror/r-posit"

setwd(localwd)
```
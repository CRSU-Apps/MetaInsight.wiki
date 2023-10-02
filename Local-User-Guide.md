**Guide For Local Users of MetaInsight**  

This guide is designed to for users who wish to run MetaInsight on their own machine. We have attempted to provide step-by-step instructions, but users with no experience of using R Studio may find it helpful to follow a short tutorial such as those found in the first bulletpoint from [RStudio Education](https://education.rstudio.com/learn/beginner/)  

1. Download and install R from [CRAN](https://cran.r-project.org/)  
2. Download and install [R Studio](https://posit.co/download/rstudio-desktop/) (free version)  
3. Download and install the latest version of [JAGS](https://sourceforge.net/projects/mcmc-jags/files/JAGS/4.x/Windows/) (or [JAGS](https://sourceforge.net/projects/mcmc-jags/files/JAGS/4.x/Mac%20OS%20X/) if using a Mac)  
4. The MetaInsight app requires a number of R packages to run. Open RStudio and copy and paste into the console the following:

```
install.packages("remotes")  
remotes::install_github("audrey-b/BUGSnet") 
install.packages("combinat") 
install.packages("cowplot")  
install.packages("data.table")  
install.packages("dplyr")  
install.packages("DT")  
install.packages("gemtc")  
install.packages("ggiraphExtra")  
install.packages("ggplot2")  
install.packages("ggrepel")  
install.packages("knitr")  
install.packages("magick")  
install.packages("metafor") 
install.packages("mvtnorm") 
install.packages("netmeta")  
install.packages("patchwork")  
install.packages("plotly")  
install.packages("plotrix")
install.packages("plyr")  
install.packages("rmarkdown")  
install.packages("shiny")  
install.packages("shinyAce")  
install.packages("shinyalert")  
install.packages("shinyBS")  
install.packages("shinycssloaders")  
install.packages("shinydashboard")  
install.packages("shinyjs")  
install.packages("shinyWidgets")  
install.packages("tidyr")  
```

It will take some time to install all the packages; while R is still working, a red ‘Stop’ symbol will appear within the console.  Wait until this disappears before moving to the next step.

5. Copy and paste into the console the command:   

```
shiny::runGitHub('MetaInsight', 'CRSU-Apps')
```
 
MetaInsight should then open.

If step 5 does not work, or you need to run MetaInsight when you do not have an internet connection, try the additional steps below.

---

* Download the latest version of [MetaInsight](https://github.com/CRSU-Apps/MetaInsight). Click on code -> Download ZIP to download all the files. Unzip the folder (likely automatically named ‘Metalnsight-main’). You can move or rename this file if you wish but **do not change the file structure within this folder**  
* In RStudio, click File -> open file to open either ‘server.R’ or ‘ui.R’  
* Launch the MetaInsight app by clicking on ‘Run app’  

---

Last updated: October 2023  
Thanks to Josie Sandercock for providing user feedback and contributing to the formation of this user guide
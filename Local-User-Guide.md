**Guide For Local Users of MetaInsight**  

This guide is designed to for users who wish to run MetaInsight on their own machine. We have attempted to provide step-by-step instructions, but users with no experience of using R Studio may find it helpful to follow a short tutorial such as those found in the first bulletpoint from [RStudio Education](https://education.rstudio.com/learn/beginner/)  

1. Download and install R from [CRAN](https://cran.r-project.org/)  
2. Download and install [R Studio](https://posit.co/download/rstudio-desktop/) (free version)  
3. Download and install the latest version of [JAGS](https://sourceforge.net/projects/mcmc-jags/files/JAGS/4.x/Windows/) (or [JAGS](https://sourceforge.net/projects/mcmc-jags/files/JAGS/4.x/Mac%20OS%20X/) if using a Mac)  
4. Open RStudio and copy and paste into the console the command: 
> shiny::runGitHub('MetaInsight', 'CRSU-Apps')
 
Wait while the required packages are automatically downloaded and installed (this may take some time) and then MetaInsight should open.

<img width="607" alt="Screenshot 2023-05-26 at 16 09 48" src="https://github.com/CRSU-Apps/MetaInsight/assets/98603626/04a51160-da1a-4c13-b379-016d3dcc354f">

If step 4 does not work, or you need to run MetaInsight when you do not have an internet connection, try the additional steps below.

---

* Download the latest version of [MetaInsight](https://github.com/CRSU-Apps/MetaInsight). Click on code -> Download ZIP to download all the files. Unzip the folder (likely automatically named ‘Metalnsight-main’). You can move or rename this file if you wish but **do not change the file structure within this folder**  
* The MetaInsight app requires a number of R packages to run. Open R Studio and click File -> Open File to open the file named ‘MetaInsight_new_user.R’  contained within the Github folder downloaded in Step 4. Run this file by selecting all the lines of code and clicking ‘Run’. This will take some time to install all the packages; while R is still working, a red ‘Stop’ symbol will appear within the console.  Wait until this disappears before moving to the next step.  
* In RStudio, click File -> open file to open either ‘server.R’ or ‘ui.R’  
* Launch the MetaInsight app by clicking on ‘Run app’  

---

Last updated: May 2023  
Thanks to Josie Sandercock for providing user feedback
# Guide For Local Users of MetaInsight

This guide is designed to for users who wish to run MetaInsight on their own machine. We have attempted to provide step-by-step instructions, but users with no experience of using RStudio may find it helpful to follow a short tutorial such as those found in the first bullet point from [RStudio Education](https://education.rstudio.com/learn/beginner/).

## Preparation

1. Download and install R from [CRAN](https://cran.r-project.org/). This must be version 4.0 or later.
2. Download and install [RStudio](https://posit.co/download/rstudio-desktop/) (free version).
3. Download and install the latest version of [JAGS](https://sourceforge.net/projects/mcmc-jags/files/JAGS/4.x/Windows/) (or [JAGS](https://sourceforge.net/projects/mcmc-jags/files/JAGS/4.x/Mac%20OS%20X/) if using a Mac).
4. The MetaInsight app uses `{renv}` to manage the packages that are required to to run. Open RStudio and copy and paste the following code chunk into the console to install those packages:

```
install.packages("renv")
renv::restore()
```

It will take some time to install all the packages; while R is still working, a red ‘Stop’ symbol will appear within the console. Wait until this disappears before moving to the next step.

## Launching the latest version directly from GitHub

* Copy and paste this command into the console:

```
shiny::runGitHub('MetaInsight', 'CRSU-Apps')
```

MetaInsight should then open.

## Launching from downloaded code

If launching directly from GitHub does not work, or you need to run MetaInsight when you do not have an internet connection, try the additional steps below.

* Download the latest version of [MetaInsight](https://github.com/CRSU-Apps/MetaInsight). Click on *code -> Download ZIP* to download all the files.
<img width="471" alt="Download the zip archive from GitHub" src="https://github.com/CRSU-Apps/MetaInsight/assets/136462397/f549535e-2f3e-434f-a025-14facd46f9db">


* Unzip the folder (likely automatically named ‘Metalnsight-main’). You can move or rename this file if you wish but **do not change the file structure within this folder**.
* Open the folder as a project in RStudio.
* Copy and paste this command into the console:
  ```
  shiny::runApp()
  ```

---

Last updated: July 2024 - Updates for meta regression.
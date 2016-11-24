To run PLMScoRe you need to download and install: 

* [**R**](https://cran.r-project.org/): R is a free software environment for statistical computing and graphics. It compiles and runs on a wide variety of UNIX platforms, Windows and MacOS.  
* you may want to add [**RStudio**](https://www.rstudio.com/products/rstudio/) to that, which is an integrated development environment (IDE) for R. It includes a console, syntax-highlighting editor that supports direct code execution, as well as tools for plotting, history, debugging and workspace management.

Once you have installed R (and possibly RStudio) you need to install PLMScoRe. 

####Fail-safe method
There is an elegant method (see below) and one that (hopefully) works no matter what:

1. In this repository, navigate to the code window, and download the [**zip file**](https://github.com/Steph-Fulda/PLMScoRe/blob/master/PLMScoRe_0.1.0.zip) to you local drive.
2. Open RStudio, locate the `packages` window (most likely one of the windows in the lower panes), click `install` and in the subsequent window, in the field `Install from` choose `Package Archive File (zip, tar.gz)`. Locate the downloaded zip file, confirm everything and **PLMScoRe** will be installed.  
2. If you are using R, select `Packages` and then `Install packages from local zip files`, locate the downloaded zip file, confirm, voilà. 
3. Do not forget to load it:  
`library(PLMScoRe)`  

####Elegant method
In R/RStudio make sure you have installed and loaded `devtools`. (if you want to know more about installing and loading, see [video](https://www.youtube.com/watch?v=u1r5XTqrCTQ)). Then:

`install_github("Steph-Fulda/PLMScoRe")`  
`library(PLMScoRe)`  
  
Problems that sometimes have been known to occur are somewhere in the notorious and ever changing landscape of windows user permissions which may affect the ability to decompress tar files and can easily cost you hours to figure out. So if that does not work right away, do not waste time, use the fail-safe method described above.

If you have already exported a [REMLogic event txt file](https://github.com/Steph-Fulda/PLMScoRe/wiki/3-Preparing-and-exporting-REMLogic-event-txt-files) you are now ready [to start with PLMScoRe](https://github.com/Steph-Fulda/PLMScoRe/wiki/4---Getting-started-with-PLMScoRe)




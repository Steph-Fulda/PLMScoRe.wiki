To run PLMScoRe you need to download and install: 

* [R](https://cran.r-project.org/): R is a free software environment for statistical computing and graphics. It compiles and runs on a wide variety of UNIX platforms, Windows and MacOS.  
* you may want to add [RStudio](https://www.rstudio.com/products/rstudio/) to that, which is an integrated development environment (IDE) for R. It includes a console, syntax-highlighting editor that supports direct code execution, as well as tools for plotting, history, debugging and workspace management.

Once you have installed R (and possibly RStudio) you need to install PLMScoRe. 

####Fail-safe method
There is an elegant method (see below) and one that (hopefully) works no matter what:

 


You will first need to install `githubinstall` to use it to subsequently install PLMScoRe. Open R/RStudio and type:

`install.packages("githubinstall")`

if you are using R/RStudio for the first time, a window will popup asking you to choose a mirror for downloading. Do so and the installation will start. On the R console you will see something like:

    package ‘chron’ successfully unpacked and MD5 sums checked  
    package ‘data.table’ successfully unpacked and MD5 sums checked  
    package ‘githubinstall’ successfully unpacked and MD5 sums checked  

    The downloaded binary packages are in  
	    C:\Users\XYZ\AppData\Local\Temp\Rtmp4SSnr9\downloaded_packages  

Now first load the package:

`library(githubinstall)`  
Do not worry if you see a warning message such as _package ‘githubinstall’ was built under R version 3.3.2_.  
You are now ready to install and load PLMScoRe.

`githubinstall("PLMScoRe")`  
`library(PLMScoRe)`  
That is all. You are ready to start.



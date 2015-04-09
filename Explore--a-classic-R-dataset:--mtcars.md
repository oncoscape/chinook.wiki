_**mtcars**_ is a demonstration dataset included in every R installation.  It is a 32 x 11 data.frame: 11 
measures (horsepower, engine displacement, miles per gallon, ...) on 32 cars published in the 1974 Motor Trend
magazine.   Of limited intrinsic interest, it is nonetheless useful for learning introductory data exploration
techniques.    At present, the two tabs of this app show how to create a simple browser UI which communicates with the server for data, data operations, and data selection, and in which the different data views (in this case, tabular and graphical) can be linked by making selections in one which are then sent to the other.  

Run an instance of this demo webapp by clicking [here.](http://chinookDemo2.sttrcancer.org)

The demonstration webapp offered here will soon include use of _lm_, another standard feature of R, which is used to create linear models, that is, predicting one variable from one or more associated variables.  Our intention to soon include _lm_ lies behind the "Model" in "ModelMPG".

The two simple features demonstrated here 

  * using the server for data and data operations
  * linking views by sending selections between them

enable the a large and rich range of exploratory data analysis capabilities.  

### To Build
* Clone this repository
* Install the latest version of <b><i>R</i></b>. 

* Start <b>R</b> and install the jsonlite, httpuv and Rcpp packages, all needed by Chinook and this demo:
<pre>R> source("http://bioconductor.org/biocLite.R");
R> biocLite(c("jsonlite", "httpuv", "Rcpp"))
* In the chinook-master/R-server directory, install the ModelMPG package (for linux or macos users):   
  <pre>R CMD INSTALL ModelMPG/ </pre>
or if you prefer, within an R session (this is the best option for Windows users):
  <pre>install.packages("ModelMPG", type="source", repos=NULL)
</pre>
* Still in <b>R</b>, source and run the supplied script
<pre>R> source("runModelMPG.R")</pre>

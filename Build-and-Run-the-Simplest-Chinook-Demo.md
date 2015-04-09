A very simple demo introduces you to programming with Chinook.  You will build and run a server on your local machine, then communicate with it from your web browser.  The server "summons" your browser to make contact with it, after which the browser loads the HTML, CSS and Javascript code the server is configured to provide.  This code includes the Javascript functions which create a websocket connection back to the server.  Messages pass back and forth between server and browser in response to your button click. 

Run an instance of this demo webapp by clicking [here.](http://chinookDemo1.sttrcancer.org)

### To Build
* Clone this repository
* Install the latest version of <b><i>R</i></b>. 

* Start <b>R</b> and install the jsonlite, httpuv and Rcpp packages, all needed by Chinook:
<pre>R> source("http://bioconductor.org/biocLite.R");
R> biocLite(c("jsonlite", "httpuv", "Rcpp"))
* In the chinook-master/R-server directory, install the Chinook package (for linux or macos users):   
  <pre>R CMD INSTALL Chinook/ </pre>
or if you prefer, within an R session (this is the best option for Windows users):
  <pre>install.packages("Chinook", type="source", repos=NULL)
</pre>
* Still in <b>R</b>, source and run the supplied script
<pre>R> source("runChinook.R")</pre>

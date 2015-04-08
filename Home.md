<h3 id="buildAndRun">Build and Run the Simplest Demo</h3>

A very simple demo introduces you to programming with Chinook.  You will build and run a server on your local machine, then communicate with it from your web browser.  The server "summons" your browser to make contact with it, after which the browser loads the HTML, CSS and Javascript code the server is configured to provide.  This code includes the Javascript functions which create a websocket connection back to the server.  

### To Build
* Clone this repository
* Install the latest version of <b><i>R</i></b>. 
* In the chinook/R-server directory:   
  <pre>R CMD install Chinook</pre>
* Start <b>R</b> and install the jsonlite and httpuv packages, both needed by Chinook:
<pre>R> source("http://bioconductor.org/biocLite.R");
R> biocLite(c("jsonlite", "httpuv"))
</pre>
* Still in <b>R</b>, source and run the supplied script
<pre>R> source("runChinook.R")</pre>

The web page depicted above (temporarily removed...) will appear in your browser.


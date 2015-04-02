<h3 id="buildAndRun">Build and Run the Simplest Demo</h3>

A very simple demo introduces you to programming with Chinook.  You will build and run a server on your local machine, then communicate with it from your web browser.  The server "summons" your browser to make contact with it, after which the browser loads the HTML, CSS and Javascript code the server is configured to provide.  This code includes the Javascript functions which create a websocket connection back to the server.  Your browser will look like this (after you click the "Get Server Status" button).
![](https://github.com/oncoscape/chinook/blob/master/images/demo0.png)

### To Build
* Clone this repository
* Install the latest version of <b><i>R</i></b>.
* Install the jsonlite and httpuv packages  (details needed here).
* In the chinook/R-server directory:   
  <pre>R CMD install Chinook
R -f runChinook.R</pre>

The web page depicted above will appear in your browser.

<h3 id="originOfChinook">Chinook Etymology</h3>

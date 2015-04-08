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

###mtcars
This is a famous demonstration dataset included in every R installation.  It is a 32 x 11 data.frame: 11 
measures (horsepower, engine displacement, miles per gallon, ...) on 32 cars published in the 1974 Motor Trend
magazine.   Though of limited intrinsic interest, it is very useful for learning introductory data exploration
techniques.  The demonstration webapp offered here will soon include use of _lm_, another standard feature of R, for creating linear models, predicting one variable from one or more associated variables.  At present, the
two tabs of this app, lacking _lm_, show how to create a simple browser UI which communicates with the server for data, data operations, and data selection, and in which the different data views (in this case, tabular and graphical) can be linked by making selections in one which are then sent to the other.  

These two features (using the server for data and data operations; linking views by sending selections between them), though simple, enable the a large and rich range of exploratory data analysis capabilities.  

###Etymology
Our protocol gets its name from the [Chinook
Jargon](http://en.wikipedia.org/wiki/Chinook_Jargon), a very simple
trading language - a pidgin or contact language - used in the Pacific
Northwest for many centuries.  Some report Chinook was spoken in Seattle as
recently as the 1930's.   As a project based in Seattle at the Fred Hutchinson
Cancer Research Center, close by the Salish Sea, and with native influence
visible throughout the city, this association with indigenous native peoples
has particular resonance. 

Chinook had a vocabulary of about 400 words, and a very simple
grammar.  It provided a common jargon, a shared "little language",
allowing speakers of many different (and sometimes quite unrelated)
Amerindian languages to conduct extensive trade with each other.  A
few French and English words were added in the nineteenth century.

Chinook is a model and inspiration for us because we face a similar
situation: like Chinook speakers, we need to connect rich and complex
entities as simply as possible.  Economies were connected in the
historical case.  In our case, we wish to connect problem domains
(genomic analysis, network biology, clinical histories), together with
computational biology and visualization tools, creating user-friendly
exploratory webapps.  Chinook speakers developed a broad and extensive
collaborative economy, connecting distinct cultures, using only a
small number of shared words. Similarly, we seek to create an
extensive computational environment based upon the exchange of simple
messages between powerful computational services and visualization
tools.

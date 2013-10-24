Dependencies for the *command lines*:

 * Bedtools [test](http:/test)

Dependencies for the *JAVA interface*:

Remember you need to install  [mysql](http://dev.mysql.com/downloads/mysql/) and [R for statistic](http://cran.us.r-project.org/). Also you need the R packages:

 * XML: enter in R, and type: install.packages("XML")
 * RMySQL: enter in R, and type: install.packages("RMySQL")
 * Blast package is mandatory if you want to map your reads automatically with seqbuster.

Optional packages for secondary structure graphics are recommended (only for the interactive sequester):

 * ps2pdf: normally installed by default. You need to find the path. In macosx /usr/local/bin/, and in linux /usr/bin/
 * RNAfold: from the [Vienna package](http://www.tbi.univie.ac.at/RNA/) and put the path where the tool is in case seqbuster did not detected at first.

Download it form svn:

{{{
svn checkout http://seqbuster.googlecode.com/svn/trunk/ seqbuster
}}}

You are ready to use it, just go to the home page and follow instructions
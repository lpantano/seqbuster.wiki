**Note:All the below doc is updated and only are here for historical reason. Ignore this section. Go to the main [README](github.com/lpantano/seqbuster) for the current working tool**


**Only needs this dependency for the visual interface tool (which is deprecated). For the command line version you can go directly to miraligner and adrec tools.**

Dependencies for the *command lines*:

 * [Bedtools ](https://github.com/arq5x/bedtools2)
 * [Bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml)
 * [pybedtools](https://pythonhosted.org/pybedtools/)

Dependencies for the *JAVA interface* (_Deprecated_):

Remember you need to install  [mysql](http://dev.mysql.com/downloads/mysql/) and [R for statistic](http://cran.us.r-project.org/). Also you need the R packages:

 * XML: enter in R, and type: install.packages("XML")
 * RMySQL: enter in R, and type: install.packages("RMySQL")
 * Blast package is mandatory if you want to map your reads automatically with seqbuster.

Optional packages for secondary structure graphics are recommended (only for the interactive sequester):

 * ps2pdf: normally installed by default. You need to find the path. In macosx /usr/local/bin/, and in linux /usr/bin/
 * RNAfold: from the [Vienna package](http://www.tbi.univie.ac.at/RNA/) and put the path where the tool is in case seqbuster did not detected at first.

Download it form git:

`
git clone https://github.com/lpantano/seqbuster.git
`

You are ready to use it, just go to the home page and follow instructions
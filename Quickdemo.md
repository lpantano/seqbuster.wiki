**Note:All the below doc is updated and only are here for historical reason. Ignore this section. Go to the main [README](github.com/lpantano/seqbuster) for the current working tool**


###quick guide to start using the JAVA interface

A complete demo for using SeqBuster to detect non-miRNA small RNAs.


* Upload **raw data**:

 * No Trimmed data:See video below. You will use a file that it is inside the folder <strong>test</strong>: <strong>test.raw</strong>. The file looks like: 

`
8       1       0       1       AAAAATTTCGGTTGGGACAATCGTATGCCGTCTTCT
`

[see video](http://www.youtube.com/v/ndX6IAUZ8WI)


 * Trimmed data:See video below. You will use a file that it is inside the folder <strong>test</strong>: <strong>test.seq</strong>. The file looks like:

`
AAAAACCACATTTACTTTTGCA  2
AAAAACTGTAATTACTTTTGTAC 4
AAAAACTGTAATTACTTTTTGAC 2
`

[see video](http://www.youtube.com/v/cNr8gUoUL_E)


* Detect **miRNA**: See video below.

[see video](http://www.youtube.com/v/ocQyGcz0T4w)

* Detect **other small RNA**:
 * Upload a genome: You can upload any fasta file containing your genome. Here there is an example using chr11 (human). The file it is in the <strong>test</strong> folder.

[see video](http://www.youtube.com/v/U1N0Uc1oYnI)

 * Upload tracks: You can upload any feature to annotate your sequence such as, gene(chr11gene), repeats(chr11repeats), and non-coding(chr11nonconding). The files are in the <strong>test</strong> folder. 

  * Gene track (location:test/chr11gene):

[see video](http://www.youtube.com/v/n5VlyivU52g)

  * Repeat track (location:test/chr11repeat):

[see video](http://www.youtube.com/v/vsTtHGKlhfs)

  * Non coding track (location:test/chr11noncoding):

[see video](http://www.youtube.com/v/f_alQiaWUdw)

 * Do alignment with seqbuster: You can decide if doing the alignment with blast which  is integrated in seqbuster

[see video](http://www.youtube.com/v/HYEW9XYlbfo)

 * Do alignment with your tool: You can decide if doing your alignment step with other tool. Here, SeqBuster will provide with the input <strong>fasta file</strong> to be used with your custom tool. After mapping, the user has to upload the file containing the mapping. An example of the output file to be loaded to SeqBuster is in <strong>test/custom.ann</strong>, and looks like:

`
seq_2   chr11   109473923       109473939       +       0
seq_3   chr11   17097391        17097416        -       0
`

[see video](http://www.youtube.com/v/vQAoOoFPONA)

* Browsing data

[see video](http://www.youtube.com/v/sEeGe3uyqdY)

* Exporting to UCSC tracks. After the analysis, a BED file is created in the project paht inside each experiments. Example: /home/user/projects/human/brain1. Here,<strong> /home/user/projects/ </strong>is the path that the user has configured in the installation(preference tab, top panel menu). <strong>human/ </strong>will be the project name, and <strong>brain1/ </strong>will be the sample name. Inside this path, there is a file called  <strong>cluster.bed</strong>, which is imported to UCSC browser.

[see video](http://www.youtube.com/v/wVxmw7INPHk)

* Secondary structure analysis and HTML output: soon

* Analysis

 * General analysis
 * Differential expression analysis
 * Gene derived usRNA inspection

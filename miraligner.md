Mapping million of reads against miRBase database.(version 21) (MacOSX and Linux) 

* Remove miRNA annotation due to cross-mapping:<font color="red"> We recommend run this script after miraligner tool to avoid miss-annotation</font>


==Cite==

SeqBuster is a bioinformatic tool for the processing and analysis of small RNAs datasets, reveals ubiquitous miRNA modifications in human embryonic cells. Pantano L, Estivill X, Martí E. *Nucleic Acids Res. 2010 Mar;38(5):e34. Epub 2009 Dec 11.*

== Download==

See [How to start using it](wiki/How-to-start-using-it) page

miRBase v19

==MANUAL==

*WHAT DO YOU NEED*

This tool comes with the version 16.0 of miRBase repository located in DB folder.
If you want to upgrade the files, you can replace them, by files from miRBase repository: 
hairpin.fa and miRNA.str they can be found at: ftp://mirbase.org/pub/mirbase/CURRENT/

*QUICK START*

```
java -jar seqbuster/modules/miraligner/miraligner.jar -h

 java -jar seqbuster/modules/miraligner/miraligner.jar -sub 1 -trim 3 -add 3 -s hsa -i seqbuster/modules/miraligner/test/test.fa -db seqbuster/modules/miraligner/DB  -o seqbuster/modules/miraligner/test/output_file 

```
Add `-freq` if you have your fasta file with this format and you want a third column with the frequency (normally value after x character)

```
>seq_1_x4
CACCGCTGTCGGGGAACCGCGCCAATTT
```
Add `-pre` if you want also sequences that map to the precursor but outside the mature miRNA

<a href=http://www.youtube.com/watch?v=D0iNUHVXQps&feature=colike>Vide tutorial</a>

* Parameter `-sub`: mismatches allowed (0/1)
* Parameter `-trim`: nucleotides allowed for trimming (max 3)
* Parameter `-add`: nucleotides allowed for addition (max 3)
* Parameter `-s`: species (3 letter, human=>hsa)
* Parameter `-i`: fasta file
* Parameter `-db`: folder where miRBase files are(one copy at miraligner-1.0/DB folder)
* Parameter `-o`: prefix for the output files
* Parameter `-freq`: add frequency of the sequence to the output (just where input is fasta file with name matching this patter: >seq_3_x67)
* Parameter `-pre`: add sequences mapping to precursors as well

*INPUT FORMAT*

A fasta file reads:
<pre>
>seq
CACCGCTGTCGGGGAACCGCGCCAATTT
</pre>
or tabular file with counts information:
<pre>
CACCGCTGTCGGGGAACCGCGCCAATTT 45
</pre>


*OUTPUT FORMAT*

Track file *.mirna.opt: information about the process

Non mapped sequences will be on *.nomap

Header of the *.mirna.out file:

 * seq: sequence
 * freq/name: depending on the input this column contains counts (tabular input file) or name (fasta file)
 * mir: miRNA name
 * start: start of the sequence at the precursor
 * end: end of the sequence at the precursor
 * mism: nucleotide substitution position-nucleotide at sequence-nucleotide at precursor
 * addition: nucleotides at 3 end added
<pre>
	
	
	precursor         => cctgtggttagctggttgcatatcc
        annotated miRNA   =>   TGTGGTTAGCTGGTTGCATAT
        sequence add: qTT =>   TGTGGTTAGCTGGTTGCATATTT

</pre>

 * tr5: nucleotides at 5 end different from the annonated sequence in miRBase:
<pre>
	precursor 	  => cctgtggttagctggttgcatatcc
	annotated miRNA   =>   TGTGGTTAGCTGGTTGCATAT
	sequence tr5: qCC => CCTGTGGTTAGCTGGTTGCATAT
	sequence tr5: tTG =>     TGGTTAGCTGGTTGCATAT

</pre>

 * tr3: nucleotides at 3 end different from the annotated sequence in miRBase:
<pre>

	precursor         => cctgtggttagctggttgcatatcc
	annotated miRNA   =>   TGTGGTTAGCTGGTTGCATAT
       sequence tr3: qCC =>   TGTGGTTAGCTGGTTGCATATCC
       sequence tr3: tAT =>   TGTGGTTAGCTGGTTGCAT

</pre>

 * s5: offset nucleotides at the begining of the annotated miRNAs
<pre>
	
	precursor         => agcctgtggttagctggttgcatatcc
	annotated miRNA   =>     TGTGGTTAGCTGGTTGCATAT
	s5                => AGCCTGTG

</pre>
 * s3:offset nucleotides at the ending of the annotated miRNAs
<pre>

	precursor         =>  cctgtggttagctggttgcatatccgc
	annotated miRNA   =>    TGTGGTTAGCTGGTTGCATAT
        s3                =>			 ATATCCGC

</pre>

 * type: mapped on precursor or miRNA sequences
 * ambiguity: number of different detected precursors

-Example:
<pre>
seq			miRNA		start	end	mism	tr5	tr3	add	s5	s3	DB amb
TGGCTCAGTTCAGCAGGACC    hsa-mir-24-2    50      67      0       qCC     0       0       0       0       precursor 1
ACTGCCCTAAGTGCTCCTTCTG  hsa-miR-18a*    47      68      0       0       0       tG      ATCTACTG        CTGGCA  miRNA 1
</pre>
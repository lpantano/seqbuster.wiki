**Note:All the below doc is updated and only are here for historical reason. Ignore this section**


Please visit: http://github.com/lpantano/seqcluster for the new version

### clustering of small RNA sequences

seqcluster generates a list of clusters of small RNA sequences, where they map on the genome, and the abundance in all the sample of the project

### quick start

_FIRST STEP_

`python prepare.data.py -c file_w_samples -o directory_for_output`

the file_w_samples should have the following format:

<pre>
lane1_sequence.txt_1_1_phred.fastq      cc1
lane1_sequence.txt_2_1_phred.fastq      cc2
lane2_sequence.txt_1_1_phred.fastq      cc3
lane2_sequence.txt_2_1_phred.fastq      cc4
</pre>

two columns file, where the first column is the name of the file with the small RNA sequences for each sample, and the second column in the name of the sample.

The fasta files should be like this:

<pre>
>seq_1_x11
CCCCGTTCCCCCCTCCTCC
>seq_2_x20
TGCGCAGTGGCAGTATCGTAGCCAATG
</pre>

Where _x[09]  indicate the abundance of that sequence, and the middle number is the index of the sequence.

This script will generate: seqs.fa and seqs.ma. 
* seqs.fa: have unique sequences and unique ids
* seqs.ma: is the abundance matrix of all unique sequences in all samples

_SECOND STEP_

You should use an aligner to map seqs.fa to your genome. A possibility is bowtie. 
From here, we need a file in SAM format for the next step.

_THIRD STEP_

`python make.cluster.py -a seqs.sam -m seqs.fa -b  ANN_FILE1,ANN_FILE2,... -i hg.19.fa -o results`

* `-a` is the SAM file generated after mapped with your tool, which input has been seqs.fa
* `-m` the previous seqs.fa
* `-b` annotation files in bed format (see below examples)
* `-g` annotation files in gtf format (see below examples)
* `-i` genome fasta file used in the mapping step
* `-o` output folder
* `-d` create debug logging
* `-s` ignore construction of putative precursor 

Example of a bed file for annotation (the fourth column should be the name of the feature): 
<pre>
chr1    157783  157886  snRNA   0       -
</pre>

Example of a gtf file for annotation (the third column should be the name of the feature): 
<pre>
chr1    source  intergenic      1       11503   .       +       .       .....
</pre>

_OUTPUTS_

* /html/info.html: html table containing the abundance of each cluster in each sample
* /html/clusters/[09].html: html showing information of specific clusters, location on the genome, abundance in all samples, multi-alignment of small RNAs in putative precursor
* /html/annotation.html: html showing a summary of the different type of clusters, annotated with the files used by the user
* clus.parse.txt: text plain file containing all information


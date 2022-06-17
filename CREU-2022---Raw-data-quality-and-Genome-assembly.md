## Revised from https://github.com/barrettlab/2021-Genomics-bootcamp/wiki/II.-Illumina-data-quality
###  Illumina Short read data
Illumina data are in a format called FASTQ

[Illumina's explanation of FASTQ format](https://support.illumina.com/bulletins/2016/04/fastq-files-explained.html)

The file extension is typically '.fastq' or 'fq'. General FASTQ format:
```
@HWI-EAS209_0006_FC706VJ:5:58:5894:21141#ATCACG/1
TTAATTGGTAAATAAATCTCCTAATAGCTTAGATNTTACCTTNNNNNNNNNNTAGTTTCTTGAGATTTGTTGGGGGAGACATTTTTGTGATTGCCTTGAT
+HWI-EAS209_0006_FC706VJ:5:58:5894:21141#ATCACG/1
efcfffffcfeefffcffffffddf`feed]`]_Ba_^__[YBBBBBBBBBBRTT\]][]dddd`ddd^dddadd^BBBBBBBBBBBBBBBBBBBBBBBB
```
[From Wikipedia](https://en.wikipedia.org/wiki/FASTQ_format):

Line 1: begins with a '@' character and is followed by a sequence identifier and an optional description (like a FASTA title line).

Line 2: raw sequence data. 

Line 3: begins with a '+' character and is optionally followed by the same sequence identifier (and any description) again.

Line 4 encodes the quality values for the sequence in Line 2, and must contain the same number of symbols as letters in the sequence.

Notice the 6-letter barcode, unique to each sequencing library, in the @ and + headers

[PHRED quality scores are on a log scale](https://gatk.broadinstitute.org/hc/en-us/articles/360035531872-Phred-scaled-quality-scores)

### Assessing data quality with FastQC
Try to install FastQC software locally on your desktop: https://www.bioinformatics.babraham.ac.uk/projects/fastqc/
1. Login to amazon instance and go to your home directory
2. Change directory to GenomeAssembly_jun24data
3.
2. 

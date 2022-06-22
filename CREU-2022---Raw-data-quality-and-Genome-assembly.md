## Revised from https://github.com/barrettlab/2021-Genomics-bootcamp/wiki/II.-Illumina-data-quality
###  Illumina Short read data
1. Illumina data are in a format called FASTQ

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

### 2. Assessing data quality with FastQC
Install FastQC software locally on your desktop: https://www.bioinformatics.babraham.ac.uk/projects/fastqc/
1. Login to amazon instance and go to your home directory
2. Change directory to CREU_RawData_Alignment: ``` cd CREU_RawData_Alignment```
3. List files using ls command. ```ls -lh``` You should see X number of raw fastq paired end sequencing files and other details regarding the files. 
4. Assess data quality using the tool fastqc. Use wildcard to assess all fastq files in the current directory.```fastqc *.fastq ```
 But, DON'T do this for lots of files!!!
   
5. You should see something similar to below. 
```
Started analysis of JPN-Kagoshima_500k_R1.fastq
Approx 5% complete for JPN-Kagoshima_500k_R1.fastq
Approx 10% Started analysis of JPN-Kagoshima_500k_R1.fastq
```
### Wait until it completes for all fastq files. It will create a few files that you can now view, e.g. with firefox or a web browser (the .html file). To open the html file from the terminal, 
```
xdg-open JPN-Kagoshima_500k_R1_fastqc.html
```
xdg-open opens a file or URL in the user's preferred application. 

### To run fastqc for multiple files in the same directory, you can use for loop as below. 
First, open a new text file using ```nano for_loop_fastqc.sh```
In the newly created text file, copy paste the below script and save it using ```Ctrl X -> Y (yes)```
```
### make an output dir. I'm using the absolute path here, but if you are already in the taget dir, you can use the relative path
mkdir ~/CREU_RawData_Alignment/fastqc_output

### use an alias to identify the output dir
output=~/CREU_RawData_Alignment/fastqc_output

### run the loop
for file in ~/CREU_RawData_Alignment/*.fastq
do
fastqc -f fastq -o ${output} ${file}
done
```
To run the script, type ```bash for_loop_fastqc.sh```

### 3. Quality and adapter trimming/filtering with bbduk
BBDUK
Running bbduk
```
### Adapter trimming (do this first). Requires input of the adapter sequence, OR (here) a fasta file of the adapter(s)
bbduk.sh in=reads_R1.fq in2=reads_R2.fq  out=clean_R1.fq out2=clean_R2.fq ref=adapters.fa ktrim=r k=23 mink=11 hdist=1 tpe tbo

### This is fine for one pair of reads, but what if you want to trim/filter an entire directory of reads? 
### Use a FOR Loop!

for i in `ls -1 *R1.fastq | sed 's/R1.fastq//'`
do 
   bbduk.sh -Xmx1g in1=$i\R1.fastq in2=$i\R2.fastq out1=$i\clean_R1.fastq out2=$i\clean_R2.fastq ref=adapters.fa qtrim=rl trimq=10
done

### Move the cleaned reads to a new dir
mkdir clean_output
mv *clean* clean_output
```
Now, you can run FastQC again on the cleaned reads to compare with unprocessed reads

4. Alignment to a reference genome using bbmap

```
for i in `ls -1 *R1.fastq | sed 's/R1.fastq//'`; do bbmap.sh t=12  ref=../JS_allchr23.fasta in=$i\R1.fastq in2=$i\R2.fastq out=$i\mapped.sam nodisk; done
```


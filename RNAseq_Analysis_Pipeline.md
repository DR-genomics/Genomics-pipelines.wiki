# Workflow - RNAseq Analysis using Salmon & DEseq2

## Quantification of transcripts in various tissue samples using salmon
Create index of the transcriptome

```
salmon index -t PO1735_Microstegium_vimineum.transcript.fasta -i Mvim_index
```
Quantify the samples all at once using the following script

```
#!/bin/bash
for i in  /data/dhanu/JS_assembly_files/RNAseq_data/*_R1_001.fastq.gz
do
        j=${i%%_R1_001.fastq.gz}"_R2_001.fastq.gz"
        describer=$(echo ${i} | sed 's/_R1_001.fastq.gz//')
        echo "Processing sample ${describer}"

#       salmon quant -i Sorghum_index -l A -1 $i -2 $j -p 8 --validateMappings --gcBias -o quants/${describer}_Sbi_quant
        salmon quant -i Mvim_index -l A -1 $i -2 $j -p 8 --validateMappings --gcBias -o quants/${describer}_Mvim_quant
done
~
```
Import reads using tximport in R
To see which genes are differentially expressed, we need to link transcript names to the gene names. Using the gtf annotation file and GenomicFeature package, follow steps below:
```
if (!requireNamespace("BiocManager", quietly = TRUE))
+     install.packages("BiocManager")

BiocManager::install("tximport")
BiocManager::install("GenomicFeatures")
BiocManager::install("readr")

library(tximport)
library(GenomicFeatures)
library(readr)

setwd('/Path_to_salmon_output/quants/')
txdb <- makeTxDbFromGFF("PO1735_Microstegium_vimineum.annotation.gtf")
k <- keys(txdb, keytype="TXNAME")
tx2gene <- select(txdb, k, "GENEID", "TXNAME")
head(tx2gene)
```
Import the salmon quantification
```
samples <- read.table("samples.txt", header = TRUE)
files <- file.path("quant", samples$sample, "quant.sf")
names(files) <- paste0(samples$sample)
txi.salmon <- tximport(files, type = "salmon", tx2gene = tx2gene)
```


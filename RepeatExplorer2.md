# RE2 Analysis

Initial run with 111,867 PE reads (1% of the genome) randomly subsampled for 32 invasive and 16 native samples. 
>>Ran with default RE2 REXdb database and Viridaeplantae taxonomy specification for annotation
>>Run completed ~ 1 week or so for all samples
>>Almost all samples were occupied predominanlty with SIRE and Ogre LTR-RTs. Variation with satellite repeats were also seen. However, most of the repeat types were unclassified. 

3/29/22
Currently running with more PE reads, sampling 10% of the genome = little over 1 million PE reads for 32 invasive and 16 native samples and annotating using JS+Poaceae database, which consists of ~35000 elements
```
singularity exec /shared/containers/repex_tarean.sif seqclust -p $f -l $f.log -m 0.05 -o 55 -v ./${f/sub_paired.fasta}_RE2 -tax VIRIDIPLANTAE3.0 -d /scratch/dramacha/JS_repeatdb/Jstilt_Poaceae_TEdb_Rbase_format_SL.fa JS_poaceae_TEdb
```
>>For 1 sample, it is taking approx 7 hours to complete the run. I see there is improvement in annotation for the sample when compared to previous run with 100,000 PE reads and default database. So, clearly using spp. specific database and adding more reads improves the run. 

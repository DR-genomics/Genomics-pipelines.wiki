# How to submit job in a HPC cluster?
## Example: running blastn using qsub (queuing system)
Note:
No jobs should be run directly on the login node. All jobs should run using the HPC's cluster queuing system (for eg., standby, comm_mmem_day, comm_mmem_week, etc.,) or research group specific queues. 

Thornyflat cluster - bioinfo software/tools are packed within a singularity container "/shared/containers/Bioinformatics_2021.sif". To access tools (such as blast, muscle, repeatmasker, etc.,) within this container, perform any analysis via this container. See below for reference.

Login to your account in the cluster using: ssh -X username@ssh.wvu.edu followed by ssh -X username@tf.hpc.wvu.edu

To perform a simple blastn analysis, open a new text file using any text editor in home directory (~/): 

```
vi blastn.qsub
```
Press "i" to get into insert mode. Copy and paste the below script in the text file. 
```
#!/bin/sh

#PBS -N JOB
#PBS -l nodes=1:ppn=4
#PBS -l walltime=20:00:00
#PBS -m ae
##PBS -q standby
#PBS -q cfb0001

module load singularity/3.7.0
module load lang/python/cpython_3.8.6_gcc93

cd /users/dramacha

singularity exec /shared/containers/Bioinformatics_2021.sif blastn -query SbiCDS.fasta -db SbiCDS.fasta -evalue 1e-10 -outfmt 6 -perc_identity 80.0 -out SbiCDS.aba.blast
```
Now, press "ESC" and type :wq (write and quit). From the command prompt, run the blastn job by typing:
```
qsub blastn.pbs
```
To check the status of the above job:
```
qstat -u <username>
```




From dnaPipeTE github webpage

_"dnaPipeTE (for de-novo assembly & annotation Pipeline for Transposable Elements), is a pipeline designed to find, annotate and quantify Transposable Elements in small samples of NGS datasets. It is very useful to **quantify the proportion of TEs in newly sequenced genomes** since it does not require genome assembly and works on small datasets (< 1X per run)."_

Data analysis - thorny flat cluster

Installed dnaPipeTE via singularity container in my scratch space
The instruction to use dnaPipeTE with Singularity are as follow:

1- First create a Singularity image from the Docker container

'mkdir ~/dnaPipeTE'
'cd ~/dnaPipeTE'
'singularity pull --name dnapipete.img docker://clemgoub/dnapipete:latest'
This step requires approximately 20 minutes to complete. However, it is only required once for installation.

2- Assuming you have a project folder with your data in ~/data. We create a file that will contain the commands for the run. For example:

cd ~/data
touch dnaPipeTE_cmd.sh
With the text editor of your choice, edit dnaPipeTE_cmd.sh with the commands for dnaPipeTE. For example:

cd /opt/dnaPipeTE
python3 dnaPipeTE.py -input /mnt/SRR14470610.mt.clean.R1.fastq -output /mnt/dnaPipeTE_0.15_1_t20 -genome_size 180000000 -genome_coverage 0.15 -sample_number 2 -RM_lib ../RepeatMasker/Libraries/RepeatMasker.lib -RM_t 0.2 -cpu 8
The first line is required to execute the scripts in the right directory of the container
The second line is a standard dnaPipeTE command
/mnt is the default directory in the Singularity container where a user directory can be mounted to access and write data outside the container. In this example, /mnt in the container will points towards ~/data in your machine. It will be specified in the next command, that actually starts the container, mount the user data and run the program.
3- Start a run

singularity exec --bind ~/data:/mnt ~/dnaPipeTE/dnapipete.img bash /mnt/dnaPipeTE_cmd.sh
Note that --bind is the command that indicates where the data are located outside the container. In this example ~/data. This directory will also be where the output folder dnaPipeTE_0.15_1_t20 will be created
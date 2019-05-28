In this Wiki page the methods that were used in this project is explained. 

Before running any analyses the modules for the program had to be loaded using the command:

`module load <module name>`

In the cases when the analyses were run by a batch script the command was added in the beginning of the script to load the relevant modules.

# Collecting raw data
The raw data was provided by the TAs of this project. Since the bat-genome is to big to run the analyses on in this course, only a subset of the genome was provided. To create softlinks from my home directory to the raw data the following commands were used.

`ln -s /proj/g2019003/nobackup/private/Your_Project/raw_data/file ./raw_data/`

# Quality control
FastQC was used to check the quality of the reads. Three different scripts were created, one for the WGS data, one for the raw RNA data and one for the pre-trimmed RNA data. The scripts can be found in the scripts folder. 

# Trimming

To improve the quality of the raw RNA data, Trimmomatic was used to trim the reads. The following command was executed in the command line to run Trimmomatic:

`java -jar trimmomatic-0.35.jar PE -phred33 sel2_SRR1719266.1.fastq.gz sel2_SRR1719266.fastq.gz output_forward_paired.fastq.gz output_forward_unpaired.fastq.gz output_reverse_paired.fq.gz output_reverse_unpaired.fq.gz LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36`

The parameters LEADING, TRAILING, SLIDINGWINDOW and MINLEN was set according to the parameters used in the paper. 

# Assembly
## DNA - SOAPdenovo
`SOAPdenovo-127 merall -s soapdenovo_wgs.config -K 49 -R -o output_soapdenovo_wgs`

## RNA - Trinity
`Trinity --seqType fq --max_memory 10G --left /home/annahi/genome_analysis/01_preprocessing/results_trimmomatic_rna/out_rna_1P.fastq.gz
 --right /home/annahi/genome_analysis/01_preprocessing/results_trimmomatic_rna/out_rna_2P.fastq.gz
 --CPU 2 --output /home/annahi/genome_analysis/02_assembly/rna_trinity_assembly`

# Assembly validation - MUMmerplot
Batch-script

# Genome Annotation - Maker2
Batch-script

# Alignment - TopHat
Batch

# Differential Expression - HTSeq 
Batch
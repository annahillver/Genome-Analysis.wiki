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

The parameters LEADING, TRAILING, SLIDINGWINDOW and MINLEN was set according to the values used in the paper. 

When the trimming of the raw RNA reads were finished, the quality was checked once again on the trimmed reads, using FastQC as described above, to make sure that the quality was improved. 

# Assembly
## DNA - SOAPdenovo
For the genome assembly, SOAPdenovo was used, which is a way to align the provided DNA reads to try to recreate the original genome. The first step in SOAPdenovo is to create a configuration file which contains some global information and defines the input libraries. The sizes of the libraries could be found at NCBI and is represented in figure 1 below.

<img width="712" alt="Skärmavbild 2019-05-29 kl  13 10 54" src="https://user-images.githubusercontent.com/49228087/58553307-e685dc80-8214-11e9-9875-5b8b498d1645.png">

Figure 1 - The libraries and their sizes.

From figure 1, you can see that the the first library SRR5819799 have the average size 5500, and the next library have the average size 3000 etc. This 

`SOAPdenovo-127 merall -s soapdenovo_wgs.config -K 49 -R -o output_soapdenovo_wgs`

### GapCloser
To improve the assembly I tried to run GapCloser in order to remove some of the gaps that had appeared. The following command was executed in the command line from the directory containing the SOAPdenovo configuration file:

`GapCloser -b soapdenovo_wgs.config -a output_soapdenovo_wgs.scafSeq -o output_soapdenovo_wgs.new.scafSeq -t 8 >> SOAPdenovo.log`

Unfortunately this command did not work, and the new .scafSeq files turned out to be empty. After some troubleshooting I decided to move on using the reference genome instead of my own assembly.

## Assembly validation - MUMmerplot
Before moving on with the reference-genome I wanted to check the quality of my genome assembly, even though I did not succeed with the GapCloser. For the validation I used MUMmerplot and I created a batch script to run the application. The script can be found in the Scripts folder. 

Batch-script

## RNA - Trinity
The transcriptome assembly was created using Trinity. The assembly was created based on the paired end reads that I had trimmed myself using Trimmomatic. The following command was executed in the command line:

`Trinity --seqType fq --max_memory 10G --left /home/annahi/genome_analysis/01_preprocessing/results_trimmomatic_rna/out_rna_1P.fastq.gz
 --right /home/annahi/genome_analysis/01_preprocessing/results_trimmomatic_rna/out_rna_2P.fastq.gz
 --CPU 2 --output /home/annahi/genome_analysis/02_assembly/rna_trinity_assembly`

This resulted in an output Trinity.Fasta which contains the actual transcriptome assembly. 

# Genome Annotation - Maker2
The Maker2-pipeline was then used to train e gene prediction model, although my pipeline was a bit modified. I used the following steps for my annotation.

1. Create control files.

The following command was executed to create the control files needed to run maker:

`maker -CTL`

2. Edit the file maker_opts.ctrl

Define the following lines in the control file:

`genome=/home/annahi/genome_analysis/raw_data/ref_genome/sel2_NW_015504334.fna #genome sequence (fasta file or fasta embeded in GFF3 file)`

`est=/home/annahi/genome_analysis/02_assembly/rna_trinity_assembly/Trinity.fasta #set of ESTs or assemb
led mRNA-seq in fasta format`

For the genome I used the reference genome and for the transcriptome I used the assembly created by Trinity.

3. run maker

The next step was to actually run maker. I created a batch-script to run maker, which can be found in the scripts folder. 

# Alignment - TopHat
Batch

# Differential Expression - HTSeq 
Batch
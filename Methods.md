In this Wiki page the methods that were used in this project is explained. 

Before running any analyses the modules for the program had to be loaded using the command:

`module load <module name>`

In the cases when the analyses were run by a batch script the command was added in the beginning of the script to load the relevant modules.

# Collecting raw data
The raw data was provided by the TAs of this project. Since the bat-genome is to big to run the analyses on in this course, only a subset of the genome was provided. To create softlinks from my home directory to the raw data the following commands were used.

`ln -s /proj/g2019003/nobackup/private/Your_Project/raw_data/file ./raw_data/`

The provided data contained:

* Pretrimmed WGS data
* Raw RNA data
* Pretrimmed RNA data
* Reference genome

The RNA data was collected from different development stages and tissues according to the following:

* CS15 + Forelimb
* CS15 + Hindlimb
* CS16 + Forelimb
* CS16 + Hindlimb
* CS17 + Forelimb
* CS17 + Hindlimb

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

From figure 1, you can see that the the first library SRR5819799 have the average size 5500, and the next library have the average size 3000 etc. This was used to define the average insert size of each library.

SOAPdenovo was then run through the following command:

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
The Maker2-pipeline was then used to train e gene prediction model, although my pipeline was a bit modified. I followed [this](https://reslp.github.io/blog/My-MAKER-Pipeline/) guide to perform maker, but made som changes that I will describe below.

For the control-file I started with the reference genome as the genome assembly and the trinity output Trinity.Fasta as transciptome assembly. 

To actually run maker I created a Batch-script since this might take some time to run, and the script can be found in the scripts folder. The script had to be placed in the same folder as the control-files to be able to run.

First I trained the prediction using SNAP twice. For each round the validation using fathom showed no errors so I could skip the steps to remove the errors. The second round I edited the control-file to include the previous prediction from SNAP. 

At last I also trained once using Augustus. According to the maker-guide linked above I should have created a new species for my training, but I used human as species instead. 

An extra step that was needed to get to perform to get Augustus to work on UPPMAX/Rackham was to create a folder called config in the maker.output directory and the  copy the folder with all the species to the new folder and then change the permissions for human. The following commands were executed:

`mkdir config`

`cp -r /sw/apps/bioinfo/augustus/3.2.3/rackham/config/* config/`

`chmod -R 0777 species/human/`

Then I had to export the new path before running maker again using the following command:

`export AUGUSTUS_CONFIG_PATH="Path/to/*.maker.output/config"`

When augustus was done, I ran maker one last time. 

# Differential expression analysis
The last step of the analysis was to try to examine the expression in the different development stages and tissues in order to make any biological interpretations. 

## Alignment - TopHat
First I had to align the provided RNA reads to the reference genome using tophat. I performed tophat twice, fist using all the paired and unpaired reads at the same time, and the with all the reads decided into its development stages and tissues. I created two different scripts for the different tophat runs. Both scripts can be found in the scripts folder. To get tophat to work I first had to create a Bowtie index file, which I created in the 
first tophat script. Then I used the same bowtie index in the second script.

## Reads count - HTSeq
Each alignment created in the tophat-step created a accepted_hits.bam which contain the actual alignment and from that one I was able to count the number of rads for each gene using HTSeq. A batch script was created for this, and can be found in the scripts folder. This was performed for all alignments divided according development stages and tissues. This means that the reads counts was counted for the following:

* CS15 + Forelimb
* CS15 + Hindlimb
* CS16 + Forelimb
* CS16 + Hindlimb
* CS17 + Forelimb
* CS17 + Hindlimb

## Differential expression
After this step I was actually supposed to perform DESeq to get the actual differential expression between the different alignment to be able to see exactly which genes were differentially expressen in the different stages and tissues, but because of some confusion in the lab manual and miscommunication I did not realize that this should have been done until it was to late to perform any more analyses. 
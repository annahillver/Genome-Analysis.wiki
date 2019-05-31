On this page I discuss the results that I got from the methods described on the "Methods" page.

# Preprocessing and Quality Control

As mentioned in the methods, the first step was to check the quality of the provided reads using FastQC. Figure 1 shows the per base sequence quality graph for the pretrimmed wgs data, figure 2 shows the per base sequence quality graph for the raw RNA data and figure 3 shows the per base sequence quality graph for the pretrimmed RNA data.

<img width="889" alt="FastQC-wgs" src="https://user-images.githubusercontent.com/49228087/58704389-19aea400-83ac-11e9-9c73-a8c42cd35b0d.png">

_Figure 1 - pretrimmed wgs data_

<img width="875" alt="FastQC-rna-raw" src="https://user-images.githubusercontent.com/49228087/58704598-e4568600-83ac-11e9-82e5-93ceb6e9457c.png">

_Figure 2 - Raw RNA data_

<img width="875" alt="FastQC-rna-pretrimmed" src="https://user-images.githubusercontent.com/49228087/58704643-08b26280-83ad-11e9-9469-5ed01a99ceec.png">

_Figure 3 - pretrimmed RNA data._

As you can se, the raw RNA data has the most questionable quality since the quality decreases a lot at the end. Therefore the raw RNA reads were trimmed with Trimmomatic to improve the quality, and the per base sequence quality graph for the new trimmed reads is shown in figure 4.

<img width="875" alt="FastQC-rna-trimmomatic" src="https://user-images.githubusercontent.com/49228087/58704793-76f72500-83ad-11e9-9ed3-4e4d9deed47f.png">

_Figure 4 - Trimmed RNA reads with Trimmomatic._

As you can see when comparing figure 2 and 4, the quality is remarkable improved after trimming.

# Genome Assembly
The genome assembly validation was performed in two ways. The first thing was to look at the output file called *.scafStatistics. This file shows some information about the created assembly. Some of the statistics are shown in table 1 below. The whole statistics file can be found in the assembly folder. 

_Table 1 - SOAPdenovo statistics_

|   | Size w/ gaps| Size w/o gaps | Mean size |
|---|---|---|---|
| Scaffolds | 28345253 | 23980503 | 271 |
| Contigs | 24658637 | 24658637 | 208 |

As you can see there are a lot of gaps in the scaffolds, which decreases the quality of the assembly. This should have been corrected with the GapCloser function, but as mentioned in the Methods page this command did not work for me so I moved on without performing the GapCloser and using the reference genome instead. 

The other validation that was performed was to create a MUMmerplot where the assembly is compared to the reference genome. The result from that is shown in figure 5, where the reference genome is represented on the x-axis and my assembly is represented on the y-axis. 

![soapdenovo_validation](https://user-images.githubusercontent.com/49228087/58707353-f50afa00-83b4-11e9-948c-f91a7724de20.png)

_Figure 5 - MUMmerplot for genome assembly._

The ideal assembly would only show a straight line in the MUMmerplot since that means that the assembly is identical to the reference genome. In this case you can see a straight line, but also some dots that diverge from the straight line. This means that there are some differences between my assembly and the reference genome.

Another thing that you can look at to evaluate the assembly is the N50 values that you can find in the *.scafStatistics file. You want the N50 to be high, but it is hard to evaluate what a high N50 value is if you do not have anything to compare with. If I would have had more time I would have performed the assembly with the software Spades as well and then compare both the N50 and the MUMmerplot from both assemblies and then choose the best assembly for the annotation. Because of the time limit I did not have this time and chose to move on with the reference genome instead.

# Annotation

I struggled a lot with the annotation, but in the end it actually worked to train using SNAP twice and the once using AUGUSTUS. This resulted in gene predictions in the *.gff format that could be used in the next step to align my RNA reads to the reference genome and get expression rates from that.

# Differential Expression
## Alignment

The alignment resulted in a *.bam file for each development stage and tissue, which contain the actual alignment. It also resulted in a text file for each development stage and tissue where you could find the overall rad mapping rate, which is listed in table 2 below. 

_Table 2 - read mapping rate from TopHat_

| Tissue and stages | Overall read mapping rate |
|---|---|
| CS15 + Forelimb | 70,2 % |
| CS15 + Hindlimb | 66,0 % |
| CS16 + Forelimb | 70,7 % |
| CS16 + Hindlimb | 68,2 % |
| CS17 + Forelimb | 72,7 % |
| CS17 + Hindlimb | 68,8 % |

## Reads count
The result from the read count can be found in the folder called 06_diff_expression. The read count for each development stage and tissue is represented in textiles where the count for each gene is listed and at the bottom there is a list of the number of reads that could not be assigned to a specific gene.

From this list I did not really see any specific genes that is extra highly expressed in the forelimb that could confirm the result from the original paper. 

To be able to draw any conclusions from this and make any biological interpretations, it would be needed to perform for example DESeq, which is a method that can compare the different read counts find the differences in expression and in that way find which genes is expressed in the forelimb but not in the hindlimb and in that way fin the genes involved in the development of the bat wing. Like I mentioned on the Methods page, I did not have time to perform this test due to the time limit, but I hope that it would have confirmed the result from the paper. It would also be a good idea to perform a BLAST search to try to find out the function of those genes and see if it maker sense that they would be involved in the wing development.
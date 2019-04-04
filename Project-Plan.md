## Project Plan
### The aim of the project
The aim of this project is to find the genetic differences that cause divergence in the development of bat forelimb and hindlimb. This project is inspired by and will use some of the same methods as the article “Transcriptomic and epigenomic characterization of the developing bat wings” written by Eckelbar et. al. The result can therefore i some ways be compared with the result from the article. 

### The analyses and time plan

|Analysis|Software|Running time|Time Plan|
|--------|--------|--------|--------|
|Quality control|FastQC|~3 min|5/4|
|Preprocessing|Trimmomatic|~1-10 min/file (2 cores)|5/4|
|DNA assembly|SOAPdenovo|~1,5 h (2 cores)|12/4|
|DNA assembly validation|MUMmerplot|< 5min (1 core)|12/4|
|RNA assembly|Trinity|~1,5 h (2 cores)|24/4|
|RNA assembly validation| MUMmerplot|< 5min (1 core)|24/4|
|Annotation|Maker2|First round 3,5 h (4 cores). Following rounds ~30-60 min(4 cores)|25/4|
|Differential Expressions|Htseq|< 5min (1 core)|7/5|
|Biological interpretations|-|-|7/5|

### Data
We will use a subset of the bat-genome since the whole genome of an eukaryote is too big for us to handle in this project. The exact size of this and how much space we need in order to store the data we do not know yet but I will pay attention to this as the project move along. 

### Data organization
* Metadata - Excel sheets.
* Data - text files (.tsv or .csv). Lage files will be compressed.
* Separate data and code - Code will be kept in a repository with version control (GitHub). Small datafiles with final results and plots can also be kept in the repository but large data files will be kept elsewhere. 
* Unique and informative names - Raw data will keep the original names and the read files will be named as their SRA accessions.
* Folder and file naming - Numbers will be used to organize. 
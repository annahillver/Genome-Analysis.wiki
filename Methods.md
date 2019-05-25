In this Wiki page the methods that were used in this project is explained. 

Before running any analyses the modules for the program had to be loaded using the command:

`module load <module name>`

In the cases when the analyses were run by a batch script the command was added in the beginning of the script to load the relevant modules.

# Collecting raw data
The raw data was provided by the TAs of this project. To create softlinks from my home directory to the raw data the following commands were used.

`ln -s /proj/g2019003/nobackup/private/Your_Project/raw_data/file ./raw_data/`

# Quality control
FastQC was used to check the quality of the reads. Three different scripts were created, one for the WGS data, one for the raw RNA data and one for the pre-trimmed RNA data. The scripts can be found in the scripts folder. 

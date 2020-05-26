# Workflow to map metagenomic files onto Genomes/Bins/genes

## **Prepare genome files**

### This pipeline assumes that the complete paths of all the genome/bins/genes files in Fasta format are contained in a list file called genomes.txt
### To avoid possible errors keep the all the genome files and the scripts in the same folder;
### You can then generate the genomes.txt as following:
### If all the genome files are in the current folder and there are no other files
`ls -1 * > orig-genomes.txt`
### If all the genome files are in a folder called genomes and there are no other files
`ls -1 genomes/* > orig-genomes.txt`

### Rename genome files so that they end in "-contigs.fa"
### Script checks for *.fasta or *.fas or *.fna extensions and replaces it with -contigs.fa
### If none of these file extensions are found, it just appends -contigs.fa at the end of the file name.
`perl rename-genome-files.pl genomes.txt`


### After renaming the files, prepare the genomes.txt file so that it contains a list of the modified genome files

`ls -1 *.fa > genomes.txt`

## **Prepare "samples.txt" as indicated at http://merenlab.org/data/2017_Delmont_et_al_HBDs/**
```Example
sample    r1    r2
ION_36_05M    ERR599143_1.fastq.gz    ERR599143_2.fastq.gz
ION_38_05M    ERR599158_1.fastq.gz    ERR599158_2.fastq.gz
ANE_150_05M    ERR599170_1.fastq.gz    ERR599170_2.fastq.gz
``` 
This is a tab-delimited file conatining 3 columns:
1. sample Id
2. Fastq file containing the forward reads
3. fastq file containing the reverse reads

## **build bowtie2 databases for all the simplified genome files in genomes.txt
`./build-bowtie2-db.sh`


## **Recruit reads for each samples onto each of the genomes

`./map-reads-to-bowtie2DB.sh`

This will output sorted and indexed .bam files for each sample on each genome
# Workflow to map metagenomic files onto Genomes/Bins/genes

## Prepare genome files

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

## Prepare "samples.txt" as indicated at http://merenlab.org/data/2017_Delmont_et_al_HBDs/
### Example
### sample        r1      r2
### ION_36_05M    ERR599143_1.fastq.gz,ERR598966_1.fastq.gz       ERR599143_2.fastq.gz,ERR598966_2.fastq.gz
### ION_38_05M    ERR599158_1.fastq.gz,ERR599102_1.fastq.gz       ERR599158_2.fastq.gz,ERR599102_2.fastq.gz
### ANE_150_05M   ERR599170_1.fastq.gz    ERR599170_2.fastq.gz

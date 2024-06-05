> # Prerequisites/Preparation
## Programs installed
* Anvi'O - Anvi’o Tutorial: https://merenlab.org/data/tara-oceans-mags/ 
* illumina-utils library v1. . (Eren et al., 2013); iu-filter-quality-minoche: Minoche et al. (Minoche et al., 2011)
* MEGAHIT v1.2.9 (Li et al., 2014)
* prodigal by Hyatt et al (doi:10.1186/1471-2105-11-119) to identify open reading frames in your data
* Kaiju 1.9.0 - Kaiju tutorial: https://merenlab.org/2016/06/18/importing-taxonomy/
  Copyright 2015-2022 Peter Menzel, Anders Krogh
  License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
* Bowtie 2 version 2.3.5.1 by Ben Langmead (langmea@cs.jhu.edu, www.cs.jhu.edu/~langmea)
* samtools v1.10, using htslib 1.10.2 - https://github.com/samtools/samtools
* CONCOCT: Johannes Alneberg, Brynjar Smári Bjarnason, Ino de Bruijn, Melanie Schirmer,
  Joshua Quick, Umer Z Ijaz, Leo Lahti, Nicholas J Loman, Anders F Andersson &
  Christopher Quince. 2014. Binning metagenomic contigs by coverage and
  composition. Nature Methods, doi: 10.1038/nmeth.3103
* CheckM (Parks et al., 2015) 
* Anvi'o will annotate your database with the KEGG KOfam database, as described in
  Aramaki et al (doi:10.1093/bioinformatics/btz859) When you publish your
  findings, please do not forget to properly credit this work.
* Please remember that the data anvi'o uses for SCG taxonomy is a courtesy of The
  Genome Taxonomy Database (GTDB), an initiative to establish a standardised
  microbial taxonomy based on genome phylogeny, primarly funded by tax payers in
  Australia. Please don't forget to cite the original work, doi:10.1038/nbt.4229
  by Parks et al to explicitly mention the source of databases anvi'o relies upon
  to estimate genome level taxonomy. If you are not sure how it should look like in your methods sections, anvi'o developers will be happy to help you if you
  can't find any published example to get inspiration.
## Pre-prep
This workflow assumes that the raw reads are in a folder called raw_data. Before we start we need to generate two text files:
1. A tab-delimited file (samples.txt) to identify the sample tags for each and the paths to where the input files are located

```
sample	r1	r2
Hartz-ModK-HP-S14	concat_data/ModK-HP-S14-Meta_S41_R1.fastq.gz	concat_data/ModK-HP-S14-Meta_S41_R2.fastq.gz
Hartz-ModK-HP-S4	concat_data/ModK-HP-S4-Meta_S43_R1.fastq.gz	concat_data/ModK-HP-S4-Meta_S43_R2.fastq.gz
McNutts-ModK-SH-S16	concat_data/ModK-SH-S16-Meta_S44_R1.fastq.gz	concat_data/ModK-SH-S16-Meta_S44_R2.fastq.gz
```


2. A file (sets.txt) indicating the number of co-assembly categories of samples, i.e a set of group tags, for co-assembling the samples based on geographical similarity, or any other treatment etc; the sample sequence files have to be renamed to include the group tag as the first part of the file name. For example, following is a "sets" file from a dataset containing metaG samples from the Atlantic shelf and Bedford Basin, collected in Spring and Fall, from Open Ocean and Coastal locations
```
AZCF
AZCS
AZOF
AZOS
BB16
```
## Quality-filtering of raw reads
This step uses the illumina-utils program. In the first step, configuration files are generated for each sample specified in the "samples.txt" file, 
```
iu-gen-configs samples.txt
```
and subsequently, the script `qual-filter-reads-iu.sh` is used to apply the Minoche et al. (2011) filtering parameters.
```
bash qual-filter-reads-iu.sh
```
This will result in cleaned up, paired files for each sample ending in the Suffix *QUALITY_PASSED_R1.fastq and *QUALITY_PASSED_R2.fastq.

The contents of the script `qual-filter-reads-iu.sh` can be examined by using the `cat` command
```
(base) dhwani@vulcan:~/$ cat qual-filter-reads-iu.sh 
for sample in `awk '{print $1}' samples.txt`
do
    if [ "$sample" == "sample" ]; then continue; fi
    echo "iu-filter-quality-minoche $sample.ini --ignore-deflines"
    iu-filter-quality-minoche $sample.ini --ignore-deflines
done

```

## Co-assembling metagenomic sets
The samples will be grouped according to the groups mentioned in the "sets.txt" file and co-assembled using `megahit`. The rationale is that samples from a similar environment or similar treatment will have similar microbial communities and merging such samples increases the depth and coverage of sequencing. This step can be run using the script `assemble-MG-sets-megahit.sh`

```
bash assemble-MG-sets-megahit.sh
```
The contents of the script `assemble-MG-sets-megahit.sh` can be examined by using the `cat` command
```
(base) dhwani@vulcan:~/$ cat assemble-MG-sets-megahit.sh 
for SET in `cat sets.txt`
do
     R1Files=`ls -1 $SET*-QUALITY_PASSED_R1.fastq|awk -vORS=, '{print $1}'|sed 's/,$//g'`
     R2Files=`ls -1 $SET*-QUALITY_PASSED_R2.fastq|awk -vORS=, '{print $1}'|sed 's/,$//g'`
     echo $R1Files
     echo $R2Files

     echo "megahit -1 $R1Files -2 $R2Files --min-contig-len 1000 -o $SET-RAW-assembly --num-cpu-threads 40"
     megahit -1 $R1Files -2 $R2Files --min-contig-len 1000 -o $SET-RAW-assembly --num-cpu-threads 40
done
```

## Binning MAGs
This stage consists of many different steps, each of which will be described in the following sections. Briefly, first the contigs assembled from each co-assembly group, are converted to Anvi'O databases, after which each contig in each database is organized (in terms of genes/ORFs called) and annotated through a series of steps. Finally, the reads from all samples are mapped back onto the contigs and an Anvi'O profiles database is generated, which has information about the co-occurrence profiles of each of the contigs (based on the number of reads from each sample that map to the contigs)

### Generating anvi’o contigs databases for each metagenomic set
Running this script creates the Anvi'O databases from the contigs assembled from each co-assembly group
```
bash generate-contigs-database-anvio.sh
```
This script first reformats the contigs file to standardize the contig IDs etc and then generates the databases
You can examine the contents of the script using the `cat' command
```
(base) dhwani@vulcan:~/$ cat generate-contigs-database-anvio.sh 
for SET in `cat sets.txt`
do
    echo $SET-RAW-assembly/$SET-RAW.fa
    echo $SET.fa
    anvi-script-reformat-fasta $SET-RAW-assembly/$SET-RAW.fa --min-len 1000 --simplify-names -o $SET.fa
    anvi-gen-contigs-database -f $SET.fa -o $SET-CONTIGS.db -n $SET-MG
done
```

### Identifying single-copy core genes
The next step is identifying single-copy core genes which are supposed to be present in exactly one copy in almost all organisms in a given domain. Anvi'O annotates these single-copy core genes using a default set of hidden Markov models (HMMs) for these genes. The SCGs can be annotated in the contigs using the following script:
```
bash identify-single-copy-core-genes-anvio.sh
```

To look at the script use the `cat` command:
```
(base) dhwani@vulcan:~/$ cat identify-single-copy-core-genes-anvio.sh

for SET in `cat sets.txt`
do
    anvi-run-hmms -c $SET-CONTIGS.db --num-threads 40 --just-do-it
done
```
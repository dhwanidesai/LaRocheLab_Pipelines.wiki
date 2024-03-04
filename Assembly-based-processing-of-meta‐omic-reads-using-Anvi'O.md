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
1. A tab-delimited file to identify the sample tags for each and the paths to where the input files are located

```
sample	r1	r2
Hartz-ModK-HP-S14	concat_data/ModK-HP-S14-Meta_S41_R1.fastq.gz	concat_data/ModK-HP-S14-Meta_S41_R2.fastq.gz
Hartz-ModK-HP-S4	concat_data/ModK-HP-S4-Meta_S43_R1.fastq.gz	concat_data/ModK-HP-S4-Meta_S43_R2.fastq.gz
McNutts-ModK-SH-S16	concat_data/ModK-SH-S16-Meta_S44_R1.fastq.gz	concat_data/ModK-SH-S16-Meta_S44_R2.fastq.gz
```


2. A file indicating the number of co-assembly categories of samples, i.e a set of group tags, for co-assembling the samples based on geographical similarity, or any other treatment etc; the sample sequence files have to be renamed to include the group tag as the first part of the file name
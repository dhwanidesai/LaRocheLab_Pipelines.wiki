# Workflow for processing 16S/18S amplicon sequences

This workflow assumes that you have QIIME 2 (version 2019.7) installed in a conda environment and that you also have FASTQC and MultiQC installed in this environment.

This workflow also assumes that the input is raw paired-end MiSeq data in demultiplexed FASTQ format located within a folder called raw_data. The filenames are expected to look like this: 105CHE6WT_S325_L001_R1_001.fastq.gz, where each field separated by an _ character corresponds to:

1. The sample name (105CHE6WT)
2. The sample number on the run (S325)
3. The lane number (L001)
4. The read number (R1 for forward and R2 for reverse)
5. The set number (001)
Often you will need to re-name your files to match this syntax. However, QIIME 2 accepts many different formats so if your files are not already in this format (e.g. not demultiplexed) you would just need to use slightly different commands for importing your data.

## 1. First steps
### 1.1 Format metadata file
You can format the metadata file (which is in a compatible format to the QIIME 1 mapping files) in a spreadsheet and validate the format using a google spreadsheet plugin as described on the QIIME 2 website. The only required column is the sample id column, which should be first. All other columns should correspond to sample metadata. Below, we assume that your metadata filename has been assigned to a bash variable called "$METADATA".

This can be done like so (for example if your file is called metadata.txt and is found in the folder /home/user):

`METADATA="/home/user/metadata.txt"`

### 1.2 Set number of cores
Several commands throughout this workflow can run on multiple cores in parallel. How many cores to use in these cases will be saved to the NCORES variable defined below. We set this variable to 1 below, but you can change this to be however many cores you would like to use.

`NCORES=1`

### 1.3 Inspect read quality
Visualize sequence quality across raw reads. This is important as a sanity check that your reads are of reasonable quality and to determine how your reads should be trimmed in downstream steps. QIIME 2 comes with a plugin for visualizing read quality, which we will use at a later step. However, when dealing with raw reads the easiest method to use is a combination of FASTQC and MultiQC. Note that these tools are not packaged with QIIME 2 so you will need to install them separately.

This is an important step for identifying outlier samples with especially low quality, read sizes, read depth, and other metrics.

You can run FASTQC with this command (after creating the output directory).
```
mkdir fastqc_out`

fastqc -t $NCORES raw_data/*.fastq.gz -o fastqc_out
```

If you receive the error Value "FASTQ" invalid for option threads (number expected) (where "FASTQ" is an input filename) then make sure you have defined the NCORES variable correctly and re-run the command.

FASTQC generates a report for each individual file. To aggregate the summary files into a single report we can run MultiQC with these commands (including entering and leaving the FASTQC output directory):

```
cd fastqc_out

multiqc .

cd ..
```
The full report is found within multiqc_report.html in the FASTQC output directory. You can view this report in a web-browser on your local computer. The most important reason to visualize this report is to ensure that your samples are of high-quality (based largely on whether the per-base quality is >30 across most of the reads) and that there are no outlier samples.

### 1.4 Activate QIIME 2 conda environment
You should run the rest of the workflow in a conda environment, which makes sure the correct version of the Python packages required by QIIME 2 are being used. You can activate this conda environment with this command (you may need to swap in source for conda if you get an error):

`conda activate qiime2-2019.7`

### 1.5 Trim the primer sequences with cutadapt

Screen out reads that do not begin with primer sequence and remove primer sequence from reads using the cutadapt program (NOTE:- This is different than the cutadapt Qiime2 plugin mentioned on the Microbiome Helper Wiki - https://github.com/LangilleLab/microbiome_helper/wiki/Amplicon-SOP-v2-(qiime2-2019.7)#16-trim-primers-with-cutadapt). You can use the GNU::Parallel utility to parallelize this step. We will first make a directory to store the primer-trimmed sequences. The primers in the command below correspond to the 16S V6-V8 region (Bacteria-specific primer set). If you are using other primer sets, chose the correct set from the list below.

```
mkdir primer_trimmed_fastqs

parallel --link --jobs $NCORES 'cutadapt --pair-filter any --no-indels --discard-untrimmed -g ACGCGHNRAACCTTACC -G ACGGGCRGTGWGTRCAA -o primer_trimmed_fastqs/{1/} -p primer_trimmed_fastqs/{2/} {1} {2} > primer_trimmed_fastqs/{1/}_cutadapt_log.txt' ::: raw_data/*_R1_*.fastq.gz ::: raw_data/*_R2_*.fastq.gz
```

If using 16S V4/V5 primers, use these options in the above command:
> 
   -g GTGYCAGCMGCCGCGGTAA

   -G CCGYCAATTYMTTTRAGTTT
>
If using 16S V6/V8 Archaeal primers, use these options in the above command:
>
   -g TYAATYGGANTCAACRCC

   -G CRGTGWGTRCAAGGRGCA
>

If using 18S V4 primers, use these options in the above command:
>
   -g CYGCGGTAATTCCAGCTC

   -G AYGGTATCTRATCRTCTTYG
>
If using Fungal ITS2 primers, use these options in the above command:
>
   -g GTGAATCATCGAATCTTTGAA

   -G TCCTCCGCTTATTGATATGC
>


Finally, parse the cutadapt logfiles to generate a summary of the cutadapt run and remove the intermediate cutadapt logfiles:
```
parse_cutadapt_logs.py -i primer_trimmed_fastqs/*log.txt

rm primer_trimmed_fastqs/*log.txt
```

### 1.6 Stitch the forward and reverse primer-trimmed reads 
You can do the stitching here, or leave it for now and proceed with the unstitched reads. You can join them later with vsearch as part of the Deblur protocol.

Use pear to stitch together reads before importing:

`run_pear.pl -p 24 -o stitched_reads primer_trimmed_fastqs/*`

Remove discarded and unassembled files

`rm stitched_reads/*.discarded.fastq stitched_reads/*.unassembled.*`

### 1.7 Import primer trimmed FASTQs as QIIME2 artifact
To standardize QIIME 2 analyses and to keep track of provenance (i.e. a list of what commands were previously run to produce a file) a special format is used for all QIIME 2 input and output files called an "artifact" (with the extension QZA).

We use a manifest file containing a list and location of the primer trimmed files to import the sequences into Qiime as a Qiime2 artifact. To generate the manifest file we will use a script called `create_manifest_metadata_Q2.pl` as follows:

First create a text file containing a list of the input files and then run the script to generate a manifest file:

```
ls $PWD/stitched_reads/*.fastq > stitched_reads.list

create_manifest_metadata_Q2.pl --listfile stitched_reads.list --paired N --metadata N --prefix test
```

You can also use this script to create a manifest file for non-stitched reads

```
ls $PWD/primer_trimmed_fastqs/*.fastq.gz > primer_trimmed_fastqs.list

create_manifest_metadata_Q2.pl --paired Y --metadata N --listfile primer_trimmed_fastqs.list
```

Now you can import the sequences (either stitched or non-stitched) into Qiime2 and sotre it as an aritfact in a directory called reads_qza:

```
mkdir reads_qza

qiime tools import --type SampleData[JoinedSequencesWithQuality] --input-path test-manifest.csv --output-path reads_qza/reads_trimmed_joined.qza --input-format SingleEndFastqManifestPhred33
```

### 1.8 Summarize trimmed FASTQs
You can run the demux summarize command after trimming the reads to get a report of the number of reads per sample and quality distribution across the reads. This generates a more basic output compared to FASTQC/MultiQC, but is sufficient for this step.

`qiime demux summarize --i-data reads_qza/reads_trimmed.qza --o-visualization reads_qza/reads_trimmed_summary.qzv`
Note that we gave the output file above the extension .qzv since this a special type of artifact file - a visualization. You can look at the visualization by uploading the file to the QIIME2 view website and clicking on the Interactive Quality Plot tab at the top of the page

## 2. Denoising the reads into amplicon sequence variants
At this stage the main 2 pipelines you can use are based on either deblur or DADA2. Below we will describe the commands for running deblur. See here if you are interested in running DADA2.

### 2.1 Join paired-end reads
** unnecessary if already stitched with pear (vsearch loses a LOT of data)

Currently deblur doesn't support unjoined paired-end reads. Forward and reverse reads can be joined with VSEARCH as follows.

Note:-  that this command is more stringent than other approaches like PEAR when joining reads. If a low proportion of reads are joined at this step then one solution would be to export the data from QIIME2, run PEAR (see the run_pear.pl script that is part of this repository), and then re-import your data

`qiime vsearch join-pairs --i-demultiplexed-seqs reads_qza/reads_trimmed.qza --o-joined-sequences reads_qza/reads_trimmed_joined.qza --verbose --p-allowmergestagger`

### 2.2 Filter out low-quality reads
This command will filter out low-quality reads based on the default options.

`qiime quality-filter q-score-joined --i-demux reads_qza/reads_trimmed_joined.qza --o-filter-stats reads_qza/filt_stats.qza --o-filtered-sequences reads_qza/reads_trimmed_joined_filt.qza`

It is a good idea at this point just to verify that there haven't been any substantial losses of reads, before going through the whole ASV process, at either the joining or quality-filtering steps above:

`qiime demux summarize --i-data reads_qza/reads_trimmed_joined_filt.qza --o-visualization reads_qza/reads_trimmed_joined_filt_summary.qzv`

### 2.3 Running deblur

Run the deblur workflow to correct reads and get amplicon sequence variants (ASVs). Note that the below command will retain singletons, which would have been filtered out unless we set --p-min-reads 1, and is for 16S sequences only. 

For other amplicon regions, you can either use the denoise-other option in the command and specify a reference database of sequences to use for positive filtering (as in the below versions for 18S and ITS) or use DADA2 as described below (the former still being preferred due to speed considerations).

Note that you will need to trim all sequences to the same length with the --p-trim-length option if you get an error. In order to determine the correct length to trim down to, take a look at the summary visualization generated above in order to select a length to trim back to that maintains the largest/acceptable quantity of reads. Finally, input that length in the deblur option --p-trim-length in place of the place-holder "X" below and rerun the command. 

Note:- If are planning to use the data for annotating Chloroplast and Cyanobacterial sequences choose a trim length of around 380. 

```
qiime deblur denoise-16S --i-demultiplexed-seqs reads_qza/reads_trimmed_joined_filt.qza --p-trim-length X --p-sample-stats --p-jobs-to-start $NCORES --p-min-reads 1 --output-dir deblur_output
```

When running 18S and ITS data with deblur you will need to specify custom reference files. on our workstation these files are as follows:

For 18S:
`/home/larochelabdhwani1/databases/gb203_pr2_all_10_28_99p_clean.fasta`

For ITS:
`/home/larochelabdhwani1/databases/UNITE_sh_refs_qiime_ver8_99_s_all_02.02.2019.fasta`

For the 18S version (note the first command imports the deblur database and only needs to be run once on your system):

```
qiime tools import \
   --input-path /home/larochelabdhwani1/databases/gb203_pr2_all_10_28_99p_clean.fasta \
   --output-path /home/larochelabdhwani1/databases/gb203_pr2_all_10_28_99p_clean.qza \
   --type 'FeatureData[Sequence]'

qiime deblur denoise-other \
   --i-demultiplexed-seqs reads_qza/reads_trimmed_joined_filt.qza \
   --i-reference-seqs /home/larochelabdhwani1/databases/gb203_pr2_all_10_28_99p_clean.qza \
    --p-trim-length X \
   --p-sample-stats \
   --p-jobs-to-start $NCORES \
   --p-min-reads 1 \
   --output-dir deblur_output
```

For the ITS version (note the first command imports the deblur database and only needs to be run once on your system):

```
qiime tools import \
   --input-path /home/larochelabdhwani1/databases/UNITE_sh_refs_qiime_ver8_99_s_all_02.02.2019.fasta \
   --output-path /home/larochelabdhwani1/databases/UNITE_sh_refs_qiime_ver8_99_s_all_02.02.2019.qza \
   --type 'FeatureData[Sequence]'

qiime deblur denoise-other \
   --i-demultiplexed-seqs reads_qza/reads_trimmed_joined_filt.qza \
   --i-reference-seqs /home/larochelabdhwani1/databases/UNITE_sh_refs_qiime_ver8_99_s_all_02.02.2019.qza \
   --p-trim-length X \
   --p-sample-stats \
   --p-jobs-to-start $NCORES \
   --p-min-reads 1 \
   --output-dir deblur_output
```

## 3. Filtering resultant table

### 3.1 Summarize output table

Once a denoising pipeline has been run you can summarize the output table with the below command, which will create a visualization artifact for you to view. You should use this visualization to decide how to filter your table and also if you want to rarefy your data (which simplifies your analyses, but throws out data!) you can choose a cut-off based on this file.

`qiime feature-table summarize --i-table deblur_output/table.qza --o-visualization deblur_output/deblur_table_summary.qzv`

### 3.2 Filter out rare ASVs

Based on the above summary visualization you can choose a cut-off for how frequent a variant needs to be (and optionally how many samples need to have the variant) for it to be retained. One possible choice would be to remove all ASVs that have a frequency of less than 0.1% of the mean sample depth. This cut-off excludes ASVs that are likely due to MiSeq bleed-through between runs (reported by Illumina to be 0.1% of reads). To calculate this cut-off you would identify the mean sample depth in the above visualization, multiply it by 0.001, and round to the nearest integer.

Once you've determined how you would like to filter your table you can do so with this command (X is a placeholder for your choice):

`qiime feature-table filter-features --i-table deblur_output/table.qza --p-min-frequency X --p-min-samples 1 --o-filtered-table deblur_output/deblur_table_filt.qza`


Since the ASVs will be in a separate FASTA file you can exclude the low frequency ASVs from the sequence file with this command:

`qiime feature-table filter-seqs --i-data deblur_output/representative_sequences.qza --i-table deblur_output/deblur_table_filt.qza --o-filtered-data deblur_output/rep_seqs_filt.qza`

Finally, you can make a new summary of the filtered abundance table:

`qiime feature-table summarize --i-table deblur_output/deblur_table_filt.qza --o-visualization deblur_output/deblur_table_filt_summary.qzv`

### 3.3 Separate analysis of Chloroplast sequences using Phytoref
At this point, the ASV table can be sub-setted to include only the Chloroplast/Cyanobacterial sequences, which can be further annotated with more resolution using the phytoref database as [explained here](https://github.com/dhwanidesai/LaRocheLab_Pipelines/wiki/Cyanobacterial-Chloroplast-sequence-analysis)

## 4A. Build a quick de novo phylogenetic tree with FastTree

### 4A.1 Making multiple-sequence alignment

We'll need to make a multiple-sequence alignment of the ASVs before running FastTree. First, we'll make a folder for the output files. Then, We'll use MAFFT to make a de novo multiple-sequence alignment of the ASVs.
```
mkdir tree_out 
qiime alignment mafft --i-sequences deblur_output/rep_seqs_filt.qza --p-n-threads 4 --o-alignment tree_out/rep_seqs_filt_aligned.qza
```

### 4A.2 Filtering multiple-sequence alignment

Variable positions in the alignment need to be masked before FastTree is run, which can be done with this command:

`qiime alignment mask --i-alignment tree_out/rep_seqs_filt_aligned.qza --o-masked-alignment tree_out/rep_seqs_filt_aligned_masked.qza`

### 4A.3 Running FastTree

Finally FastTree can be run on this masked multiple-sequence alignment:
`qiime phylogeny fasttree --i-alignment tree_out/rep_seqs_filt_aligned_masked.qza --p-n-threads 4 --o-tree tree_out/rep_seqs_filt_aligned_masked_tree`

### 4A.4 Add root to tree

FastTree returns an unrooted tree. One basic way to add a root to a tree is to add it add it at the midpoint of the largest tip-to-tip distance in the tree, which is done with this command:

`qiime phylogeny midpoint-root --i-tree tree_out/rep_seqs_filt_aligned_masked_tree.qza --o-rooted-tree tree_out/rep_seqs_filt_aligned_masked_tree_rooted.qza`

### 4A.5 Re-name file
To keep this output filename consistent with the SOP you can simply make a copy of this output tree.

`cp tree_out/rep_seqs_final_aligned_masked_tree_rooted.qza asvs-tree.qza`


## 4B. Build tree with SEPP QIIME 2 plugin - placing sequences into a reference tree
SEPP is one method for placing short sequences into a reference phylogenetic tree. This is a useful way of determining a phylogenetic tree for your ASVs. For 16S data you can do this with q2-fragment-insertion using the below command:
```
qiime fragment-insertion sepp \
   --i-representative-sequences deblur_output/rep_seqs_final.qza \
   --o-tree asvs-tree.qza \
   --o-placements insertion-placements.qza \
   --p-threads $NCORES
```

You can specify custom reference files to place other amplicons, but the easiest approach for 18S and ITS data is to instead create a de novo tree as mentioned above.

## 5.  Generate rarefaction

ey quality control step is to plot rarefaction curves for all of your samples to determine if you performed sufficient sequencing. The below command will generate these plots (X is a placeholder for the maximum depth in your dataset, which you can determine by running the summarize command above).

```
qiime diversity alpha-rarefaction --i-table deblur_output/deblur_table_filt.qza \

--p-max-depth 30452 \

--p-steps 20 \

--i-phylogeny tree_out/rep_seqs_filt_aligned_masked_tree_rooted.qza \

--m-metadata-file metadata.txt \

--o-visualization rarefaction_curves.qzv
```

For some reason, the QIIME2 default in the above curves with the metadata file (which you can see in the visualization) is to not give you the option of seeing each sample's rarefaction curve individually (even though this is the default later on in stacked barplots!), only the "grouped" curves by each metadata type. As it can be quite important in data QC to see if you have inconsistent samples, we need to rerun the above command, but this time omitting the metadata file (use the same X for the maximum depth, as above.

## 6. Assign taxonomy

You can assign taxonomy to your ASVs using a Naive-Bayes approach implemented in the scikit learn Python library and the SILVA database. Note that we have trained classifiers for a few different amplicon regions already (which are available in the /home/shared/taxa_classifiers folder), but you will need to generate your own if your region of interest isn't there. The classifier filename below is for the V6/V8 B969F-BA1406R region. The regions that we have trained classifiers for are:

* Silva 16S Full Length - classifier_silva_132_99_16S_20.08.2019.qza
* Silva 16S V4/V5 region - classifier_silva_132_99_16S_V4.V5_515F_926R_20.08.2019.qza
* Silva 16S V6/V8 region targeting Archaea - classifier_silva_132_99_16S_V6.V8_A956F_A1401R_20.08.2019.qza
* Silva 16S V6/V8 region targeting Bacteria - classifier_silva_132_99_16S_V6.V8_B969F_BA1406R_20.08.2019.qza
* Silva 18S V4 region - classifier_silva_132_99_18S_V4_E572F_E1009R_20.08.2019.qza
* PhytoRef Chloroplast/Cyanobacteria Full Length - classifier_phytoref_full-length-q2-2019.7-011019.qza
* PhytoRef Chloroplast/Cyanobacteria V4/V5 region - classifier_phytoref_V4V5_515F_926R-q2-2019.7-011019.qza
* PhytoRef Chloroplast/Cyanobacteria V6/V8 region - classifier_phytoref_V6V8_B969F_BA1406R-q2-2019.7-011019.qza
* NifH Full Length - classifier_nifH-q2-2019.7-011019.qza

`qiime feature-classifier classify-sklearn --i-reads deblur_output/rep_seqs_filt.qza --i-classifier /home/larochelabdhwani1/databases/Qiime2_classifiers/ --p-n-jobs 4 --output-dir taxa`
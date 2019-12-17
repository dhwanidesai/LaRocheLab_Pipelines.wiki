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
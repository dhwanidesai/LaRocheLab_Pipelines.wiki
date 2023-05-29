This is a workflow for classifying nifH amplicon sequences processed though Qiime2, using phylogenetic tree placement in the tree published in Kapili and Dekas, 2021, _Bioinformatics_, https://doi.org/10.1093/bioinformatics/btab100. The ASV sequences are first aligned to the multiple alignment constructed in this paper and then placed into the tree using the program epa-ng. The taxonomy of the sequences placed in the tree is then assigned using the program gappa (see Pre-requisites section for more details on the  programs involved).

# Pre-requisites
The following programs need to be installed for using this workflow:
* epa-ng (https://github.com/Pbdas/epa-ng#usage)
* gappa (https://github.com/lczech/gappa)
* hmmer(version >= 3.1, http://hmmer.org/documentation.html)
* Emboss (https://emboss.sourceforge.net/download/)
* Perl (installed with BioPerl packages including Bio::SeqIO)
* Krona Tools toolkit (optional, for visualizing Krona Charts, https://github.com/marbl/Krona/wiki)

# Preparing the ASV sequences
The ASV sequences need to be aligned to the multiple sequence alignment of the Kapili tree. We use the program hmmalign from the hmmer package for doing this. We converted the reference alignment from Kapili and Dekas into a hidden Markov model (hmm). The query seuences (nifH amplicon ASVs will be aligned to this hmm.

To align the query sequences to the Reference alignment:

`
hmmalign --mapali ~/databases/kapili-data/kapili-ppit-reference-ali.fasta --dna -o query-alignedToRef-withRef.stockholm ~/databases/kapili-data/kapili-ref-seq.hmm ArcticGEOTRACES_nifH_dna-sequences.fasta
`

The output file query-alignedToRef-withRef.stockholm contains the original alignment of the Kapili tree and the query sequence aligned  to this alignment in the Stockholm format. This needs to be converted to fasta and then the query alignment needs to be extracted from this file.

To convert the stockholm format to fasta:

`
seqret -sequence query-alignedToRef-withRef.stockholm -sformat1 stockholm -outseq query-alignedToRef-withRef-aln.fasta -osformat2 fasta
`

Next, the query sequences aligned to the Reference alignment need to be extracted to a separate file. For this we first need to get the sequence IDs for the ASV in to a text file

`
grep ">" ArcticGEOTRACES_nifH_dna-sequences.fasta |sed -r 's/>//' > query-nifH-amplicon-ASV-ids.txt
`

Then we use the 'get-sequences-by-id.pl' Perl script (included in this repository) to extract the aligned query sequences as well as the aligned reference sequences to separate files
Extract the query sequence alignment:

`
get-sequences-by-id.pl --idfile query-nifH-amplicon-ASV-ids.txt --seqfile query-alignedToRef-withRef-aln.fasta --out query-alignedToRef-only-aln.fasta
`

Extract the Reference sequence alignment:

`get-sequences-by-id.pl --idfile ~/databases/kapili-data/kapili-refSeq-ids.txt --seqfile query-alignedToRef-withRef-aln.fasta --out RefSeq-alignedToHMM-aln.fasta

`

# Placing the query sequences into the Kapili and Dekas phylogenetic tree

Now we use the epa-ng program to place the query sequences in the Kapili and Dekas reference tree.
First make a directory to store the placement results:

`
mkdir ArcticGeotraces-nifH-placement
`

Then run epa-ng:

`
epa-ng --tree ~/databases/kapili-data/kapili-ppit-reference-tree-bifurcating.tre --ref-msa RefSeq-alignedToHMM-aln.fasta --query query-alignedToRef-only-aln.fasta --model ~/databases/kapili-data/kapiliReftree.raxml.bestModel --baseball-heur --filter-max 1 -T 20 --preserve-rooting on -w ArcticGeotraces-nifH-placement
`

NOTE:- In case you get a "aborted (core dumped)" message on running epa-ng, it might be becasue the output folder that you specified with -w argument already exists and is non-empty. In that case you can re-run the epa-ng command with the --redo option.

//NOTE:- epa-ng crashes with "segmentation fault (core dumped)":
The reason could be that there are too many query sequences. In this case you could use the following script to break up your input ...//


# Assigning taxonomy to the placed sequences using gappa

The next step is to assign the taxonomy to the placed sequences using Gappa:

`
gappa examine assign --jplace-path ArcticGeotraces-nifH-placement/epa_result.jplace --taxon-file ~/databases/kapili-data/kapili-ppit-reference-taxonomy-forGappa-edited.txt --ranks-string "phylum|class|order|family|genus|species" --krona --per-query-results --best-hit --file-prefix nifhQuery-gappaClassification --resolve-missing-paths --verbose --log-file logfile.txt --out-dir nifHQuery_classification
`

This will create output files in the folder called nifHQuery-classification. The output file *per_query.tsv will have the 6-level classification of each ASV placed in the tree.

NOTE:- Again, in case you get a "aborted (core dumped)" message on running gappa, it might be becasue the output folder that you specified already exists and is non-empty. In that case you can re-run the gappa command with the --allow-file-overwriting option.

# Convert taxonomy results to Krona charts for visualization

The gappa classification can be converted to HTML Krona charts for and interactive visualization of the relative percentages of each level of taxonomy in the query sequences

`
ktImportText nifHQuery_classification/nifhQuery-gappaClassificationkrona.profile -o nifHQuery-gappaClassification-KronaChart.html
`

The resulting HTML file can be interactively viewed in a browser (e.g google-chrome)

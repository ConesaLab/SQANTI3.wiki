SQANTI3 is the newest version of the SQANTI tool ([publication](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5848618/)) 
that merges features from SQANTI, ([code repository](https://github.com/ConesaLab/SQANTI)) and 
SQANTI2 ([code repository](https://github.com/Magdoll/SQANTI2)), together with new additions. 
SQANTI3 will continue as an integrated development aiming to  providing you the best characterization 
possible for your new long read-defined transcriptome. 

SQANTI3 is the first module of the [Functional IsoTranscriptomics (FIT)](https://tappas.org/) 
framework, that also includes IsoAnnot and tappAS.

New features implemented in SQANTI3 not available in previous versions are:
* Short-reads processing pipeline included. Now, providing directly your short-read data (FASTA/FASTQ format), SQANTI3 will:
    * Map them against the genome to identify SJ and calculate their coverage.
    * Calculate the "ratio_TSS" value for each isoform of your transcriptome.
    * If pair-end data is provided, isoform expression will be computed using kallisto.
* New subcategories for FSM: Reference match, Alternative 3' UTR, Alternative 5' UTR and Alternative 5' and 3' UTRs.
* IsoAnnotLite bugs fixed.
* IsoAnnotLite implemented to generate tappAS compatible GFF3 files. GFF3 output may incorporate functional annotation labels for model species supported by tappAS.
* CAGE peak definitions: CAGE peak will only be associated to a transcript when located upstream of the transcription start sites. This option requires CAGE peak data.
* Updated `bite` definition and ISM subcategories `5prime_fragment` and `3prime_fragment`. 
* Accepts several short Reads expression files at the same time or as an expression matrix.
* New plots:
    *  Saturation curves (number of transcripts detected as a function of the sequencing depth)
    *  Distance to CAGE (if any).
    *  Reference transcript redundance (number of FSM and ISM with the same reference transcript match)
* Installation provided as a Conda yml environment file
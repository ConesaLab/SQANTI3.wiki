## Table of contents:

* <a href="#output">SQANTI3 QC output</a>

    * <a href="#main">Main output</a>

    * <a href="#transcriptome">Transcriptome files</a>

    * <a href="#report">Report</a>

    * <a href="#supplementary">Supplementary output</a>

* <a href="#classifcols">Glossary of classification file columns </a>

* <a href="#junctioncols">Glossary of junction file columns </a>


__________________________________

<a name="output"/>

## SQANTI3 QC output

As a result of [running SQANTI3 QC](https://github.com/ConesaLab/SQANTI3/wiki/Running-SQANTI3-Quality-Control), the tool will create a series of output files in the specified directory (`--dir` or `-d` flag in the QC script), all of which will be named using the supplied prefix (`--output` or `-o` flag in the QC script). Given that SQANTI3 also runs several other tools internally (e.g. STAR, kallisto, GMST...), a series of subfolders will also appear in the output directory. 

The [example/SQANTI3_QC_output](https://github.com/ConesaLab/SQANTI3/tree/master/example/SQANTI3_QC_output) subfolder in the SQANTI3 main directory contains an updated example of what the output of SQ3 QC looks like:

[[https://github.com/aarzalluz/figures_public/blob/master/SQANTI3/example_output_SQ3-QC.png]]

This is the result of [running SQANTI3 QC on example data](https://github.com/ConesaLab/SQANTI3/wiki/Tutorial:-running-SQANTI3-on-an-example-dataset), i.e. a subset of the UHR dataset. A more detailed explanation of the different output files included below.

<a name="main"/>

### Main output: classification and junction files



<a name="transcriptome"/>

### Transcriptome files: fasta, GTF and GFF files



<a name="report"/>

### SQANTI QC report

The PDF file shows all the figures drawn using R script [SQANTI3_report.R](https://github.com/ConesaLab/SQANTI3/blob/tree/master/utilities/SQANTI3_report.R), taking the `UHR_chr22_classification.txt` and `UHR_chr22_junctions.txt` of the same folder as input. Around 150 plots are generated in the PDF report. We know that this number might seem huge, so we implemented the `--report` argument with four options: `pdf`, `html`, `both` and `skip`. This means that the report can be created also as an interactive HTML document 

If you know R well, fell free to modify the R script to add new figures! We will be constantly adding new figures as well, so check out <a href="#Updates">the updates section</a> 


<a name="supplementary"/>

### Supplementary output


<a name="classifcols"/>

## Glossary of classification file columns (`classification.txt`)

The output `_classification.txt` has the following fields:

1. `isoform`: the isoform ID. Usually in `PB.X.Y` format.
2. `chrom`: chromosome.
3. `strand`: strand.
4. `length`: isoform length.
5. `exons`: number of exons.
6. `structural_category`: one of the categories ["full-splice_match", "incomplete-splice_match", "novel_in_catalog", "novel_not_in_catalog", "genic", "antisense", "fusion", "intergenic", "genic_intron"]
7. `associated_gene`: the reference gene name.
8. `associated_transcript`: the reference transcript name.
9. `ref_length`: reference transcript length.
10. `ref_exons`: reference transcript number of exons.
11. `diff_to_TSS`: distance of query isoform 5' start to reference transcript start end. Negative value means query starts downstream of reference.
12. `diff_to_TTS`: distance of query isoform 3' end to reference annotated end site. Negative value means query ends upstream of reference.
13. `diff_to_gene_TSS`: distance of query isoform 5' start to the closest start end of *any* transcripts of the matching gene. This field is different from `diff_to_TSS` since it's looking at all annotated starts of a gene. Negative value means query starts downstream of reference.
14. `diff_to_gene_TTS`: distance of query isoform 3' end to the closest end of *any* transcripts of the matching gene. Negative value means query ends upstream of reference.
15. `subcategory`: additional splicing categorization, separated by semi-colons. Categories include: `mono-exon`, `multi-exon`. Intron rentention is marked with `intron_retention`. 
16. `RTS_stage`: TRUE if one of the junctions could be a RT switching artifact.
17. `all_canonical`: TRUE if all junctions have canonical splice sites.
18. `min_sample_cov`: sample with minimum coverage.
19. `min_cov`: minimum junction coverage based on short read STAR junction output file. NA if no short read given.
20. `min_cov_pos`: the junction that had the fewest coverage. NA if no short read data given.
21. `sd_cov`: standard deviation of junction coverage counts from short read data. NA if no short read data given.
22. `FL` or `FL.<sample>`: FL count associated with this isoform per sample if `--fl_count` is provided, otherwise NA.
23. `n_indels`: total number of indels based on alignment.
24. `n_indels_junc`: number of junctions in this isoform that have alignment indels near the junction site (indicating potentially unreliable junctions).
25. `bite`: TRUE if contains at least one "bite" positive SJ.
26. `iso_exp`: short read expression for this isoform if `--expression` is provided, otherwise NA.
27. `gene_exp`: short read expression for the gene associated with this isoform (summing over all isoforms) if `--expression` is provided, otherwise NA.
28. `ratio_exp`: ratio of `iso_exp` to `gene_exp` if `--expression` is provided, otherwise NA.
29. `FSM_class`: This feature classifies the transcript according to the expression of other isoforms in the gene to which the transcript belongs. Transcripts belonging to genes that only express one isoform are classified as A. Transcripts belonging to genes that express more than one isoform but none is a FSM are classified as B. Transcripts belonging to genes which express more than one isoform and other isoforms and at least one is a FSM are classified as C.
30. `coding`: Coding potential capacity according to GeneMarkS-T. It can take values of "coding" or "non_coding"
31. `ORF_length`: predicted ORF length.
32. `CDS_length`: predicted CDS length. It does include the stop codon. 
33. `CDS_start`: CDS start.
34. `CDS_end`: CDS end.
35. `CDS_genomic_start`: genomic coordinate of the CDS start. If on - strand, this coord will be greater than the end.
36. `CDS_genomic_end`: genomic coordinate of the CDS end. If on - strand, this coord will be smaller than the start.
37. `predicted_NMD`: TRUE if there's a predicted ORF and CDS ends at least 50bp before the last junction; FALSE if otherwise. NA if non-coding.
38. `perc_A_downstreamTTS`: percent of genomic "A"s in the downstream 20 bp window. If this number if high (say > 0.8), the 3' end site of this isoform is probably not reliable.
39. `seq_A_downstream_TTS`: sequence of the downstream 20 bp window.
40. `dist_to_CAGE_peak`: distance to closest TSS based on CAGE Peak data. Negative means upstream of TSS and positive means downstream of TSS. Strand-specific. SQANTI3 only searches for nearby CAGE Peaks within 10000 bp of the PacBio transcript start site. Will be `NA` if none are found within 10000 bp.
41. `within_CAGE_peak`: TRUE if the transcript start site is within a CAGE Peak. 
42. `dist_to_polyA_site`: distance to the closest polyA site.
43. `within_polyA_site`: TRUE if the transcript start site is within a polyA site.
44. `polyA_motif`: if `--polyA_motif_list` is given, shows the top ranking polyA motif found within 50 bp upstream of end.
45. `polyA_dist`: if `--polyA_motif_list` is given, shows the location of the  last base of the hexamer. Position 0 is the putative poly(A) site. This distance is hence always negative because it is upstream. 
46. `polyA_motif_found`: TRUE if a polyA motif given via `--polyA_motif_list` is detected in the 3'end of the transcript.  
47. `ORF_seq`: Predicted ORF sequence. These sequences are also stored in the `*_corrected.faa` file.
48. `ratio_TSS`: Using Short-Read data, we measure the mean coverage of the 100bp upstream and downstream a reported TSS. Then we calculate the ratio *coverage inside isoform + 0.01/ coverage outside isoform + 0.01*. If several SR samples are provided, `ratio_TSS` will represent the maximum value of the ratios across the samples. This means that if an isoform have a `ratio_TSS` greater than 1 it is more likely that its TSS is true. Meanwhile, if the `ratio_TSS` is close or lower than 1, the SR coverage is similar inside and outside the isoform, something that we wouldn't expect if the TSS was true.


<a name="junctioncols"/>

## Glossary of junction file columns (`junctions.txt`)

THe `.junctions.txt` file shows every junction for every PB isoform. NOTE because of this the *same* junction might appear multiple times if they are shared by multiple PB isoforms. 

1. `isoform`: Isoform ID.
2. `junction_number`: The i-th junction of the isoform.
3. `chrom`: Chromosome.
4. `strand`: Strand.
5. `genomic_start_coord`: Start of the junction (1-based), note that if on - strand, this would be the junction acceptor site instead.
6. `genomic_end_coord`: End of the junction (1-based), note that if on - strand, this would be the junction donor site instead.
7. `transcript_coord`: Currently not implemented. Ignore.
8. `junction_category`: `known` if the (donor-acceptor) combination is annotated in the GTF file, `novel` otherwise. Note that it is possible to have a `novel` junction even though both the donor and acceptor site are known, since the combination might be novel.
9. `start_site_category`: `known` if the junction start site is annotated. If on - strand, this is actually the donor site.
10. `end_site_category`: `known` if the junction end site is annotated. If on - strand, this is actually the acceptor site.
11. `diff_to_Ref_start_site`: distance to closest annotated junction start site. If on - strand, this is actually the donor site.
12. `diff_to_Ref_end_site`: distance to closest annotated junction end site. If on - strand, this is actually the acceptor site.
13. `bite_junction`: Applies only to novel splice junctions. If the novel intron partially overlaps annotated exons the bite value is TRUE, otherwise it is FALSE.
14. `splice_site`: Splice motif.
15. `RTS_junction`: TRUE if junction is predicted to a template switching artifact.
16. `indel_near_junct`: TRUE if there is alignment indel error near the junction site, indicating potential junction incorrectness.
17. `sample_with_cov`: If `--coverage` (short read junction coverage info) is provided, shows the number of samples (cov files) that have uniquely mapped short read that support this junction.
18. `total_coverage_unique/multi`: Total number of uniquely or multi-mapped short read support from all samples that cover this junction.


* <a href="#Running">Running SQANTI3 Quality Control</a>
    * <a href="#cage">Incorporating CAGE peak data</a>
    * <a href="#polya">Incorporating polyA site data or polyA motif list</a>
    * <a href="#flcount">Single or Multi-Sample FL Count Plotting</a>
    * <a href="#exp">Short Read Expression</a>


<a name="Running"/>

## Running SQANTI3 Quality Control (please read completely specially when planning to use tappAS for downstream analysis)

Before starting any SQANTI3 run, remember that you need to activate the SQANTI3 environment and add `cDNA_Cupcake/sequence` to `$PYTHONPATH`.

```
$ source activate SQANTI3.env
(SQANTI3.env)-bash-4.1$ export PYTHONPATH=$PYTHONPATH:<path_to>/cDNA_Cupcake/sequence/
```

#### Minimum Input to SQANTI3 QC

This are the minimal files that you will need to run SQANTI3:


*   **Long read-defined transcriptome**. It can be obtained from any of the available Third Generation Sequencing techonologies like Iso-Seq (PacBio) or Nanopore. SQANTI3 accepts it in several formats such as FASTA, FASTQ and GTF (using `--gtf` option). If you provide the sequences of your transcripts, a mapping step will be performed initially with *minimap2*. It is strongly recommended to collapse sequences into unique transcripts *BEFORE* running SQANTI3 using [cDNA_Cupcake](https://github.com/Magdoll/cDNA_Cupcake/wiki/Cupcake-ToFU:-supporting-scripts-for-Iso-Seq-after-clustering-step#collapse) or [TAMA](https://github.com/GenomeRIK/tama/wiki).

*   **Reference annotation** in GTF format. This file will be taken as reference to describe the degree of novelty of each transcript. Some examples of reference transcriptomes can be, for example, [GENCODE](https://www.gencodegenes.org/releases/current.html) or [CHESS](http://ccb.jhu.edu/chess/).

*   **Reference genome**, in FASTA format. For example hg38. *Make sure your annotation GTF is based on the correct ref genome version!* Please check that the chromosome/scaffolds names are the same in the reference annotation and the reference genome.

#### Optional inputs:

* CAGE Peak data (from FANTOM5). In SQANTI2, it was provided a version of [CAGE Peak for hg38 genome](https://github.com/Magdoll/images_public/blob/master/SQANTI2_support_data/hg38.cage_peak_phase1and2combined_coord.bed.gz) which was originally from [FANTOM5](http://fantom.gsc.riken.jp/5/datafiles/latest/extra/CAGE_peaks/). Now, we recommend to use data from [refTSS](http://reftss.clst.riken.jp/reftss/Main_Page). Files can be found in their webpage. However, we have uploaded some versions of it at the `data/ref_TSS_annotation` folder and we will try to keep them updated for new genome releases.

* [Intropolis](https://github.com/nellore/intropolis/blob/master/README.md) Junction BED file. In previous versions of SQANTI, it was provided a version of [Intropolis for hg38 genome, modified into STAR junction format](https://github.com/Magdoll/images_public/tree/master/SQANTI2_support_data) which is still valid.

* polyA motif list. A ranked  list of polyA motifs to find upstream of the 3' end site. See [human polyA list](https://raw.githubusercontent.com/Magdoll/images_public/master/SQANTI2_support_data/human.polyA.list.txt) for an example. We have included a list of motifs that can be used for mouse and human data at the `data/polyA_motifs/` folder. Please, if you know which are the most likely polyA motifs for other type of organism/clade, we would highly appreciate if you let us know.

* FL count information. See <a href="#flcount">FL count section</a> to include Iso-Seq FL count information for each isoform.

* Short read expression. See <a href="#exp">Short Read Expression section</a> to include short read expression (RSEM or Kallisto output files or a user-defined expression matrix).

* Short read files. Now it is possible to feed SQANTI3 with your matching RNA-Seq data (FASTA/FASTQ files) through the `--short_reads` argument. It will run STAR and kallisto for you to calculate automatically the coverage of the SJ, the isoform expression and also the `ratio_TSS`, a metric that quantifies the differences of mean coverage 100bp upstream and downstread the reported TSS. If you are going to activate this option, please be aware that it will need enough memory and processing resources for mapping and quantifying.

* Short read BAMs. If you want to use your favorite mapper for SJ detection, you provide the coverage information through `-c` argument. However, to calculate `ratio_TSS`, we need some information about how your SR mapped against the genome. We will be able to calculate it if you input through the `--SR_bam` option your BAM files. 

* tappAS-annotation file. A GFF3 file which contains functional annotations of a reference transcriptome (e.g. Ensembl) at the isoform level. When `--isoAnnotLite` option is activated and a gff3 tappAS-like is provided, SQANTI3 will run internally [isoAnnot Lite](https://isoannot.tappas.org/isoannot-lite/). You can find some of them in this [repository](http://app.tappas.org/resources/downloads/gffs/). For more information about tappAS functionalities visit its [webpage](https://app.tappas.org/).


#### Running SQANTI3 Quality Control script

The script usage is:

```
python sqanti3_qc.py [-h] [--min_ref_len MIN_REF_LEN] [--force_id_ignore]
                     [--aligner_choice {minimap2,deSALT,gmap}]
                     [--cage_peak CAGE_PEAK]
                     [--polyA_motif_list POLYA_MOTIF_LIST]
                     [--polyA_peak POLYA_PEAK] [--phyloP_bed PHYLOP_BED]
                     [--skipORF] [--is_fusion] [-g] [-e EXPRESSION]
                     [-x GMAP_INDEX] [-t CPUS] [-n CHUNKS] [-o OUTPUT]
                     [-d DIR] [-c COVERAGE] [-s SITES] [-w WINDOW]
                     [--genename] [-fl FL_COUNT] [-v] [--report {pdf, html, both, skip}]
                     [--saturation] [--isoAnnotLite] [--gff3 GFF3] 
                     [--short_reads] [--SR_bam]
                     isoforms annotation genome

```

If you don't feel like running the ORF prediction part, use `--skipORF`. Just know that all your transcripts will be annotated as non-coding.
If you have short read data, you can run STAR to get the junction file (usually called `SJ.out.tab`, see [STAR manual](https://github.com/alexdobin/STAR/blob/master/doc/STARmanual.pdf)) and supply it to SQANTI3 as is. If you have several samples, it is recommended to provide them as separated `*SJ.out.tab` files.

By way of example, the following command was used to run SQANTI3 with th `example` data. The input files are a subdivision of the [Melanoma Cancer Cell Line IsoSeq Data](https://github.com/PacificBiosciences/DevNet/wiki/Melanoma--Cancer-Cell-Line-Iso-Seq-Data) that corresponds just to those polished sequences that map to chromosome 13. 

```
python sqanti3_qc.py --gtf input.gtf \
                     gencode.v35.annotation.gtf \
                     hg38.fa \
                     --cage_peak hg38.cage_peaks.chr13.bed --polyA_motif_list  polyA.list \
                     --expression rsemQuantification.chr13.isoforms.results \
                     --fl_count input.abundances.txt \
                     -c star.SJ.out.tab \
                     --isoAnnotLite --gff3 tappAS.input.gff3
                     
```


It is *highly recommended* that you run SQANTI3 using an input GFF3/GTF (adding the `--gtf` option in front) instead of input fasta/fastq.

You can obtain the input GFF3/GTF using [Cupcake collapse](https://github.com/Magdoll/cDNA_Cupcake/wiki/Cupcake:-supporting-scripts-for-Iso-Seq-after-clustering-step#collapse)

There are two options related to parallelization. The first is `-t` (`--cpus`) that designates the number of CPUs used by the aliger. 
If your input is GTF (using `--gtf` option), the `-t` option has no effect.
The second is `-n` (`--chunks`) that chunks the input (GTF or fasta) into chunks and run SQANTI3 in parallel before combining them. 
Note that if you have `-t 30 -n 10`, then each chunk gets (30/10=3) CPUs.



### SQANTI3 Quality Control Output


You can look at the [example_out](https://github.com/ConesaLab/SQANTI3/tree/master/example/example_out) subfolder for a sample output. The PDF file shows all the figures drawn using R script [SQANTI3_report.R](https://github.com/ConesaLab/SQANTI3/blob/tree/master/utilities/SQANTI3_report.R), taking the `melanoma_chr13_classification.txt` and `melanoma_chr13_junctions.txt` of the same folder as input. If you know R well, you are free to modify the R script to add new figures! We will be constantly adding new figures as well, so check out <a href="#Updates">the updates section</a> 

Detailed explanation of `_classification.txt` and `_junctions.txt` <a href="#explain">below</a>.


<a name="cage"/>

### Incorporating CAGE peak data

CAGE peak data must be provided in BED file format where:
- column 1 is chromosome (chr1, chr2...)
- column 2 is 0-based start coordinate
- column 3 is 1-based end coordinate
- column 5 is strand information 

For human and mouse, you can download [refTSS](http://reftss.clst.riken.jp/reftss/Main_Page) BED files.

Provide the CAGE peak BED file with the `--cage_peak` parameter in `sqanti3_qc.py`.

Distance to the closest CAGE peak signal is the `dist_peak` and `within_peak` columns in the output `.classification.txt` file. 
See [here](https://github.com/ConesaLab/SQANTI3#classification-output-explanation) for more info.


<a name="polya"/>

### Incorporating polyA site data or polyA motif list


PolyA site data must be provided in BED file format where:
- column 1 is chromosome (chr1, chr2...)
- column 2 is 0-based start coordinate
- column 3 is 1-based end coordinate
- column 5 is strand information 

For human, mouse, and worm, you can download the [Atlas BED files](https://polyasite.unibas.ch/atlas#2).

Note however that the chromosomes in the BED files are missing the "chr" prefix!  
You can modify the downloaded bed file as shown below:

```
sed -i 's/^/chr/' atlas.clusters.2.0.GRCh38.96.bed
```
 
Provide the PolyA site BED file with the `--polyA_peak` parameter in `sqanti3_qc.py`.

Distance to the closest PolyA site is the `dist_to_polya_site` and `within_polya_site` columns in the output `.classification.txt` file. 
See [here](https://github.com/ConesaLab/SQANTI3#classification-output-explanation) for more info.


In addition, you can also provide a polyA motif list in the form of a text file. 
For example, the common polyA motifs for human are shown [here](https://github.com/ConesaLab/SQANTI3/blob/master/example/polyA.list)

Provide the PolyA site BED file with the `--polyA_motif_list` parameter in `sqanti3_qc.py`.

Distance to the closest PolyA site is the `polyA_motif` and `polyA_dist` columns in the output `.classification.txt` file. 
See [here](https://github.com/ConesaLab/SQANTI3#classification-output-explanation) for more info.



<a name="flcount"/>

### Single or Multi-Sample FL Count Plotting

`sqanti3_qc.py` supports single or multi-sample FL counts from PacBio Iso-Seq pipeline. There are three acceptable formats.

#### Single Sample FL Count

A single sample FL Count file is automatically produced by the Iso-Seq With Mapping pipeline in [SMRTLink/SMRTAnalysis](https://www.pacb.com/products-and-services/analytical-software/) with the following format:

```
#
# -----------------
# Field explanation
# -----------------
# count_fl: Number of associated FL reads
# norm_fl: count_fl / total number of FL reads, mapped or unmapped
# Total Number of FL reads: 1065
#
pbid    count_fl        norm_fl
PB.1.1  2       1.8779e-03
PB.1.2  6       5.6338e-03
PB.1.3  3       2.8169e-03
PB.2.1  3       2.8169e-03
PB.3.1  2       1.8779e-03
PB.4.1  8       7.5117e-03

```


#### Multi Sample Chained FL Count

A multi-sample FL Count file produced by the [chain_samples.py](https://github.com/Magdoll/cDNA_Cupcake/wiki/Cupcake-ToFU:-supporting-scripts-for-Iso-Seq-after-clustering-step#chain) script in Cupcake will have the following format:

| superPBID | sample1 | sample2 | 
| --------- | ------- | ------- |
| PB.1.2 | 3 | NA |
| PB.2.1 | 2 | NA |
| PB.3.1 | 2 | 2 |
| PB.3.2 | 5 | 3 |
| PB.3.3 | 5 | 2 | 

This is a tab-delimited file.


#### Multi Sample Demux FL Count

A multi-sample Demux FL Count file produced by the [demux_isoseq_with_genome.py](https://github.com/Magdoll/cDNA_Cupcake/wiki/Tutorial:-Demultiplexing-SMRT-Link-Iso-Seq-Jobs) script in Cupcake will have the following format:

```
id,sample1,sample2
PB.1.1,3,10
PB.1.2,0,11
PB.1.3,4,4
```

This is a comma-delimited file.


#### SQANTI3 output of FL Count information

For each sample provided through the `--fl_count` option, `sqanti3_qc.py` will create a column in the `_classification.txt` output file that is `FL.<sample>`. Note that this is the raw FL count provided. The sum of all the FL reads accross the samples associated to one transcript will be recorded in th `FL` column of the `_classification.txt` output file.

When plotted, the script [SQANTI3_report.R](ConesaLab/SQANTI3/blob/tree/master/utilities/SQANTI3_report.R) will convert the FL counts to TPM using the formula:

```
                           raw FL count for PB.X.Y in sample1
FL_TPM(PB.X.Y,sample1) = ------------------------------------- x 10^6
                               total FL count in sample1
```

Two additional columns, `FL_TPM.<sample>` and `FL_TPM.<sample>_log10` will be added and output to a new classification file with the suffix `_classification_TPM.txt`. Please, do not mix up `_classification_TPM.txt`  and `_classification.txt` files. The one used in subsequent scripts (filtering, future isoAnnot, etc.) will be the `_classification.txt` one. 


<a name="exp"/>

### Short Read Expression

Use `--expression` to optionally provide short read expression data. Two formats are supported if you input one file per sample. In any case, you can provide several expression data files as a chain of comma-separated paths or by providing a directory were ONLY expression data is present. If more than one file is provided, `iso_exp` column will represent the average expression value accross all the files.

There is also the possibility of using as input an expression matrix, as a tab-separated file, in which each transcript will be a row and each sample/replicate a column. Transcript idientifiers must be the same than the ones described in the *Long read-defined transcriptome* used as input and the name for that column must be `ID`. The rest of the column names in the header should be the sample/replicate identifier.

#### Kallisto Expression Input

Kallisto expression files have the format:

```
target_id   length  eff_length  est_counts  tpm
PB.1.1  1730    1447.8  0   0
PB.1.3  1958    1675.8  0   0
PB.2.1  213 54.454  0   0
PB.2.2  352 126.515 0   0
PB.3.1  153 40.3918 0   0
PB.4.1  1660    1377.8  0   0
PB.5.1  2767    2484.8  0   0
```

#### RSEM Expression Input

RSEM expression files have the format:

```
transcript_id   gene_id length  effective_length        expected_count  TPM     FPKM    IsoPct  posterior_mean_count    posterior_standard
_deviation_of_count     pme_TPM pme_FPKM        IsoPct_from_pme_TPM     TPM_ci_lower_bound      TPM_ci_upper_bound      FPKM_ci_lower_boun
d       FPKM_ci_upper_bound
PB.1.1  PB.1    1516    1369.11 8.00    0.05    0.22    100.00  8.00    0.00    0.06    0.25    100.00  0.0233365       0.0984532       0.
0981584 0.413561
PB.10.1 PB.10   1101    954.11  0.00    0.00    0.00    0.00    0.00    0.00    0.01    0.04    100.00  4.80946e-08     0.0283585       2.
01809e-07       0.11905
PB.100.1        PB.100  979     832.11  0.00    0.00    0.00    0.00    6.62    6.60    0.08    0.35    4.00    3.51054e-06     0.241555 1.47313e-05      1.01397
PB.100.2        PB.100  226     81.11   20.18   2.26    9.47    100.00  16.84   5.20    1.99    8.36    96.00   0.559201        3.45703 2.
34572   14.5141
```

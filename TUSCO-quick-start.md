# TUSCO Quick Start (SQANTI3 QC)

## What it is
**TUSCO (Transcriptome Universal Single-isoform COntrol)** benchmarks your transcriptome reconstruction against curated single-isoform genes and produces an **HTML report** with summary metrics and IGV-like gene plots.

---

## Prerequisites
- Provide your isoforms as a transcript **GTF** via `--isoforms` for best plots.  
  - If you start from FASTA/FASTQ, SQANTI3 will generate a corrected GTF internally and use it for TUSCO.
- Ensure `--report` is **not skipped** (TUSCO runs alongside the main SQANTI3 report).

---

## Run
```bash
python sqanti3_qc.py \
  --isoforms your_transcripts.gtf \
  --refGTF reference.gtf \
  --refFasta genome.fasta \
  --tusco human|mouse \
  --report html \
  -o <prefix> -d <outdir>
```

---

## Outputs
- `<outdir>/<prefix>_TUSCO_report.html` — HTML benchmarking report  
- `<outdir>/logs/tusco_report.log` — Rscript log  
- `<outdir>/igv_plots/` — one PNG per gene with Gviz tracks  

---

## Reference Data (bundled)
- `src/utilities/report_qc/tusco_human.gtf` **and** `tusco_human.tsv`  
- `src/utilities/report_qc/tusco_mouse.gtf` **and** `tusco_mouse.tsv`  
- Current gene counts: **human = 50**, **mouse = 32**  
- Species-to-assembly mapping for plots:  
  - human → `hg38`  
  - mouse → `mm10`

---

## How the `--tusco` flag works
- Values: `human` or `mouse`.  
- The report loader **prefers GTF** (better for plots) and **falls back to TSV**:  
  - Checks `src/utilities/report_qc/tusco_<species>.gtf` first, otherwise uses `tusco_<species>.tsv`.
- **Important:** When using tissue-specific panels, **update both files** for the target species (the `.gtf` **and** the `.tsv`) so the fallback file never points to an outdated panel.

> The report is optional; failures do not stop the QC pipeline (check the log).

---

## Using tissue-specific TUSCO sets
Tissue-specific TUSCO references are available at <https://tusco.uv.es> for human and mouse.

Replace the bundled **pair** for your species **in sync**:  
- Human: `src/utilities/report_qc/tusco_human.gtf` **and** `src/utilities/report_qc/tusco_human.tsv`  
- Mouse: `src/utilities/report_qc/tusco_mouse.gtf` **and** `src/utilities/report_qc/tusco_mouse.tsv`
> Then run with `--tusco human|mouse`.

---

## What the report computes
- **Metrics:** Sensitivity, Non-redundant Precision, Redundant Precision, Positive Detection Rate, False Discovery Rate, False Detection Rate, Redundancy.  
- **Categories:**  
  - **TP:** reference match or qualifying mono-exon FSM  
  - **PTP:** FSM/ISM not counted as RM  
  - **FP:** NIC/NNC/genic/antisense/fusion/intergenic within TUSCO set  
  - **FN:** TUSCO genes with no detected transcript  
- **Visuals:**  
  - Per-gene plots with sample transcripts colored by SQANTI3 structural category  
  - Optional overlay of the TUSCO reference (if GTF provided)

---

## Advanced (custom datasets)
- **Other species:**  
  Code changes are required to accept a new `--tusco` value and define its genome assembly for Gviz.  
  - **Workaround:** rename your file pair to `tusco_human.gtf` and `tusco_human.tsv` and run with `--tusco human`.
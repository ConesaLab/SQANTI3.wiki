### TUSCO quick start (SQANTI3 QC)

- **What it is**: TUSCO (Transcriptome Universal Single-isoform COntrol) benchmarks your reconstruction against curated single-isoform genes and produces an HTML report.

- **Prerequisites**:
  - Provide your isoforms as a transcript GTF via `--isoforms`. The TUSCO report expects a GTF file.
  - Ensure `--report` is not `skip` (TUSCO runs together with the main SQANTI3 report).

- **Run**:

```bash
python sqanti3_qc.py \
  --isoforms your_transcripts.gtf \
  --refGTF reference.gtf \
  --refFasta genome.fasta \
  --tusco human|mouse \
  --report html \
  -o <prefix> -d <outdir>
```

- **Outputs**:
  - `<outdir>/<prefix>_TUSCO_report.html`
  - `<outdir>/logs/tusco_report.log`
  - `<outdir>/igv_plots/` with per-gene tracks

- **Reference data** (bundled):
  - `src/utilities/report_qc/tusco_human.gtf`
  - `src/utilities/report_qc/tusco_mouse.gtf`
  - Current gene counts: **human 50**, **mouse 32**
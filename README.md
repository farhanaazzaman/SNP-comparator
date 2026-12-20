# SNP Comparator

A simple Python command-line tool for comparing a reference DNA sequence against a query sequence in FASTA format to detect single-nucleotide polymorphisms (SNPs), classify substitutions biologically, compute summary metrics, and export a structured CSV report.

Built with **zero external dependencies** (Python standard library only) as a modular bioinformatics utility following my Java `DNASequence` analysis project.

---

## Features

- **FASTA Parsing:** Reads single-sequence `.fasta` files, skips `>` header lines, ignores blank lines/whitespace, and normalizes bases to uppercase.
- **Input Validation:** Verifies non-empty sequences and rejects invalid characters (with optional support for ambiguous `N` bases).
- **SNP Detection:** Performs 1-based positional comparison to identify single-base mismatches between reference and query sequences.
- **Biological Classification:** Labels every variant as a:
  - **Transition** (purine ↔ purine: `A ↔ G`, or pyrimidine ↔ pyrimidine: `C ↔ T`)
  - **Transversion** (purine ↔ pyrimidine)
  - **Ambiguous** (positions containing `N`)
- **Summary Metrics:** Prints total SNP count, SNP density (per 100 bp / per kb), and transition-to-transversion (`Ti/Tv`) ratio (safely handling zero-transversion cases).
- **CSV Export:** Writes all detected variants to a spreadsheet-friendly CSV file (`position,ref,alt,mutation_type`).

---

## Project Structure

```text
snp-comparator/
├── snp_comparator.py      # Main CLI script with modular parsing & analysis functions
├── sample_ref.fasta       # Example baseline reference DNA sequence
├── sample_query.fasta     # Example sample/query DNA sequence
└── README.md


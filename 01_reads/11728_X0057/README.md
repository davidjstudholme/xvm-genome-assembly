# Illumina delivery 11728_X0057

[Study isolate and SRA table](../../README.md#input-reads) · [FASTQ checksum inventory](fastq_checksums.tsv) · [Source file fingerprints](sources.sha256)

The sample sheet, MultiQC report and Krona dataset list agree on six labels. Five match the repository's isolates by NCPPB number. The sixth is a control. The match is by identifier only and does not establish file identity with an SRA download.

| Delivery label | Collection record or role |
| --- | --- |
| `11728_NCPPB_2005_S92` | NCPPB 2005 |
| `11728_NCPPB_2251_S93` | NCPPB 2251 |
| `11728_NCPPB_4379_S94` | NCPPB 4379 |
| `11728_NCPPB_4381_S95` | NCPPB 4381 |
| `11728_NCPPB_4395_S96` | NCPPB 4395 |
| `11728_Negative_S97` | Negative control, outside the five-isolate cohort |

## What the checksums establish

The inventory transcribes `11728.sha256sum` and `11728_X0057_001_fastp.sha256`. Each lists 12 distinct compressed FASTQ filenames, one R1 and one R2 for each label. The 24 entries describe two file stages for the same six samples. The FASTQ files were unavailable for checksum verification. The presence of a fastp manifest does not establish which files were deposited or used for subsequent analyses.

The source fingerprints cover the eight distinct supplied files, including the two original manifests. The duplicate copies of the Krona report and fastp manifest were byte-identical to their respective originals. The source files remain external to this directory.

## Report provenance

- `11728_X0057_sequencing_qc.html` is the MultiQC report. The supplied `citations.txt` lists MultiQC 1.26, FastQC 0.12.1, FastQ Screen 0.16.0 and BLAST 2.11.0+.
- `11728_X0057_krona.html` contains six datasets. The accompanying `krona_citation.txt` records KronaTools 2.7.1 (ktImportBLAST).
- `project_options.sh` is a configuration record. It does not establish which options were executed.

The label “Negative” records the intended control role. No conclusion about control performance or sample purity follows from these metadata alone.

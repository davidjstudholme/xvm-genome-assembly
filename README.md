# Alternative genome assemblies of Xanthomonas vasicola pv. musacearum

Long-read consensus assembly and short-read polishing for five NCPPB isolates of the banana wilt pathogen. This workflow complements the [Hybracter cohort](https://github.com/davidjstudholme/assembling-bacterial-genomes/tree/main/PRJNA1280879-musacearum) associated with [PRJNA1280879](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1280879); sequence equivalence remains untested.

## Input reads

| Isolate | Illumina | Nanopore |
|---|---|---|
| NCPPB 2005 | [SRR34103842](https://www.ncbi.nlm.nih.gov/sra/SRR34103842) | [SRR34105450](https://www.ncbi.nlm.nih.gov/sra/SRR34105450) |
| NCPPB 2251 | [SRR34103841](https://www.ncbi.nlm.nih.gov/sra/SRR34103841) | [SRR34105449](https://www.ncbi.nlm.nih.gov/sra/SRR34105449) |
| NCPPB 4379 | [SRR34103838](https://www.ncbi.nlm.nih.gov/sra/SRR34103838) | [SRR34105446](https://www.ncbi.nlm.nih.gov/sra/SRR34105446) |
| NCPPB 4381 | [SRR34103839](https://www.ncbi.nlm.nih.gov/sra/SRR34103839) | [SRR34105447](https://www.ncbi.nlm.nih.gov/sra/SRR34105447) |
| NCPPB 4395 | [SRR34103840](https://www.ncbi.nlm.nih.gov/sra/SRR34103840) | [SRR34105448](https://www.ncbi.nlm.nih.gov/sra/SRR34105448) |

Source: [read retrieval commands](01_reads/commands.txt).

The [11728_X0057 Illumina delivery record](01_reads/11728_X0057/) links these five isolates to the facility sample labels and documents the separate negative control. Its [checksum inventory](01_reads/11728_X0057/fastq_checksums.tsv) covers both original and fastp-labelled files. The supplied hashes have not been checked against FASTQ contents.

## Workflow

| Stage | Commands |
|---|---|
| Read retrieval | [01_reads](01_reads/commands.txt) |
| Illumina trimming | [02_illumina_trimmed](02_illumina_trimmed/commands.txt) |
| Nanopore filtering | [03_ont_trimmed](03_ont_trimmed/commands.txt) |
| Alternative long-read assemblies | [04_long-read_assemblies](04_long-read_assemblies/commands.sh) |
| Trycycler clustering, reconciliation and consensus | [05_trycycler](05_trycycler/commands.sh) |
| Polypolish and Pypolca | [06_polishing](06_polishing/commands.sh) |

The recorded workflow includes manual contig removal. Treat commands as historical records, not an unattended pipeline; inspect paths and removal commands before rerunning. Large inputs may be absent. Retained clusters are not automatically validated chromosomes or plasmids.

## Related research resources

See the [central bacterial genome assembly catalogue](https://github.com/davidjstudholme/assembling-bacterial-genomes) for assembly provenance, public accession reconciliation and selection evidence, and its [companion repository index](https://github.com/davidjstudholme/assembling-bacterial-genomes/blob/main/RELATED_REPOSITORIES.md). Shared strains or projects do not establish sequence identity between assembly versions.

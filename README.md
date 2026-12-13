# Alternative genome assemblies of Xanthomonas vasicola pv. musacearum

Long-read consensus assembly and short-read polishing for five NCPPB isolates of the banana wilt pathogen. This workflow complements the [Hybracter cohort](https://github.com/davidjstudholme/assembling-bacterial-genomes/tree/main/PRJNA1280879-musacearum) associated with [PRJNA1280879](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1280879); sequence equivalence remains untested.

## Why these five isolates?

All five were included in [Wasukira et al. (2012), Table 1](https://doi.org/10.3390/genes3030361). That study used the name *Xanthomonas campestris* pv. *musacearum* (Xcm) for the organism now called *X. vasicola* pv. *musacearum* (Xvm). The panel includes both original sub-lineages and the original draft reference, NCPPB 4381. This makes it possible to revisit published observations in the same named strains.

| NCPPB | Collection locality and year | Historical run as published | Sub-lineage |
|---|---|---|---|
| 2005 | Ethiopia, 1967 | SRR489154.7 | I |
| 2251 | Ethiopia, 1969 | SRR494492.2 | I |
| 4379 | Kayunga, Uganda, 2007 | SRR494484.2 | II |
| 4381 | Luwero, Uganda, 2007 | SRR020203.3 | II |
| 4395 | Muleba, Tanzania, 2007 | SRR494490.2 | II |

The runs below are from the newer sequencing project. Matching collection numbers link the records but do not establish that the DNA stocks were identical.

## Research questions for the new assemblies

These are proposed comparisons. The historical observations have yet to be tested here.

1. **Do the apparent losses in Figure 4 have different boundaries?** In 2012, short-read coverage suggested that NCPPB 2005 lacked 11 genes in a phage-related region and NCPPB 4395 lacked at least 17 relative to NCPPB 4381 (scaffold GG699410.1). A five-strain figure showing the region between conserved flanks would distinguish a shared gap from overlapping losses with different endpoints. Mark unresolved joins explicitly. Distinct boundaries would support independent changes, though establishing the direction of change requires wider sampling.
2. **How much variation was invisible in 2012?** Only 2,908,042 of 4,782,144 reference bases passed the original filters across all 14 isolates. The study reported 86 SNPs separating the two groups. Start with the same five strains in both generations of data. Report agreement at comparable sites separately from variation in newly resolved sequence. Reducing the panel from 14 to five can itself increase the callable fraction. The [published SNP supplement](https://pmc.ncbi.nlm.nih.gov/articles/instance/3902798/bin/genes-03-00361-s001.pdf) is the source for a future site-by-site audit.
3. **Which apparent differences depend on assembly method?** [Wasukira et al. (2014), Figure 2](https://doi.org/10.3390/pathogens3010211) explicitly discuss gaps caused by incomplete assemblies in comparisons with pv. *vasculorum*. For each isolate, record whether Trycycler and Hybracter agree on chromosome structure and any additional replicons. Flag differences associated with discarded contigs and retain an unresolved category where read evidence is ambiguous. Agreement from the same input reads is a consistency check, not independent replication.

### Limits of the panel

[Nakato et al. (2021)](https://pmc.ncbi.nlm.nih.gov/articles/PMC7984043/) identified four further clades in Ethiopia. These five genomes can anchor comparisons of the original two groups but cannot represent all known Xvm diversity. NCPPB 2005 was the only enset isolate in the 2012 panel. Its differences from the Ethiopian banana isolate NCPPB 2251 cannot establish host adaptation. The [2011 study of banana-associated Group 1 xanthomonads](https://pmc.ncbi.nlm.nih.gov/articles/PMC3927605/) also illustrates why host of isolation alone cannot define Xvm membership.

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

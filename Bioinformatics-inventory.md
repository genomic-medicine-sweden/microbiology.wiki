# Bioinformatics pipeline inventory
Done in November 2026

### Gothenburg
| Pipeline | Description | Note | Clinical/Research |
|---|---|---|---|
|nf-core/taxprofiler| Shotgun metagenomics | In use | Both |
|HICCOP| HIV typing | In use | Clinical |

### Linköping
| Pipeline | Description | Note | Clinical/Research |
|---|---|---|---|
|Bacterial_WGS_typing| Species ID, MLST, spa-type, gene detection, SNP analysis, TB Resistance (WHO) and lineage, *M. abscessus* and *M. avium* complex resistance (in house) | In routine use | Clinical|
|nf-core/taxprofiler| Shotgun metagenomics taxonomic profiling | In routine use | Clinical |
|metaAMR-Plus| Long-read metagenomics AMR detection, plasmid and virulence factor identification and taxonomic profiling, with results in an interactive HTML report | Nextflow pipeline implemented at Clinical Genomics | Research |
|JASEN/Bonsai/MIMOSA| Bacterial typing and resistance detection + visualisation | In testing | Research |
|SARS-CoV-2_pangolin| SARS-CoV-2 typing (in house) | Archived and replaced by upload to Gensam | Clinical |

### Lund
| Pipeline | Description | Note | Clinical/Research |
|---|---|---|---|
|cmd-job/cgviz|Bacterial epityping and virulence/amr detection|In house analysis system that is being phased out|Clinical|
|sarscov2-pipe/sc2reporter|Sars-CoV-2 typing and visualisation|In house|Clinical|
|jasen/bonsai| Microbial WGS epityping and resistance gene detection and visualisation| In clinical routine for TB, streptococcus, spyogenes. Validating ecoli and mrsa | Clinical|
|trana/eyrie|16S metagenomics|16S validation with Sanger|Clinical|
|virpipa/virtitta|HCV typing and resistance marker detection| In routine |Clinical|

### Stockholm
| Pipeline | Description | Note | Clinical/Research |
|---|---|---|---|
|microSALT| Microbial WGS epityping and resistance detection | Planned to be replaced with JASEN (Q3 2027) | Both |
|1928 Diagnostics|Detailed epidemiological profiling| | Surveillance |
|nf-core/taxprofiler| Shotgun metagenomics | | Both |
|MUTANT|Sars-CoV-2 typing |Wrapper on GMS-Artic|Clinical|
|Time pipeline| Determining time of HIV infection||Research|
|TRANA|16S metagenomics|In production for some sample types|Clinical|

### Umeå
| Pipeline | Description | Note | Clinical/Research |
|---|---|---|---|
|JASEN|MRSA typing|in validation|clinical|

### Uppsala
| Pipeline | Description | Note | Clinical/Research |
|---|---|---|---|
|Geneious_SARS-CoV-2|SARS-CoV-2 typing (in house)|in routine|Both|
|Geneious_metabarcoding|Species identification from 16S and ITS (in house)|16S in routine, validation pending for ITS|Both|
|Geneious_typing|Gene panel for typing of MRSA (in house)|in routine, nextflow version in development|Both|
|jasen|Bacterial WGS typing|validation pending for MRSA|Both|
|Twist ONT Viral Research panel|probe-based WGS|in house pre-processing + nf-core/taxprofiler|Research|
|nf-core/taxprofiler|Shotgun metagenomics|various purposes|Research|

### Örebro
| Pipeline | Description | Note | Clinical/Research |
|---|---|---|---|
|nf-core/taxprofiler|shotgun metagenomics|Implemented|Research|
|JASEN/Bonsai/MIMOSA|Bacterial typing and resistance detection + visualisation|Implemented|Research|
|TRANA|16S metagenomics|Implemented|Clinical|
|Ridom SeqSphere+|MRSA, MC|Implemented|Clinical|
|1928 Diagnostics|MRSA, VRE, C.Diff, Klebsiella|Implemented|Clinical|
|Sensityper on Galaxy|GC-typing|Implemented|Clinical|
|PubMLST/BIGSdb|MC|Implemented|Clinical|
|GMS Artic|SARS-CoV-2|Implemented|Clinical (not in use)|

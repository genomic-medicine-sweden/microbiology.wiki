# Hackathon, 4th May 2026 
**connected to a GMS-workshop 5th-6th May 2026**

Add your name to the topic you are interested in.
Add topics under Discussion and/or Coding 
Deadline 2026-04-23

Preliminary agenda: 
9:30-11:30   Discussion topics: 1) planning development of Jasen, 2) validation & standardisation
11:30-12:30  Lunch break
12:30-14:30  Hands-on session 1: 1) ITS implementation in Trana, 2) Metaval, 3) plasmid analysis in Jasen
14:30-15:00  Fika
15:00-17:00  Hands-on session 2: see Hands-on session 1



## Discussion topics
- Jasen: wishes/plans for the future (new species, undefined species track, nf-core compatible, plasmid detection) (KS,JB, IK)
- standardisation of QC - shape recommendations (KS)
- validation data for jasen (IK)
- Publication plans
  - Zenodo

## Coding/implementation/documentation topics
Jasen
- plasmid detection in Jasen (KS)

Trana
- ITS implementation in Trana (KS, AN, RJK, JB, IK)
  - KronaTools import for UNITE database
  - Include UNITE species hypotheses in emu db/TRANA output (IK)

Metaval
- Prepare a local genome database to include representative genome assembly for each taxid (need help).
- Include alignment in the [BLAST ouput](https://blast.ncbi.nlm.nih.gov/doc/blast-topics/resultformatoptions.html#example) (need help).
- Generate metromap (LAL).
- Modify `samplesheet.csv` to allow reads from multiple lanes and concatenate the read files (SST).
- Include mapping stats/spades to the MultiQC report
- Improve HTML report. 


## Historical Suggested topics:


General
- Report generation
- OpenOnDemand integration
- 

Jasen
- prioritise addition of new microorganism-specific workflows; how big/small should a pipeline be?
- should it be nf-core compatible?
- add plasmid detection ***
- add transposable element detection ***
- are there important issues that we can work on during hackathon?

Trana
- create a logo?
- make instructions for running a pipeline clearer
- help with integrating ITS analysis? ***
- are there important issues that we can work on during hackathon?

Viralrecon
- Add a new feature `lowfreq` to the pipeline

Metaval
- Generate metromap.
- Modify `samplesheet.csv` to allow reads from multiple lanes and concatenate the read files.
- Include mapping stats to the multiple report.
- Prepare a local genome database to include representative genome assembly for each taxid.
- Improve HTML report. 

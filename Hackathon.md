# Hackathon, 4th May 2026 
**connected to a GMS-workshop 5th-6th May 2026**

- Venue: Gävlegatan 68, L2:02 (2 stairs) [Map](https://maps.app.goo.gl/ZvTHof1cijysywAQA)
  - Go in, straight as far as possible, then right through the corridor, and then right again into the next "trapphus", then go up 2 stairs, and call e.g. Samuel to get in: 070-2073732.

## Notes from discussions during presentation on day 2 of the workshop
- Audience wants a maintenance plan, written documentation of how maintenance is done of the pipeline, for example what steps do you take when something breaks/goes wrong and how extensively and in what way does it need to be verified when something in the pipeline changes
- Validation guide, summarized from what the nodes do, describing what would be the minimal validation work needed to be done.
  - Global validation set (in-silico?): Adrian Egli (Switzerland) and Patiyan Andersson collecting and working with common datasets, could share them with GMS 
  - Clinical genomics already has a plan for IVDR, set a common way of working based on this
  - Centralise validation, so more specific validation on each site can be minimal
  - QC metrics need to be set with the type of sequencing in mind, therefore they could differ between the sites/hospitals and need to be adjusted locally.
  - Hard to validate wetlab and pipeline for smaller sites. Hence a want for a centralized validation of pipelines.
- More collaboration between users and bioinformaticians: maybe include a session with users during a hackathon and invite them to our meetings when we will be discussing topics that are reaching beyond bioinformatics.
- Need to have a discussion with Jens and Per (NGP) about implementing pipelines on NGP, who does which pipeline. Divide work among the bioinformatician. David hired for this bridge between NGP and bioinformaticians.
  - In the future, with guidelines on what works with NGP, we can develop more in line with those guidelines. As of now, the pipelines were developed before NGP.
- It could be great if there would be some kind of facility/position that would help users with NGP-related matters - running the pipelines, updating them, troubleshooting when it fails...

## Notes from the hackathon

Overview of the recent work on pipelines, challenges and future plans  
* Current status of the pipelines  
* Discussion points:
	* Jasen: add plasmid analysis, add general bacterial workflow (not species dependant), make it similar to nf-core
	* Metaval: how to reduce the database to bring down the run time? How to choose representative genomes for each organism?
	* Trana: implement ITS analysis  

Restructure meetings:
* Keep reporting short
* Include a topic for discussion - emphasis on sharing experiences, collecting information from different sites, suggesting recomendations 
	* 16S interpretation
	* Automation (collect data from the lab, report result to clinicians/LIS)
	* Mock communities and test/validation data
	* QC tresholds and recommended tresholds for different workflows
	* Validation of pipelines; pipeline specific - share knowledge, collect info, create recommendations

Hands-on sessions after lunch:
2 groups: Trana (edited the Unite database to be used for ITS analysis), Metaval (made a plan for future work)

Positive feedback, could be recurring event connected to GMS-mikro workshop


## Preliminary agenda:   
9:30-11:30   Discussion topics: 1) planning development of Jasen, 2) validation & standardisation, 3) strategy for representative, genomes database for metagenomics, review a list of bioinformaticians attending different discussion groups
11:30-12:30  Lunch break  
12:30-14:30  Hands-on session 1: 1) ITS implementation in Trana, 2) Metaval, 3) plasmid analysis in Jasen  
14:30-15:00  Fika  
15:00-17:00  Hands-on session 2: see Hands-on session 1

It would be great if everyone could do a bit of pre-reading on their topics of interest. If we come prepared with a few thoughts in advance, we can spend less time on the basics and more time actually building together! If you find any cool articles or documentation, feel free to add them here or drop them in the Slack chat so we're all on the same page! :)

## Discussion topics

Add your name to the topic you are interested in.
Add topics under Discussion and/or Coding 
Deadline 2026-04-23

- Jasen: wishes/plans for the future (new species, undefined species track, nf-core compatible, plasmid detection) (KS,JB, IK)
- standardisation of QC - shape recommendations (KS)
- validation data for jasen (IK)
- Publication plans
  - Zenodo
- Approaches for lab analysis automation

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
- Include mapping stats to the multiQC report.
- Prepare a local genome database to include representative genome assembly for each taxid.
- Improve HTML report. 

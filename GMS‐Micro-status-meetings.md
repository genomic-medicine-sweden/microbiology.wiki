# 2026-12-10

## Agenda/Topics

## Legal
IVDR-workshop/presentation next year.

Discussion regarding licences. Everyone affected will read. Will discuss more next meeting.

## NGP
New Bonsai version using data directly from HCI
Reference groups - next year
Bioinformatic guide - sending it out now

## Pipelines
Jasen requirements - What species are in clinical practice but not yet in JASEN?
...

## Mimosa publication accepted 
https://academic.oup.com/bioinformatics/advance-article/doi/10.1093/bioinformatics/btag896/9137550

# 2026-11-26

## Agenda/Topics

SUP
deadline tomorrow. Final Decision after December 8 but before Christmas. 

Reference group for Bonsai and MIMOSA
No invitations sent out yet.

IVDR:
- Is there an initiative to prepare for/work with IVDR in GMS, with focus on bioinformatic tools?
- How are different nodes preparing for it? Tips about good sources: clear description of what and hoe to do it, seminars?

Annick will check with Anders L regarding Stockholms work.
(An early paper that can be helpful as basic reading https://www.degruyterbrill.com/document/doi/10.1515/cclm-2022-0278/html )


Licenses for Jasen databases
- Have there been discussions regarding having a shared license for e.g., pubMLST and making updates retrievable from NGP for all nodes?

Ryan is organising a GMS-user (for NGP).

Pipelines on NGP
Taxprofiler, MetaAMRplus and Trana will be installed/updated on NGP, no progress yet.


Conferences/Courses:
ECDC GenEpi-BioTrain - Virtual Training 31 - Clinical application of Illumina sequencing in diagnostic HIV drug-resistance testing. It will take place on Tuesdays 1 and 8 December 2026 from 09:00 to 12:30 (CET) (ECDC & Karolinska University Hospital)
Stockholm is leading this. Please register on https://learning.ecdc.europa.eu/course/view.php?id=1323

Nanopore days in Copenhagen in January: https://nanoporetech.com/about/events/nanopore-days/wymm-tournordics2027


# 2026-11-12

## Agenda/Topics

## git repo

hit maximum users - Mårten will follow up and prune. Every node sends a list of inactive users to Mårten.

### EMU database

Prepared for ITS integration. Setting up a bi-weekly series of meetings. Contact 16s-its-reference-group slack channel to be added. Directlink to the repo: https://github.com/genomic-medicine-sweden/16s-its-dbs

### Pipeline inventory
Almost finished

### NGP update
NGP-day 18/11 in Gothenburg. Bioinformatic User Guide on the way. David is helping out to install pipelines on NGP. 

 

# 2026-10-29

## Agenda/Topics

### EMU database

### Pipeline inventory

### Strategiska Utvecklings Projekt


# 2026-10-15

## Agenda/Topics

### Follow-up from Lund meeting

### EMU database

Stockholm will set up a repository to handle , e.g. missing species --> forces alignment to wrong species. Taxid evolution. (can handle "error corrections" to different versions of the "base EMU database" ). Anna will arrange the TRANA-reference-group-meeting.

Discussions regarding different ways to handle suggestions git issues, spreadsheet, slack. Forums to discuss.  

### Reference groups

First user reference group will be Jasen-Bonsai-Mimosa. Already exists a structure from the "share data on NGP"-SUP.

An invite will be sent out for NGP-reference group, will be two groups IT/network and bioinformatics. Contact David. For connection to NGP there is a list of local IT admins to contact.

### Documentation

General NGP-documentation is on the way. Reaching out to pipeline developers to NGP-installation.

### Strategiska Utvecklings Projekt

Under construction, important for the writing group to liase with bioinformaticians. 

### Pipeline maintenance (NGP)

For long term maintenance of pipelines on NGP there will be discussion with the GMS management to reserve money in the budget for this.

### Pipeline inventory (update)

### 

###



## Pipeline updates

### Jasen

### Bonsai

### Trana

### Taxprofiler

### Metaval

### ViralRecon

### MetaAMR-Plus




# 2026-10-01

## Agenda/Topics


### General Data Access SDK
Proposed toolkit to access HCP-storage. 


### Lund-meeting
Coming up.

### Reference groups
Under construction. Will be a mix of molecular biologist, bioinformaticians and MDs.



## Pipeline updates

### Jasen

Jasen 1.4.0 is ready to be tested with nanopore data (tested with Illumina data)

### Bonsai

Temporary solution before GDA can be applied.

### Trana

Version 1.1. released (including seqtype-parameter for faster run)

### Taxprofiler

Manuscript under revision - Deadline November, 29th.

Major release including deacon as the main host removal tool in two weeks.

### Metaval

### ViralRecon

### MetaAMR-Plus



# 2026-09-17

From last meeting
* Update on rewrite of Bonsai. Still not decided, will be more meetings. 

* Reference group - still planning

* flagship-project: All 7 GMC have now signed the agreement for sharing data. Analysis in JASEN on NGP started

## Agenda/Topics

TranaVy in Trana - thoughts? /Anna N
  Anna presented the output from TranaVy. Everyone is positive. Local modification will be possible (and needed).  ( https://github.com/kclinmicro/TranaVy )

* Start of a "yellow pages" of bioinformaticians in the SciLifeLabs general slack channel. More micro-bioinformaticians should sign up!

## Pipeline updates

### Jasen
* integrating with the new version of Bonsai. 
PR : adding a new organism. Annick will look at it

### Bonsai
v 3 released. (more stable, faster, etc)

### Mimosa
Released v 0.6.0 - full readthedocs now available.

### Trana
flag to run faster implemented (seqtype-parameter)

### Taxprofiler
Added decon instead of bowtie2 for human contamination. Not validated yet.
Looking at changing from Centrifuge to Centrifuger.

### Metaval
In a final stage before release. Planned released end of September


### ViralRecon
changing to ViralReco

### MetaAMR-Plus
Released

# 2026-09-03

## Agenda/Topics

No topics planned.

There were no updates regarding development and update of tools.

Update about setting up tools on NGP:
- Jens: rewrites of Bonsai would need to be extensive, it might be better to start from scratch to create something that will work on NGP. Looking into possible solutions at the moment.
- David: Reference group will work on suggestion how tools should be (re)written to be compatible with NGP; they would like to here more about user requirements from microbiology group to take this into consideration when building new solutions. Outcome will also be a reference material for other users outside microbiology area.
- Jan: update on flagship project; Jasen will run on NGP, running Bonsai and Mimosa locally in Örebro to get project going. Verify the results later (when tools are available) on NGP.
- Orchestrator is now containerised. Any region interested in using this solution can contact David.

## Pipeline updates

### Jasen

### Bonsai

### Mimosa

### Trana

### Taxprofiler

### Metaval

### ViralRecon

### MetaAMR-Plus




# 2026-08-20

## Agenda/Topics

National metagenomics meeting. Leila and Samuel will present.

Future presentations

* HCP capabilities
* AI driven development - short presentation and "workshop"/discussions.

Usage of HCP instead of MongoDB. 


ITS database UNITE and correction of wrong annotations



## Pipeline updates

### Jasen

### Bonsai

### Mimosa

### Trana

### Taxprofiler

### Metaval

### ViralRecon

### MetaAMR-Plus





# 2026-06-25

## Agenda/Topics

Presentation of the NGP orchestrator by David

Future presentations

ITS database UNITE and correction of wrong annotations



## Pipeline updates

### Jasen


### Bonsai


### Mimosa
Configurable Maps, support for pdf-reports. Working on minor code improvements atm. 
Application note


### Trana
- ITS database UNITE being tested and partly curated for wrong annotations.


### Taxprofiler


### Metaval


### ViralRecon
- Enterovirus typing PR under review


### MetaAMR-Plus






# 2026-06-11

## Agenda/Topics


Access to HCI via sjunet?


Summer-schedule for meetings?

New attendees

future presentations




## Pipeline updates

Jasen


Bonsai


Mimosa


Trana


Taxprofiler


Metaval
- Update into the latest nf-core template
- PR of the html report is ready for review
- Testing metaval for routine samples in Stockholm


ViralRecon


MetaAMR-Plus



# 2026-05-28

Mårten, Jens, Ryan, Paula, Markus, Anna, Isak, Katja, Abigayle, Jenny, David, Leila, Samuel, Annick, Jonas, Ida

## Agenda/Topics

Course 16S longread
1 juni och 5 juni (2 halvdagar)
https://learning.ecdc.europa.eu/enrol/index.php?id=1258

MetaAMRplus släppt officiellt på GMS-github. Some minor additions will be added (documentation etc)

Testdataset

https://epi2me.nanoporetech.com/dataindex/
(add links)

Hackathon
* Allt påbörjat håller på att följas upp.




## Pipeline updates

Jasen
Klebsiella runs but not in Bonsai (yet)
Bonsai

Mimosa


Trana
* Anna N: Added branch 8-its-an for ITS analysis, WIP.

Taxprofiler

* Manuscript to be submitted tomorrow.

Metaval

Viralrecon
* Anna N: Enterovirus typing PR pushed (needs additional push from Sarai, PR-creater), will be reviewed during June most probably.

Meta AMR
* MetaAMR-Plus is published on GMS GitHub: https://github.com/genomic-medicine-sweden/metaAMR-Plus


NGP integration
JASEN 1.3 håller på att installeras. 
Sätter upp struktur för orkestrator. David implementerar orkestratorn som följer prover genom JASEN-BONSAI-MIMOSA



# 2026-04-30

Mårten, Erika (+1), Katja, Samuel, Jonas, Johan, Lili, David, Anna, Leila, Sanna, Jens, Ida, Jenny, Ryan, Olivia

## **Hackathon**

Proposed agenda discussed. Will start with group discussion and possibly branch out. Implementations in afternoon.

Taxprofiler
Supposed to be submitted end of May to Microbial Genomics

Metaval
Adding a static report

Jasen
Release of v 1.3 maybe today - compatible with Bonsai 2.1.1
Variant calling now implemented for both Illumina and Nanopore. 

Bonsai
Working on v 3 relase. Version 2.1.1 is a patch to sync with Jasen (PRP) output. 


Trana
Make sure to have the latest version of Trana if you run the latest nextflow (26.04 - problems with config files.
Raw alignment scores report is under development
Stable release. 

Viral recon
Still working on some changes, nf-text

Meta-AMR: 
Updated tools. MultiQC issue fixed.

MIMOSA
New version 0.5 - changelog


# 2026-04-16

Mårten, Katja, Anna N, Ida K, Jens, Johan, Markus J, Ryan, Leila, Per, Samuel, Subazini, David, Jan, Abi

**Hackathon planning document** - contribute and discuss ideas on topics to cover: https://github.com/genomic-medicine-sweden/microbiology/wiki/Hackathon

Taxprofiler:
- New release out: 3 nanopore classifiers are now supported
- strict nextflow syntax 
- nf-tests for all profiles
- Working on the taxprofiler manuscript - deadline: end of April

Metaval:
- Ignored analysis for a list of phages (Lili)
- Updated the pipeline following the Nextflow strict syntax rules (Lili & Sofia)
- Working on generating a html report (Lili)
- Adding nf-test (Sofia)

JASEN:
- release 1.3 soon. 
- Clare variant calling

Bonsai:
- Status quo --> progress
- Working towards integration and compatibility of Bonsai for NGP
- patch for handling samtools

TRANA: 
- Unite database (ITS)
- Pre-production release v0.6.1
- New major release soon: v1.0.0, compatible with Eyrie 
- Installation of TRANA GridION - readme file (https://github.com/genomic-medicine-sweden/trana-setup-gridion)
- New metric (median aligned identity) based on raw alignments for each taxon against the taxon database (before EMU) **requires SAM files** (keep files)
- (Html report generation/new metric implement into TRANA/EMU?)

Viralrecon: 
- Primer-trimming (enterovirus) - Large PR incoming (goal to be completed by next meeting)

Meta-AMR: 
- Updated all tools and issues from latest update.

MIMOSA: 
- readthedocs improvements.

Other: 
- GMS Workshop in May. Sign up, last day is 2026-04-17.
- Hackathon agenda
- **Hackathon planning document** - contribute and discuss ideas on topics to cover: https://github.com/genomic-medicine-sweden/microbiology/wiki/Hackathon
(what to prioritise, who should work on them etc...)
- Slack - join the GMS microbiology channel

# 2026-04-02

Olivia, Katja, David, Markus, Ryan Jonas, Ida, Leila, aron, Jens, Subazini, Anna 

JASEN:

- Ongoing work on Kraken optimisation - High RAM usage when processing many samples is causing crashes. Requires  80-100 Gb RAM per node.  The optimisation will be introduced as an opt-in setting. 
- Version 1.3 expected within the next few week - module and database updates along with the Kraken optimisation

Bonsai:
- Adapting to new data formats, requiring some restructuring.
- Planning the next release. 
- Initial set-up on NGP, attempting to load real data but encountering problems with Bonsai refusing the import, no problems with the mock data. 

TRANA: 
- awaiting Review to merge dev into main -  Contains a substantial number of updates.

Taxprofiler: 


Metaval:


Viralrecon: 
- Continued work on primer trimming.

Meta-AMR: 
- Leila is testing it with nf-core tests, 

MIMOSA: 
- Adding a notifications module - new release expected in a couple of weeks.
- Instance set up on NGP and tested with test data. 


Other: 
- GMS Workshop in May.
- Hackathon planning document - contribute ideas on topics to cover: https://github.com/genomic-medicine-sweden/microbiology/wiki/Hackathon



# 2026-03-19

Ryan, Mårten, Leila, Sanna, Katja, Anna, Jonas, Samuel,
Jenny Jakobsson, Jens Werling, Erika Tång Hallbäck, Kekki Jan, Per Fahlberg

JASEN:
- Katja tested the latest version of Chewbbaca and created PR
- version is not reported in the output folder of Chewbbaca, created an issue

Bonsai:
- Marcus on vacation
- Ryan is dividing prp into two tools: a tool that does analysis (qc step), prp only for Bonsai
- don't pull the master branch, broken at the moment
- there was a meeting about installing Bonsai on NGP - schedule another meeting to report and discuss this further

TRANA:
- Frans had a problem with access to NGP to work on Trana installation as he is not employed anymore by Region Örebrö
- Ryan: version 1.0 coming soon

Taxprofiler:
- hackhaton last week
- preparing an erticle
- adding Centrifuger that can replace Centrifuge

Metaval:
- no big changes
- Lili will prioritise work on it

Viralrecon:
- Anna: use of dual primers is now possible

Meta-AMR
- Leila asking if someone has data that could be used for testing?

Other:
- Discussions how to get access to NGP without SITHS (Could BankID be a good solution? How to know who is employed at which institution?)
- Discussion about Galaxy: what is it, how it runs, how it would be possible to run it on NGP?
- Erika will include a question about attending the hackathon in the registration form for the GMS workshop, will soon send out official information 
- Katja will create a document on GitHub Microbiology site where we can collect ideas what to focus on at the hackathon


# 2026-03-05

Olivia, Anna, Jonas, Abigayle, Jenny, MArkus, Jan, Ryan, Leila, Lili, Carl, Samuel, Sofia

JASEN:
- Ryan released new version, 1.2.0, of JASEN last week. Everything seems to be working as it should.
- Jan has run the new version.
- There are 12 Klebsiella panel samples available for JASEN if someone is interested.

Bonsai:
- Markus Johansson has been working on it but haven’t had too much time as he has been working on other things.
- There will be a meeting 6/3 regarding Bonsai on the NGP.

TRANA
- Frans has had some issues accessing the NGP. Will try to solve that.
- Version 1 should be release soon by Ryan.

Taxprofiler:
- Sofia is preparering a manuscript for Taxprofiler.
- Hackathon next week.

Metaval
- Lili is debugging.
- The goal to release first version before the GMS workshop (beginning of May).
 
Viralrecon
- NF-core hackathon next week.

Meta-AMR:
- There were some issues with versioning of the tools but they are fixed.

Other:
- More space on GitHub? No news here.
- Galaxy on the NGP? They have not had time to discuss it.
- Mårten wants TRANA to do the alignment outside of EMU. Started an issue for that. This could shorten the running time. Minimap is taking 95% of the time. Ongoing discussion to see if this would speed up things.


# 2026-02-19
Sanna, Olivia, Anna, Abigyale, Ida, Katja, Leila, Mårten, Samel, Sofia, Jonas, Ryan, Markus

JASEN: 
- Chewbacca to allow for names longer then 30 bp, schema does not work anymore. 3.4.0 should work, keep that in 1.2 version of jasen. 
- Should the short reads be filtered? should not be to many reads for the assembly. It should be within the pipeline. Ida suggested she can implement it. 
- Klebsiella change the schema before it is implemented on the NGP. 
- Can the 1.2 be done before 1 March? Probably. 
- Klebsiella 1.2.1 in a near future. Need testing to know if it is easy to change species when using nanopore data. Illumina should not be a problem. 
- Missmatch between medaka file and fly file in nextflow. Need to be debugged. 

Bonsai: 
- Trying to get things ready 

TRANA:
- Almost installed in the ngp 

Eyrie:
- Software that validates the samples you have, output useful figures for your own validation 

Taxprofiler:
- New patch release this monday, working on nanopore classifiers. 

Metaval:
- Bug testing

Viralrecon:
- HIV resistance testing, merged
- Enterovirus on hold, working with cutadapt, considering using fastp. 

Meta-AMR:
- Tested with new data. Fix multiqc report

Others: 
- Still need more space for github
- Galaxy dont know if we can put 
- Permanent storage for example kraken2. Block storage. 
- Hackaton aim to start 9:30 monday 4th may.  

# 2026-02-05

Ryan, Leila, Markus, Katja, Sanna, Lili, Mårten, Sofia, Anna, Ida, Samuel, Jenny, Jonas

JASEN:
- Katja tested latest version of chewbbaca - works with longer names. Schema prep doesn't work. Issue created.
- Ryan fixed Iontorrent. Someone from Gothenburg should be responsible.
- Increase GMS github actions computational resources for JASEN automated ci to run.
- How to handle testing all the profiles/sequencing platforms. Add comprehensive dataset. Assign someone responsible for functional testing?
- Documentation on level of maintenance that developers provide. Add where and what profiles are used in production (bit complex).
- Perhaps assign people/groups/sites responsible for certain platforms that need to run tests before releases?
- Hackathon idea: Define test dataset and documentation for testing all profiles/sequencing platforms.
- Gothenburg plans to keep using Iontorrent.

Bonsai:
- Release candidate soon to support long read + extra analyses.
- Has not tried installing Bonsai on NGP.

TRANA:
- Updated eyrie-popup to generate yaml for uploading to eyrie.
- Sthlm wanting to add ITS to TRANA.
- Add ITS profile that changes length that filtlong filters in order for ITS to work as well.
- Add UNITE database. Any other suggestions?
- ^Anyone wanting to assist?
- Interest from Umeå, Lund, Uppsala, Örebro, Sthlm.

Eyrie:
- Ryan working on validation reports. Added QC boundaries.

Taxprofiler:
- Nf-test merged
- Meta cache(catch?) being added.
- Adding metaval config.

Metaval:
- Bug in extract reads channel -> release postponed.

Viralrecon:
- HIV drug resistance text in dev branch (please try!)
- Enterovirus cutadapt problems changing results quite a lot - primer trimming not working well +  too many reads removed. 

Meta-AMR:
- Linköping interested in virus detection.

Other:
- Still need more space for testing JASEN.
- Possible to run galaxy on NGP? Sanna will ask and get back to Mårten.
- Hackathon starting time on Monday: 4th of May kl. 9.30 (Medical Diagnostics Karolinska).

# 2026-01-22

Olivia, Mårten, Leila, Kennedy, Markus, Erika, Jan, Anna, Paula, Jonas, Sofia, Daniel, Ida

JASEN:
- Katja working on finishing up the long-read track for MRSA. Some minor changes needed as well before it can be tested and released.
Some installation problems with ChewBBACA. Limitations with character lengths for sample ids.
- Örebro has some test data that can be use to verify that the Klebsiella track works.
- Gothenburg looking into installing the latest JASEN version on the NGP.

Bonsai:
- Markus working on Improvements on the API and handling of data. Not likely that Bonsai will be up-and-running on the NGP for the flagship project. 
- Daniel will look into installation of Bonsai on the NGP.

MIMOSA:
- New release – added support for Klebsiella

TRANA:
- Ongoing discussions regarding whether the database should be updated.

Eyrie:
- Ryan working on Validation reports- sequencing run information, read quality analysis and contamination analysis.
- Lund is currently validating locally

Taxprofiler:
- PR regarding nf-tests

Metaval:
- Release is postponed until spring

Viralrecon:
- Currently comparing results with another pipeline, if it looks good then a new version will be released

Meta-AMR:
- Comparing different tools for viral genes

Other:
- Need more space on github for testing.


# 2026-01-08

- Sanna, Jonas, Markus, Samuel, Olivia, Mårten, Abi, Anna, Ida.

Everyone has been on winter-holiday and it is status quo in the development.

- Hackathon
4th of May. Will have to decide when to start at a future meeting when more participants are present. 

- TRANA:
Stockholm will soon look at ITS implementation.



# 2025-12-11

- Leila, Anna, Katja, Markus, Sofia, Ida, Jonas, Frans, Ryan, Lili, Mårten, Samuel

- Metadata:
As everything will be on cloud the suggestion is to use sample date and (hospital) postal number to hold the metadata minimal but sufficient for the pipelines.


- Running flagship:
2 months can be sufficient time to run the data, if everything is set up and work stable.


- Documentation:
Went through a suggestion for documentation-scheme for NGP. 


- Taxprofiler:
Bug in the latest version. If you want to use Kraken unique use v1.2.4 . 

- TRANA:
There are suggestions to add more species to the default DB. Ida will invite for a meeting regarding TRANA DB through the slack.

Samuel presented a GUI for connecting barcodes with lab-eans. Link:https://github.com/samuell/bartender

- JASEN:
Katja will update nanoplot together with other long read software.



# 2025-11-27
- Leila, Katja, Markus, Sofia, Samuel, Paula D., Ida, Jonas, Frans, Ryan   
JASEN:
- Merged updates regarding PR. kleborate results included in json blob. 
- MRSA workflow may not work. 

- All workflows should run on ci in future. Not sure if our github can handle all workflows but it might with another/paid licence. Samuel will talk to Anders.  

- nanopore results were not present in json file. Katja and Ryan will talk about this.
Bonsai:
- Adding testdata for future.
- Ryan will talk to a contact about klebsiella test data. Well tested validation set.  

TRANA:
- Samuel will fix the PR about a broken container-name

- Lund has done more or less a validation of TRANA. 

- Stockholm, maybe in production in december. max 30000 reads, downsample. sequencing 8 hours. Expecting non-complex compositions. 

Eyrie:
- Possibly release 1 on friday
- Ryan can present next meeting. 
- You can add metadata. 
- Trend analysis for specific groups e.g., specific tissues. combined with other metadata. 

Taxprofiler:
- New release out. 
- Improving test. working with review comments. 
- Working on metacache. 

Metaval:
- Taxprofiler will now create the samplesheet for metaval. 

ViralRecon:
- Adding HIV and enterovirus.
- Anna course now. Maybe more updates next time.

Meta-AMR:
- More orginized output. 
- Ida invited Leila to the GMS slack. 

Other:
- NGP: Questions about if ssh is ok or not. Probobly not in future but right now some developers have access do NGPc with ssh-key + password. 

- May 4th : Samuel has booked rooms. 2 different rooms. Save the date. Time? Solna KUL. Gävlegatan 68. Booked from 0900 but the time to be there will be flexible - soft start. Check traveling possibilites and come back to Samuel. 

- Videos from IMMEM is - see Jasen channel. 

# 2025-11-13
- Mårten, Olivia, Markus, Leila, Katja, Lilli, Frans, Sofia, Anna, Jonas, Ryan, Abi, Samuel, Ida, Paula, Subazini

JASEN:
- Katja has made some changes – two PRs are to be merged within the next days: Flye parameter for genome size and updates for ONT tools (minimap, flye and Medaka). Some compatibility issues with Medaka.

- PR for adding kleborate – some final testing to be done before merging

Bonsai:
- Awaiting kleborate

TRANA:
- New Release – V0.6.0. Added option to save down sampled reads, EMU updated to latest version (fixed crash with some datasets).

Eyrie:
- Planning on adding metadata. Yaml file from TRANA output, that is to be uploaded to Eyrie. 

Taxprofiler:
- New patch release that includes the latest nf-core template. 

Metaval:
- Continuous improvements to the pipeline

Meta-Vis:
- Meta-Vis will be stopped indefinitely.

GMS-Artic:


ViralRecon:
- New release – V3.0
- PR for updating blast.

Meta-AMR:
- Leila has tested it with some new datasets.

Other:
- Frans will be working 20% for Örebro, and some time will be allocated to GMS-work.
- Hackathon in connection to the meeting in May.
- EQA benchmarking – Currently running in JASEN in Lund. 



# 2025-10-30
- Active: Samuel, Sofia, Markus, Ryan, Leila, Ida, Daniel JL, Olivia, Mårten
- Listening: Annic , Paula, Abi

JASEN:

Bonsai:

Trana:
- Samuel: updating nanoplot, solved the bug in EMU software.


Taxprofiler:
- Sofia:improving nf_test, validating to add Diamond.

Metaval: improving the nf_test , integrating taxprofiler to Metaval

Meta-Vis:

GMS-ARTIC: 

ViralRecon: Anna is not present. 

Meta-AMR: Improving tests.





# 2025-10-16

- Active: Samuel, Lili, Sofia, Jonas, Markus, Katja, Anna, Ryan
- Listening: Subazini


JASEN:
- Katja: wgMLST issue; chewie-ns database had issue, they uploaded back all the schemes, but under different names than before; PR to correct for that waiting for a review
- Katja: cgMLST issue; names of shemes are changing with time, so are the urls that stop working after some time; updated names to match current names, but we need to think of a more robust way to download schemes?
- Katja: what to do with CI tests? Override them for now.
- Samuel: configuration is not modular, how to add local settings when running the pipeline?; working on E.faecium workflow

Bonsai:
- Markus: final testing before release, making export function (for local LIS) more modular
- Katja: PR waiting for a review

Trana:
- Samuel: there is a bug in Emu for some datasets, working on it
- Ryan: demo of visualisation tool Eyrie

Taxprofiler:
- Sofia: working on improving nf-test
- Lili: working on generating samplesheet for MetaVal

Metaval:
- Lili: brainstorming about how to construct a report

Meta-Vis:
- (Isak not present)

GMS-ARTIC:
- Sofia: fixed issue with container


ViralRecon:
- Anna: fixing minor details, release is close

Meta-AMR:

Notices:
- discussing a hackathon at next in-person GMS-mikro meeting, how long time, before or after the GMS-mikro meeting? Evereyone check with their departments for how long and when could they join.
- discussing tools for Eiyre development



# 2025-10-02

- Active: Leila, Ryan, Samuel, Lili, Sofia, Mårten, Anna
- Listening: 
- Away?: Markus, Katja, Isak, Olivia, Daniel S, Daniel J, Abigayle, Sarai, Paula

Notices:
- Mårten will present at the GMS informatics advisory board in Uppsala on Oct 8th, instead of Isak.
- Asking each project lead to send a slide with a summary of the pipeline, with info about:
  - What it does
  - People & Centers involved
  - Tech stack (nf-core/nextflow/snakemake/web-app, etc) (open source vs proprietary code)
  - Development status
  - Who's using it
  - We put a note about "slide-responsible" for each project below.
  - Find the slides [here](https://docs.google.com/presentation/d/1s3Uc9oGjEZf0ZWdbb9nDycp6ZkmnIx3E0Gzo8Wu5eR0/edit?usp=sharing)

JASEN:
- E. faecium PR is in review
- Waiting on ChewBBACA update before merging Katja's PR
- CI storage is too small for even a single pipeline
- Katja will make it optional whether to mask polymorphic sites
- Slide-responsible: Ryan

Bonsai:
- Ryan:A somewhat big update is coming:
  - Still updating the minHash database service
  - Work going on in the LIMS interface
- Slide-responsible: Ryan

16S:
- A bigger new release v0.5.0 is out, with an nf-core update and more.
- The project has changed name to TRANA
- Ryan: Has created a graphical interface, Eyrie, based on Python/Flask for viewing output from the pipeline.
  - Repo: https://github.com/SMD-Bioinformatics-Lund/eyrie
  - Needs Docker > 18.4?
- Ryan: Otherwise working on putting into production
- Stockholm working on putting into production
- Slide-responsible: Mårten

Taxprofiler:
- Sofia: PR for new classifier, Melon, merged
- Sofia: Will work on improving nf-test
- Lili: Fixed a bug so you can now run it on PacBio data (fastq)
- Lili: Working on generating samplesheet for MetaVal, as these are planned to be chained together, using new feature for this in Nextflow.
- Slide-responsible: Sofia

Metaval:
- Lili: Have added IGV to the pipeline. PR ready to be merged.
- Lili: Will then work with the end user report
- Slide-responsible: Lili

Meta-Vis:
- (Nothing to report right now)
- Slide-responsible: Isak?

GMS-ARTIC:
- Sofia: Trying to build container with newer version with Nextclade and Pangolin, but for some reason it takes more time when running on previous validation samples.
- Slide-responsible: -

ViralRecon:
- Anna: Testing enterovirus with an updates blast.
- Anna: Will be a new release this week or next week.
- Lili: Sarai, the main developer, is currently working in Stockholm
- Lili: Sarai will be adding a module for [sierra-local](https://github.com/PoonLab/sierra-local) for HIV resistance testing.
- Slide-responsible: Anna

Meta-AMR:
- Leila: A first working working is now published on GitHub (CG Linköping)
- Leila: Is in use, have been doing some projects with it.
- Slide-responsible: Leila

Notices:
- Katja / Ida: Idea for a hackathon connected to the next physical GMS mikro workshop, to work on shared challenges.


# 2025-09-04

Active: Leila, Markus, Ryan, Katja, Samuel, Lili, Frans, Mårten, Olivia
Listening: Daniel S, Daniel J, Abigayle, Sarai, Paula

Project Updates

JASEN:
- Katja: added additional output for NanoPlot

Bonsai:
- Katja: added parsing for NanoPlot results
- Markus: how to use Sourmash, Sourmash released new db format

16S
- Frans: new release, several patches
- Samuel and Ryan will become admins for the pipeline
- Ryan fixed a bug when no reads are left after filtering
- update dev when starting to work on it, merge to main as soon as possible

Taxprofiler:
- Lili: fixed bug in Diamond, could not run for paired-end read
- patch relese last week, fixed many bugs
- Sofia working with metacache

Metaval:
- PR ready for review
- Lili: combine resut from Metaval and Taxprofiler
- syntax change in nextflow, adapting it in Metaval, aiming to present it on hackathon in October

Meta-Vis:
- N/A

GMS-ARTIC:
- N/A

ViralRecon:
- Sarai, main developer of ViralRecon working with Lili

Meta-AMR:
Leila - waiting for feedback, after that it goes public

Notices:
- new bioinformatician in Örebrö: Abigayle, previously working in Sth
- further discussion about 16S after the status meeting


# 2025-08-21

Active: Leila, Markus, Subazini, Ryan, Isak, Katja, Jonas, Ida

Project Updates

JASEN:
- chewbacca having issues with old schemas, halts e.coli. progress.
- MRSA LR track qc metrics being investigated, some suggestions on updates.
- Current version 1.1.2
- Investigating JASEN resource usage on NGP.
- Klebsiella status?


Bonsai:
- Different database structure
- Fine grained access rights no development, not necessary due to research project.
- Adapter layer for external
- Current version 2.0.0

16S
- Trying to get it up on NGP. Some issues with integration. Some things remaining. 
Current version 0.3.1

Taxprofiler:
- Some issues with running latest release.

Metaval:
- N/A

Meta-Vis:
- N/A

GMS-ARTIC:
- N/A

ViralRecon:
- N/A

Meta-AMR:
Leila - First internal release version in June!! 🥳  Örebro and Uppsala have started testing using. 

Notices:

GH; DH


# 2025-08-07

Active: Frans, Anna, Lili
Listening: Katja, Paula, Mårten, Olivia, Daniel, Leila

Project Updates

JASEN:
- N/A

Bonsai:
- N/A

16S
- Frans: created and showed plots for easier interpretation of results from Emu, added function for downsampling of data, updated help page, planning to do more tests. Plots Reads vs Taxid (likelihood that assignment is correct), suggestion to substitute Taxid with species name; plot of abundance of different taxa for checking potential contaminants
- Samuel: has fixed help page, was focusing on nf-tests and linting

Taxprofiler:
- Lili: bug in KrakenUniq

Metaval:
-Lili: working on fetching the genome, blast. It will be ready for first release after adding report function.

Meta-Vis:
- N/A

GMS-ARTIC:
- N/A

ViralRecon:
- Anna: finished blastn module update for nf-core, though it is unsure if it will be included in nf-core as it is not testable within nf-core frames due to dependancy on other things needed to perform the test.

___

# 2025-07-24

Active: Lili, Ryan, Samuel
Listening: /

Project Updates

JASEN:
- N/A

Bonsai:
- Ryan: Been working on bugfixing. Soon ready for a new release.

16S
- Samuel: Working adding tests, first for paired end short read data, and also for the main parameter combinations. Lili and Ryan can review.

Taxprofiler:
- N/A

Metaval:
- Lili is adding nf-test to all test configurations, using snapshots etc. Almost there.
- Trying to pull genomes in beforehand. Will use `ncbi-genome-download`. Need to create a lookup index for: Genome assembly accession ID -> Sequence accession ID.

Meta-Vis:
- N/A

GMS-ARTIC:
- There has been some questions about how to solve automatic update of Pangolin version now that it seem one can not specify `:latest` in Dockerhub anymore(?). We need to bring it up with Sofia is back though as she reportedly had found some solution or workaround to this.

Notices:
- N/A


# 2025-07-09

Active: Anna, Ryan, Katja, Lili, Sofia, Frans, Samuel
Listening: /

Project Updates

JASEN - 
Katja: suggested updating Chewbbaca and Virulencefinder, posted PR and issue about it, working on parsing qc for ONT
When should we update software in the pipeline? Only when it is needed, even if newer version exists, as this means validating every change of the software in every node that is using the software

Bonsai - 
Ryan: it is not stable after , fixing bugs before taking in new things, fixing clustering
Katja: working on parsing qc for ONT

Taxprofiler - 
Sofia: bug for bracken is fixed (regarding qc report), added nf-test, testing melo

Meta-Val, Taxprofiler validator 
Lili: updated templates, working on adding mapping after blast

Meta-Vis - On hold. 

GMS 16s (Taco) - 
Frans: installation on NGP, showed results - the waiting time on NGP is longer than locally, but the pipeline is installed and it works
Samuel: focusing on deployment part, delayed start on Jasen
Sofia: Name Taco could be problematic, general opinion of the group is that bioinformatics is quite far from political sphere, but we could discuss it with Paula and others if they feel it could be problematic and possibly change the name to Tacos (append "s" at the end)

PLP3.2, AMR Metagenomics (Meta AMR) - 

MIMOSA, Outbreak analysis tool - 

COVID - N/A / Viralrecon - 
Anna: updating blast module, WIP


Notices
Sofia: gms-artic is failing to push to dockerhub; suggested to check credentials as it works for others

___


# 2025-06-26

Active: Leila, Ryan, Katja, Ida, Anna, Samuel

Listening: /

Project Updates

JASEN - 
Katja: troubles with installation

Bonsai - 
Ryan: using javascriptinstead of API, a little faster; bug updates; general streptococcus, because they don't have a ref genome, bonsai-prp cannot handle that
Katja: working on changed output from Virulencefinder

Taxprofiler - 

Meta-Val, Taxprofiler validator 

Meta-Vis - On hold. 

GMS 16s (Taco) - 
Samuel: merged the big PR; still has some things before new release: problems with SR, add tests, adapt to new nf-core 

PLP3.2, AMR Metagenomics (Meta AMR) - 
Leila: waiting for feedback, will make some improvements, but no big changes

MIMOSA, Outbreak analysis tool - 

COVID - N/A / Viralrecon - 
Anna: WIP


Notices
/

___

# 2025-06-12

Active: Leila, Ryan, Samuel, Katja, Lili, Jonas, Ida, Sofia, Mårten, Anna, Markus

Listening: /

Project Updates

JASEN - 
Katja: updating code to run newer version of Virulencefinder, troubles with installation
Ryan: fixed container issue that should solve installation problems, submodule update, soon new release 1.1
Samuel: will start again to work on Jasen in a few weeks; will evaluate TB pipeline (student Mohammad); created a static report from Jasen, pdf similar to output from microSALT

Discussion around adding MultiQC to Jasen output, opinions are divided

Bonsai - 
Markus: new release coming - few display things, fixing bugs
Katja: working on changed output from Virulencefinder

Taxprofiler - 
Sofia: adding Metacache; hackathon about matching the latest nf-core template and tests; collecting info from all the nodes about work on metagenomic fill in information here: https://github.com/genomic-medicine-sweden/taxprofiler_guidelines/blob/main/Inventory_taxprofiler.md 

Meta-Val, Taxprofiler validator 
Lili: Adding blastx, joining hackathon

Meta-Vis - On hold. 
What is different from visualisation covered already in Taxprofiler and Taco? Organise a meeting to discuss this (Lili, Jonas, Isak)

GMS 16s (Taco) - 
Samuel: delayed release due to technical troubles including handling of samples in samplesheet, editing due to new nf-core template
Mårten: troubles installing pipeline on NGP, noone else have experience with this

PLP3.2, AMR Metagenomics (Meta AMR) - 
Leila: collected output in one single report, now it is available for others to test it

MIMOSA, Outbreak analysis tool - 
Mårten: testing it on NGP

COVID - N/A / Viralrecon - 
Anna: updating denovo assembly module to take taxid input, checking if it is possible to create a custom nextclade db for hepatitis delta (not supported now; big diversity may be problematic)


Notices

Samuel: Problem with ssh connection in VScode due to old operating system on nodes (library glibc is problematic). Suggestion from others is to run older version of VScode that is compatible with older systems, however this is not possible on newer Macs.

___

# 2025-05-15
Active: Isak, Leila, Markus, Samuel, Katja, Lili, Jonas, Olivia, Ida, Sofia, Mårten, Anna
Listening: Emilio, Paula

Project Updates

JASEN - Katja: sccmec to prp, almost done. ONT possibly done before end of Q2. Prp needs QC of raw reads & support virulence finder.

Bonsai - Markus - Add metadata to samples. 

Taxprofiler - Sofia - Split multiqc reports for SR and LR & bug resolve. Interest in NGP.

Meta-Val, Taxprofiler validator Lili - Blastn done. Adding blastx.

Meta-Vis - On hold.

GMS 16s (Taco) - Samuel: Adding nf-core template (init).
Katarina - PhyloSeq merged into dev (standardized formatting for R)
Ida - New database is upcoming soon.
New release within the next 4 weeks.

PLP3.2, AMR Metagenomics (Meta AMR) 
Leila - Added specific species targetting.
Ida + Mårten + Olivia will test, install & review.

MIMOSA, Outbreak analysis tool 
Halfdan - Testing installation

COVID - N/A / Viralrecon 
Lili - still testing HIV drug resistance pipeline, plans to incorporate it
Emilio - Adding offline support.

Notices

Sthlm - Anna, new bioinfo, doing some JASEN/Viralrecon work.
Dockerhub fix
Github
Bonsai - Booking followup meet regarding HCI + Bonsai.
MIMOSA - Booking followup meet regarding HCI + MIMOSA.
Taxprofiler - Booking followup meet (Sofia+Lili)
NGP workshop.

---


# 2025-04-17

Active: Katja, Leila, Lili, Jonas, Sofia, Ida, Markus, Samuel, Katharina, Ryan
Listening in: Daniel


Project Updates

JASEN - Katja: spatyper added to prp to include results in final json file
Ryan's PR waiting for a review

Bonsai - 
Markus - /

Taxprofiler - 
Sofia - Sylph in dev branch; split multiqc reports for SR and LR

Meta-Val, Taxprofiler validator 
Lili - Still adding BLAST support.

Meta-Vis -
Isak not present

GMS 16s (Taco) - 
Sofia - updating verions
Ida - building a new updated db as the one from Emu is old and hasn't been updated for some time

Q: Is it best to include (in the repo) a db or only the code for updating the databse? More info:
https://github.com/treangenlab/emu/issues/15

Suggested solution: It would be better to host it somewhere else, not in git repo. Ida will get back with information about location of the db so others can test it.

PLP3.2, AMR Metagenomics (Meta AMR) 
Leila - Improving report, adding option to filter report by species of interest, in testing phase

MIMOSA, Outbreak analysis tool 
Örebrö absent

COVID - N/A / Viralrecon
Lili - still testing HIV drug resistance pipeline, plans to incorporate it

Notices

Sofia: pangolin docker build is failing; only Stockholm using GMS-artic
Samuel: will again focus on Jasen, adding workflows for species that are prioritised from their site

Tips on conferences:
- Microbial typing: https://www.escmid.org/congress-events/immem-xiv/
- Dynamics and evolution of human viruses:  https://dynamicsevolution.org/event/5/page/15-agenda

----------------------------
# 2025-04-03

Active: Isak, Katja, Leila, Lili, Samuel, Sofia, Markus, Olivia, Ryan
Listening in: Mårten


Project Updates

JASEN - Katja: ONT Minimap, Samtools. Platform decided on config level.
Ryan: #421 Restructured all code using sub-workflows to reduce code redundancy. Move configs into config repo asap.
TBD: Other variantcaller, add ONT virulencefinder option and new version, add tools to PRP, Validation.

Bonsai - 
Markus - Stable. Polishing. Improved profile support.
TBD: Custom metadata visualisation support (region etc).

Taxprofiler - 
Sofia - Sylph (classifier) in PR
Report from nf-core hackathon: More work done to add additional classifiers. Expected release Q2 2025

Meta-Val, Taxprofiler validator 
Lili - Still adding BLAST support.

Meta-Vis -
Isak - On hold
TBD: Add Metaval results to visualisation.

GMS 16s (Taco) - 
Samuel & C:/O - NF-core templating (almost) done! 🥳  . Name change done in conjunction w version update.
Frans - Adding Taco to NGP

PLP3.2, AMR Metagenomics (Meta AMR) 
Leila - First release done 🥳 . Documentation is being revised. Still invite only, TBD.

MIMOSA, Outbreak analysis tool 
Olivia - Awaiting testing by linköping

COVID - N/A / Viralrecon
- Thoughts about adding more HIV support 
Participating Lili, Emilio (GBG), Samuel

Notices 

- CI for JASEN should be updated. Might need a bigger billing plan
- Bonsai prevalence - Lund, Örebro
- Requested NGP Bonsai Demo.
- pubMLST changed name of E.Coli to E.Species
- Örebro is recruiting bioinformaticians
- FOHM reports cgMLST. Could probably be from SeqSphere.

# 2025-03-20

Active: Isak, Markus, Lili, Frans, Sofia, Ida, Samuel, Jonas, Katja, Olivia, Ryan
Listening in: Mårten


Project Updates

JASEN - 
Ryan - Version 1.0 released! (In addition to everything else: Pyogenes updates, bumped container versions)
Still dev on Hostile.
Evaluating using Gambit (for general streptoc.)
Katja - Ongoing LR work via minimap and samtools. Discussion point up as draft. Freebayes still up in the air. Most inventoried.
Approved Suggestion: Stub-run on each PR. Do a full CI on each tagged release
Samuel - Evaluating adding multiQC support. Evaluating adding stockholms 4 species. (VRE, Baumanii & Aerigonosa)

Bonsai - 
Markus - Stable. Polishing. Dynamically resolves broken links, etc.

Taxprofiler - 
Sofia - New patch release w/ bugfixes. Adding classifier (Sylph)

Meta-Val, Taxprofiler validator 
Lili - Adding BLAST to pipeline

Meta-Vis -
Isak - No new updates.

GMS 16s - 
Ryan - Added SeqTK support for downsampling. Added results aggregator. Improved module importing a lot.
Markus - FastQpass now dynamically produces sample names
Samuel - NF-core templating ongoing. going well.
Frans - Back to review and organise gms_16s. New name - TACO! 
Katarina - Phyloseq mod in dev.
Ida - Reviewing database to add additional species support.
Sofia - Added minimal test
Olivia - Added SR workflow



PLP3.2, AMR Metagenomics (Meta AMR) 
Leila - Not present.

MIMOSA, Outbreak analysis tool 
Olivia - Cluster identification updates. Tested by linköping.

COVID - N/A / Viralrecon
Lili - Will look into replacing w viralrecon in September
Sofia - Sarai (viralrecon) will join stockholms group for 3 months.

Notices 

- HIV (drug) resistance pipeline GBG/STHLM. Early stage looking for more participants. 
- CI for JASEN should be updated. Might need a bigger billing plan
- Lecture series; Moving Samuel presentation to next biweekly
- NGP-access: Dev build accessible to Pipeline leads/ Heavily involved.
- Slack: Gradually moving to GMS
- 16s: Really uneven sample distribution causing some really barcode demultiplexing obfuscation for 16s based analysis (minnow etc).
- Abstract deadline for Applied Bioinformatics & Public Health Microbiology next week

---

# 2025-02-20 Validation

Aim: How should one approach validation of a bioinformatic pipeline? Is there anything that can be set as a guideline/standard for doing this?

Present: Katja, Leila, Ryan, Amaya, Paula, Jenny Gustafsson, Katharina, Daniel Jean-Luchoro, Samuel, Markus

One should get equal or better results than with previous method, explore every difference carefully to find a reason for it. When number of samples is big, then it is hard to go through manually, create scripts for this purpose and search for outliers.

When there are no previous results to compare new method to, then collaborate with a lab to create such a collection of samples for the purpose of (sequencing and) validation.

To check if the method (pipeline) is working, it is enough to use a publicly available dataset. 

Most of the tools that we are using in our pipelines are published, peer reviewed and extensively tested before by others. It seems more important to show that we get expected results than to validate every tool in the pipeline separately. After showing that the pipeline does what it is expected to do (with publicly available data), we should be able to validate pipeline with reasonable amount of samples prepared in local laboratory to confirm that the whole workflow is working, but does not need to be extensive. What is a reasonable number for this? 20-50 samples? One could also use samples from collections, results from such validation could be also shared as it is public data.

A dataset that could be used for validation is also GMS MRSA dataset of 20 samples that were sequenced in different sites and with different sequencing technologies. Additional 23 MRSA samples will be collected for AMR project.

When to repeat validation?
Assess if software needs to be updated (security patches, new functionality) and update and validate one by one. 
Re-validate a part of the pipeline that was updated.

What are reasonable minimum QC thresholds looking at quality of the sequencing reads, alignment to the reference genome and assembled genome? Collect practices from different sites and create guidelines.
 - coverage: agreeing that 50x should be sufficient, but one could aim to sequence to 100x
 - at least 90% of genome 10x cov for MLST
Flag a sample not reaching min criteria for quality, but investigate it nonetheless to learn what it means.

Suggestions for a good dataset for simulating outbreak are welcome.

Is variation that some tools can introduce big enough to affect end-results?
Variation in the length of genome assembly with Flye and Medaka (r9 chemistry) was observed, but it did not affect end-results.

Document validation, do a risk assesment


----------------------------------

# 2025-02-20

Active: Leila, Katja, Samuel, Ryan
Listening: Paula, Daniel Jaen-Luchoro, Gustafsson Jenny, Ida, Olivia, Katharina

Notices 

- Leila has presented MetaAMR tool
- Discussing if there is an interest of having short static reports to give it to healthcare personnel. What is the simplest way to do this, could it be standardised in some way? Probably python and jinja would be a suitable option.

Article about MIMOSA published on GMS News

Project Updates

JASEN - 
Katja - Updated Medaka and activated model for bacteria, merged SpaTyper and changed settings for resFinder for LR. Working on adding minimap for initial qc of reads and alignment.
Ryan & C:O - added Hostile to work offline, changed activation of some modules based on sequencing technology, but this introduced a bug in PRP. Will be fixed for v 1.1.0. Waiting for last review to release 1.0.0.

Bonsai - 

Taxprofiler - 
Sofia - vacations

Meta-Val, Taxprofiler validator 

Meta-Vis -

GMS 16s - 
Samuel - coordinating merges with Mårten as this will introduce bigger changes

PLP3.2, AMR Metagenomics (Meta AMR) 
Leila - Pipeline finished. Tested AMR analysis with true samples, have to get samples with plasmids. Requires additional validation. Output is in form of multiple files, tsv files and reports outputed from e.g. tools for AMR detection, multiqc reports.

MIMOSA, Outbreak analysis tool 
Olivia just came from holidays.

COVID - N/A / Viralrecon


 
# 2025-02-06
Active: Leila, Katja, Sofia, Ida Jonas, Katharina
Listening: Mårten, Subazini

Notices 

Move meeting to first half
GMS meet followup
Lecture series - Leila 20/2 (MetaAMR), Samuel 6/3 (rebasing git)
GMS 16S Status news to be posted on GMS homepage.
21–23 May 2025 Conference (https://coursesandconferences.wellcomeconnectingscience.org/event/applied-bioinformatics-public-health-microbiology-20250521/)


Project Updates

JASEN - 
Katja - SpaTyper in PR state. New settings for resFinder for LR. miniMap plans in progress.
Ryan & C:O - Misc development

Configs should probably be moved out to seperate instance.

Bonsai - 
Marcus on another project for a few weeks. Similar to previous weeks.

Taxprofiler - 
Sofia - Adding silph (Nanopore), new face getting involved in project


Meta-Val, Taxprofiler validator 
Lili is on holiday.

Meta-Vis -
No progress rn. 

GMS 16s - 
Olivia - SR (Illumina) supported. EMU DB resynced to latest release. 
Samuel - Still looking into nf-core template

PLP3.2, AMR Metagenomics (Meta AMR) 
Leila - got new data from hospital, close to be finished. Validated w hospital data. Looks good so far. Requires additional validation

MIMOSA, Outbreak analysis tool 
Olivia is on holiday. 

COVID - N/A / Viralrecon



# 2025-01-23
Active: Leila, Ida, Markus, Katja, Samuel, Olivia, Ryan, Sofia, Mårten
Listening: Daniel, Katharina


Project Updates

JASEN - 
Ryan & C:O - new way of reporting results, yaml instead of json, yaml will just point to the paths (similar to Scout)
Katja - added sccmec module to S. aureus track, in the process of adding spaTyper, help with specifying which modules should be run for which sequencing platform

Bonsai - 
Ryan & C:O - minor bug fixes

Taxprofiler - 
Sofia - testing new classifier

Meta-Val, Taxprofiler validator 
Lili - only BLAST step left to work on

Meta-Vis 

GMS 16s - 
Samuel - meeting notes available in 16S Slack channel, discussed what to include in the first release, creating list of issues

PLP3.2, AMR Metagenomics (Meta AMR) 
Leila - got new data from hospital, close to be finished

MIMOSA, Outbreak analysis tool 
Olivia - how to collect data from Bonsai, checking output, feedback from clinicians

COVID - N/A

Viralrecon

Notices 

Could we have meetings in the morning as Frans is working only first half of the day?
Leila could present her work on one of the coming thursday meetings


# 2025-01-09

Active: Leila, Isak, Ida, Samuel, Jonas, Sofia, Olivia, Lili, Ryan
Listening: Mårten, Katharina


Project Updates

JASEN - 
Ryan & C:O - Working on releasing 1.0. Final validations of on-site organisms. Added some tidbits for Bonsai support.
Isak - Updated installation procedure, added NGP support tidbits

Bonsai -
Ryan & C:O - Additional support for small things like NG50 and such. Set up Selenium support for accelerated testing. 

Taxprofiler -
Lili - New patch release coming latest next week (:o). Template updates, centrifuge related update.
New MSc student will work on ONT classifiers (Sthlm). 

Meta-Val, Taxprofiler validator
Lili - Documentation is being updated. Now called Metaval. Hiatus 9-Jan until 1-Mar

Meta-Vis
Isak - Pending approval of new metadata. (2 weeks)

GMS 16s
Frans is back (50%)
Request for confidence in results has come up.

PLP3.2, AMR Metagenomics (Meta AMR)
Leila - All planned tools are in. Verifing results. First release within February.

MIMOSA, Outbreak analysis tool
Olivia - Still testing tools for clusters. Working on visualising in the frontend. Similar progress.

COVID - N/A

Notices
Viralrecon has picked up on development again.

# 2024-12-12

Active: Halfdan, Lili, Tomas, Samuel, Leila, Olivia, Ida, Mårten, Ryan, Katja
Listening in: Daniel S

Project Updates

JASEN - 

Marcus & Jonas - looking at subspecies classification with Kraken for Streptococcus

Bonsai -

Taxprofiler -
Sofia - working on ONT classifier
Lili - working on mOTUs for long reads, updating templates due to new nf-core template change

Meta-Val, Taxprofiler validator
Lili - PR approved, merging soon, adding blast to the pipeline

Meta-Vis

GBG - 

GMS 16s
had coordination meeting
Sth - nf-core organisation, adding automation, checks
Ryan - adding html report which will point to all htmls that Emu creates, optimisation for local cluster, maybe implementing jinja (template software in python)

PLP3.2, AMR Metagenomics (Meta AMR)
Leila - meta AMR works, adding plasmid finder, making it public after that, plan to make it nf-core pipeline

MIMOSA, Outbreak analysis tool
Olivia - testing tools
Halfdan - testing ReporTree, it produces expected clusters

COVID

Lili is testing viralrecon, joined development team

Notices
Samuel - cut down the time to run 16S pipeline with filtering species list with Kraken
Ida - has anyone started to work on ITS sequencing? Lund is interested, but no resources atm, Sth is also planning to take home this analysis in the future, Uppsala is planning to look into it after Christmas

# 2024-11-28

Active: Markus, Leila, Olivia, Lili, Sofia, Samuel, Katja, Jonas B, Halfdan, Ida
Listening in: Mårten, Daniel Jaen,

Project Updates

JASEN - 
Katja - Added 2 ONT tools. One for SPAtyper. One for SCCMec.

Bonsai -
Markus/Skåne - Still working on the "SNPCalling".

Taxprofiler -
Sofia - New classifier (ONT) half done. Other half is being worked on.
Lili - Patch today for templates, KrakenUnique and Nonpareil

Meta-Val, Taxprofiler validator
Lili - Still on PR for Consensus calling. Keeps updating.

Meta-Vis

GBG - Added Vilma to group. Improving mock data, adding API.

GMS 16s
Added Sofia to group. 
Sofia + Samuel discussing development plan. Samuel adding NF-core template to pipeline. Sofia adding nf-tests.
Attempting to merge krona diagrams into one big one per project.
Frans returning from beginning of December.
Katarina - Starting up work w R code and code contributing in general. Working on PhyloSeq.

PLP3.2, AMR Metagenomics (Meta AMR)

Leila - Assembly and 2 AMR detectors work. Works on both reads and assembly start. Still needs a lot of tools to be added.

MIMOSA, Outbreak analysis tool

Olivia - On hold for now to prioritise 16S
Halfdan - Investigating usability of ReportTree

COVID


Notices

Investigating using viralrecon instead of gms-artic
Presentation round start
Workshop
16s - Running samples w lots of reads tend to lose positive control results. Weird.


# 2024-11-14

Present Active: Amaya, Lili, Katja Samuel, Leila, Halfdan, Mårten, Jonas, Olivia, Ida, Sofia
Listening: Paula, Daniel Jaen,
Project Updates

JASEN 

Jonas(Skåne) - See last update

Bonsai

Jonas(Skåne) - See last update, focus on SNP free typing

Taxprofiler

Sofia - Been busy. Evaluating new classifier. 

Meta-Val, Taxprofiler validator

Lili - PR on Consensus calling

Meta-Vis

Isak,Erik,Moe - Still frontend dev. API setup.

GMS 16s
Olivia - Added short read support. Still needs to go public.
Samuel - Finished adding CI

PLP3.2, AMR Metagenomics (Meta AMR)

Leila - Assembly and 2 AMR detectors work. Works on both reads and assembly start. Still needs a lot of tools to be added.

MIMOSA, Outbreak analysis tool

Olivia - On hold for now to prioritise 16S
Halfdan+Jenny - Testing algorithms for identifying outbreaks

COVID
Isak - Dockerhub

Notices

Katja - Busy
GMS-workshop input? 
* Validation of 16S Pipeline. 
* Micro, hands on time vs fast response time. Many many small pipelines. Advantage in collaboration?

* Presentation meeting round.

Taxprofiler is now in production in Sthlm!
16s has been evaluated w community samples. Ida has compared it with the relevant nf-core pipeline. Örebro/Frans has validated w 1928 Diagnostics.
Frans will return at 50% in Dec.
microSALT (local Sthlm) has been updated and feels stable!

# 2024-10-31

Present Active: Leila, Samuel, Olivia, Markus, Katharina D, Katja

Project Updates

JASEN 

Katja - working on local implementation, how and which results should be reported back to LIS; planning to add sccmec and spa typing
Markus - new release with Streptococcus, adding downsampling option and option for removing human reads; planning to run TB in production later in november
Samuel - focusing on 16S, sugesting to include a trimming option

Bonsai

Markus - bug fixes, adding public test dataset, so it is easier to install and try out a demo version

Taxprofiler

Meta-Val, Taxprofiler validator

Meta-Vis

GMS 16s
Samuel - adding GitHub actions, trying to find a good test data as running the test run has failed, suggested to find a better name for the pipeline as it is too general
Katharina, Örebro - adding changes to be able to run it on short reads, planning visualisation of results.

PLP3.2, AMR Metagenomics (Meta AMR)

Leila - working on the assembly part; currently pipeline does not include binning, it might be added at a later stage

MIMOSA, Outbreak analysis tool

Olivia - code for Demo went public, local front end fixes, decide on a threshold when to isolates are similar

COVID


Notices

We are in AP2-micro
Discussing how and what different nodes report back to the lab.
Lund - differently for different bacteria. Lab technicians check quality of the sequencing data for MRSA, for TB bioinformaticians will be more involved to make sure there are no false positives variants. For MRSA basic stats like sequencing depth and completness (nr of cgMLST loci) is reported. Results are given to the lab, but not directly imported to LIS.
Stockholm - basic rules for QC
Umeå - planning to import chosen results to LIS, where doctors and vårdhygien can access them; not sure who should be responsible for QC check


# 2024-10-17


Present Active: Isak, Leila, Markus, Jonas, Ryan; Katja, Amaya, Sofia, Halfdan, Lili, Olivia, Mårten, Ida, Katharina D
Listening: Mårten, Amaya, Ida

Project Updates

JASEN 
Katja - Bit of a break, starting up again. Investigating tool support for Nanopore. Requesting git related support. 
Ryan - See previous entry. + PRP and automation for local infrastructure

Bonsai

Markus - Doing a practical setup of Bonsai w/ Jasen and other software (E2E)

Taxprofiler

Sofia - Looking into LR Classifiers goal 
Lili + Sofia - Looking into general nextflow pipeline merging strats
Lili - Updating taxprofiler templates

Meta-Val, Taxprofiler validator

Lili - Updating metaval templates

Meta-Vis

Isak - Working on updating mock data, API calls; to support frontend. 

GMS 16s

Katharina, Örebro - See previous note.

PLP3.2, AMR Metagenomics (Meta AMR)

Leila - nf-core. Private code.

MIMOSA, Outbreak analysis tool

Olivia - Finalising code for Demo.
Halfdan - Idea for hierarchal clustering prior to running MIMOSA

COVID

Isak - Looking into DH financing.

Notices

Extended time window til Q2 2025 for certain projects


# 2024-10-03

Present
Active: Isak, Leila, Markus, Sofia, Olivia, Katharina D, Adam R, Lili A, Jonas, Samuel
Listeners: Dani, Mårten

Project Updates

JASEN
Katja - Bit of a break, starting up again. Investigating tool support for Nanopore. Requesting git related support. 
Markus - Same work as mentioned as previous instance.
Ryan - Finishing strepto. May be able to assist in NP MRSA dev.


Bonsai

Markus - Misc polishing, bug resolving etc.

Taxprofiler

Lili/Sofia - Version 1.2. flagged to be released _today._

Meta-Val, Taxprofiler validator

Lili - Updates to assembly, decontamination and consensus steps for improved usability. Also improved readme.

Meta-Vis

Isak - Ongoing. First pages coming up.

GMS 16s

Katharina, Örebro - Will start working on it. Requesting nextflow support

PLP3.2, AMR Metagenomics

Leila - See previous note; First release available soonish (end of year or so).

MIMOSA, Outbreak analysis tool

Olivia - Frontend being developed. Data is now accessible for development.

COVID

N/A

Notices

pubMLST may be able to handle missing alleles. Interesting.
Samuel interested in 16s. But has internal structure delays.
Adam R working under Umeå
Adam R looking into nfcores MAG pipe
Leila taking over from Jyo as primary contact for his related issues.

# 2024-09-19
Present
Active: Isak, Halfdan, Leila, Ryan, Ida, Jyo, Katja, Olivia
Listeners: Paula, Daniel Schmidt, Dani

Project Updates

JASEN
Ryan - Progress on Strepto pipeline (A,C,G but generelizable); SKA support (k-mer based SNV analysis)
TB progress still ongoing.
Katja - Still developing on nanopore path MRSA. Requests JASEN structure dialogue.
Halfdan - Installing JASEN + Bonsai on local machine.

Bonsai

Ryan/Lund - Finished TB (almost). SAurueus almost finished. EColi still ongoing.
Works very well for TB 🥳 

Taxprofiler
Meta-Val, Taxprofiler validator

N/A

Meta-Vis

N/A

GMS 16s

Multiple sites use/interested in pipeline.
EMU quite slow (surprisingly).
No obvious candidate.
Ida - Validating local EMU pipeline. 

PLP3.2, AMR Metagenomics

Leila+Jyo - First release available soonish (end of year or so).

MIMOSA, Outbreak analysis tool

Olivia - Frontend being developed. Dialogue w Bonsai/Lund. 

COVID

N/A

Notices

NovaSeqX has issues with SPADES. Tends to prudce cut MLST sequences. SKESA works far better.
Add SKESA as default for JASEN CI.



-----
# 2024-09-19
Present
Active:
Listeners:

Project Updates
JASEN
Bonsai
Taxprofiler
Meta-Val, Taxprofiler validator
Meta-Vis
GMS 16s
PLP3.2, AMR Metagenomics
MIMOSA, Outbreak analysis tool
COVID

Notices

# 2024-09-05
Present

Active: Isak, Katja, Lili, Dani, Sofia, Leila, Jyo, Ida, Samuel, Mårten

Listeners: Paula, Amaya, Sanna, Olivia, Katharina

Project Updates
JASEN 
Leila - Testing local install
Katja - Nanopore, dev progressing.
v 0.9.0 released (https://github.com/genomic-medicine-sweden/jasen/pull/343)

Bonsai
N/A

Taxprofiler

Leila - Testing local install. Worked flawlessly 👍 
Lili - V1.2 standing on last PR. Likely release week 37.
Sofia - Back in buisness again, reviewing PR.

Meta-Val, is a bioinformatics pipeline for post-processing of [nf-core/taxprofiler](https://github.com/nf-core/taxprofiler) results. It verifies the species classified by the nf-core/taxprofiler pipeline using Nanopore and Illumina shotgun metagenomic data.

Lili - Still Prepping seperate bam file for each species. Some samtools formatting issues.

Meta-Vis

Isak - Dev stack is up. Frontend defined. Working on first prototype

GMS 16s

N/A
Samuel - Likely to start working on it from w38

PLP3.2, AMR Metagenomics

Ida - Created virutal test data. Gonna continue to more realistic data
Leila+Jyo - First steps of nextflow pipe. Possible showcase end of september?

MIMOSA

Mårten - Frontend still being deved. Trying to integrate Bonsai. Autumn Demo still on track.

COVID

Keepalive PR merged & update, works.

Notices

Frans parental lead until November (Paula might assign a temp replacement for 16s etc)
Paula sick today

# 2024-08-21
Present
Active: Isak, Ida K, Lili AL, Markus J, Katja S, Mårten L, Ryan, Ida, Dani
Listeners: Amaya, Paula, Samuel, Erika, Katharina


Project updates
JASEN
Katja: Added Nanopore data, doing QC track. + sharing samples w Amaya
Ryan: (PRP+JASEN) Saureus validation 100 samples. TB 50%. Ecoli validation starting.
S.Aureus weeks from finalisation.
TB a few month(s).
Ida: Installing JASEN local cluster testing nanopore support.
Dani: Installing JASEN local cluster

Bonsai
Markus: Saureus validation 100 samples. TB 50%. Ecoli validation starting.

Taxprofiler
Lili: Prepping release ver 1.2 Taxprofiler (long read support etc) https://github.com/genomic-medicine-sweden/taxprofiler

Meta-val
Lili: Currently working on. Collecting dataset for mock development downstream.

Meta-vis
Isak: Dev Back-end done. Setting up frontend in React.

GMS 16S
Adding versioning

Covid
Stable. 
Lili: Added keepalive function 

PLP3.2, AMR Metagenomics
Ida: Still presteps. Article scouring, finding data etc.

MIMOSA
First physical project meeting starting soon. Expecting demo late autumn.

Non-project work

Samuel: Stuck on local IT updates. No current work on JASEN.

Added JASEN installation support block



# 2024-08-08
## Present
* Gbg: Daniel Schmidt, Erika Tång Hallbäck
* Umeå: Katja
* Skåne: Jonas, Markus
* Sthlm: Samuel, Lili
* Örebro: Paula M, Amaya
* Linköping: Jyo, Leila

## Project updates
### JASEN
* Lund: Not a lot of changes
* Lund: TBProfiler released a fix for a critical bug, bumping the Jasen version.
* Stockholm: Still occupied with internal matters, delaying the work on adding new organisms, installing locally and validating.
* Gothenburg: Tried to install it
* Örebro: Managed to install it, had some challenges with Bonsai, which were probably resolved.
* Umeå: 
  * Installed it previously.
  * Starting to work on it again now. Will use Nanopore for MRSA.
### Bonsai
* Minor updates, filters etc. (Prio in Lund to validate methods atm.)
### Taxprofiler
* Will have the second major release in two weeks hopefully.
  * Update all tools to latest version.
  * Focus on long reads.
### Meta-val
* Added de novo-assembly and consensus calling.
* Plan to add blasting too for verification.
### Meta-vis
* (Isak or other people involved not here today)
### GMS 16S
* Some meetings to plan putting into production on local cluster.
### Covid
* Jyo: No updates since before the vacation.

## Non-project work
* Jyo: PLP project to detect AMR on metagenomic data (initially long read, but short read also in the plans)
* There's a tool for outbreak alerting. Olivia might present on that next week.

## Other
* Remember the PLP retreat in Aronsborg in the end of August.

# 2024-06-27
## Present
* Gbg: Isak, Daniel Schmidt, Paula
* Ume: Katja
* Skåne: Ryan, Markus
* Sthlm: Samuel
* Örebro: Paula M
* Linköping: Jyo
* Extra: Olivia

## Project updates
### JASEN
* 0.8 Released yesterday https://github.com/genomic-medicine-sweden/jasen/releases/tag/v0.8.0
### Bonsai
* Updated to converge with Skåne's validation of the tool. Misc bug fixes and improvements like utiziling SampleID.
### Taxprofiler
* None
### Meta-val
* None
### Meta-vis
* Backend ready. Front-end still needs security access. Data handlers are being worked at.
### GMS 16S
* None
* Multiple people are awaiting Frans (PL) return
### Covid
* None

## Non-project work
* Katja: Stuck on TB lab work. No current work on JASEN.
* Samuel: Stuck on local IT updates. No current work on JASEN.


## Other
* NGPc is available in dev form. Everyone but Ume has access. Remember its for Dev and not Production (yet).
* NGPc is being updated with optimization to improve IO
* Request to add NGP University side access for Linköping. Currently only clinic works for them.
* Introduce PLP Project WP3.2 (Ida, Olivia, Jyo) to status updates
* Introduce VINNOVA Project MIMOSA (working name) (Olivia) to status updates. 
Visualisation tool for geographical data. Agnostic. Built based on JASEN and Bonsai. Curently primed for Staphyllococcus. 

# 2024-06-13
**Gothenburg:** Isak, Sanna  
**Linköping:** Jyo   
**Lund:** Ryan, Jonas, Markus  
**Stockholm:** Anders L, Samuel, Sofia, Lili  
**Uppsala:** Ida    
**Umeå:** Katja  
**Örebro:** Amaya, Olivia, Mårten, Katharina   

1. Status round - Progress, near future plans and who are the contributing devs
  - **JASEN** 
    - Bugfixing the TB workflow for BONSAI compatibility
    - Updated TB-profiler to most recent version
    - Fine tuning and stability
    - Sample name can be kept regarding of seq top-ups
    - Lund will start validating the TB workflow
    - Linköping (Halfdan) have been trying to get JASEN running in a Windows environment
    - Stockholm working (together with Örebro) on adding more organism workflows to JASEN
    - Work on JASEN documentation, incl. software versions, as part of validation/accreditation is happening in Lund. In JASEN GMS repo.
  - **Bonsai**
    - Polishing and getting ready for first release of TB.
    - Improving the technical documentation incl. installation instructions.
  - **Taxprofiler**
    - Some bug fixes for output formats
    - Can now keep the intermediate bracken files (CLI flag)
    - Happy to hear suggestions about additional classifiers
  - **Meta-val**
    - Working on the mapping of the reads against the genomes
  - **Meta-vis**
    - Database backend now in place and populated with mock data
    - Basic FAST-API instance running and working
    - DB schema established
    - Working on setting up access to other nodes (Sthlm)
    - Getting ready for front end work
  - **GMS 16S**
    - Frans has been looking at getting it installed at the NGP.
    - Frans back from parental leave end of summer
    - Samuel has been installing on WSL2 for testing purposes.
  - **GMS Artic**
    - No updates on code-base
    - Q: From which step in the pipe are people uploading consensus sequence from? Get back to Lili

2. GMS micro coordinator role change. Anders -> Isak

3. Other
  - Pipeline versioning on the NGP. 
    - We would need to be able to run different versions of pipelines to not force nodes to switch
    - Using env modules could be a way forward
    - One take away is that all of our GMS pieplines need to have good versioning and perhaps even packaging
  - Human depletion/filtering
    - Taxprofiler uses bowtie2 to map all reads to human genome. Some human read remain after in classification
    - There is a tool called Hostile. Jonas is interested in testing this. Indications that it strikes a good balance between removing too much and too little
    - Human SRA scrubber from NCBI has been tested by Ida. Was some human reads left as well.

# 2024-05-30
**Gothenburg:** Sanna, Daniel   
**Linköping:** Katharina, Jyo   
**Lund:** Ryan, Jonas, Markus    
**Stockholm:** Sofia, Lili, Samuel  
**Uppsala:** Ida    
**Umeå:** Katja   
**Örebro:** Frans, Olivia, Paula, Mårten  

1. Demo of nf-core/taxprofiler + meta-val (Sofia and Lili)
2. Reference files for JASEN. What is a good way forward? Storing them in the JASEN repo, or generating them ourselves.
  * Storing them at a third-party repo doesn't seem like a preferred solution

# 2024-05-16
**Gothenburg:** Daniel,Erika  
**Linköping:** Jyo  
**Lund:** Jonas, Ryan, Markus 
**Stockholm:** Sofia, Samuel  
**Uppsala:**  Ida
**Umeå:** Katja  
**Örebro:**  Amaya, Olivia, Frans, Mårten, Katharina, Paula

 **JASEN**
Katja has adapted JASEN for Nanopore data. Flye and Medaka were added to assemble Nanopore reads, now checking other tools if they ae compatible with Nanopore and if there is a need to add additional ones. Will discuss this futher with Amaya in a separate meeting.

 **NGPc**
Demo yesterday by NGPc-developers Jens and Per. Contact them for account (e.g. through slack-GMS-NGP-workgroup).


# 2024-05-02
**Gothenburg:** Daniel  
**Linköping:** Jyo  
**Lund:** Jonas, Ryan  
**Stockholm:** Sofia, Samuel  
**Uppsala:**  
**Umeå:** Katja  
**Örebro:**  Amaya, Olivia, Frans, Mårten, Katharina

1. Demo of GMS_16S - Frans Wallin
  - Video is available on request
2. GitHub teams
  - Anders L will try to define GitHub teams more based on repos rather than developer location and use this as a basis for setting up code ownership

# 2024-04-18
**Gothenburg:** Sanna  
**Linköping:** Jenny, Jyo, Halfdan  
**Lund:** Jonas, Ryan, Markus, Lokesh  
**Stockholm:** Lili, Samuel, Sofia  
**Uppsala:** Ida  
**Umeå:**  
**Örebro:** Amaya, Olivia, Mårten, Frans, Paula

1. BONSAI demo from Lund
2. GMS GitHub teams -> Move to next week

# 2024-04-04
**Gothenburg:** Daniel  
**Linköping:** Halfdan, Jenny  
**Lund:** Markus, Jonas                  
**Stockholm:** Samuel, Lili, Sofia  
**Uppsala:** Ida  
**Umeå:** Katja   
**Örebro:** Olivia, Mårten

1. BONSAI demo from Lund
  - Technical difficulties make it hard to do this
  - Committed to demo next time

2. Pipeline inventory

3. Other
  - Mårten:
    - Have together with Per Sikora in Gothenburg started talking about how to use the NGP compute resource
    - Will call to a start-up meeting together with the Gothenburg team.
    - Those that want to be involved in such a meeting contact Mårten.
    - No date yet, but hope for it to happen in a few weeks.
  - Samuel:
    - Currently looking into how JASEN is doing trimming (or not)
    - Quality trimming might not always be needed, but adapter-trimming is probably always a good idea.
  - Jonas:
     - Have started working on the 16S nanopore using Frans gms_16s, working quite well.
     - Was quite easy to have it set up
     - Perhaps it is time to set up a dev group for the gms_16s development as many regions are or plan to use it.
     - Can use next times meeting to try to organise a group
  - Katja:
    - Is now working on the nanopore support in JASEN. 
    - Having some issues in downloading some model containers, working for Lund and Stockholm.
  - Markus:
    - Got a question from clinical micro if plasmids can be detected/characterized in JASEN. Does anybody have experience with it, know tools about it etc?
    - Having the plasmid genomes in the kraken database is something. Some builds of the pre-built databases which have plasmids exists
  - Lili:
    - What is the HICOP pipeline for HIV typing?
    - GBG in-house pipeline using a Stanford tool for HIV typing


# 2024-03-21
**Gothenburg:** Sanna  
**Linköping:** Jyo  
**Lund:** Markus, Jonas, Ryan                     
**Stockholm:** Samuel, Lili, Sofia   
**Uppsala:** Ida  
**Umeå:**  
**Örebro:** Olivia, Mårten

1. Status round - Progress, near future plans and who are the contributing devs
  - **JASEN**
    - Various minor things, some tweak to output results. Getting it ready to take into prod at Lund
    - Som additional annotations added   
    - Stockholm also moving towards implementing in production
    - Q from Samuel: Has someone else dealt with the scenarion of not knowing the organism a priori?
      - Not so much one can do without knowing the organism. 7 loci MLST perhaps he only thing
      - JASEN could probably be modified so it could do a "unknown organism" workflow. Should not be too much work.
    - Q from Jonas: What is the status of the Klebsiella part?
      Ryan has added some initial parts
  - **Bonsai** 
    - Same as JASEN really. Moving towards production in Lund 
  - **Taxprofiler**  
    - Nanopore classifier metamaps, now have a running conda for it. Building modules for it
    - Will be a patch release tomorrow. Improving loading data into the databases. Will split into short and long read DBs 
  - **Meta-vis**
    - Will continue with Lokesh trying to help build some wireframes. Will be good to have a joint meeting to hash it out.  
  - **Meta-val**
    - Updated the nf-core templates. Will start adding the first modules soon
  - **GMS 16S**  
    - Frans back after easter
    - Pipeline currently possible to output results
  - **GMS Artic**  
    - Updates are working

2. [Bioinformatics inventory](https://github.com/genomic-medicine-sweden/microbiology/wiki/Bioinformatics-inventory-2024)

3. National outbreak analysis on the NGP - Örebro & Linköping
  - Mårten is in contact with Per S in GBG to set things up.
  - There isn't a solid plan for what to build yet.
  - BONSAI will be a part of it, but not fully up to speed on how this would be used
  - Lund can demo BONSAI on the next GMS micro meeting


# 2024-03-07
**Gothenburg:** Daniel   
**Linköping:** Jyo  
**Lund:** Markus, Ryan, Jonas                         
**Stockholm:**  Samuel  
**Uppsala:** Ida  
**Umeå:**  
**Örebro:** Oliva

1. Status round - Progress, near future plans and who are the contributing devs
  - **JASEN**  
    - Finished the CI pipeline. Now working on a static reporting tool.
    - Now there is a how-to guide on merging the reference databases for the setup. Working on automatic make
    - Ryan will get in tough with Katja regarding the Nanopore workflow
  - **Bonsai**
    - Getting ready to support supporting tuberculosis variants
    - Support for annotation of resistance to variants
    - Hoping to do a release at the end of the month.
    - Lund is working on a JASEN/Bonsai validation for internal use
    - Is Bonsai going to be the official front end for JASEN output? Anders can bring question to Paula
      - Bonsai itself is built with flexibility in mind to be used for multiple species and to be used in multiple CG locations
      - Very welcome for anyone to contribute to the repo at CG Lund. 
      - At this stage in the development there are still some Lund specific integrations part of it, this is easier to work with in the Lund repo.
  - **Taxprofiler**
    - Worked on the new NF-core validation template
  - **Meta-vis**
    - Lokesh at Lund joining in in to do wire-frame together with Moe in Stockholm
  - **Meta-val**
  - **GMS 16S**
    - Frans back beginning of April
    - Sthlm interested in using the pipe, if so want to add a resource to dev
  - **GMS Artic**
    - Last week Jyo and Sofia have corrected some GitHub actions. Need to run this action manually, but works for now
    - Working on the medaka pipeline, waiting for feedback from Sofia
 
2. National outbreak analysis on the NGP - Örebro & Linköping
    - Mårten is the lead on this question, some progress have been made.

3. For next meeting will try to do a small inventory of which pipes are in use (or decided to not use) at each node

***


# 2024-02-22
**Gothenburg:** Sanna   
**Linköping:** Jyo  
**Lund:** Jonas, Ryan, Markus                          
**Stockholm:**  Sofia  
**Uppsala:**   
**Umeå:** Katja  
**Örebro:** Oliva

1. Status round - Progress, near future plans and who are the contributing devs
   - **JASEN** 
     - Working on the TB workflow
     - Serotype finder for E. coli
     - Documenting the workflow in a flowchart 
   - **Bonsai**
     - No plans right now to move this to the GMS github. Still in the dev phase  
   - **Taxprofiler**
     - Lili is working on moving from input sample sheet. Bioconda recipes for nanopore together with James. Any nanopore classifiers from this group?  
   - **Meta-vis**
     - Meeting today with Lund and Sthlm to discuss how to move forward. New resource in Lund, Lokesh. Frontend dev in Sthlm back from parental leave (Moe)
   - **Meta-val**
     - Lili has added kraken tools as a model to extract kraken reads  
   - **GMS 16S**
     - Who are interested in continuing development?
       - Not anyone in the meeting who are directly interested in dev.
       - In Lund, it is one of the tools being evaluated for use, and if decided on want to integrate it into the current workflows.
       - Stockholm in a similar position as Lund - There is a request for it in the clinic  
   - **GMS Artic**
     - Jyo working on the pipe, and if people have good testing data Jyo is interested. Sofia in Stockholm has some.
     - Nanopore issues is now working  

2. National outbreak analysis on the NGP - Örebro & Linköping
    - Mårten is the lead on this question. Currently on Sportlov.

***

# 2024-02-08
**Gothenburg:** Sanna   
**Linköping:** Jenny, Halfdan, Jyotirmoy  
**Lund:**                                
**Stockholm:** Samuel, Sofia, Lili  
**Uppsala:**  Ida  
**Umeå:** Katja  
**Örebro:** Olivia, Mårten

1. Status round - Progress, near future plans and who are the contributing devs
   - **JASEN**
     - Working on improving the CI
     - Establishing small test databases for this purpose
     - Skåne is running the current version in prod (?) 
     - Örebro is also getting it to run. Validating it now.
     - Umeå is having the pipe installed and working. Now moving to testing it. Want to use it for MRSA samples sequenced with Nanopore. Katja is looking at adding this type of analysis to JASEN.
     - Lund working on the containerisation of the pipelines, getting them more easily uploaded to places like dockerhub.
   - **Bonsai**
     - Stockholm is currently trying to get it installed and tested
   - **Taxprofiler**
     - A two-part release has recently been made. Fixing bugs in long-read use and a bug in centrifuge (James). Also have the nf-core template updated.
     - GU is currently validating the pipeline for production (150 samples). Hospital wants it ASAP, but will hopefully happen in the next 6 month. Runtime is about 48h for all 150 samples.
     - Örebro is running it for research purposes, working well. Not sure what the clinical need is. Probably will be added eventully
     - Linköping is setting up the pipeline for validation.
   - **Meta-vis**
     - Slow since lack of people (parental leave). Will pick up soon.
   - **Meta-val**
     - Have had some issues with large test data interfering with github actions.
     - Will start working on the kracken2 reads.
   - **GMS 16S**
     - Frans most likely back in Feb.
   - **GMS Artic**
     - Fixing some issues with the nanopore module. Sofia will be involved in testing.
     - Q from Mårten: Are the nanopore and Illumina workflows in sync? Same workflow after consensus?
       - A: They are separate. Might be possible to have them in sync, bu there are no requests for this as of now.

2. FoHM and SaRS-CoV-2 sequencing
    - GENSAM platform can analyse Illumina and Nanopore data
    - One will be able to download consensus and typing information through a portal
    - Ambition is to connect more to NGP and do reporting back via this - February
    - Aim to offer download of analysis via an API - 2024
    - Umeå has tried to use GENSAM, but today it is quite cumbersome and manual. Also the report is one per sample.

3. Other
    - Regarding the NGP. When will it be possible to install and run things like JASEN there?
     - Isak worked a lot on it before. Not sure the status now.
     - Örebro and Linköping got asked if we could run national outbreak analysis on the NGP, but not sure how to proceed.
       - Contact Per Sikora in GU and ask for help setting this up.
       - Halfdan had contact with Jens and Per Fahlberg in GU and asked about storage, but not sure about the compute part.

***


# 2024-01-25
**Gothenburg:** Daniel          
**Linköping:**  
**Lund:**                                
**Stockholm:** Lili, Sofia, Tanja, Samuel  
**Uppsala:**  
**Umeå:**  Katja                            
**Örebro:** Olivia, Mårten


**Agenda:**
1. Status round - Progress, near future plans and who are the contributing devs
   - **JASEN**
      - Samuel is working on the CI, discussion how to set up testing the databases. Minimal version of databases.
      - Mårten and Olivia have been testing to istall jasen, discussion about installation issues.
   - **Bonsai**
   - **Taxprofiler**
     - Sofia and Lili added new nf-core template + patch release 1.1.3 (James)
     - Sofia tested KrakenUniq with the current cluster resources, it took one day to complete.
     - Sofia did a patch release 1.1.4 with bug fixes for kaiju and samtools_fastq modules.
     - Lili is working with splitting of long-read and short-read databases.csv.
     - Lili is working with nf-validation to replace input_check script.
     - Sofia started testing mmseqs2 classifier for long-reads.
   - **Meta-vis**
   - **Meta-val**
     - Lili has updated the repo with the latest nf-core template.
   - **GMS 16S**
   - **GMS Artic**


***


# 2024-01-11
**Gothenburg:** Daniel Schmidt           
**Linköping:**  
**Lund:** Markus, Ryan           
**Stockholm:** Lili, Sofia, Tanja, Anders, Samuel            
**Uppsala:**                 
**Umeå:**          
**Örebro:** Amaya, Olivia

**Agenda:**
1. Change of coordinator
   - Isak on parental leave. Anders Lind from Stockholm has taken over the GMS-micro coordinator role
   - Will start with having status updates meetings, hope to add some more progress tracking going forward
   - Will try to keep all notes and info in this repo

2. Status round - Progress, near future plans and who are the contributing devs
   - **JASEN**
     - Samuel adding a repport to output
     - Samuel happy to help improve the continuous integration of the JASEN repo.
     - Just got out 7.4 with tuberculosis support, lineage and AMR prediction - Ryan developer
     - Have developed an in-house DB for TB. TB-profiler is used to build it from a CSV file. DB is sharable throughout GMS
     - Continuous integration with Bonsai
   - **Bonsai**
     - Just released second beta version. Contains support for JASEN. 
     - Prediction of TB
     - Starting to use Bonsai for clinical diagnostics
     - Sthlm also trying to get it installed
     - Will currently stay at the CG lund Github org.
     - Markus is lead dev with help from Ryan and Alex
   - **Taxprofiler**
     - Will today start with improving the long read support. Aim of release in March/April. Together with Lili.
     - Working on establishing joint databases for the common classifiers.
     - Working on validating the different classifiers
     - Lili will meet with GU to be able to share databases on the NGP
   - **Meta-vis**
     - Isak main back-dev now on paternal leave. We will have to see if someone else from GBG will take over.
     - Sthlm might be able to get a full stack dev 
     - Jonas from Lund also involved in the dev process
   - **Meta-val**
     - Have the test data in place. Adding more modules to the nf workflow. Lily sole dev currently
     - Hopefully a first release before summer
   - **GMS 16S**
     - Waiting for Frans to come back from parental leave
     - Might be possible to do a joint visualiser with taxprofiler (meta-vis)
   - **GMS Artic**
     - Still some pull-requests that need to be finalised, for instance nanopore support
     - Jyo on partial and Isak on full parental leave
     - Tanja will leave for new job in February.
     - Anders L is meeting with Carlo at FoHM to hear what their plans are

3. Other
   - Nothing for today
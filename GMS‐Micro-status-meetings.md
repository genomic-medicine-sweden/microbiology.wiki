# 2024-02-08
**Gothenburg:**    
**Linköping:**  
**Lund:**                                
**Stockholm:**  
**Uppsala:**  
**Umeå:**                         
**Örebro:**  

1. Status round - Progress, near future plans and who are the contributing devs
   - **JASEN**
   - **Bonsai**
   - **Taxprofiler**
   - **Meta-vis**
   - **Meta-val**
   - **GMS 16S**
   - **GMS Artic**

2. FoHM and SaRS-CoV-2 seqeuncing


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
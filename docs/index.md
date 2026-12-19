<link rel="icon" type="image/x-icon" href="https://auditengine.org/docs/assets/images/A.png">
<img src="images/AuditEngineLogo.png" alt="AuditEngineLogo.png" width='300' />



AuditEngine is an election auditing platform which performs "Ballot Image Auditing". Relatively high-resolution ballot images are now captured by voting machine scanners used in polling places or central count operations. AuditEngine processes these ballot images to create an independent tabulation, and then it compares with the official cast-vote record files and can provide detailed reports which detail any discrepancy between the official records and our independent tabulation.

## Primary Links

- <a href="https://auditengine.org">AuditEngine Landing Site</a>
- [AuditEngine Background -- start here](user-guide/auditengine-background-doc.md)
- [AuditEngine FAQs: Frequently Asked Questions](user-guide/auditengine_faqs.md)
- [Active AuditEngine site: (click to Enter)](https://engine.auditengine.org) -- Use this to upload election files and start audits (you must have approval)
- [Sign up for email updates (click)](https://cdn.forms-content.sg-form.com/44cfbb84-fc79-11ea-a7dd-167274f38d34)

## Latest News

### AuditEngine Audit Reports

- [Audits in Three Counties (2020): GA/WI](audit-results/3-audits-GA-WI.md) -- AuditEngine was used to audit two counties in GA (Bartow and Fulton) and also Dane, WI. This audit confirmed consistency of results but there were unusual quirks that were quite interesting.

#### Video Presentation regarding "Audits in Three Counties (2020) GA/WI":
<iframe width="560" height="315" src="https://www.youtube.com/embed/hQSbcDsUaPw" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

- [Three Counties in Florida (2020): Collier, St. Lucie, Volusia](audit-results/case-study.md) -- AuditEngine was used to audit three counties in Florida: Collier, Volusia, and St. Lucie Counties. Learn about audit engine and its unbelievable accuracy, which is better
    than the official voting systems by 93% on contests where we have located a disagreement (excluding corrupted ballot images). Also exposed in this report is the fact that the Election Systems & Software (ES&S) Election Management System (EMS) uses two internal tabulations that do not agree! This seems like it could be a security risk.
    (Read the report and watch four videos on this page.)

## How AuditEngine Works

<a href="images/auditengine_overview.png"><img src="images/auditengine_overview.png" alt="AuditEngine in four phases: Index, Map, Extract, Compare" style="display: block; width: 420px; max-width: 100%; margin: 0 auto 1em auto;" /></a>

AuditEngine works in four phases. It uses two sets of files from the election office.


- The [Cast Vote Records (CVR)](user-guide/glossary.md#cast-vote-record-cvr) give a record for each sheet. Each record holds the votes the voting system found, and metadata such as precinct, ballot style and voting group.
- The Ballot Image Archive (BIA) holds the images of each sheet, front and back, in one or more ZIP archives.

**1. Index.** AuditEngine combines the metadata from the CVR and the images into one index. It does not use the votes in the CVR. It reads each image for the style codes printed on it. It finds which sheets are hand-marked and which are BMD sheets. It checks for repeated ballot IDs and duplicate images.

**2. Map.** AuditEngine maps where each oval is, and which contest and option it stands for. It does not rely on the voting system's map, or on its QR codes and barcodes. Proofs of the map are reviewed by eye.

**3. Extract.** AuditEngine reads the votes from the original images. On a hand-marked sheet, it judges each mark. On a BMD sheet, it reads the printed text, not the QR code or barcode.

**4. Compare.** Only now do the CVR votes enter. AuditEngine compares its votes with the CVR, sheet by sheet. The Reconciliation Report shows each difference, for review.

More detail is in [How AuditEngine Works](user-guide/auditengine-background-doc.md).

## The Voting System and AuditEngine
This block diagram shows the voting system above, and AuditEngine below.

The upper block shows the operation of the voting system, which scans hand-marked paper ballots and creates ballot images, which are then analyzed to extract the vote and create cast-vote records. Those can be totalled up to create the election results.

The lower block shows how AuditEngine accepts ballot images, and then performs style analysis, to provide a map of the contests and options to where the bubbles are. The ballots are then fully processed to extract the vote and then these cast vote records are compared with the official records. Discrepancies can then be reviewed using our Adjudicator App if the election is close enough to require that.

<img src="https://copswiki.org/w/pub/Common/AuditEngine/AuditEngine High level flow chart.png" alt="AuditEngine High level flow chart.png" width='800'/>

## How It Works
### Getting the data together
First, the data must be assembled for use by AuditEngine. Most of this is already produced and available by Election Officials.


- **Ballot Images:** 
    - Modern voting equipment used in most districts in the U.S. create ballot images as they process the ballots. 
    - It is essential that this equipment be set so the ballot images are not deleted after they are used to extract the vote. 
    - These images are then transferred to the Election Management System (EMS) from voter-facing scanners using flash media or from central scan operations using similar methods.
    - The EMS can export the ballot images for use by AuditEngine. These should be placed into ZIP archives with about 30,000 to 50,000 ballots per archive. 
    - Please see [exporting guide](user-guide/exporting_guide.md) for step-by-step guides for exporting Ballot Images from popular voting systems.
    - The ballot images are then uploaded to our datacenter so we can process them using thousands of computers in parallel. See [Sending Election Data to AuditEngine](user-guide/sending_data.md) for instructions.
- **Cast Vote Records (CVRs):**
    - Officials can produce cast-vote-record files (CVRs) which lists the results of their interpretation of the ballots. 
    - AuditEngine currently supports the ES&S format and the Liberty Vote (formerly Dominion Voting Systems) format.
    - If any ballots are suppressed for privacy reasons, the total number of ballots suppressed and their vote totals should be provided.
    - AuditEngine can also be run without the CVR but some additional information is required:
        - **Results Summary:** The official (or unofficial) results that _should_ match the totals from the cast-vote-records file, but may not if any ballots have been suppressed for privacy concerns.  For some systems, we can scrape the data from the official election website report.

- **Ballot Style Masters:**

    - It is necessary for us to generate a map of the targets (ovals) on hand-marked paper ballots and what they mean. To do this with the least opportunity for human error, we can parse the ballot style master PDF files. These are the files actually sent to the printing contractor, and must have all barcode information included, and be in "searchable" PDF format. 
    - Please see [exporting guide](user-guide/exporting_guide.md) for step-by-step guides for exporting Ballot Style Masters from popular voting systems.

- **Election Information File (EIF):** 
    - Our system requires additional information regarding the information actually printed on the ballots. This we can generally generate automatically by parsing the CVRs files. 

    - The EIF lists
        - all contest and option (candidate) names, as used in the CVR 
        - the number of write-ins, and the vote-for number. 
        - The actual text found on BMD ballot summary cards for each contest and option name.

    - This information is available from sample ballots and can be assembled prior to the election.

- **Logic and Accuracy Test (LAT) Ballot Images and CVR:**
    - When working with states and counties that want quick turnaround of our audits during the rush of the election period, it is required that we obtain the Ballot Style Master PDFs as well as the ballot images and CVR from the Logic and Accuracy Test (LAT). We require that the CVR is annotated with the "Ballot Style" so we can easily use these images to prepare our target map.


### Guides:
- [Exporting Guide](user-guide/exporting_guide.md) -- Guide for election staff to export ballot images, Cast-vote records, and Ballot Style Masters from ES&S, Liberty Vote, or Hart systems.
    - [Liberty Vote Exporting Guide](user-guide/dom_exporting_guide.md) -- step-by-step instructions for exporting ballot images, cast vote records, and ballot style masters from the Liberty Vote voting system.
    - [ES&S Exporting Guide](user-guide/ess_exporting_guide.md) -- step-by-step instructions for exporting ballot images, cast vote records, and ballot style masters from the Election Software & Systems (ES&S) voting system.
    - [Hart Exporting Guide](user-guide/hart_exporting_guide.md) -- step-by-step instructions for exporting ballot images, cast vote records, and ballot style masters from the Hart InterCivic voting system.

### Creating an Account
- **Registration:** You must register on the <https://AuditEngine.org> website to create a user identity


### Creating a Job
- **Name the Job:** Create a job with a name for future reference. You must include the district, election date, and election type to distinguish it from other jobs you (and others) might submit. We use the naming convention as follows:
    ST_County_YYYYMMDD, like CA_SanDiego_20201103.
- **Image Files:**
    - **Direct Uploading:** We recommend that you upload your archives directly to our site using our browser interface, which has no limit to the size of each file uploaded.
    - **Send Files on USB drive or thumbdrive:** It is common that files are very large, and then it may be more convenient to send us the data. However, please use direct uploading if possible.

- **Cast Vote Records File(s) (CVR Files):** 
    - A cast-vote record file (CVR) provides the result of the election as determined by the voting system. 
        - A CVR can be broken down to the individual ballot (which is preferred) or it can provide results based on higher level groups, such as precincts or batches.
        - AuditEngine does not require the CVR file, and it does not rely on the CVR file in its own processing of the ballot images.
        - However, AuditEngine will make use of the CVR to a limited extent, if it is available, as follows:
            - To redunce the processing required in the initial pre-scan of the ballots. 
            - If no CVR is provided, all ballot images are prescanned to extract style information from barcodes on hand-marked paper ballots, i.e. which contests are included on each ballot style.
            - If the CVR is provided with style for each ballot, then a full prescan of the ballots is not required. Use of this style information, if incorrect, will be discovered in the style templating and mapping process. Reliance on the style from the CVR does not change the vote extraction process (which is performed without reference to the CVR).
            - To locate discrepancies between the voting-system tabulation and the audit system.
            - Only after AuditEngine has fully extracted the vote, the voting system CVR is compared with that result to provide the discrepancy report. 

    - AuditEngine supports voting-system cast-vote-record (CVR) files in vendor-defined formats and in the new "Common Data Format" as defined by NIST or variants.
        - ES&S Legacy Format: 
            - This is a table-oriented format which results in a reasonable size and number of files.
            - Use CSV (character separated data) or .xlsx format. 
            - Please limit the size of any single .xlsx file to no more than 99,999 records (100,000) lines by splitting into several files if needed. 
            - Please compress each file using ZIP.
        - Liberty Vote Legacy Format:
            - This is a CSV "tidy" format which has only a few columns and many records. 
            - Each record contains fields that identify the data value, and one data value.
            - Please compress each file using ZIP.
            - This format has been generally used for batch or precinct level reports and not broken down by ballot.
        - Liberty Vote JSON CVR format:
            - This format is similar to the NIST standard but is not an exact implementation.
            - It results in typically one JSON file per batch on a given tabulator.
            - For example, in the 2020 Primary in San Francisco, more than 13,000 files resulted.
            - All the files should be combined into a single ZIP file.
        - Other formats:
            - We can add other formats as needed.
   
- **Election Information File (EIF):** AuditEngine generally also requires an Election Information File which provides the official contest names, and options.
  
- **Results Summary:** The system requires the official or unofficial results eiher in CSV, .xlsx format, or as a link to a web-page report, if we support that format. Even if the full CVR is provided, AuditEngine will compare with the final totals in the contests.
  
- **Adjudications File:** After you have completed your first run, you may want to also submit and adjudications files, which essentially amends the AuditEngine result to reflect the review of voter intent from the ballot images on any ballots that are a concern.
  
- **Job Controls:** You can limit the review to given ranges of ballot image numbers or only to certain precincts.


### Processing an Election on AuditEngine
- **Register** with the site and create a user name.
- **Define an election.** The election will contain the uploaded ballot images, official results, and other files from the election office staff.
- **Define an Audit  Job:** You will need to ask an administrator to define a new job and provide access to your account.
    - Once your job has been defined, the job can be launched. There are several phases:
- **Phase 1 -- Uploading files:**
    - The first phase of the process includes uploading ballot images, CVR files and EIF files.
    - The system will inspect the job specification and the input files for format and consistency.
    - Precheck: Consistency checks include comparing the number of ballot images with the number of cast-vote records in the CVR files and that the contests as provided in the EIF can be found in the CVR.
- **Phase 2 -- Generate Style Templates:**
    - After the files have been uploaded as provided in Phase 1, Style Templates can be generated.
    - AuditEngine will visually inspect the ballots and learn the format of ballots that have the same style. Each style has either all or a subset of the contests in the election, and in each style, the location of targets for a given contest option will be in the same location.
- **Phase 3 -- Target Mapping**
    - We now use the helper browser app called TargetMapper. The user will select each style and using a mouse, locate the target for that option.
    - Similar styles can be copied and pasted, and the system will drop any contests not in the new style, and then the user can add any new contests.
    - Multiple users will be able to help perform the mapping by splitting up the range of styles.
    - At the end, the result is exported from TargetMapper. 
    - The map is imported into AuditEngine, and it performs an additional consistency check.
    - Redline proofs are created in a styles report. These proofs must be inspected manually to insure accuracy.
- **Phase 4 -- Vote Extraction and reporting:**
    - After generation of Style Templates and approval of the contest mapping, you can launch the extraction phase.
    - Audit Engine will detect marks on the ballots and create an comprehensive database containing information for each style and each ballot.
    - During this phase, the work will be split up among many separate virtual machines in the cloud-based computing services, which can provision 10s of thousands of virtual machines that run in parallel in massive data centers. This will allow us to finish your job in minutes instead of many hours or days if run on a single machine.
- **Phase 5 -- Comparison and Discrepancy Report**
    - If a detailed CVR is available detailed to the individual ballot, then the compare-cvr (CMPCVR) process is started to compare all the records and generate a discrepancy report.
- **Phase 6 -- Reporting and Adjudication:**
    - After the processing is complete, Audit Engine provides a comprehensive report, and allows interactive inspection of individual ballots and contest to resolve voter-intent in difficult cases.
    - The Adjudications File can then be prepared for future runs.  

### Additional Notes 
- We are working to establish a full-ballot image securty standard which is based on the concept of "Trusted Systems" to ensure that we can trust that the ballot images are an accurate representation of the paper ballots.
- In addition, 
    - **Digital Poll Tape Report:** AuditEngine can perform a digital poll tape audit, which compares the "poll tape" from each of the polling place machines (in digital form) with the official report of election day and early voting use of those machines. 
    - The "Poll List" which provides the totals of all the voters who voted so we can check that all the ballots are represented in the ballot images set. This is an area that needs further standardization.
    - **Hash Manifest:** This file provides the SHA256 (or similar) hash for each file uploaded to the posting service. When the files are uploaded to our cloud-based provider (AWS) they use a slightly different method (etags) and it is important to generate the hash values the same way. 
    - **Computer Code Verification File:** This is at present a proposal to make sure we can trust the scanner hardware. See [Securing Digital Ballot Images to Enable Auditing](https://copswiki.org/Common/M1936)

Copyright (c) Citizens Oversight, Inc.

# LSS — Late-Summer Internship Scanner

Scans for **US internships at well-known firms** in **software engineering, product management, data/analytics and finance/investment** that can run **after an early-summer internship: starting mid/late July 2027 and ending by 2027-09-30**. Sister project of [QJS](https://github.com/Jiang6082/QJS), [PTS](https://github.com/Jiang6082/PTS) and [ECS](https://github.com/Jiang6082/ECS).

**Filters:** US only (incl. US-remote) · known firms only ([list](inputs/known_firms.json)) · pay ≥ $30/hr when the posting states pay · undergrad roles (PhD / MBA / master's-only excluded) · titles naming C++, Java, iOS/Android, embedded or hardware skipped (Python-friendly) · posted in the last 30 days (undated postings kept) · window 2027-07-13 → 2027-09-30 ([config](inputs/config.json))

> **Last scan:** 2026-12-11 &nbsp;•&nbsp; **0 dates fit** &nbsp;•&nbsp; **0 flexible / near miss** &nbsp;•&nbsp; **416 summer, dates not stated** &nbsp;•&nbsp; **43 new** &nbsp;•&nbsp; 2 closed postings dropped

**Jump to:** [✅ Dates fit](#-dates-fit) · [🟡 Flexible](#-flexible-start--near-miss) · [⚪ Dates not stated](#-summer-2027--dates-not-stated) · [🆕 New](#-new-since-last-scan) · [How it works](#how-it-works) · [How to run](#how-to-run) · [CSV of everything](reports/roles.csv)

| Bucket | What it means | What to do |
|---|---|---|
| ✅ **Dates fit** | The posting's own dates (or start + length) land inside 2027-07-13 → 2027-09-30 | Apply |
| 🟡 **Flexible / near miss** | Flexible, rolling or multiple start dates; off-cycle; Summer/Fall; a start inside the window with no end date; or a few days outside it | Apply, then confirm dates with the recruiter |
| ⚪ **Dates not stated** | Summer 2027 role whose posting gives no dates | Ask whether a late-July start is possible before investing in the application |

Posted: the most recent date the role was posted on any board. Py: ✓ = posting mentions Python · ✗ = mentions only other languages · blank = none listed. UG: ✓ = posting explicitly includes undergraduates · blank = description read, no degree level stated · ? = description couldn't be read, check the posting. Roles requiring a Master's, PhD, MBA or JD are removed ([what was removed](reports/degree_screen.md)).

---

## ✅ Dates fit

_None right now._

---

## 🟡 Flexible start / near miss

_None right now._

---

## ⚪ Summer 2027 — dates not stated

416 roles. The first 60 per track are below; the full list is in [reports/summer_dates_not_stated.md](reports/summer_dates_not_stated.md).

<details>
<summary><strong>💻 Software Engineering</strong> (229)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Activision Blizzard** | Data Platform Engineering Intern | Irvine, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-21 | [Apply](https://xboxgaming.wd1.myworkdayjobs.com/Blizzard_External_Careers/job/Irvine---Blizzard---Blizzard-Way/Blizzard-2027-Summer-Internships---Data-Platform-Engineering_R028358) |
| **Activision Blizzard** | Data Platform Engineering Intern - Data Platform Engineering | Irvine, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-16 | [Apply](https://xboxgaming.wd1.myworkdayjobs.com/Blizzard_External_Careers/job/Irvine---Blizzard---Blizzard-Way/Blizzard-2027-Summer-Internships---Data-Platform-Engineering_R028358) |
| **Activision Blizzard** | Game Systems Engineering Intern | United States | Summer 2027 dates not stated |  |  | ? | 2026-11-13 | [Apply](https://xboxgaming.wd1.myworkdayjobs.com/External/job/Middleton/Activision-2027-Summer-Internships---Game-Systems-Engineering_R028106) |
| **Activision Blizzard** | Site Reliability Engineering Intern | Irvine, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://xboxgaming.wd1.myworkdayjobs.com/Blizzard_External_Careers/job/Irvine---Blizzard---Blizzard-Way/Blizzard-2027-Summer-Internships---Site-Reliability-Engineering_R028427) |
| **Amazon** | Software Developer Engineer Intern | San Jose, CA; San José Province, San José, Costa Rica | term dates not stated |  | ✓ | ✓ | 2026-11-30 | [Apply](https://amazon.jobs/en/jobs/10617199/software-dev-engineer-intern) |
| **Amazon** | Software Engineer Intern | San Francisco, CA | Summer 2027 dates not stated |  |  | ✓ | 2026-12-08 | [Apply](https://atoz.amazon/en-us/jobs/job/10621263) |
| **Amazon** | Software Engineering Intern | San Francisco, CA; San Francisco, California, USA | Summer 2027 dates not stated | $53/hr |  | ✓ | 2026-12-08 | [Apply](https://atoz.amazon/en-us/jobs/job/10619681) |
| **Cisco** | Software Engineer Data & AI I - Intern - United States 🆕 | Fulton, MD | term dates not stated |  |  | ? | 2026-12-09 | [Apply](https://cisco.wd5.myworkdayjobs.com/en-US/cisco_careers/job/Fulton-Maryland-US/Software-Engineer-Data---AI-I--Intern----United-States_2033704) |
| **Cisco** | Software Engineer Full Stack Backend I - Intern - United States | Fulton, MD +1 | term dates not stated |  |  | ? | 2026-12-09 | [Apply](https://cisco.wd5.myworkdayjobs.com/en-US/cisco_careers/job/Fulton-Maryland-US/Software-Engineer-Full-Stack-Backend-I--Intern----United-States_2033710) |
| **Microsoft** | Information Security Engineering Intern, Detection and Response | Sunnyvale, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $45/hr | ✓ | ✓ | 2026-12-08 | [Apply](https://jobs.smartrecruiters.com/LinkedIn3/744000166069249) |
| **Microsoft** | Software Engineer Intern - CoreAI | SF; Redmond, WA +3 | Summer 2027 dates not stated | $52/hr |  | ✓ | 2026-12-07 | [Apply](https://apply.careers.microsoft.com/careers/job/1970393557114913) |
| **Microsoft** | Software Engineer Intern, Fullstack Product (Web + Services) | Multiple Locations, United States; Redmond, WA | Summer 2027 dates not stated | $33/hr | ✓ | ✓ | 2026-12-01 | [Apply](https://apply.careers.microsoft.com/careers?query=intern&start=0&location=untied+states&sort_by=relevance&filter_include_remote=1&filter_include_relocation=0&pid=1970393556922922) |
| **NVIDIA** | Developer Relationship Management Intern - NVIDIA DRIVE Automotive - Summer 2027 | Santa Clara, CA | Summer 2027 dates not stated | $62/hr |  | ? | 2026-11-30 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Developer-Relationship-Management-Intern--NVIDIA-DRIVE-Automotive---Summer-2027_JR2029332) |
| **NVIDIA** | Developer Technology Intern | Santa Clara, CA; Canada +1 | Summer 2027 dates not stated |  |  | ? | 2026-11-25 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Developer-Technology-Intern--AI---Summer-2027_JR2030178) |
| **NVIDIA** | Developer Technology Intern, AI | Santa Clara, CA | Summer 2027 dates not stated |  |  | ✓ | 2026-11-24 | [Apply](https://jobs.nvidia.com/careers/job/893398824101) |
| **NVIDIA** | Software Engineer Intern, Simulation Technology | Santa Clara, CA; Canada +1 | Summer 2027 dates not stated |  |  | ? | 2026-11-25 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Software-Engineering-Intern--Simulation-Technology---Summer-2027_JR2029531) |
| **NVIDIA** | Software Engineering Intern | Canada; Santa Clara, CA +2 | Summer 2027 dates not stated |  | ✓ | ✓ | 2026-11-24 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/NVIDIA-2027-Internships--Software-Engineering_JR2023495) |
| **NVIDIA** | Software Engineering Intern, Simulation Technology | Santa Clara, CA | Summer 2027 dates not stated |  | ✓ | ✓ | 2026-11-25 | [Apply](https://jobs.nvidia.com/careers/job/893398660005) |
| **Oracle** | OCI Intern Conversion - Undergrad Software Engineer Full-Time - Nashville - TN - Summer 2027 | Nashville, TN | Summer 2027 dates not stated |  |  | ✓ | 2026-12-03 | [Apply](https://careers.oracle.com/jobs/#en/sites/jobsearch/job/352642) |
| **Palantir** | Forward Deployed Software Engineer Intern, US Government | Washington, DC | Summer 2027 dates not stated | $58/hr | ✓ |  | 2026-12-03 | [Apply](https://jobs.lever.co/palantir/e6ff8bf2-135e-474d-ad37-24f490ae1dd2) |
| **Palantir** | Software Engineer Intern, Production Infrastructure | Seattle, WA; Washington, DC | Summer 2027 dates not stated | $61/hr | ✓ |  | 2026-12-03 | [Apply](https://jobs.lever.co/palantir/373367a9-3160-49d8-b7af-2efec062fad1) |
| **Pinterest** | Software Engineer Intern | Remote in USA | Summer 2027 dates not stated | $52/hr | ✓ | ✓ | 2026-12-08 | [Apply](https://www.pinterestcareers.com/jobs/?gh_jid=8443043) |
| **Pinterest** | Software Engineer Intern, AI Enablement | San Francisco, CA; Seattle, WA | Summer 2027 dates not stated | $48-64/hr | ✓ | ✓ | 2026-12-07 | [Apply](https://www.pinterestcareers.com/jobs/8443043/software-engineer-intern-ai-enablement-usa/) |
| **Salesforce** | DevOps Engineer Intern, Security & Government 🆕 | San Francisco, CA; Bellevue, WA | Summer 2027 dates not stated | $43-52/hr | ✓ |  | 2026-12-10 | [Apply](https://salesforce.wd12.myworkdayjobs.com/Futureforce_Internships/job/California---San-Francisco/Summer-2027-Intern---DevOps-Engineer---Security---Government_JR364927-1) |
| **Salesforce** | Summer 2027 Intern - DevOps Engineer - Security & Government 🆕 | California, USA +2; California - San Francisco +1 | Summer 2027 dates not stated | $54/hr | ✓ |  | 2026-12-11 | [Apply](https://salesforce.wd12.myworkdayjobs.com/en-US/external_career_site/job/California---San-Francisco/Summer-2027-Intern---DevOps-Engineer---Security---Government_JR364927-2) |
| **Samsung** | 5G vRAN Automation Intern | Plano, TX | term dates not stated |  |  | ? | 2026-11-23 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/6555-Excellence-Way-Plano-TX-USA/XMLNAME-5G-vRAN-Automation-Intern_R122025) |
| **Samsung** | Architecture Research Engineer Intern - MoE Placement for Serving at Scale | San Jose, CA | term dates not stated | $28-68/hr |  |  | 2026-11-18 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8208494003) |
| **Samsung** | Generative AI Software Engineer Intern | San Jose, CA | term dates not stated | $28-68/hr | ✓ | ✓ | 2026-12-08 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8227801003) |
| **Samsung** | Software Development Engineer Intern | Mountain View, CA | term dates not stated |  | ✓ | ✓ | 2026-11-24 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/645-Clyde-Avenue-Mountain-View-CA-USA/Software-Development-Engineer---Intern_R122018) |
| **Tesla** | Automated Diagnostics Intern | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-08 | [Apply](https://www.tesla.com/careers/search/job/292511) |
| **Tesla** | CAE Engineer Intern - Drive Systems | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-02 | [Apply](https://www.tesla.com/careers/search/job/291767) |
| **Tesla** | Manufacturing Test and Engineering Software Intern - Manufacturing Test Engineering - Software | Palo Alto, CA; Houston, TX +4 | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://www.tesla.com/careers/search/job/291706) |
| **Tesla** | Software Engineer Intern - Engineering Automation Software Engineer - Vehicle Engineering | Palo Alto, CA; Fremont, CA +1 | Summer 2027 dates not stated |  |  | ? | 2026-12-08 | [Apply](https://www.tesla.com/careers/search/job/291577) |
| **Tesla** | Software Engineer Intern - Robotaxi | Austin, TX | Summer 2027 dates not stated |  |  | ? | 2026-12-04 | [Apply](https://www.tesla.com/careers/search/job/291830) |
| **TikTok** | Software Engineer Intern - Infrastructure Distributed Storage | San Jose, CA | term dates not stated | $45/hr |  | ✓ | 2026-12-08 | [Apply](https://jobs.bytedance.com/en/position/7714139341548554501/detail) |
| **TikTok** | Software Engineer Intern, CIS | San Jose, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $45/hr | ✓ | ✓ | 2026-12-01 | [Apply](https://joinbytedance.com/search/7713877957139810613) |
| **Waymo** | Infrastructure Software Engineer Intern, Simulation | Mountain View, CA | Summer 2027 dates not stated | $60/hr | ✓ | ✓ | 2026-12-09 | [Apply](https://careers.withwaymo.com/jobs/2027-summer-intern-bs-infrastructure-software-engineer-simulation-mountain-view-california-united-states?gh_jid=8465430) |
| **Waymo** | Software Engineer Intern - Multiple Teams | Mountain View, CA | Summer 2027 dates not stated | $60/hr | ✓ | ✓ | 2026-12-10 | [Apply](https://careers.withwaymo.com/jobs?gh_jid=8465430) |
| **Anduril** | 2027 Engineering Systems Intern | Costa Mesa, California, United States | term dates not stated; 12+ weeks, so a late-July start would run into October | $34-50/hr | ✓ | ✓ | 2026-11-19 | [Apply](https://boards.greenhouse.io/andurilindustries/jobs/5302147007?gh_jid=5302147007) |
| **Anduril** | Business Systems Engineer Intern | Costa Mesa, CA; Costa Mesa, California, United States | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $28-45/hr | ✓ | ✓ | 2026-11-30 | [Apply](https://boards.greenhouse.io/andurilindustries/jobs/5300647007) |
| **Anduril** | Business Systems Engineer Intern, AES | Costa Mesa, CA; Costa Mesa, California, United States | Summer 2027 dates not stated |  | ✓ |  | 2026-11-30 | [Apply](https://job-boards.greenhouse.io/andurilindustries/jobs/5275848007) |
| **Cerebras** | System Engineer Intern | Sunnyvale, CA | term dates not stated |  | ✓ | ✓ | 2026-12-09 | [Apply](https://jobs.ashbyhq.com/cerebras/088ea695-e264-447a-a5ce-b1534b0bac6b) |
| **SambaNova** | Cloud Platform Engineer Intern | San Jose, CA | Summer 2027 dates not stated |  |  |  | 2026-11-25 | [Apply](https://sambanova.ai/company/careers/job-openings?gh_jid=6271352004) |
| **SambaNova** | Cloud Platform Engineer Intern - San Jose | San Jose, CA | term dates not stated |  |  |  | 2026-11-26 | [Apply](https://sambanova.ai/sambanova-available-positions/?gh_jid=6271352004) |
| **SambaNova** | DFT Engineer Intern | Austin, TX; San Jose, CA | Summer 2027 dates not stated |  |  |  | 2026-11-25 | [Apply](https://sambanova.ai/company/careers/job-openings?gh_jid=6271345004) |
| **SambaNova** | ML Infrastructure Engineer Intern | Austin, TX; San Jose, CA +1 | Summer 2027 dates not stated |  |  |  | 2026-11-26 | [Apply](https://sambanova.ai/company/careers/job-openings?gh_jid=6271289004) |
| **SambaNova** | Runtime Engineer Intern | Austin, TX; San Jose, CA +1 | Summer 2027 dates not stated |  |  |  | 2026-11-24 | [Apply](https://sambanova.ai/sambanova-available-positions/?gh_jid=6270727004) |
| **Shield AI** | 2027 Summer Intern - Solution Systems Engineer (6537, 6540, 6541) | San Diego, CA, US; Arlington, VA, US | Summer 2027 dates not stated |  |  | ✓ | 2026-11-12 | [Apply](https://jobs.ashbyhq.com/shield/354d464d-ca91-4ce3-bd3f-d811b13755be) |
| **Shield AI** | 2027 Summer Intern - X-BAT Engineering Avionics - 5923 | Dallas, TX, US | Summer 2027 dates not stated | $35-75/hr |  |  | 2026-11-25 | [Apply](https://jobs.ashbyhq.com/shield/aa894b5e-8101-4980-a716-785ce34e1286) |
| **Shield AI** | Software Engineering Intern | Dallas, TX | Summer 2027 dates not stated | $35-75/hr | ✓ | ✓ | 2026-12-01 | [Apply](https://jobs.ashbyhq.com/shield/f96617c2-a120-4b3b-844d-790fcda42503/application?embed=true) |
| **Shield AI** | Summer 2027 - Software Engineer Intern | San Diego, CA, US; Seattle, WA, US +2 | Summer 2027 dates not stated; 10-week program |  | ✓ | ✓ | 2026-11-12 | [Apply](https://jobs.ashbyhq.com/shield/db04c516-d21a-449c-8bfd-1cf830eafb5a) |
| **Skydio** | Autonomy Engineer Intern - Autonomy Infrastructure - Systems and Tools - 2027 - HQ | San Mateo, CA | term dates not stated | $47/hr | ✓ | ✓ | 2026-12-02 | [Apply](https://jobs.ashbyhq.com/skydio/ec82eb16-a5b4-46e7-827a-326b33d7d2cb) |
| **Skydio** | Systems Engineering Intern | San Mateo, California, United States | term dates not stated | $47/hr | ✓ | ✓ | 2026-12-11 | [Apply](https://jobs.ashbyhq.com/skydio/33f1f123-8cec-4e6a-b125-e8831603a62a) |
| **Arrowstreet Capital** | Quantitative Developer Intern, Summer 2027 | Boston | Summer 2027 dates not stated |  |  | ? | 2026-11-12 | [Apply](https://arrowstreetcapital.wd5.myworkdayjobs.com/Campus_Careers/job/Boston/Quantitative-Developer-Intern--Summer-2027_R1506) |
| **Schonfeld** | Platform Engineering Intern | New York, NY; New York, New York, United States | Summer 2027 dates not stated | $48/hr | ✓ |  | 2026-11-16 | [Apply](https://job-boards.greenhouse.io/schonfeld/jobs/8171699) |
| **Verition** | Technology Intern | Chicago, CT | Summer 2027 dates not stated; 10-week program | $72-96/hr | ✓ | ✓ | 2026-12-02 | [Apply](https://job-boards.greenhouse.io/veritiongroupllcinternships/jobs/5260449007) |
| **Ally** | Technology Intern, Software Engineering | Detroit, MI; Charlotte, NC | Summer 2027 dates not stated |  |  | ? | 2026-12-07 | [Apply](https://ally.wd1.myworkdayjobs.com/Ally/job/Charlotte-NC/Summer-2027-Internship---Technology---Software-Engineering_R2600501) |
| **Cboe** | DevOps Intern | Overland Park, KS | Summer 2027 dates not stated |  |  | ? | 2026-11-12 | [Apply](https://cboe.wd1.myworkdayjobs.com/external_career_cboe/job/Overland-Park-OPX/Trade-Desk-Intern_R-4659) |
| **CME Group** | Cyber Defense Monitoring Intern | Chicago, IL | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://cmegroup.wd1.myworkdayjobs.com/cme_careers/job/Chicago---20-S-Wacker/Cyber-Defense-Monitoring-Internship---Summer-2027_35072) |
| **GEICO** | TDP Software and AI Intern | Palo Alto, CA; NYC +1 | Summer 2027 dates not stated |  |  | ? | 2026-12-08 | [Apply](https://geico.wd1.myworkdayjobs.com/en-US/External/job/Bethesda-MD/TDP-Software-and-AI-Internship_R0067024) |

_+169 more in the full list._

</details>

<details>
<summary><strong>📱 Product Management</strong> (15)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Shield AI** | Program Manager, Intern Experience | Seattle, WA, US | term dates not stated |  |  |  | 2026-11-17 | [Apply](https://jobs.ashbyhq.com/shield/af061c1a-f291-4540-be30-2df5adc22cc5) |
| **PNC** | Product Innovation Intern | Philadelphia, PA; Pittsburgh, PA | Summer 2027 dates not stated |  |  | ? | 2026-12-07 | [Apply](https://pnc.wd5.myworkdayjobs.com/External/job/PA---Pittsburgh-15222/Product-Innovation-Undergraduate-Intern_R243716-1) |
| **State Street** | Liquidity Product Intern - Liquidity Product Team | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-12-02 | [Apply](https://statestreet.wd1.myworkdayjobs.com/Global/job/Boston-Massachusetts/State-Street-Product-Office---Liquidity-Product-Team--Summer-Internship-2027_R-801794) |
| **CrowdStrike** | IT Launch Intern 🆕 | Austin, TX; Redmond, WA +1 | Summer 2027 dates not stated |  |  | ? | 2026-12-10 | [Apply](https://crowdstrike.wd5.myworkdayjobs.com/crowdstrikecareers/job/USA---Sunnyvale-CA/IT-Launch-Intern--Summer-2027-_R31046) |
| **CoStar Group** | Product Intern | Richmond, VA | Summer 2027 dates not stated |  |  | ? | 2026-12-07 | [Apply](https://costar.wd1.myworkdayjobs.com/confidential/job/US-VA-Richmond---CoStar-Tower/Product-Intern---Richmond--VA--Summer-2027-_R39900-1) |
| **DocuSign** | Product Manager Intern | Seattle, WA; SF +2 | term dates not stated; 13+ weeks, so a late-July start would run into October | $38-44/hr |  | ✓ | 2026-11-25 | [Apply](https://careers.docusign.com/jobs/32541?icims=1&lang=en-us) |
| **DocuSign** | Product Manager Intern - Abuse Protection | Seattle, WA; SF | term dates not stated; 13+ weeks, so a late-July start would run into October | $38-44/hr |  | ✓ | 2026-11-25 | [Apply](https://careers.docusign.com/jobs/32212?icims=1&lang=en-us) |
| **T-Mobile** | Product Owner Intern | Bellevue, WA; Overland Park, KS | Summer 2027 dates not stated |  |  | ? | 2026-12-08 | [Apply](https://tmobile.wd1.myworkdayjobs.com/External/job/Bellevue-Washington/Summer-2027-Product-Owner-Internship_REQ383605) |
| **Trimble** | Product Management Intern | Westminster, CO | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://trimble.wd1.myworkdayjobs.com/en-US/TrimbleCareers/job/US---CO-Westminster/Product-Management-Intern_R58296) |
| **Zebra Technologies** | Product Management Intern, Gen AI | Holtsville, NY | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://zebra.wd501.myworkdayjobs.com/Zebra_careers/job/Holtsville-New-York/XMLNAME-2027-Summer-Internship--US----Gen-AI--Product-Management_JR103655) |
| **CVS Health** | Store Brands Corporate Internship | Woonsocket, RI | Summer 2027 dates not stated |  |  | ? | 2026-11-18 | [Apply](https://cvshealth.wd1.myworkdayjobs.com/CVS_Health_Careers/job/RI---Woonsocket/Store-Brands-Corporate-Internship---Summer-2027_R1106847) |
| **Elevance Health** | Behavioral Health Product Management Intern | Atlanta, GA | Summer 2027 dates not stated |  |  | ? | 2026-12-03 | [Apply](https://elevancehealth.wd1.myworkdayjobs.com/ELV-ET/job/GA-ATLANTA-740-W-PEACHTREE-ST-NW/Behavioral-Health-Product-Management-Intern--Summer-2027_JR211600-1) |
| **iHeartMedia** | Digital Product Management Intern | NYC | Summer 2027 dates not stated |  |  | ? | 2026-12-04 | [Apply](https://iheartmedia.wd5.myworkdayjobs.com/External_iHM/job/New-York-NY-55th-St/Digital-Product-Management-Intern_Req39758-3) |
| **Philips** | Upstream Product Management Intern | Bedford, MA | Summer 2027 dates not stated |  |  | ? | 2026-11-15 | [Apply](https://philips.wd3.myworkdayjobs.com/jobs-and-careers/job/Bedford-Massachusetts-United-States/Intern---Upstream-Product-Management--MBA---PhD----Bedford--MA---Summer-2027_593145) |
| **Roche** | Product Definition Intern - Multiple Teams | Santa Clara, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-02 | [Apply](https://roche.wd3.myworkdayjobs.com/roche-ext/job/Santa-Clara/XMLNAME-2027-Summer-Intern---Product-Definition----Roche-Diagnostic-Solution--RDS---Computational-Science-and-Informatics--CSI----Pathology-Lab-Solution_202611-130687) |

</details>

<details>
<summary><strong>📊 Data / Analytics / ML</strong> (162)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Amazon** | Data Scientist Intern | Foster City, CA | Summer 2027 dates not stated; 13+ weeks, so a late-July start would run into October |  | ✓ | ✓ | 2026-11-18 | [Apply](https://jobs.lever.co/zoox/c6d372ce-1203-4d34-bd3e-f637e7d23483) |
| **Atlassian** | Financial Data Analyst Intern | SF; San Francisco, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $53/hr |  |  | 2026-12-02 | [Apply](https://careers-americas.icims.com/jobs/27403/financial-data-analyst-intern%2c-2027-summer-u.s./job) |
| **Cisco** | Data Engineer I Intern | Research Triangle Park, NC | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://cisco.wd5.myworkdayjobs.com/Cisco_Careers/job/RTP-North-Carolina-US/Data-Engineer-I--Intern----United-States_2030131) |
| **Microsoft** | Applied Scientist: Internship Opportunities - Turing | Redmond, WA | term dates not stated | $52/hr |  | ✓ | 2026-12-01 | [Apply](https://apply.careers.microsoft.com/careers/job/1970393557050150) |
| **NVIDIA** | Agentic AI Engineer Intern - Summer 2027 | Canada; Santa Clara, CA +2 | Summer 2027 dates not stated | $62/hr |  | ? | 2026-12-04 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Agentic-AI-Engineer-Intern---Summer-2027_JR2028524) |
| **NVIDIA** | AI and Quant Devtech Engineering Intern | Canada; Santa Clara, CA +1 | Summer 2027 dates not stated |  |  | ? | 2026-11-25 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/AI-and-Quant-DevTech-Engineering-Intern---Summer-2027_JR2030517) |
| **NVIDIA** | AI and Quant DevTech Engineering Intern - Summer 2027 | Santa Clara, CA | Summer 2027 dates not stated | $62/hr |  | ? | 2026-11-24 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/AI-and-Quant-DevTech-Engineering-Intern---Summer-2027_JR2030517) |
| **NVIDIA** | Finance AI Engineer Intern | Canada; Santa Clara, CA +1 | Summer 2027 dates not stated |  |  | ? | 2026-11-25 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Finance-AI-Engineering-Intern---Summer-2027_JR2029131) |
| **NVIDIA** | Finance AI Engineering Intern | Santa Clara, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-19 | [Apply](https://nvidia.wd5.myworkdayjobs.com/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Finance-AI-Engineering-Intern---Summer-2027_JR2029131) |
| **NVIDIA** | Finance AI Engineering Intern - Summer 2027 | Santa Clara, CA | Summer 2027 dates not stated | $62/hr |  | ? | 2026-11-19 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Finance-AI-Engineering-Intern---Summer-2027_JR2029131) |
| **Samsung** | AI Storage Systems Engineering Intern | San Jose, CA | Summer 2027 dates not stated | $28-68/hr | ✓ | ✓ | 2026-12-02 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8221383003) |
| **Samsung** | Architecture Research Engineer Intern, Agentic AI Workload Characterization | San Jose, CA | Summer 2027 dates not stated | $28-68/hr |  |  | 2026-11-18 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8208600003) |
| **Samsung** | Data Engineer Intern | Plano, TX | term dates not stated |  | ✓ | ✓ | 2026-11-24 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/6555-Excellence-Way-Plano-TX-USA/Data-Engineer-Intern_R122374) |
| **Samsung** | Intern - AI Storage Systems Engineering | San Jose, CA | term dates not stated | $28-68/hr | ✓ | ✓ | 2026-12-02 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8221383003) |
| **Samsung** | Intern - Architecture Research Engineer - Agentic AI Workload Characterization | San Jose, CA | term dates not stated | $28-68/hr |  |  | 2026-11-19 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8208600003) |
| **Samsung** | LLM Inference Acceleration Architecture Intern - Moe & Attention-FFN Disaggregation | San Jose, CA | term dates not stated | $28-68/hr | ✓ |  | 2026-11-25 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8216717003) |
| **TikTok** | Machine Learning Engineer Intern | San Jose, CA | Summer 2027 dates not stated | $45-60/hr | ✓ | ✓ | 2026-11-13 | [Apply](https://lifeattiktok.com/search/7667338938890930437) |
| **TikTok** | Machine Learning Engineer Intern, Data-Global E-Commerce-Search | San Jose, CA | Summer 2027 dates not stated | $45/hr | ✓ | ✓ | 2026-11-13 | [Apply](https://lifeattiktok.com/search/7698822572474583301) |
| **TikTok** | Machine Learning Engineer Intern, Global Monetization Product and Technology 🆕 | San Jose, CA | Summer 2027 dates not stated | $45-60/hr | ✓ | ✓ | 2026-12-11 | [Apply](https://lifeattiktok.com/search/7716921021072296245) |
| **Waymo** | Intern | Mountain View, CA | Summer 2027 dates not stated | $60/hr | ✓ | ✓ | 2026-12-09 | [Apply](https://careers.withwaymo.com/jobs?gh_jid=8464008) |
| **Waymo** | Machine Learning Engineer Intern | Mountain View, CA | Summer 2027 dates not stated | $60/hr | ✓ | ✓ | 2026-12-08 | [Apply](https://careers.withwaymo.com/jobs/2027-summer-intern-bs-ms-machine-learning-engineer-mountain-view-california-united-states?gh_jid=8464008) |
| **Anduril** | Machine Learning Engineer Intern | Santa Ana, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $42-60/hr | ✓ | ✓ | 2026-11-18 | [Apply](https://boards.greenhouse.io/andurilindustries/jobs/5274037007) |
| **SambaNova** | AI Performance Engineer Intern | Austin, TX; San Jose, CA +1 | Summer 2027 dates not stated |  |  |  | 2026-11-26 | [Apply](https://sambanova.ai/company/careers/job-openings?gh_jid=6271183004) |
| **SambaNova** | Machine Learning Engineer Intern | Austin, TX; San Jose, CA +1 | Summer 2027 dates not stated |  |  |  | 2026-11-26 | [Apply](https://sambanova.ai/company/careers/job-openings?gh_jid=6271395004) |
| **Baird** | Finance Data & Analytics Intern | Milwaukee, WI | Summer 2027 dates not stated |  |  | ? | 2026-12-09 | [Apply](https://baird.wd1.myworkdayjobs.com/careers/job/WI-Milwaukee/Internship---Finance-Data---Analytics--Year-Roud--Immediate-Start-_R20261394-2) |
| **Piper Sandler** | Data Engineering Intern | Minneapolis, MN | Summer 2027 dates not stated |  |  | ? | 2026-11-19 | [Apply](https://pipersandler.wd501.myworkdayjobs.com/Piper_Sandler_Careers/job/Minneapolis-MN---HQ/XMLNAME-2027-Summer-Internship-Program---Data-Engineering_R-100805) |
| **Stifel** | Data Analyst Intern | St. Louis, MO | Summer 2027 dates not stated |  | ✓ |  | 2026-12-09 | [Apply](https://careers-stifel.icims.com/jobs/11510/job?mobile=true&needsRedirect=false) |
| **Stifel** | Data Analyst Intern - Summer 2027 | St. Louis, MO | Summer 2027 dates not stated |  | ✓ |  | 2026-12-09 | [Apply](https://stifel.jibeapply.com/jobs/11510?icims=1&lang=en-us) |
| **Allstate** | Supply Management & Data Analytics Intern - Summer 2027 | Remote - USA | Summer 2027 dates not stated |  |  | ? | 2026-12-08 | [Apply](https://allstate.wd5.myworkdayjobs.com/en-US/allstate_careers/job/USA---IL-Remote/Supply-Management---Data-Analytics-Intern--Summer-2027-_R36103) |
| **CME Group** | Data & Analytics Intern | Chicago, IL | Summer 2027 dates not stated |  |  | ? | 2026-12-07 | [Apply](https://cmegroup.wd1.myworkdayjobs.com/en-US/cme_careers/job/Chicago---20-S-Wacker/Data---Analytics-Intern---Summer-2027_35094) |
| **CME Group** | Quantitative Data & AI Analytics Intern | NYC | term dates not stated |  |  | ? | 2026-11-18 | [Apply](https://cmegroup.wd1.myworkdayjobs.com/en-US/cme_careers/job/New-York---300-Vesey-Street/Quantitative-Data---AI-Analytics-Intern---Year-Round_35061) |
| **Marsh McLennan** | Data Science Intern | Raleigh, NC +1 | term dates not stated |  |  | ? | 2026-11-18 | [Apply](https://mmc.wd1.myworkdayjobs.com/en-US/careers/job/Raleigh---Sugar-Bush/Data-Science-Intern_R_373306) |
| **Nasdaq** | Data Engineering Intern | Denver, CO | Summer 2027 dates not stated |  |  | ? | 2026-11-24 | [Apply](https://nasdaq.wd1.myworkdayjobs.com/Global_External_Site/job/Denver-18-Street/Data-Engineering-Intern---2027-Summer-Internship_R0027379) |
| **PNC** | Data, Modeling, and Analytics Intern - Modeling | Tysons, VA; Pittsburgh, PA +1 | Summer 2027 dates not stated |  |  | ? | 2026-12-07 | [Apply](https://pnc.wd5.myworkdayjobs.com/External/job/NJ---East-Brunswick/Data--Modeling--and-Analytics-Undergraduate-Intern_R243877-1) |
| **S&P Global** | Machine Learning Engineer - Summer Intern 2027 | Cambridge, MA +1 | Summer 2027 dates not stated |  |  | ? | 2026-12-07 | [Apply](https://spgi.wd5.myworkdayjobs.com/en-US/spgi_careers/job/Cambridge-MA/Machine-Learning-Engineer---Summer-Intern-2027_331714-1) |
| **State Street** | AI Engineer Intern | Cambridge, MA | Summer 2027 dates not stated |  |  | ? | 2026-11-18 | [Apply](https://statestreet.wd1.myworkdayjobs.com/Global/job/Cambridge-Massachusetts/AI-Engineering-Intern---Full-time-Internship--Jan---June-2027-_R-801273) |
| **The Hartford** | Intern - Model & AI Risk Management | Hartford, CT | term dates not stated |  |  | ? | 2026-12-01 | [Apply](https://thehartford.wd5.myworkdayjobs.com/en-US/careers_external/job/Hartford-CT/Intern--Model---AI-Risk-Management_R2627969) |
| **The Hartford** | Model & AI Risk Management Intern | Hartford, CT | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://thehartford.wd5.myworkdayjobs.com/Careers_External/job/Hartford-CT/Intern--Model---AI-Risk-Management_R2627969) |
| **Travelers** | Data Science Leadership Development Program - DSLDP Intern | Hartford, CT +1 | term dates not stated |  |  | ? | 2026-11-30 | [Apply](https://travelers.wd5.myworkdayjobs.com/en-US/external/job/CT---Hartford/Data-Science-Leadership-Development-Program--DSLDP--Intern_R-53886-1) |
| **Travelers** | Data Science Leadership Development Program Intern | Hartford, CT; St Paul, MN | term dates not stated |  |  | ? | 2026-11-30 | [Apply](https://travelers.wd5.myworkdayjobs.com/External/job/CT---Hartford/Data-Science-Leadership-Development-Program--DSLDP--Intern_R-53886-1) |
| **BlackRock** | CUNY Sophomore Intern - Technology - Data Analytics & Modeling | NYC | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://blackrock.wd1.myworkdayjobs.com/BlackRock_Early_Careers_Program/job/New-York-NY/XMLNAME-2027-CUNY-Sophomore-Internship-Program---Technology---Data-Analytics---Modeling---New-York_R267344) |
| **Calamos** | Data Engineering Intern | Naperville, IL | Summer 2027 dates not stated |  |  |  | 2026-11-21 | [Apply](https://recruiting2.ultipro.com/cal1001cala/JobBoard/46b96419-fba6-4dd0-a5fa-715bdfcf845b/OpportunityDetail?opportunityId=fcc43164-f08a-4252-aa1b-4707337a92d4) |
| **Cambridge Associates** | Data Science & AI Engineer Intern | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-12-03 | [Apply](https://cambridgeassociates.wd5.myworkdayjobs.com/Handshake/job/Boston/Data-Science---AI-Engineer-Internship-Program_JR0000493) |
| **Cambridge Associates** | Data Science & AI Engineer Internship Program | Boston, MA | term dates not stated |  |  | ? | 2026-12-03 | [Apply](https://cambridgeassociates.wd5.myworkdayjobs.com/en-US/handshake/job/Boston/Data-Science---AI-Engineer-Internship-Program_JR0000493) |
| **DraftKings** | Data Engineer Intern | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-11-19 | [Apply](https://draftkings.wd1.myworkdayjobs.com/Campus_Career_Portal/job/Boston-MA/Data-Engineer-Intern--Summer-2027-_JR15464) |
| **DraftKings** | Data Engineer Intern - Summer 2027 | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://draftkings.wd1.myworkdayjobs.com/en-US/campus_career_portal/job/Boston-MA/Data-Engineer-Intern--Summer-2027-_JR15464) |
| **Lucid Motors** | ADAS Product Benchmarking & Analytics Intern 🆕 | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $53-72/hr | ✓ | ✓ | 2026-12-11 | [Apply](https://lucidmotors.com/careers/search/5290782007?gh_jid=5290782007) |
| **Lucid Motors** | AI/ML Intern - Vehicle Infotainment - Summer 2027 | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $53-72/hr | ✓ | ✓ | 2026-11-21 | [Apply](https://lucidmotors.com/careers/search/5290923007?gh_jid=5290923007) |
| **Lucid Motors** | AI/ML Intern, Vehicle Infotainment | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $53-72/hr | ✓ | ✓ | 2026-11-20 | [Apply](https://lucidmotors.com/careers/search/5290923007?gh_jid=5290923007) |
| **Lucid Motors** | IT AI Engineering Intern | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $41-57/hr | ✓ | ✓ | 2026-12-09 | [Apply](https://lucidmotors.com/careers/search/5290776007?gh_jid=5290776007) |
| **Rivian** | UIUC Research Park Intern - ML AI Motor Controls Algorithm | Champaign, IL | term dates not stated | $51/hr | ✓ | ✓ | 2026-12-10 | [Apply](https://us-careers-rivian.icims.com/jobs/40046/job) |
| **Zynga** | Ad Research & Measurement Intern | San Mateo, CA | term dates not stated | $38/hr |  |  | 2026-11-25 | [Apply](https://job-boards.greenhouse.io/zyngaearlycareers/jobs/6266006004) |
| **Zynga** | Yield Analyst Intern | San Mateo, CA | term dates not stated | $40/hr |  | ✓ | 2026-11-25 | [Apply](https://job-boards.greenhouse.io/zyngaearlycareers/jobs/6255459004) |
| **Applied Materials** | Data Analyst Intern | Santa Clara, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-28 | [Apply](https://amat.wd1.myworkdayjobs.com/External/job/Santa-ClaraCA/Summer-2027-Data-Finance-Analyst-Intern--Bachelor-s--Santa-Clara--CA-_R2626652) |
| **Applied Materials** | Product Line Management Intern | Santa Clara, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-04 | [Apply](https://amat.wd1.myworkdayjobs.com/External/job/Santa-ClaraCA/Summer-2027-Product-Line-Management-Intern--Bachelor-s--Santa-Clara--CA-_R2632872) |
| **ASML** | Algorithm/Deep Learning Intern | San Jose, CA | term dates not stated |  | ✓ | ✓ | 2026-12-09 | [Apply](https://asml.wd3.myworkdayjobs.com/asmlext1/job/San-Jose-CA-USA/Internship-Algorithm-Deep-Learning_J-00359297) |
| **ASML** | Data & AI Intern - Controls | San Diego, CA | term dates not stated |  |  | ? | 2026-11-23 | [Apply](https://asml.wd3.myworkdayjobs.com/asmlext1/job/San-Diego-CA-USA/Internship-Data---AI--Controls_J-00357861) |
| **ASML** | Data Scientist Intern | Wilton, CT | Summer 2027 dates not stated |  |  | ? | 2026-11-13 | [Apply](https://asml.wd3.myworkdayjobs.com/asmlext1/job/Wilton-CT-USA/Internship---Data-Scientist_J-00356462) |
| **ASML** | Internship - Production Data Analyst | Wilton, CT | term dates not stated |  |  | ? | 2026-12-07 | [Apply](https://asml.wd3.myworkdayjobs.com/en-US/asmlext1/job/Wilton-CT-USA/Internship---Production-Data-Analyst_J-00358884) |
| **ASML** | Internship-Algorithm/Deep Learning | San Jose, CA | term dates not stated |  | ✓ | ✓ | 2026-12-09 | [Apply](https://asml.wd3.myworkdayjobs.com/en-US/asmlext1/job/San-Jose-CA-USA/Internship-Algorithm-Deep-Learning_J-00359297) |

_+102 more in the full list._

</details>

<details>
<summary><strong>📈 Finance / Investment / Quant</strong> (10)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Teza Technologies** | Quantitative Research Intern | London, UK; Austin, TX +2 | Summer 2027 dates not stated |  | ✓ | ✓ | 2026-12-04 | [Apply](https://jobs.ashbyhq.com/teza-technologies/97aa06da-19b6-4baf-b8e4-4cd3b7f229b8/application?embed=true) |
| **Citi** | Markets Analyst Intern - Quantitative Analysis | NYC; New York, NY | Summer 2027 dates not stated | $53/hr | ✓ | ✓ | 2026-11-28 | [Apply](https://citi.wd5.myworkdayjobs.com/2/job/New-York-New-York-United-States/Markets---Quantitative-Analysis--Summer-Analyst---New-York-City---US--2027_25928747) |
| **Goldman Sachs** | Summer Analyst Intern - Multiple Teams | Albany, NY | Summer 2027 dates not stated; 9-week program |  |  | ✓ | 2026-11-18 | [Apply](https://higher.gs.com/roles/189373?type=students) |
| **JPMorgan Chase** | 2027 Quantitative Research – Markets – Summer Internship - Analyst – United States | New York, NY, United States | Summer 2027 dates not stated |  | ✓ | ✓ | 2026-12-07 | [Apply](https://jpmc.fa.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CX_1001/job/210774038) |
| **State Street** | Enterprise Risk Management – Interest Rate Risk Intern | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://statestreet.wd1.myworkdayjobs.com/Global/job/Boston-Massachusetts/State-Street-Enterprise-Risk-Management---Interest-Rate-Risk-Internship---Summer-2027_R-801738) |
| **Vanguard** | Investment Management Fintech Strategies Intern | Malvern, PA | term dates not stated |  |  | ? | 2026-12-01 | [Apply](https://vanguard.wd5.myworkdayjobs.com/en-US/contractors_restricted/job/Malvern-PA/Investment-Management-Fintech-Strategies--IMFS--Internship_183331) |
| **Ramp** | Risk Strategy Intern | New York, NY (HQ) | term dates not stated; 12+ weeks, so a late-July start would run into October | $46/hr | ✓ | ✓ | 2026-11-13 | [Apply](https://jobs.ashbyhq.com/ramp/b87e898f-8d8b-447d-b3d5-9073ccf7d109) |
| **Robinhood** | Capital Markets Intern (Summer 2027) | New York, NY | Summer 2027 dates not stated | $33/hr |  | ✓ | 2026-12-01 | [Apply](https://boards.greenhouse.io/robinhood/jobs/8417892?t=gh_src=&gh_jid=8417892) |
| **Robinhood** | Corporate Finance Intern (Summer 2027) | New York, NY | Summer 2027 dates not stated | $33/hr |  |  | 2026-11-13 | [Apply](https://boards.greenhouse.io/robinhood/jobs/8357464?t=gh_src=&gh_jid=8357464) |
| **Robinhood** | Investor Relations Intern (Summer 2027) | New York, NY | Summer 2027 dates not stated | $33/hr |  | ✓ | 2026-12-01 | [Apply](https://boards.greenhouse.io/robinhood/jobs/8421891?t=gh_src=&gh_jid=8421891) |

</details>

---

## 🆕 New since last scan

| Company | Role | Track | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|---|
| **Cisco** | Software Engineer Data & AI I - Intern - United States 🆕 | Software | Fulton, MD | term dates not stated |  |  | ? | 2026-12-09 | [Apply](https://cisco.wd5.myworkdayjobs.com/en-US/cisco_careers/job/Fulton-Maryland-US/Software-Engineer-Data---AI-I--Intern----United-States_2033704) |
| **Salesforce** | DevOps Engineer Intern, Security & Government 🆕 | Software | San Francisco, CA; Bellevue, WA | Summer 2027 dates not stated | $43-52/hr | ✓ |  | 2026-12-10 | [Apply](https://salesforce.wd12.myworkdayjobs.com/Futureforce_Internships/job/California---San-Francisco/Summer-2027-Intern---DevOps-Engineer---Security---Government_JR364927-1) |
| **Salesforce** | Summer 2027 Intern - DevOps Engineer - Security & Government 🆕 | Software | California, USA +2; California - San Francisco +1 | Summer 2027 dates not stated | $54/hr | ✓ |  | 2026-12-11 | [Apply](https://salesforce.wd12.myworkdayjobs.com/en-US/external_career_site/job/California---San-Francisco/Summer-2027-Intern---DevOps-Engineer---Security---Government_JR364927-2) |
| **Asana** | Software Engineer Intern 🆕 | Software | Reykjavík | term dates not stated; 12+ weeks, so a late-July start would run into October |  |  | ✓ | 2026-12-10 | [Apply](https://www.asana.com/jobs/apply/8443434?gh_jid=8443434) |
| **Planet** | Software Engineer Intern - Enterprise AI 🆕 | Software | SF; San Francisco, CA | Summer 2027 dates not stated; 10-week program | $40/hr | ✓ | ✓ | 2026-12-11 | [Apply](https://job-boards.greenhouse.io/planetlabs/jobs/8448489) |
| **Seagate** | Software Engineering Intern, Edge Engineering Client Software 🆕 | Software | Fremont, CA | Summer 2027 dates not stated | $27-32/hr | ✓ | ✓ | 2026-12-11 | [Apply](https://seagatecareers.com/job/Fremont-Software-Engineering-Summer-2027-Intern-Edge-Engineering-Client-Software-CA-94536/15480-en_US/) |
| **Trimble** | DevOps Engineering Intern 🆕 | Software | Lake Oswego, OR | term dates not stated |  |  | ? | 2026-12-10 | [Apply](https://trimble.wd1.myworkdayjobs.com/en-US/trimblecareers/job/US---OR-Lake-Oswego/DevOps-Engineering-Intern_R57844) |
| **Trimble** | Software Testing Engineer Intern 🆕 | Software | Westminster, CO | term dates not stated |  |  | ? | 2026-12-10 | [Apply](https://trimble.wd1.myworkdayjobs.com/en-US/trimblecareers/job/US---CO-Westminster/Software-Testing-Engineer-Intern_R58077) |
| **Booz Allen Hamilton** | University - 2027 Summer Games Software Developer Intern - Atlanta - GA 🆕 | Software | Atlanta, GA | Summer 2027 dates not stated |  |  | ? | 2026-12-10 | [Apply](https://bah.wd1.myworkdayjobs.com/en-US/bah_jobs/job/Atlanta-GA/University---2027-Summer-Games-Software-Developer-Intern---Atlanta--GA_R0248138) |
| **ConocoPhillips** | Information Technology Intern 🆕 | Software | Bartlesville, OK; Houston, TX +1 | Summer 2027 dates not stated |  |  | ? | 2026-12-08 | [Apply](https://conocophillips.wd1.myworkdayjobs.com/en-US/External/job/Bartlesville-OK/Intern--Information-Technology-2027_REQ-006200) |
| **GE** | GE Vernova GridOS Software Test Engineer - Intern - Summer 2027 🆕 | Software | Atlanta, GA +1 | Summer 2027 dates not stated |  |  | ? | 2026-12-10 | [Apply](https://gevernova.wd5.myworkdayjobs.com/en-US/only_confidential_executive_recruiting/job/Atlanta/GE-Vernova-GridOS--Software-Test-Engineer---Intern---Summer-2027_R5049907-1) |
| **General Dynamics** | Cloud Developer Intern 🆕 | Software | Falls Church, VA | Summer 2027 dates not stated |  |  | ? | 2026-12-10 | [Apply](https://gdit.wd5.myworkdayjobs.com/gdit_earlytalent/job/USA-VA-Falls-Church/Summer-2027-Cloud-Developer-Intern_RQ233797-3) |
| **General Dynamics** | Software Test Engineering Intern 🆕 | Software | Dedham, MA | Summer 2027 dates not stated | $31/hr | ✓ |  | 2026-12-10 | [Apply](https://careers-gdms.icims.com/jobs/89952/software-test-engineering-intern/job) |
| **General Dynamics** | Systems Engineer Intern 🆕 | Software | Dedham, MA | term dates not stated | $31/hr |  |  | 2026-12-10 | [Apply](https://careers-gdms.icims.com/jobs/89953/job?mobile=true&needsRedirect=false) |
| **Johnson Controls** | Software Engineer Intern 🆕 | Software | Glendale, WI | Summer 2027 dates not stated |  |  | ? | 2026-12-10 | [Apply](https://jci.wd5.myworkdayjobs.com/JCI/job/Glendale-Wisconsin-United-States-of-America/Software-Engineering-Intern_WD30287196) |
| **Johnson Controls** | Software Engineering Intern 🆕 | Software | Glendale, WI | term dates not stated |  |  | ? | 2026-12-10 | [Apply](https://jci.wd5.myworkdayjobs.com/en-US/jci/job/Glendale-Wisconsin-United-States-of-America/Software-Engineering-Intern_WD30287196) |
| **Leidos** | Software Engineer Intern 🆕 | Software | Lawton, OK | Summer 2027 dates not stated |  |  | ? | 2026-12-10 | [Apply](https://leidos.wd5.myworkdayjobs.com/External/job/Lawton-OK/Software-Engineering-Intern_R-00198836) |
| **Lockheed Martin** | Classified Cyber Security Intern 🆕 | Software | Orlando, FL | Summer 2027 dates not stated |  |  | ✓ | 2026-12-11 | [Apply](https://lockheedmartin.eightfold.ai/careers/job/996478364883) |
| **Lockheed Martin** | Software Engineer - Simulation - Intern 🆕 | Software | Orlando, FL | term dates not stated |  | ✗ c++ | ✓ | 2026-12-03 | [Apply](https://lockheedmartin.eightfold.ai/careers/job/996478289395) |
| **Lockheed Martin** | Software Engineer Intern, Simulation 🆕 | Software | Orlando, FL | Summer 2027 dates not stated |  | ✗ c++ | ✓ | 2026-12-11 | [Apply](https://lockheedmartin.eightfold.ai/careers/job/996478289395) |
| **RTX** | Networking Research Engineer Intern 🆕 | Software | Cambridge, MA | Summer 2027 dates not stated |  |  | ? | 2026-12-10 | [Apply](https://globalhr.wd5.myworkdayjobs.com/rec_rtx_ext_gateway/job/US-MA-CAMBRIDGE-BBN06--10--50-Moulton-St--MOULTON-B6/Networking-Research-Engineer---Summer-2027-Intern_01892546) |
| **RTX** | Software Engineering Co-op - Spring/Summer 2027 🆕 | Software | Cedar Rapids, IA | Summer 2027 dates not stated |  |  | ? | 2026-12-10 | [Apply](https://globalhr.wd5.myworkdayjobs.com/en-US/rec_rtx_ext_gateway/job/US-IA-CEDAR-RAPIDS-130--5350-C-Ave-NE--BLDG-130/Software-Engineering-Co-op--Spring-Summer-2027-_01881996) |
| **The Home Depot** | 2027 Summer Internship - Software Engineering 🆕 | Software | Atlanta, GA | Summer 2027 dates not stated |  |  | ? | 2026-12-10 | [Apply](https://homedepot.wd5.myworkdayjobs.com/en-US/careerdepot/job/STORE-SUPPORT-CENTER-ATLANTA---9090/XMLNAME-2027-Summer-Internship---Software-Engineering_Req191937) |
| **CrowdStrike** | IT Launch Intern 🆕 | Product | Austin, TX; Redmond, WA +1 | Summer 2027 dates not stated |  |  | ? | 2026-12-10 | [Apply](https://crowdstrike.wd5.myworkdayjobs.com/crowdstrikecareers/job/USA---Sunnyvale-CA/IT-Launch-Intern--Summer-2027-_R31046) |
| **TikTok** | Machine Learning Engineer Intern, Global Monetization Product and Technology 🆕 | Data | San Jose, CA | Summer 2027 dates not stated | $45-60/hr | ✓ | ✓ | 2026-12-11 | [Apply](https://lifeattiktok.com/search/7716921021072296245) |
| **Lucid Motors** | ADAS Product Benchmarking & Analytics Intern 🆕 | Data | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $53-72/hr | ✓ | ✓ | 2026-12-11 | [Apply](https://lucidmotors.com/careers/search/5290782007?gh_jid=5290782007) |
| **Hewlett Packard Enterprise** | AI Efficiency Intern 🆕 | Data | San Jose, CA | term dates not stated |  |  | ? | 2026-12-10 | [Apply](https://hpe.wd5.myworkdayjobs.com/en-US/jobsathpe/job/San-Jose-California-United-States-of-America/AI-Efficiency-Intern_1216068) |
| **KLA** | Edge AI / Smart Sensors Intern 🆕 | Data | Ann Arbor, MI | Summer 2027 dates not stated |  |  | ? | 2026-12-10 | [Apply](https://kla.wd1.myworkdayjobs.com/UR/job/Ann-Arbor-MI/Edge-AI---Smart-Sensors-Intern_2643530) |
| **Motorola Solutions** | Edge AI Engineering Intern - Summer 2027 🆕 | Data | Plantation, FL | Summer 2027 dates not stated |  |  | ? | 2026-12-09 | [Apply](https://motorolasolutions.wd5.myworkdayjobs.com/en-US/careers/job/Plantation-FL/Edge-AI-Engineering-Intern--Summer-2027-_R71568) |
| **Proofpoint** | AI Intern — Education 🆕 | Data | Draper, UT +2 | term dates not stated |  |  | ? | 2026-12-10 | [Apply](https://proofpoint.wd5.myworkdayjobs.com/en-US/proofpointcareers/job/Draper-UT/AI-Intern---Education_R15115) |
| **Trimble** | AI Quality Assurance Intern 🆕 | Data | Lake Oswego, OR | term dates not stated |  |  | ? | 2026-12-10 | [Apply](https://trimble.wd1.myworkdayjobs.com/en-US/trimblecareers/job/US---OR-Lake-Oswego/AI-Quality-Assurance-Intern_R57840) |
| **AstraZeneca** | Process Development AI & Data Science Engineer Intern 🆕 | Data | Santa Monica, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-10 | [Apply](https://astrazeneca.wd3.myworkdayjobs.com/en-US/Careers/job/US--Santa-Monica-Colorado-Avenue--CA/Process-Development-AI---Data-Science-Engineering-Intern_R-266331) |
| **Bosch** | AI Integration Intern 🆕 | Data | Albion, IN | term dates not stated |  |  | ✓ | 2026-12-10 | [Apply](https://jobs.smartrecruiters.com/BoschGroup/744000166533729) |
| **Genentech** | 2027 Summer Intern - Multimodal AI - Lab Automation 🆕 | Data | South SF | Summer 2027 dates not stated |  |  | ? | 2026-12-10 | [Apply](https://roche.wd3.myworkdayjobs.com/ROG-A2O-GENE/job/South-San-Francisco/XMLNAME-2027-Summer-Intern---Multimodal-AI---Lab-Automation_202612-130830) |
| **Genentech** | Agentic AI Intern - AI for Drug Discovery 🆕 | Data | NYC | Summer 2027 dates not stated |  |  | ? | 2026-12-10 | [Apply](https://roche.wd3.myworkdayjobs.com/ROG-A2O-GENE/job/New-York/XMLNAME-2027-Summer-Intern---Agentic-AI---AI-for-Drug-Discovery_202612-131324) |
| **Genentech** | AI for Drug Discovery Intern 🆕 | Data | NYC | Summer 2027 dates not stated |  |  | ? | 2026-12-10 | [Apply](https://roche.wd3.myworkdayjobs.com/ROG-A2O-GENE/job/New-York-City/XMLNAME-2027-Summer-Intern---AI-for-Drug-Discovery_202612-131160) |
| **General Dynamics** | Artificial Intelligence/Machine Learning Associate Intern 🆕 | Data | Chantilly, VA | Summer 2027 dates not stated |  |  | ? | 2026-12-10 | [Apply](https://gdit.wd5.myworkdayjobs.com/gdit_earlytalent/job/USA-VA-Chantilly/Summer-2027-Artificial-Intelligence-Machine-Learning-Associate-Internship_RQ233852) |
| **General Dynamics** | Artificial Intelligence/Machine Learning Intern - Defense Agencies 🆕 | Data | Falls Church, VA | Summer 2027 dates not stated |  |  | ? | 2026-12-10 | [Apply](https://gdit.wd5.myworkdayjobs.com/external_career_site/job/USA-VA-Falls-Church/XMLNAME-2027-Summer-Intern---Defense-Angencies--AI-ML-_RQ230275-3) |
| **General Dynamics** | Data Analytics Associate Internship 🆕 | Data | Chantilly, VA | Summer 2027 dates not stated |  |  | ? | 2026-12-10 | [Apply](https://gdit.wd5.myworkdayjobs.com/gdit_earlytalent/job/USA-VA-Chantilly/GDIT-Summer-Internship-Program---Summer-2027-Data-Analytics-Associate-Internship_RQ233857) |
| **Hyundai** | ADAS Perception & Machine Learning Engineering Intern 🆕 | Data | Superior Township, MI | Summer 2027 dates not stated |  |  |  | 2026-12-10 | [Apply](https://careers-americas.hyundai.com/hatci/job/Superior-Charter-Township-ADAS-Perception-&-ML-Engineering-Intern-(Internship-Summer-2027)-MI-48198/1457639300/?ats=successfactors) |
| **John Deere** | Data Science and Engineering Student Intern 🆕 | Data | Urbandale, IA; Ames, IA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $15-40/hr | ✓ | ✓ | 2026-12-10 | [Apply](https://johndeere.eightfold.ai/careers/job/137484901046) |
| **John Deere** | Student Data Science and Engineering Intern - Data Science and Engineering 🆕 | Data | Urbandale, IA; Ames, IA | term dates not stated; 12+ weeks, so a late-July start would run into October | $15-40/hr | ✓ | ✓ | 2026-12-10 | [Apply](https://johndeere.eightfold.ai/careers/job/137484901046) |
| **Lockheed Martin** | AI Intern, IT Health Digital Solutions 🆕 | Data | Fort Worth, TX; Orlando, FL +4 | Summer 2027 dates not stated | $25-35/hr | ✓ | ✓ | 2026-12-10 | [Apply](https://lockheedmartin.eightfold.ai/careers/job/996477363194) |


<details>
<summary>47 roles no longer found this scan</summary>

- TikTok — Machine Learning Engineer Intern - E-Commerce Recommendation Mall (ask; first seen 2026-11-03)
- L3Harris — Software Engineering Intern (ask; first seen 2026-11-03)
- Booz Allen Hamilton — University - 2027 Summer Games Software Developer Intern - Dayton - OH (ask; first seen 2026-11-03)
- Western Digital — Summer 2027 Intern - Software Engineering (ask; first seen 2026-11-03)
- PACCAR — Data Engineer Intern (ask; first seen 2026-11-03)
- Lockheed Martin — Software Development Intern (ask; first seen 2026-11-10)
- Palantir — Software Engineer Intern - Connectivity Platform and Product (ask; first seen 2026-11-10)
- General Dynamics — Systems Intern, Cybersecurity and Linux Administration (ask; first seen 2026-11-10)
- Palantir — Software Engineer Intern - Data Connectors (ask; first seen 2026-11-10)
- Palantir — Software Engineer Intern - Connectivity Platform - Product (ask; first seen 2026-11-11)
- Skydio — Middleware Software Engineer Intern (ask; first seen 2026-11-11)
- TikTok — Site Reliability Engineer Intern, Data Platform, Computer Platform (ask; first seen 2026-11-11)
- Western Digital — Software Engineering Intern (ask; first seen 2026-11-11)
- 7-Eleven — Enterprise Technology Intern (ask; first seen 2026-11-11)
- Tower Research Capital — Finance Intern (ask; first seen 2026-11-11)
- PTC — Creo Core Geometry Intern (ask; first seen 2026-11-12)
- Hewlett Packard Enterprise — Research Associate Intern, Systems Architecture Lab (ask; first seen 2026-11-12)
- Rockwell Automation — Intern - Software Developer/Engineering (ask; first seen 2026-11-13)
- KLA — Software Application Engineer Intern (ask; first seen 2026-11-20)
- GCM Grosvenor — 2027 Credit Summer Intern (ask; first seen 2026-11-20)
- Lucid Motors — Intern, ADAS Systems, Summer 2027 (ask; first seen 2026-11-20)
- Lucid Motors — Intern, Vehicle Motion Controls Engineer, Summer 2027 (ask; first seen 2026-11-20)
- ASML — Internship-Data & AI - Controls (ask; first seen 2026-11-24)
- NVIDIA — Developer Technology Intern - AI - Summer 2027 (ask; first seen 2026-11-24)
- ABB — AI Engineering - Business Systems Intern- Summer 2027 (ask; first seen 2026-11-30)
- ABB — AI Engineering - ERP Intern- Summer 2027 (ask; first seen 2026-11-30)
- CarGurus — Software Development Engineer Intern, Full Stack (ask; first seen 2026-11-30)
- Salesforce — Summer 2027 Intern - Product Solutions & Strategy: Financial Services (ask; first seen 2026-12-01)
- General Dynamics — AI/ML Business Intelligence Development Intern (ask; first seen 2026-12-02)
- McKesson — CMM Technology Intern (ask; first seen 2026-12-02)
- ASML — Data Analyst Intern (ask; first seen 2026-12-02)
- ASML — AI & Computational Science Intern (ask; first seen 2026-12-02)
- Genentech — 2027 Summer Intern - AI for Drug Discovery - AIDD (ask; first seen 2026-12-02)
- Lucid Motors — Intern, IT Infrastructure, Summer 2027 (ask; first seen 2026-12-02)
- General Dynamics — Data Engineering and Analytics Intern (ask; first seen 2026-12-03)
- General Dynamics — Cybersecurity Defense and Resilience Intern (ask; first seen 2026-12-03)
- General Dynamics — Network Developer Intern (ask; first seen 2026-12-03)
- Johnson Controls — Digital Engineering Intern (ask; first seen 2026-12-04)
- T-Mobile — Data Science Intern (ask; first seen 2026-12-04)
- T-Mobile — Summer 2027 Software Engineering Intern (ask; first seen 2026-12-05)
- T-Mobile — Summer 2027 Data Science Internship (ask; first seen 2026-12-05)
- Lockheed Martin — Software Engineer - Math/Physics - Intern (ask; first seen 2026-12-08)
- Global Payments — Cyber Security Intern (ask; first seen 2026-12-08)
- General Dynamics — Software Intern Engineer for Crypto and Cross Domain Solutions (ask; first seen 2026-12-10)
- Roche — 2027 Summer Intern - RDS Sequencing Network - Sequencing Software Chapter (ask; first seen 2026-12-10)
- Lucid Motors — Intern, IT Salesforce Engineering, Summer 2027 (ask; first seen 2026-12-10)
- Lucid Motors — Intern, Supplier Industrialization Engineer, Summer 2027 (ask; first seen 2026-12-10)

</details>

---

## How it works

1. **Community lists** — pulls every active posting from [SimplifyJobs/Summer2027-Internships](https://github.com/SimplifyJobs/Summer2027-Internships) (summer + off-season `listings.json`), [vanshb03/Summer2027-Internships](https://github.com/vanshb03/Summer2027-Internships), and speedyapply's [2027 SWE](https://github.com/speedyapply/2027-SWE-College-Jobs) and [2027 AI](https://github.com/speedyapply/2027-AI-College-Jobs) lists (which include salary).
2. **Official ATS boards** — Greenhouse, Lever, Ashby, Workday, SmartRecruiters, Workable, iCIMS, Oracle, Eightfold and amazon.jobs boards for known firms, from [inputs/ats_seeds.json](inputs/ats_seeds.json) plus PTS's verified seeds (fetched at run time) plus guessed Greenhouse/Lever/Ashby slugs. This catches finance roles the tech lists miss.
3. **Screen** — internship titles only; known firm ([inputs/known_firms.json](inputs/known_firms.json), or speedyapply's FAANG+/Quant sections); track (Software / Product / Data / Finance); US location; no PhD/MBA/senior; no C++/Java/mobile/hardware titles; term year 2027.
4. **Detail fetch** — opens each posting through its ATS API (or the page's schema.org JobPosting) to read the full description and confirm it is still open. Closed postings are dropped.
5. **Date classifier** ([tools/dates.mjs](tools/dates.mjs)) — reads date ranges ("July 20 – September 25"), start dates, program length ("10-week"), flexible-start wording and Summer/Fall terms, ignoring graduation and deadline dates, then buckets the role. Postings whose own dates conflict go to [reports/excluded_by_dates.md](reports/excluded_by_dates.md) with the sentence that was used.
6. **Pay** — parsed from the posting or speedyapply; roles below the minimum are dropped (unstated pay is kept).

## How to run

Requires **Node.js 18+** (no dependencies).

```bash
npm run scan            # full scan, writes README + reports
npm run scan:fast       # community lists only (no ATS boards), ~2-4 min
npm test                # offline self-test
```

**On GitHub:** [.github/workflows/scan.yml](.github/workflows/scan.yml) runs daily, on manual dispatch, and on any push that edits [.github/scan-request](.github/scan-request).

**Tuning:** window dates, minimum pay and source URLs are in [inputs/config.json](inputs/config.json); add firms to [inputs/known_firms.json](inputs/known_firms.json); add ATS boards to [inputs/ats_seeds.json](inputs/ats_seeds.json); list roles you've applied to in [inputs/applied.csv](inputs/applied.csv) to tag them ✅.

## Files

| File | What it is |
|---|---|
| [reports/roles.csv](reports/roles.csv) | Every kept role with bucket, dates, pay, sources |
| [reports/summer_dates_not_stated.md](reports/summer_dates_not_stated.md) | Full ⚪ list |
| [reports/date_evidence.md](reports/date_evidence.md) | The sentence behind every ✅ / 🟡 verdict |
| [reports/degree_screen.md](reports/degree_screen.md) | Roles removed for requiring a Master's / PhD / MBA / JD, with the sentence used |
| [reports/excluded_by_dates.md](reports/excluded_by_dates.md) | Roles dropped for conflicting dates, with evidence |
| [reports/scan_audit.md](reports/scan_audit.md) | Source health, funnel, rejection reasons, unlisted firms, ATS boards |
| [data/roles.json](data/roles.json) · [data/history.json](data/history.json) | Machine-readable results and first-seen history |

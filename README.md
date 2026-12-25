# LSS — Late-Summer Internship Scanner

Scans for **US internships at well-known firms** in **software engineering, product management, data/analytics and finance/investment** that can run **after an early-summer internship: starting mid/late July 2027 and ending by 2027-09-30**. Sister project of [QJS](https://github.com/Jiang6082/QJS), [PTS](https://github.com/Jiang6082/PTS) and [ECS](https://github.com/Jiang6082/ECS).

**Filters:** US only (incl. US-remote) · known firms only ([list](inputs/known_firms.json)) · pay ≥ $30/hr when the posting states pay · undergrad roles (PhD / MBA / master's-only excluded) · titles naming C++, Java, iOS/Android, embedded or hardware skipped (Python-friendly) · posted in the last 30 days (undated postings kept) · window 2027-07-13 → 2027-09-30 ([config](inputs/config.json))

> **Last scan:** 2026-12-25 &nbsp;•&nbsp; **0 dates fit** &nbsp;•&nbsp; **0 flexible / near miss** &nbsp;•&nbsp; **446 summer, dates not stated** &nbsp;•&nbsp; **37 new** &nbsp;•&nbsp; 2 closed postings dropped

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

446 roles. The first 60 per track are below; the full list is in [reports/summer_dates_not_stated.md](reports/summer_dates_not_stated.md).

<details>
<summary><strong>💻 Software Engineering</strong> (250)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Activision Blizzard** | Site Reliability Engineering Intern | Irvine, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://xboxgaming.wd1.myworkdayjobs.com/Blizzard_External_Careers/job/Irvine---Blizzard---Blizzard-Way/Blizzard-2027-Summer-Internships---Site-Reliability-Engineering_R028427) |
| **Amazon** | Associate Engagement Manager Intern- National Security, AWS Professional Services | Arlington, Virginia, USA | term dates not stated; 12+ weeks, so a late-July start would run into October |  |  | ✓ | 2026-12-11 | [Apply](https://www.amazon.jobs/en/jobs/10627155/associate-engagement-manager-intern-national-security-aws-professional-services) |
| **Amazon** | Software Engineer Intern | San Francisco, CA | Summer 2027 dates not stated |  |  | ✓ | 2026-12-16 | [Apply](https://atoz.amazon/en-us/jobs/job/10621263) |
| **Amazon** | Software Engineering Intern | San Francisco, CA; San Francisco, California, USA | Summer 2027 dates not stated | $53/hr |  | ✓ | 2026-12-15 | [Apply](https://atoz.amazon/en-us/jobs/job/10619681) |
| **Cisco** | Site Reliability Engineer I - Intern - United States | North Carolina, USA | term dates not stated | $89/hr | ✓ | ✓ | 2026-12-21 | [Apply](https://cisco.wd5.myworkdayjobs.com/en-US/cisco_careers/job/RTP-North-Carolina-US/Site-Reliability-Engineer-I--Intern----United-States_2029867) |
| **Cisco** | Site Reliability Engineer I Intern | Research Triangle Park, NC | Summer 2027 dates not stated | $89/hr | ✓ | ✓ | 2026-12-21 | [Apply](https://cisco.wd5.myworkdayjobs.com/cisco_careers/job/RTP-North-Carolina-US/Site-Reliability-Engineer-I--Intern----United-States_2029867) |
| **IBM** | AI Software Engineer Intern 🆕 | San Jose, CA; Durham, NC +2 | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=137214) |
| **IBM** | Application Developer Intern 🆕 | Buffalo, NY | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=128797) |
| **IBM** | Application Developer Intern - Oracle 🆕 | Baton Rouge, LA | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=128815) |
| **IBM** | Back End Developer Intern 🆕 | Poughkeepsie, NY | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=130876) |
| **IBM** | Microarchitecture / Software Intern - AI Accelerators Research 🆕 | Yorktown Heights, NY | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=132416) |
| **IBM** | Software Developer Intern 🆕 | Austin, TX; San Jose, CA +2 | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=128497) |
| **Intel** | Software Engineer Intern | Hillsboro, OR | Summer 2027 dates not stated |  |  | ? | 2026-12-14 | [Apply](https://intel.wd1.myworkdayjobs.com/en-us/external/job/US-Oregon-Hillsboro/Software-Engineer-Undergraduate-Intern_JR0290009) |
| **Microsoft** | Information Security Engineering Intern, Detection and Response | Sunnyvale, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $45/hr | ✓ | ✓ | 2026-12-08 | [Apply](https://jobs.smartrecruiters.com/LinkedIn3/744000166069249) |
| **Microsoft** | Software Engineer Intern - CoreAI | SF; Redmond, WA +3 | Summer 2027 dates not stated | $52/hr |  | ✓ | 2026-12-07 | [Apply](https://apply.careers.microsoft.com/careers/job/1970393557114913) |
| **Microsoft** | Software Engineer Intern, Fullstack Product (Web + Services) | Multiple Locations, United States; Redmond, WA | Summer 2027 dates not stated | $33/hr | ✓ | ✓ | 2026-12-01 | [Apply](https://apply.careers.microsoft.com/careers?query=intern&start=0&location=untied+states&sort_by=relevance&filter_include_remote=1&filter_include_relocation=0&pid=1970393556922922) |
| **NVIDIA** | Deep Learning Software Engineering Intern - Summer 2027 | 2 Locations | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Canada-Toronto/Deep-Learning-Software-Engineering-Intern---Summer-2027_JR2028999-1) |
| **NVIDIA** | Developer Relations Intern - Physical AI - Summer 2027 | Santa Clara, CA; US, CA, Santa Clara | Summer 2027 dates not stated | $62/hr |  | ? | 2026-12-15 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Developer-Relations-Intern--Physical-AI---Summer-2027_JR2031603) |
| **NVIDIA** | Developer Relations Intern, Physical AI | Santa Clara, CA | Summer 2027 dates not stated |  |  | ✓ | 2026-12-15 | [Apply](https://nvidia.eightfold.ai/careers/job/893399263418) |
| **NVIDIA** | Developer Relationship Management Intern - NVIDIA DRIVE Automotive - Summer 2027 | Santa Clara, CA; US, CA, Santa Clara | Summer 2027 dates not stated | $62/hr | ✓ | ✓ | 2026-11-30 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Developer-Relationship-Management-Intern--NVIDIA-DRIVE-Automotive---Summer-2027_JR2029332) |
| **NVIDIA** | Flow Network Modeling and CFD Digital Twins Intern- Summer 2027 | 2 Locations | Summer 2027 dates not stated |  |  | ? | 2026-12-18 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Flow-Network-Modeling-and-CFD-Digital-Twins-Intern--Summer-2027---Heat-Rejection_JR2031622) |
| **NVIDIA** | Software Engineer Intern, AI Agent Platform - Summer 2027 | 2 Locations | Summer 2027 dates not stated |  |  | ? | 2026-12-11 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Vietnam-Ho-Chi-Minh-City/Software-Engineer-Intern--AI-Agent-Platform---Summer-2027_JR2031453) |
| **NVIDIA** | Software Engineering Intern, AI Inference Systems - Summer 2027 | 2 Locations | Summer 2027 dates not stated |  |  | ? | 2026-12-02 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Canada-Toronto/Software-Engineering-Intern--AI-Inference-Systems---Summer-2027_JR2030447) |
| **Palantir** | Forward Deployed Software Engineer Intern, US Government | Washington, DC | Summer 2027 dates not stated | $58/hr | ✓ |  | 2026-12-03 | [Apply](https://jobs.lever.co/palantir/e6ff8bf2-135e-474d-ad37-24f490ae1dd2) |
| **Palantir** | Software Engineer Intern, Production Infrastructure | Seattle, WA; Washington, DC | Summer 2027 dates not stated | $61/hr | ✓ |  | 2026-12-03 | [Apply](https://jobs.lever.co/palantir/373367a9-3160-49d8-b7af-2efec062fad1) |
| **Pinterest** | Software Engineer Intern | Remote in USA | Summer 2027 dates not stated | $52/hr | ✓ | ✓ | 2026-12-07 | [Apply](https://www.pinterestcareers.com/jobs/?gh_jid=8443043) |
| **Pinterest** | Software Engineer Intern, AI Enablement | San Francisco, CA; Seattle, WA | Summer 2027 dates not stated | $48-64/hr | ✓ | ✓ | 2026-12-07 | [Apply](https://www.pinterestcareers.com/jobs/8443043/software-engineer-intern-ai-enablement-usa/) |
| **Salesforce** | DevOps Engineer Intern, Security & Government | San Francisco, CA; Bellevue, WA | Summer 2027 dates not stated | $43-52/hr | ✓ |  | 2026-12-10 | [Apply](https://salesforce.wd12.myworkdayjobs.com/Futureforce_Internships/job/California---San-Francisco/Summer-2027-Intern---DevOps-Engineer---Security---Government_JR364927-1) |
| **Salesforce** | Summer 2027 Intern - DevOps Engineer - Security & Government | California, USA +2; California - San Francisco +1 | Summer 2027 dates not stated | $54/hr | ✓ |  | 2026-12-10 | [Apply](https://salesforce.wd12.myworkdayjobs.com/en-US/external_career_site/job/California---San-Francisco/Summer-2027-Intern---DevOps-Engineer---Security---Government_JR364927-2) |
| **Samsung** | Generative AI Software Engineer Intern | San Jose, CA | term dates not stated | $28-68/hr | ✓ | ✓ | 2026-12-08 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8227801003) |
| **Snap** | Software Engineer Intern - Summer 2027 | LA; NYC +2 | Summer 2027 dates not stated |  |  | ? | 2026-12-14 | [Apply](https://snapchat.wd1.myworkdayjobs.com/sourced/job/Los-Angeles-California/Software-Engineer-Intern--Summer-2027_H127SWEI) |
| **Tesla** | CAE Engineer Intern - Drive Systems | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-02 | [Apply](https://www.tesla.com/careers/search/job/291767) |
| **Tesla** | Cell Engineer Intern - Cell Qualification, Fleet Analysis | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-22 | [Apply](https://www.tesla.com/careers/search/job/293429) |
| **Tesla** | Machine Learning Software Engineer Intern - Information Security | Bellevue, WA | Summer 2027 dates not stated |  |  | ? | 2026-12-17 | [Apply](https://www.tesla.com/careers/search/job/293242) |
| **Tesla** | Manufacturing Test and Engineering Software Intern - Manufacturing Test Engineering - Software | Palo Alto, CA; Houston, TX +4 | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://www.tesla.com/careers/search/job/291706) |
| **Tesla** | Product Engineer Intern - Applications Engineering | Fremont, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-12 | [Apply](https://www.tesla.com/careers/search/job/292724) |
| **Tesla** | Software Engineer Intern - Cell Data Engineering | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-18 | [Apply](https://www.tesla.com/careers/search/job/293227) |
| **Tesla** | Software Engineer Intern - Engineering Automation Software Engineer - Vehicle Engineering | Palo Alto, CA; Fremont, CA +1 | Summer 2027 dates not stated |  |  | ? | 2026-12-08 | [Apply](https://www.tesla.com/careers/search/job/291577) |
| **Tesla** | Software Engineer Intern - Integration Tools | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-22 | [Apply](https://www.tesla.com/careers/search/job/293543) |
| **Tesla** | Software Engineer Intern - Linux Update Systems | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-18 | [Apply](https://www.tesla.com/careers/search/job/293388) |
| **Tesla** | Software Engineer Intern - Module Infrastructure, Terafab | Austin, TX | Summer 2027 dates not stated |  |  | ? | 2026-12-18 | [Apply](https://www.tesla.com/careers/search/job/293401) |
| **Tesla** | Software Engineer Intern - Robotaxi | Austin, TX | Summer 2027 dates not stated |  |  | ? | 2026-12-04 | [Apply](https://www.tesla.com/careers/search/job/291830) |
| **Tesla** | Software Engineer Intern - Robotaxi Experience | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-18 | [Apply](https://www.tesla.com/careers/search/job/293427) |
| **Tesla** | Software Engineer Intern - Service Engineering Toolbox Team | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-17 | [Apply](https://www.tesla.com/careers/search/job/293239) |
| **Tesla** | Software Engineer Intern - SI Infrastructure | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-15 | [Apply](https://www.tesla.com/careers/search/job/293013) |
| **Tesla** | Software Engineer Intern - Vehicle UI Development | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-18 | [Apply](https://www.tesla.com/careers/search/job/283995) |
| **Tesla** | Software Integration Engineer Intern | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-18 | [Apply](https://www.tesla.com/careers/search/job/292366) |
| **TikTok** | Software Engineer Intern - Infrastructure Distributed Storage | San Jose, CA | term dates not stated | $45/hr |  | ✓ | 2026-12-08 | [Apply](https://jobs.bytedance.com/en/position/7714139341548554501/detail) |
| **TikTok** | Software Engineer Intern - Video-on-Demand Algorithm | San Jose, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $45/hr |  | ✓ | 2026-12-16 | [Apply](https://lifeattiktok.com/search/7670281449669790005) |
| **TikTok** | Software Engineer Intern, CIS | San Jose, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $45/hr | ✓ | ✓ | 2026-12-01 | [Apply](https://joinbytedance.com/search/7713877957139810613) |
| **TikTok** | Software Engineer Project Intern, AI Agent Security | San Jose, CA | Summer 2027 dates not stated | $60/hr | ✓ | ✓ | 2026-12-24 | [Apply](https://joinbytedance.com/search/7721601232116353333) |
| **Uber** | Software Engineer Intern | Seattle, WA; SF +4 | term dates not stated | $52/hr | ✓ | ✓ | 2026-10-21 | [Apply](https://iaziqy.fa.ocs.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CX_1/job/303922) |
| **Anduril** | Business Systems Engineer Intern | Costa Mesa, CA; Costa Mesa, California, United States | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $28-45/hr | ✓ | ✓ | 2026-11-30 | [Apply](https://boards.greenhouse.io/andurilindustries/jobs/5300647007) |
| **Anduril** | Business Systems Engineer Intern, AES | Costa Mesa, CA; Costa Mesa, California, United States | Summer 2027 dates not stated |  | ✓ |  | 2026-11-30 | [Apply](https://job-boards.greenhouse.io/andurilindustries/jobs/5275848007) |
| **Anduril** | Software Engineer Intern - Connected Warfare | Washington, DC | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October |  | ✓ | ✓ | 2026-12-17 | [Apply](https://boards.greenhouse.io/andurilindustries/jobs/5275839007) |
| **Figure** | Developer Productivity Intern | San Jose, CA | Summer 2027 dates not stated | $40-45/hr | ✓ | ✓ | 2026-12-16 | [Apply](https://job-boards.greenhouse.io/figureai/jobs/4736955006) |
| **Figure** | Middleware Intern | San Jose, CA | Summer 2027 dates not stated | $40-45/hr | ✓ | ✓ | 2026-12-16 | [Apply](https://job-boards.greenhouse.io/figureai/jobs/4736967006) |
| **Figure** | Test Automation Intern | San Jose, CA | Summer 2027 dates not stated; 10-week program | $40-45/hr | ✓ | ✓ | 2026-12-16 | [Apply](https://job-boards.greenhouse.io/figureai/jobs/4736958006) |
| **Shield AI** | 2027 Summer Intern - Supplier Development Engineer - 6463 | Dallas, TX, US | Summer 2027 dates not stated | $35-75/hr |  |  | 2026-12-18 | [Apply](https://jobs.ashbyhq.com/shield/463966b6-fd51-47ef-b9b1-cb53c47cc275) |
| **Shield AI** | 2027 Summer Intern - X-BAT Engineering Avionics - 5923 | Dallas, TX, US | Summer 2027 dates not stated | $35-75/hr |  |  | 2026-11-25 | [Apply](https://jobs.ashbyhq.com/shield/aa894b5e-8101-4980-a716-785ce34e1286) |

_+190 more in the full list._

</details>

<details>
<summary><strong>📱 Product Management</strong> (26)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Adobe** | GTM AI Product Management Intern | San Jose, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-23 | [Apply](https://adobe.wd5.myworkdayjobs.com/external_experienced/job/San-Jose/XMLNAME-2027-Intern---GTM-AI-Product-Management-Intern_R173510) |
| **IBM** | Product Management Intern 🆕 | Yorktown Heights, NY | term dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=136426) |
| **IBM** | Product Manager Intern 🆕 | Austin, TX; San Jose, CA +2 | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=128509) |
| **NVIDIA** | Technical Program Management Intern - Summer 2027 | US, CA, Santa Clara | Summer 2027 dates not stated |  |  | ? | 2026-12-03 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Technical-Program-Management-Intern---Summer-2027_JR2026667) |
| **NVIDIA** | Technical Program Management Intern, Nemotron - Summer 2027 | US, CA, Santa Clara | Summer 2027 dates not stated |  |  | ? | 2026-12-18 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Technical-Program-Management-Intern--Nemotron---Summer-2027_JR2031578) |
| **NVIDIA** | Technical Program Management Intern, Tools Automation and Agentic Workflows - Summer 2027 🆕 | US, CA, Santa Clara | Summer 2027 dates not stated |  |  | ? | 2026-12-11 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Technical-Program-Management-Intern--Tools-Automation-and-Agentic-Workflows---Summer-2027_JR2031055) |
| **Pinterest** | Product Manager Intern | SF | Summer 2027 dates not stated | $43-58/hr |  | ✓ | 2026-12-12 | [Apply](https://www.pinterestcareers.com/jobs/?gh_jid=8443069) |
| **Roblox** | Analytics Data Product Intern | San Mateo, CA | term dates not stated | $62/hr | ✓ | ✓ | 2026-12-18 | [Apply](https://careers.roblox.com/jobs/8347779?gh_jid=8347779) |
| **Salesforce** | Product & Program Management Intern | SF; NYC +2 | Summer 2027 dates not stated | $57/hr |  | ✓ | 2026-12-18 | [Apply](https://salesforce.wd12.myworkdayjobs.com/Futureforce_Internships/job/California---San-Francisco/Summer-2027-Intern---Product---Program-Management_JR372808) |
| **Samsung** | Product Management Intern | Plano, TX | term dates not stated |  |  | ? | 2026-12-15 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/6625-Excellence-Way-Plano-TX-USA/Product-Management-Intern_R122859) |
| **TikTok** | AI Product Manager Intern | San Jose, CA | Summer 2027 dates not stated | $35/hr |  | ✓ | 2026-12-11 | [Apply](https://lifeattiktok.com/search/7717548092419442949) |
| **Anduril** | 2027 Program Manager Intern | Honolulu, Hawaii, United States | term dates not stated; 12+ weeks, so a late-July start would run into October |  |  | ✓ | 2026-12-15 | [Apply](https://boards.greenhouse.io/andurilindustries/jobs/5286702007?gh_jid=5286702007) |
| **Santander** | Digital Product Management & Transformation Intern | Miami, FL; NYC | Summer 2027 dates not stated |  |  | ? | 2026-12-18 | [Apply](https://santander.wd3.myworkdayjobs.com/SantanderCareers/job/New-York/XMLNAME-2027-Digital-Product-Management---Transformation-Intern_Req1642856) |
| **Santander** | Digital Product Management Intern | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-12-21 | [Apply](https://santander.wd3.myworkdayjobs.com/SantanderCareers/job/Boston/XMLNAME-2027-Digital-Product-Management-Summer-Intern_Req1643005) |
| **State Street** | Product Intern - Data Intelligence | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-12-17 | [Apply](https://statestreet.wd1.myworkdayjobs.com/Global/job/Boston-Massachusetts/State-Street-Product-Team---Data-Intelligence---Summer-Internship-2027_R-802496) |
| **Oscar Health** | Technical Product Manager Intern | NYC | term dates not stated | $55/hr |  | ✓ | 2026-12-15 | [Apply](https://oscarhealth.com/careers/jobs?gh_jid=8484122) |
| **CoStar Group** | Product Intern | Richmond, VA | Summer 2027 dates not stated |  |  | ? | 2026-12-07 | [Apply](https://costar.wd1.myworkdayjobs.com/confidential/job/US-VA-Richmond---CoStar-Tower/Product-Intern---Richmond--VA--Summer-2027-_R39900-1) |
| **DocuSign** | Product Manager Intern | Seattle, WA; SF | term dates not stated |  |  |  | 2026-11-25 | [Apply](https://careers.docusign.com/jobs/32541?icims=1&lang=en-us) |
| **DocuSign** | Product Manager Intern - Abuse Protection | Seattle, WA; SF +1 | term dates not stated |  |  |  | 2026-12-12 | [Apply](https://careers.docusign.com/jobs/32212?icims=1&lang=en-us) |
| **T-Mobile** | Product Manager Intern - AI Consumer Services | Bellevue, WA | Summer 2027 dates not stated |  |  | ? | 2026-12-21 | [Apply](https://tmobile.wd1.myworkdayjobs.com/External/job/Bellevue-Washington/Summer-2027-Product-Manager--AI-Consumer-Services-Internship_REQ385137) |
| **Trimble** | Product Management Intern | Westminster, CO | Summer 2027 dates not stated |  |  | ? | 2026-12-17 | [Apply](https://trimble.wd1.myworkdayjobs.com/en-US/TrimbleCareers/job/US---CO-Westminster/Product-Management-Intern_R58296) |
| **Trimble** | Software Product Manager Intern | Westminster, CO | Summer 2027 dates not stated |  |  | ? | 2026-12-16 | [Apply](https://trimble.wd1.myworkdayjobs.com/en-US/TrimbleCareers/job/US---CO-Westminster/Software-Product-Manager--Summer-2027-_R58286) |
| **Zebra Technologies** | Product Management Intern, Gen AI | Holtsville, NY | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://zebra.wd501.myworkdayjobs.com/Zebra_careers/job/Holtsville-New-York/XMLNAME-2027-Summer-Internship--US----Gen-AI--Product-Management_JR103655) |
| **Elevance Health** | Commercial Product Development Intern | Atlanta, GA | Summer 2027 dates not stated |  |  | ? | 2026-12-11 | [Apply](https://elevancehealth.wd1.myworkdayjobs.com/ELV-ET/job/GA-ATLANTA-740-W-PEACHTREE-ST-NW/Commercial-Product-Development-Intern--Summer-2027_JR214994) |
| **GE** | Product Management Leadership Program Intern | Schenectady, NY | Summer 2027 dates not stated |  |  | ? | 2026-12-15 | [Apply](https://gevernova.wd5.myworkdayjobs.com/vernova_externalsite/job/Schenectady/Product-Management-Leadership-Program---Summer-Internship_R5061936-3) |
| **iHeartMedia** | Digital Product Management Intern | NYC | Summer 2027 dates not stated |  |  | ? | 2026-12-04 | [Apply](https://iheartmedia.wd5.myworkdayjobs.com/External_iHM/job/New-York-NY-55th-St/Digital-Product-Management-Intern_Req39758-3) |

</details>

<details>
<summary><strong>📊 Data / Analytics / ML</strong> (149)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Adobe** | 2027 Intern - GTM AI Engineer Intern | San Jose, CA | term dates not stated | $55/hr |  | ? | 2026-12-23 | [Apply](https://adobe.wd5.myworkdayjobs.com/en-US/external_experienced/job/San-Jose/XMLNAME-2027-Intern---GTM-AI-Engineer-Intern_R173509) |
| **Adobe** | GTM AI Engineer Intern | San Jose, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-23 | [Apply](https://adobe.wd5.myworkdayjobs.com/external_experienced/job/San-Jose/XMLNAME-2027-Intern---GTM-AI-Engineer-Intern_R173509) |
| **Amazon** | Data Scientist Intern | Foster City, CA | Summer 2027 dates not stated; 13+ weeks, so a late-July start would run into October |  | ✓ | ✓ | 2026-11-18 | [Apply](https://jobs.lever.co/zoox/c6d372ce-1203-4d34-bd3e-f637e7d23483) |
| **Atlassian** | Financial Data Analyst Intern | SF; San Francisco, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-02 | [Apply](https://careers-americas.icims.com/jobs/27403/financial-data-analyst-intern%2c-2027-summer-u.s./job) |
| **Cisco** | Data Engineer I Intern | Research Triangle Park, NC | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://cisco.wd5.myworkdayjobs.com/Cisco_Careers/job/RTP-North-Carolina-US/Data-Engineer-I--Intern----United-States_2030131) |
| **IBM** | Data Engineer Intern - AI & Analytics 🆕 | Baton Rouge, LA; Monroe, LA | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=128818) |
| **IBM** | Data Engineer Intern - Data Services 🆕 | Baton Rouge, LA | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=128824) |
| **IBM** | Quantum Algorithms and Quantum Machine Learning Intern 🆕 | Chicago, IL | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=132433) |
| **IBM** | Quantum Data Analyst Intern 🆕 | Cambridge, MA; San Jose, CA +1 | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=132431) |
| **IBM** | Quantum Data Scientist Intern 🆕 | Yorktown Heights, NY | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=132776) |
| **Microsoft** | Applied Scientist: Internship Opportunities - Turing | Redmond, WA | term dates not stated | $52/hr |  | ✓ | 2026-12-01 | [Apply](https://apply.careers.microsoft.com/careers/job/1970393557050150) |
| **Microsoft** | Security Research Intern, SPEAR Team | Redmond, WA | Summer 2027 dates not stated | $33/hr |  | ✓ | 2026-12-16 | [Apply](https://apply.careers.microsoft.com/careers/job/1970393557114594) |
| **NVIDIA** | Agentic AI Engineer Intern - Summer 2027 | Canada; Santa Clara, CA +2 | Summer 2027 dates not stated | $62/hr |  | ? | 2026-12-04 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Agentic-AI-Engineer-Intern---Summer-2027_JR2028524) |
| **NVIDIA** | AI Factory Digital Twin Intern - Summer 2027 | Remote - Santa Clara, CA +2; 3 Locations | Summer 2027 dates not stated | $62/hr |  | ? | 2026-12-16 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/AI-Factory-Digital-Twin-Intern---Summer-2027_JR2031587) |
| **NVIDIA** | Surrogate Modeling Intern - AI Thermals - Fluids and Materials - Summer 2027 | Remote - Santa Clara, CA +1; 2 Locations | Summer 2027 dates not stated | $62/hr |  | ? | 2026-12-16 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Surrogate-Modeling-Intern--AI-Thermals--Fluids-and-Materials---Summer-2027_JR2031670) |
| **Salesforce** | AI Builder Intern | New York, NY | Summer 2027 dates not stated |  |  | ? | 2026-12-14 | [Apply](https://salesforce.wd12.myworkdayjobs.com/Futureforce_Internships/job/New-York---New-York/Summer-2027-Intern---AI-Builder_JR372300) |
| **Salesforce** | Summer 2027 Intern - Slack Research, Undergrad | California - San Francisco | Summer 2027 dates not stated | $57/hr |  | ✓ | 2026-12-22 | [Apply](https://salesforce.wd12.myworkdayjobs.com/External_Career_Site/job/California---San-Francisco/Summer-2027-Intern---Slack-Research--Undergrad_JR371631-2) |
| **Samsung** | AI Storage Systems Engineering Intern | San Jose, CA | Summer 2027 dates not stated | $28-68/hr | ✓ | ✓ | 2026-12-02 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8221383003) |
| **Samsung** | Intern - AI Storage Systems Engineering | San Jose, CA | term dates not stated | $28-68/hr | ✓ | ✓ | 2026-12-02 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8221383003) |
| **Snap** | Machine Learning Engineer Intern | LA; Bellevue, WA +1 | Summer 2027 dates not stated |  |  | ? | 2026-12-14 | [Apply](https://snapchat.wd1.myworkdayjobs.com/sourced/job/Los-Angeles-California/Machine-Learning-Engineer-Intern--Summer-2027_H127SWEMLEI) |
| **Tesla** | Computer Vision Engineer Intern - Cell Qualification | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-18 | [Apply](https://www.tesla.com/careers/search/job/293236) |
| **Tesla** | Data Engineer Intern - Fleet Data, Self-Driving | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-19 | [Apply](https://www.tesla.com/careers/search/job/293527) |
| **TikTok** | Machine Learning Engineer Intern - TikTok Privacy and Security | San Jose, CA | Summer 2027 dates not stated | $60/hr | ✓ |  | 2026-12-11 | [Apply](https://lifeattiktok.com/search/7717552744619428101) |
| **TikTok** | Machine Learning Engineer Intern, Global Monetization Product and Technology | San Jose, CA | Summer 2027 dates not stated | $45-60/hr | ✓ | ✓ | 2026-12-11 | [Apply](https://lifeattiktok.com/search/7716921021072296245) |
| **TikTok** | Machine Learning Engineer Project Intern - Global Monetization Product and Technology | San Jose, CA | Summer 2027 dates not stated | $60/hr | ✓ | ✓ | 2026-12-11 | [Apply](https://lifeattiktok.com/search/7716921021072296245) |
| **Waymo** | Intern | Mountain View, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-08 | [Apply](https://careers.withwaymo.com/jobs?gh_jid=8464008) |
| **Waymo** | Intern - Multiple Teams | Mountain View, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://careers.withwaymo.com/jobs?gh_jid=8358262) |
| **Workday** | Data Scientist Intern | Pleasanton, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-14 | [Apply](https://workday.wd5.myworkdayjobs.com/Workday_Early_Career/job/USA-CA-Pleasanton/Data-Scientist-Intern_JR-0112541) |
| **Baird** | Finance Data & Analytics Intern | Milwaukee, WI | Summer 2027 dates not stated |  |  | ? | 2026-12-09 | [Apply](https://baird.wd1.myworkdayjobs.com/careers/job/WI-Milwaukee/Internship---Finance-Data---Analytics--Year-Roud--Immediate-Start-_R20261394-2) |
| **Santander** | 2027 Data & Analytics Summer Intern | Boston, MA +1 | Summer 2027 dates not stated |  |  | ? | 2026-12-18 | [Apply](https://santander.wd3.myworkdayjobs.com/en-US/santandercareers/job/Boston/XMLNAME-2027-Data---Analytics-Summer-Intern_Req1642833) |
| **CME Group** | Data & Analytics Intern | Chicago, IL | Summer 2027 dates not stated |  |  | ? | 2026-12-07 | [Apply](https://cmegroup.wd1.myworkdayjobs.com/en-US/cme_careers/job/Chicago---20-S-Wacker/Data---Analytics-Intern---Summer-2027_35094) |
| **Fannie Mae** | Campus - Data Science Intern - Analytics & Modeling Program | Washington, DC | term dates not stated |  |  | ? | 2026-12-15 | [Apply](https://fanniemae.wd1.myworkdayjobs.com/en-US/fanniemaecareers/job/Washington-DC/Campus---Data-Science-Intern--Analytics---Modeling-Program-_JR2815) |
| **GEICO** | AI Applied Research & Machine Learning Intern | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-21 | [Apply](https://geico.wd1.myworkdayjobs.com/en-US/External/job/Palo-Alto-CA/AI-Applied-Research---Machine-Learning-Internship--PhD-_R0067025) |
| **M&T Bank** | Corporate Summer Internship Program - Mortgage Servicing Analytics Intern | Amherst, NY | Summer 2027 dates not stated |  |  | ? | 2026-12-15 | [Apply](https://mtb.wd5.myworkdayjobs.com/Campus/job/Amherst-NY/XMLNAME-2027-Corporate-Summer-Internship-Program--Mortgage-Servicing-Analytics_R92326) |
| **M&T Bank** | Mortgage Servicing Analytics Intern | Amherst, NY | Summer 2027 dates not stated |  |  | ? | 2026-12-15 | [Apply](https://mtb.wd5.myworkdayjobs.com/Campus/job/Amherst-NY/XMLNAME-2027-Corporate-Summer-Internship-Program--Mortgage-Servicing-Analytics_R92326) |
| **State Street** | State Street Enterprise Risk Management - AI Risk Governance - Summer Internship 2027 | Boston, MA; Boston, Massachusetts | Summer 2027 dates not stated |  |  | ? | 2026-12-14 | [Apply](https://statestreet.wd1.myworkdayjobs.com/en-US/global/job/Boston-Massachusetts/State-Street-Enterprise-Risk-Management---AI-Risk-Governance---Summer-Internship-2027_R-802324) |
| **The Hartford** | Intern - Model & AI Risk Management | Hartford, CT | term dates not stated |  |  | ? | 2026-12-01 | [Apply](https://thehartford.wd5.myworkdayjobs.com/en-US/careers_external/job/Hartford-CT/Intern--Model---AI-Risk-Management_R2627969) |
| **The Hartford** | Model & AI Risk Management Intern | Hartford, CT | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://thehartford.wd5.myworkdayjobs.com/Careers_External/job/Hartford-CT/Intern--Model---AI-Risk-Management_R2627969) |
| **Travelers** | Data Science Leadership Development Program - DSLDP Intern | Hartford, CT +1 | term dates not stated |  |  | ? | 2026-11-30 | [Apply](https://travelers.wd5.myworkdayjobs.com/en-US/external/job/CT---Hartford/Data-Science-Leadership-Development-Program--DSLDP--Intern_R-53886-1) |
| **Travelers** | Data Science Leadership Development Program Intern | Hartford, CT; St Paul, MN | term dates not stated |  |  | ? | 2026-11-30 | [Apply](https://travelers.wd5.myworkdayjobs.com/External/job/CT---Hartford/Data-Science-Leadership-Development-Program--DSLDP--Intern_R-53886-1) |
| **BlackRock** | CUNY Sophomore Intern - Technology - Data Analytics & Modeling | NYC | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://blackrock.wd1.myworkdayjobs.com/BlackRock_Early_Careers_Program/job/New-York-NY/XMLNAME-2027-CUNY-Sophomore-Internship-Program---Technology---Data-Analytics---Modeling---New-York_R267344) |
| **DraftKings** | Data Engineer Intern - Summer 2027 | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://draftkings.wd1.myworkdayjobs.com/en-US/campus_career_portal/job/Boston-MA/Data-Engineer-Intern--Summer-2027-_JR15464) |
| **Lucid Motors** | ADAS Product Benchmarking & Analytics Intern | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $53-72/hr | ✓ | ✓ | 2026-12-11 | [Apply](https://lucidmotors.com/careers/search/5290782007?gh_jid=5290782007) |
| **Lucid Motors** | IT AI Engineering Intern | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $41-57/hr | ✓ | ✓ | 2026-12-09 | [Apply](https://lucidmotors.com/careers/search/5290776007?gh_jid=5290776007) |
| **Planet** | Edge AI Intern | SF | Summer 2027 dates not stated; 10-week program | $40/hr | ✓ | ✓ | 2026-12-18 | [Apply](https://job-boards.greenhouse.io/planetlabs/jobs/8458821) |
| **Planet** | Machine Learning & AI Intern | SF | Summer 2027 dates not stated; 10-week program | $42/hr | ✓ | ✓ | 2026-12-17 | [Apply](https://job-boards.greenhouse.io/planetlabs/jobs/8458657) |
| **Rivian** | Data Engineering Intern - AI & Analytics | Palo Alto, CA; Irvine, CA +2 | Summer 2027 dates not stated | $40-51/hr | ✓ | ✓ | 2026-10-23 | [Apply](https://jobs.ashbyhq.com/rivianvw.tech/7967cd44-5469-48b8-b69f-f036e4098464/application?embed=true) |
| **Rivian** | UIUC Research Park Intern - Data Analytics Intern | Champaign, IL | term dates not stated | $51/hr |  | ? | 2026-12-10 | [Apply](https://us-careers-rivian.icims.com/jobs/41266/job) |
| **Rivian** | UIUC Research Park Intern - ML AI Motor Controls Algorithm | Champaign, IL | term dates not stated | $51/hr |  | ? | 2026-12-09 | [Apply](https://us-careers-rivian.icims.com/jobs/40046/job) |
| **Tanium** | AI Data Scientist Intern | Emeryville, CA; Durham, NC | Summer 2027 dates not stated | $55/hr | ✓ |  | 2026-12-18 | [Apply](https://job-boards.greenhouse.io/tanium/jobs/8176472) |
| **Analog Devices** | AI and Agentic Engineering Intern | San Jose, CA; Canada +2 | term dates not stated |  |  | ? | 2026-12-23 | [Apply](https://analogdevices.wd1.myworkdayjobs.com/External/job/US-CA-San-Jose-Rio-Robles/AI-and-Agentic-Engineering-Intern--PhD-_R2610126) |
| **Applied Materials** | AI/Machine Learning Engineering Intern | Santa Clara, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-16 | [Apply](https://amat.wd1.myworkdayjobs.com/External/job/Santa-ClaraCA/Summer-2027-AI-Machine-Learning-Engineering-Intern--Master-s-PhD--Santa-Clara--CA-_R2635961) |
| **Applied Materials** | Data Analyst Intern | Santa Clara, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-28 | [Apply](https://amat.wd1.myworkdayjobs.com/External/job/Santa-ClaraCA/Summer-2027-Data-Finance-Analyst-Intern--Bachelor-s--Santa-Clara--CA-_R2626652) |
| **Applied Materials** | Product Line Management Intern | Santa Clara, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-04 | [Apply](https://amat.wd1.myworkdayjobs.com/External/job/Santa-ClaraCA/Summer-2027-Product-Line-Management-Intern--Bachelor-s--Santa-Clara--CA-_R2632872) |
| **ASML** | Algorithm/Deep Learning Intern | San Jose, CA | term dates not stated |  | ✓ | ✓ | 2026-12-09 | [Apply](https://asml.wd3.myworkdayjobs.com/asmlext1/job/San-Jose-CA-USA/Internship-Algorithm-Deep-Learning_J-00359297) |
| **ASML** | Diagnostics and Data Intelligence Intern - Diagnostics and Data Intelligence | Austin, TX | Summer 2027 dates not stated |  | ✓ | ✓ | 2026-12-15 | [Apply](https://asml.wd3.myworkdayjobs.com/asmlext1/job/Austin-TX-USA/Internship---Diagnostics-and-Data-Intelligence_J-00361195) |
| **ASML** | E-Beam Inspection Algorithm Intern | San Jose, CA | term dates not stated |  |  | ? | 2026-12-16 | [Apply](https://asml.wd3.myworkdayjobs.com/asmlext1/job/San-Jose-CA-USA/Internship---E-Beam-Inspection-Algorithm_J-00360937) |
| **ASML** | Engineering Intern - Data Science & Computer Vision | San Diego, CA | term dates not stated |  | ✓ | ✓ | 2026-12-16 | [Apply](https://asml.wd3.myworkdayjobs.com/asmlext1/job/San-Diego-CA-USA/Internship---Data-Science---Computer-Vision_J-00361796) |
| **ASML** | EUV End to End Industrialization Intern | Hillsboro, OR | term dates not stated |  |  | ✓ | 2026-12-11 | [Apply](https://asml.wd3.myworkdayjobs.com/asmlext1/job/Hillsboro-OR-USA/Internship---EUV-End-to-End-Industrialization_J-00360929) |
| **ASML** | Internship - AI Supply Planning Intern | San Diego, CA | term dates not stated |  |  | ? | 2026-12-11 | [Apply](https://asml.wd3.myworkdayjobs.com/en-US/asmlext1/job/San-Diego-CA-USA/Internship---AI-Supply-Planning-Intern_J-00358893) |

_+89 more in the full list._

</details>

<details>
<summary><strong>📈 Finance / Investment / Quant</strong> (21)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **IBM** | Quantum Control Distributed Runtime Intern 🆕 | Cambridge, MA; Yorktown Heights, NY | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=133145) |
| **IBM** | Quantum Error Correction Theory Intern 🆕 | Yorktown Heights, NY | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=131910) |
| **IBM** | Quantum Performance and Demonstrations Intern 🆕 | Cambridge, MA; San Jose, CA +1 | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=133798) |
| **Teza Technologies** | Quantitative Research Intern | London, UK; Austin, TX +2 | Summer 2027 dates not stated |  | ✓ | ✓ | 2026-12-04 | [Apply](https://jobs.ashbyhq.com/teza-technologies/97aa06da-19b6-4baf-b8e4-4cd3b7f229b8/application?embed=true) |
| **Jain Global** | Commodities Quantitative Research Extern Intern | London, UK; Houston, TX | term dates not stated |  |  | ? | 2026-12-17 | [Apply](https://jainglobal.wd5.myworkdayjobs.com/ExternalSite/job/Houston-Texas/Commodities-Extern_JR100684) |
| **Schonfeld** | Quantitative Research Intern | Greenwich, CT | Summer 2027 dates not stated; 10-week program | $106/hr |  | ✓ | 2026-12-18 | [Apply](https://job-boards.greenhouse.io/schonfeld/jobs/8498386) |
| **Barclays** | Equity Research Analyst Summer Internship Program 2027 New York 🆕 | New York, 745 7th Avenue | Summer 2027 dates not stated |  |  | ? | 2026-12-23 | [Apply](https://barclays.wd3.myworkdayjobs.com/External_Career_Site_Barclays/job/New-York-745-7th-Avenue/Equity-Research-Analyst-Summer-Internship-Program-2027-New-York_JR-0000083413) |
| **Citi** | Markets Analyst Intern, Quantitative Analysis | New York, NY | Summer 2027 dates not stated |  |  | ? | 2026-11-28 | [Apply](https://citi.wd5.myworkdayjobs.com/2/job/New-York-New-York-United-States/Markets---Quantitative-Analysis--Summer-Analyst---New-York-City---US--2027_25928747) |
| **Santander** | Risk Model Development Intern | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-12-21 | [Apply](https://santander.wd3.myworkdayjobs.com/SantanderCareers/job/Boston/XMLNAME-2027-Risk-Model-Development-Summer-Intern_Req1643055) |
| **CME Group** | Market Regulation - Data Investigations Intern - Summer 2027 🆕 | Chicago - 20 S. Wacker | Summer 2027 dates not stated |  |  | ? | 2026-12-23 | [Apply](https://cmegroup.wd1.myworkdayjobs.com/cme_careers/job/Chicago---20-S-Wacker/Market-Regulation---Data-Investigations-Intern---Summer-2027_35165) |
| **M&T Bank** | 2027 Commercial Credit Internship - C&I Baltimore 🆕 | Baltimore, MD | term dates not stated |  |  | ? | 2026-12-09 | [Apply](https://mtb.wd5.myworkdayjobs.com/Campus/job/Baltimore-MD/XMLNAME-2027-Commercial-Credit-Internship---C-I-Baltimore_R92786) |
| **M&T Bank** | 2027 Commercial Credit Internship - C&I Buffalo 🆕 | Buffalo, NY | term dates not stated |  |  | ? | 2026-12-09 | [Apply](https://mtb.wd5.myworkdayjobs.com/Campus/job/Buffalo-NY/XMLNAME-2027-Commercial-Credit-Internship---C-I-Buffalo_R92785) |
| **M&T Bank** | 2027 Commercial Credit Internship - CRE, Boston | Boston, MA | term dates not stated |  |  | ? | 2026-12-02 | [Apply](https://mtb.wd5.myworkdayjobs.com/Campus/job/Boston-MA/XMLNAME-2027-Commercial-Credit-Internship---CRE--Boston_R92477) |
| **M&T Bank** | 2027 Commercial Credit Internship - CRE, Buffalo | Buffalo, NY | term dates not stated |  |  | ? | 2026-12-02 | [Apply](https://mtb.wd5.myworkdayjobs.com/Campus/job/Buffalo-NY/XMLNAME-2027-Commercial-Credit-Internship---CRE--Buffalo_R92475) |
| **M&T Bank** | 2027 Commercial Credit Internship - CRE, Radnor | Radnor, PA | term dates not stated |  |  | ? | 2026-12-02 | [Apply](https://mtb.wd5.myworkdayjobs.com/Campus/job/Radnor-PA/XMLNAME-2027-Commercial-Credit-Internship---CRE--Radnor_R92478) |
| **M&T Bank** | 2027 Commercial Credit Internship - CRE, Richmond | Richmond, VA | term dates not stated |  |  | ? | 2026-12-07 | [Apply](https://mtb.wd5.myworkdayjobs.com/Campus/job/Richmond-VA/XMLNAME-2027-Commercial-Credit-Internship---CRE--Richmond_R92488) |
| **M&T Bank** | 2027 Commercial Credit Internship - SI, Boston | Boston, MA | term dates not stated |  |  | ? | 2026-12-09 | [Apply](https://mtb.wd5.myworkdayjobs.com/Campus/job/Boston-MA/XMLNAME-2027-Commercial-Credit-Internship---SI--Boston_R92482) |
| **M&T Bank** | 2027 Commercial Credit Internship - SI, Buffalo | Buffalo, NY | term dates not stated |  |  | ? | 2026-12-10 | [Apply](https://mtb.wd5.myworkdayjobs.com/Campus/job/Buffalo-NY/XMLNAME-2027-Commercial-Credit-Internship---SI--Buffalo_R92479) |
| **M&T Bank** | 2027 Corporate Summer Internship Program- Banking Services: Insurance Services | Buffalo, NY | Summer 2027 dates not stated |  |  | ? | 2026-12-15 | [Apply](https://mtb.wd5.myworkdayjobs.com/Campus/job/Buffalo-NY/XMLNAME-2027-Corporate-Summer-Internship-Program--Banking-Services--Insurance-Services_R92510) |
| **M&T Bank** | 2027 Corporate Summer Internship Program- Banking Services: Print Services | Buffalo, NY | Summer 2027 dates not stated |  |  | ? | 2026-12-15 | [Apply](https://mtb.wd5.myworkdayjobs.com/Campus/job/Buffalo-NY/XMLNAME-2027-Corporate-Summer-Internship-Program--Banking-Services--Print--Services_R92509) |
| **Marsh McLennan** | Government Health Consulting Financial Intern | Seattle, WA; Phoenix, AZ +1 | Summer 2027 dates not stated |  |  | ? | 2026-12-21 | [Apply](https://mmc.wd1.myworkdayjobs.com/mmc/job/Minneapolis---South-Seventh/Government-Health-Consulting-Financial-Summer-Intern---College-Program-2027_R_362071) |

</details>

---

## 🆕 New since last scan

| Company | Role | Track | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|---|
| **IBM** | AI Software Engineer Intern 🆕 | Software | San Jose, CA; Durham, NC +2 | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=137214) |
| **IBM** | Application Developer Intern 🆕 | Software | Buffalo, NY | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=128797) |
| **IBM** | Application Developer Intern - Oracle 🆕 | Software | Baton Rouge, LA | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=128815) |
| **IBM** | Back End Developer Intern 🆕 | Software | Poughkeepsie, NY | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=130876) |
| **IBM** | Microarchitecture / Software Intern - AI Accelerators Research 🆕 | Software | Yorktown Heights, NY | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=132416) |
| **IBM** | Software Developer Intern 🆕 | Software | Austin, TX; San Jose, CA +2 | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=128497) |
| **Fannie Mae** | Cybersecurity Program Intern, Enterprise 🆕 | Software | Reston, VA | Summer 2027 dates not stated |  |  | ? | 2026-12-24 | [Apply](https://fanniemae.wd1.myworkdayjobs.com/en-US/fanniemaecareers/job/Reston-VA/Enterprise---Cybersecurity-Program---Intern_JR2812-1) |
| **Pega** | Cloud Engineering Intern 🆕 | Software | Waltham, MA | Summer 2027 dates not stated | $35/hr | ✓ | ✓ | 2026-12-23 | [Apply](https://www.pega.com/about/careers/24272/cloud-engineering-intern) |
| **Pega** | Software Engineer Intern 🆕 | Software | Waltham, MA; Manchester, NH +1 | Summer 2027 dates not stated |  | ✓ | ✓ | 2026-12-23 | [Apply](https://www.pega.com/about/careers/24258/software-engineer-intern-genai) |
| **Hewlett Packard Enterprise** | Technology Solutions Intern 🆕 | Software | Sunnyvale, CA | term dates not stated |  |  | ? | 2026-12-24 | [Apply](https://hpe.wd5.myworkdayjobs.com/jobsathpe/job/Sunnyvale-California-United-States-of-America/Technology-Solutions-Intern_1214137) |
| **Siemens** | 3D Tech Intern 🆕 | Software | Huntsville, AL | Summer 2027 dates not stated | $18-50/hr | ✗ java | ✓ | 2026-12-25 | [Apply](https://siemens.avature.net/en_US/externaljobs/JobDetail/532094) |
| **Siemens** | AI Software Developer Intern - T&I 🆕 | Software | Mason, OH | Summer 2027 dates not stated | $18-50/hr | ✓ | ✓ | 2026-12-25 | [Apply](https://siemens.avature.net/en_US/externaljobs/JobDetail/531443) |
| **Siemens** | Infrastructure & Security Software Engineer Intern - Electronic Board Systems 🆕 | Software | Remote in USA; Remote +1 | Summer 2027 dates not stated | $18-50/hr | ✓ | ✓ | 2026-12-25 | [Apply](https://siemens.avature.net/en_US/externaljobs/JobDetail/532871) |
| **Siemens** | Software Developer Intern 🆕 | Software | Burlington, MA | Summer 2027 dates not stated | $18-50/hr | ✓ | ✓ | 2026-12-25 | [Apply](https://siemens.avature.net/en_US/externaljobs/JobDetail/531925) |
| **Siemens** | Software Developer Intern - Lifecycle Collaboration Software 🆕 | Software | Mason, OH | Summer 2027 dates not stated | $18-50/hr | ✗ java | ✓ | 2026-12-25 | [Apply](https://siemens.avature.net/en_US/externaljobs/JobDetail/531442) |
| **Siemens** | Software Development Intern - EDA 🆕 | Software | Burlington, MA | Summer 2027 dates not stated | $18-50/hr | ✓ | ✓ | 2026-12-25 | [Apply](https://siemens.avature.net/en_US/externaljobs/JobDetail/531926) |
| **Siemens** | Software Development Intern - LCS 🆕 | Software | Mason, OH | Summer 2027 dates not stated | $18-50/hr | ✗ java | ✓ | 2026-12-25 | [Apply](https://siemens.avature.net/en_US/externaljobs/JobDetail/532095) |
| **Siemens** | Software Development Intern - Lifecycle Collaboration Software 🆕 | Software | Troy, MI; Livonia, MI +2 | Summer 2027 dates not stated | $18-50/hr | ✓ | ✓ | 2026-12-25 | [Apply](https://siemens.avature.net/en_US/externaljobs/JobDetail/532096) |
| **Siemens** | Software Development Intern - Simulation and Test Solutions 🆕 | Software | Remote in USA; Remote +1 | Summer 2027 dates not stated | $18-50/hr | ✓ | ✓ | 2026-12-25 | [Apply](https://siemens.avature.net/en_US/externaljobs/JobDetail/531928) |
| **Siemens** | Software Engineer Intern - Product Engineering Software 🆕 | Software | Costa Mesa, CA | Summer 2027 dates not stated | $18-50/hr |  | ✓ | 2026-12-25 | [Apply](https://siemens.avature.net/en_US/externaljobs/JobDetail/532917) |
| **IBM** | Product Management Intern 🆕 | Product | Yorktown Heights, NY | term dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=136426) |
| **IBM** | Product Manager Intern 🆕 | Product | Austin, TX; San Jose, CA +2 | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=128509) |
| **NVIDIA** | Technical Program Management Intern, Tools Automation and Agentic Workflows - Summer 2027 🆕 | Product | US, CA, Santa Clara | Summer 2027 dates not stated |  |  | ? | 2026-12-11 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Technical-Program-Management-Intern--Tools-Automation-and-Agentic-Workflows---Summer-2027_JR2031055) |
| **IBM** | Data Engineer Intern - AI & Analytics 🆕 | Data | Baton Rouge, LA; Monroe, LA | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=128818) |
| **IBM** | Data Engineer Intern - Data Services 🆕 | Data | Baton Rouge, LA | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=128824) |
| **IBM** | Quantum Algorithms and Quantum Machine Learning Intern 🆕 | Data | Chicago, IL | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=132433) |
| **IBM** | Quantum Data Analyst Intern 🆕 | Data | Cambridge, MA; San Jose, CA +1 | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=132431) |
| **IBM** | Quantum Data Scientist Intern 🆕 | Data | Yorktown Heights, NY | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=132776) |
| **Kaiser Permanente** | Data Analytics Intern 🆕 | Data | Tustin, CA | term dates not stated |  |  |  | 2026-12-24 | [Apply](https://kp.taleo.net/careersection/external/jobdetail.ftl?job=1468655) |
| **Meijer** | Data Science Intern - Summer 2027 🆕 | Data | Grand Rapids, MI | Summer 2027 dates not stated |  |  | ? | 2026-12-24 | [Apply](https://meijer.wd5.myworkdayjobs.com/en-US/meijer/job/Grand-Rapids-MI/Data-Science-Intern---Summer-2027_R000699579) |
| **IBM** | Quantum Control Distributed Runtime Intern 🆕 | Finance | Cambridge, MA; Yorktown Heights, NY | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=133145) |
| **IBM** | Quantum Error Correction Theory Intern 🆕 | Finance | Yorktown Heights, NY | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=131910) |
| **IBM** | Quantum Performance and Demonstrations Intern 🆕 | Finance | Cambridge, MA; San Jose, CA +1 | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=133798) |
| **Barclays** | Equity Research Analyst Summer Internship Program 2027 New York 🆕 | Finance | New York, 745 7th Avenue | Summer 2027 dates not stated |  |  | ? | 2026-12-23 | [Apply](https://barclays.wd3.myworkdayjobs.com/External_Career_Site_Barclays/job/New-York-745-7th-Avenue/Equity-Research-Analyst-Summer-Internship-Program-2027-New-York_JR-0000083413) |
| **CME Group** | Market Regulation - Data Investigations Intern - Summer 2027 🆕 | Finance | Chicago - 20 S. Wacker | Summer 2027 dates not stated |  |  | ? | 2026-12-23 | [Apply](https://cmegroup.wd1.myworkdayjobs.com/cme_careers/job/Chicago---20-S-Wacker/Market-Regulation---Data-Investigations-Intern---Summer-2027_35165) |
| **M&T Bank** | 2027 Commercial Credit Internship - C&I Baltimore 🆕 | Finance | Baltimore, MD | term dates not stated |  |  | ? | 2026-12-09 | [Apply](https://mtb.wd5.myworkdayjobs.com/Campus/job/Baltimore-MD/XMLNAME-2027-Commercial-Credit-Internship---C-I-Baltimore_R92786) |
| **M&T Bank** | 2027 Commercial Credit Internship - C&I Buffalo 🆕 | Finance | Buffalo, NY | term dates not stated |  |  | ? | 2026-12-09 | [Apply](https://mtb.wd5.myworkdayjobs.com/Campus/job/Buffalo-NY/XMLNAME-2027-Commercial-Credit-Internship---C-I-Buffalo_R92785) |


<details>
<summary>45 roles no longer found this scan</summary>

- NVIDIA — NVIDIA 2027 Internships: Software Engineering (ask; first seen 2026-11-03)
- NVIDIA — NVIDIA 2027 Internships: Systems Software Engineering (ask; first seen 2026-11-03)
- NVIDIA — NVIDIA 2027 Internships: Deep Learning Computer Architecture (ask; first seen 2026-11-03)
- NVIDIA — NVIDIA 2027 Internships: Deep Learning (ask; first seen 2026-11-03)
- ASML — Internship - Application Software QA Engineer (ask; first seen 2026-11-03)
- Crowe — AI Engineering Intern (ask; first seen 2026-11-03)
- General Motors — 2027 Summer Intern - Software Engineer - AV/AI Platform (ask; first seen 2026-11-06)
- Motorola Solutions — Software System Technologist Intern - Summer 2027 Internship (ask; first seen 2026-11-14)
- Samsung — LLM Inference Acceleration Architecture Intern - Moe & Attention-FFN Disaggregation (ask; first seen 2026-11-25)
- SambaNova — Runtime Engineer Intern (ask; first seen 2026-11-25)
- Hewlett Packard Enterprise — Cloud Security Engagement Intern (ask; first seen 2026-11-25)
- NVIDIA — Software Engineering Intern, Simulation Technology (ask; first seen 2026-11-25)
- SambaNova — AI Performance Engineer Intern (ask; first seen 2026-11-25)
- SambaNova — ML Infrastructure Engineer Intern (ask; first seen 2026-11-25)
- SambaNova — Cloud Platform Engineer Intern (ask; first seen 2026-11-25)
- SambaNova — Machine Learning Engineer Intern (ask; first seen 2026-11-25)
- SambaNova — DFT Engineer Intern (ask; first seen 2026-11-26)
- SambaNova — Cloud Platform Engineer Intern - San Jose (ask; first seen 2026-11-26)
- NVIDIA — Software Engineer Intern, Simulation Technology (ask; first seen 2026-11-28)
- NVIDIA — Developer Technology Intern (ask; first seen 2026-11-28)
- KLA — Computational & Electromagnetics Intern (ask; first seen 2026-11-28)
- State Street — Software Engineer Intern (ask; first seen 2026-11-28)
- ABB — AI Engineering - Business Systems Intern- Summer 2027 (ask; first seen 2026-11-30)
- ABB — AI Engineering - ERP Intern- Summer 2027 (ask; first seen 2026-11-30)
- NVIDIA — AI and Quant Devtech Engineering Intern (ask; first seen 2026-12-02)
- Vanguard — Investment Management Fintech Strategies Intern (ask; first seen 2026-12-02)
- General Dynamics — Network Developer Intern (ask; first seen 2026-12-03)
- Waymo — Summer Intern - Driver Understanding and Evaluation - Large Model Evaluation (ask; first seen 2026-12-05)
- ASML — Repair and Reuse Database Intern (ask; first seen 2026-12-05)
- Carrier — Digital Technology Intern (ask; first seen 2026-12-05)
- Lockheed Martin — Software Engineer - OOP - Intern (ask; first seen 2026-12-08)
- Lockheed Martin — Software Engineer - Cyber/Information Systems - Intern (ask; first seen 2026-12-08)
- Trimble — Software Testing Engineer Intern (ask; first seen 2026-12-11)
- Proofpoint — AI Intern — Education (ask; first seen 2026-12-11)
- Genentech — 2027 Summer Intern - AIBT (ask; first seen 2026-12-12)
- Snap — Machine Learning Engineer Intern - Summer 2027 (ask; first seen 2026-12-15)
- Johns Hopkins Applied Physics Laboratory — Artificial Intelligence and Complex Systems Intern (ask; first seen 2026-12-17)
- Genentech — Computational Sciences Center of Excellence Intern - Analytics and Workflows (ask; first seen 2026-12-17)
- Lockheed Martin — Software Engineer - Cyber - Intern (ask; first seen 2026-12-17)
- Roche — Digital Pathology Intern (ask; first seen 2026-12-18)
- Genentech — Data and Digital Catalysts Intern (ask; first seen 2026-12-18)
- Santander — Data & Analytics Intern (ask; first seen 2026-12-19)
- Accenture — AI/ML Computational Scientist - Advanced Degree Intern - NAELFY27 (ask; first seen 2026-12-19)
- Genentech — Summer Intern - Functional Genomics, Automation (ask; first seen 2026-12-24)
- PayPal — Machine Learning, AI Intern (ask; first seen 2026-12-24)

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

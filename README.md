# LSS — Late-Summer Internship Scanner

Scans for **US internships at well-known firms** in **software engineering, product management, data/analytics and finance/investment** that can run **after an early-summer internship: starting mid/late July 2027 and ending by 2027-09-30**. Sister project of [QJS](https://github.com/Jiang6082/QJS), [PTS](https://github.com/Jiang6082/PTS) and [ECS](https://github.com/Jiang6082/ECS).

**Filters:** US only (incl. US-remote) · known firms only ([list](inputs/known_firms.json)) · pay ≥ $30/hr when the posting states pay · undergrad roles (PhD / MBA / master's-only excluded) · titles naming C++, Java, iOS/Android, embedded or hardware skipped (Python-friendly) · posted in the last 30 days (undated postings kept) · window 2027-07-13 → 2027-09-30 ([config](inputs/config.json))

> **Last scan:** 2026-12-31 &nbsp;•&nbsp; **0 dates fit** &nbsp;•&nbsp; **2 flexible / near miss** &nbsp;•&nbsp; **392 summer, dates not stated** &nbsp;•&nbsp; **6 new** &nbsp;•&nbsp; 3 closed postings dropped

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

### 💻 Software Engineering (1)

<details open>
<summary>1 role</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Rubrik** | Software Engineer Intern - Summer 2027 | Palo Alto, CA | Jul, 12 wks — start day not stated - confirm it is mid/late month | $60-63/hr | ✓ | ✓ | 2026-12-19 | [Apply](https://www.rubrik.com/company/careers/departments/job.8187334?gh_jid=8187334) |

</details>

### 📊 Data / Analytics / ML (1)

<details open>
<summary>1 role</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Qualcomm** | Government Technologies Machine Learning / AI Engineer Intern - Multiple Teams | Boulder, CO; San Diego, CA | May - Sep — 11-14 wks anywhere in May - Sep; ask for a late-July start | $17-98/hr | ✓ | ✓ | 2026-12-29 | [Apply](https://qualcomm.eightfold.ai/careers/job/446723037891) |

</details>

---

## ⚪ Summer 2027 — dates not stated

392 roles. The first 60 per track are below; the full list is in [reports/summer_dates_not_stated.md](reports/summer_dates_not_stated.md).

<details>
<summary><strong>💻 Software Engineering</strong> (223)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Amazon** | Associate Engagement Manager Intern- National Security, AWS Professional Services | Arlington, Virginia, USA | term dates not stated; 12+ weeks, so a late-July start would run into October |  |  | ✓ | 2026-12-11 | [Apply](https://www.amazon.jobs/en/jobs/10627155/associate-engagement-manager-intern-national-security-aws-professional-services) |
| **Amazon** | Junior Software Development Engineer Intern, Junior Developer Program | New York, NY | Summer 2027 dates not stated |  |  |  | 2026-12-18 | [Apply](https://atoz.amazon/en-us/jobs/job/10628296) |
| **Amazon** | Software Engineer Intern | San Francisco, CA | Summer 2027 dates not stated |  |  | ✓ | 2026-12-16 | [Apply](https://atoz.amazon/en-us/jobs/job/10621263) |
| **Amazon** | Software Engineering Intern | San Francisco, CA; San Francisco, California, USA | Summer 2027 dates not stated | $53/hr |  | ✓ | 2026-12-15 | [Apply](https://atoz.amazon/en-us/jobs/job/10619681) |
| **Cisco** | Site Reliability Engineer I Intern | Research Triangle Park, NC | Summer 2027 dates not stated |  |  | ? | 2026-12-21 | [Apply](https://cisco.wd5.myworkdayjobs.com/cisco_careers/job/RTP-North-Carolina-US/Site-Reliability-Engineer-I--Intern----United-States_2029867) |
| **IBM** | AI Software Engineer Intern | San Jose, CA; Durham, NC +2 | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=137214) |
| **IBM** | Back End Developer Intern | Poughkeepsie, NY | term dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=137095) |
| **IBM** | Microarchitecture / Software Intern - AI Accelerators Research | Yorktown Heights, NY | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=132416) |
| **IBM** | Software Developer Intern | Austin, TX; San Jose, CA +2 | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=128497) |
| **Intel** | Software Engineer Intern | Hillsboro, OR | Summer 2027 dates not stated |  |  | ? | 2026-12-14 | [Apply](https://intel.wd1.myworkdayjobs.com/en-us/external/job/US-Oregon-Hillsboro/Software-Engineer-Undergraduate-Intern_JR0290009) |
| **Microsoft** | Information Security Engineering Intern, Detection and Response | Sunnyvale, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $45/hr | ✓ | ✓ | 2026-12-08 | [Apply](https://jobs.smartrecruiters.com/LinkedIn3/744000166069249) |
| **Microsoft** | Software Engineer Intern - CoreAI | SF; Redmond, WA +3 | Summer 2027 dates not stated | $52/hr |  | ✓ | 2026-12-07 | [Apply](https://apply.careers.microsoft.com/careers/job/1970393557114913) |
| **NVIDIA** | Developer Relations Intern - Physical AI - Summer 2027 | Santa Clara, CA; US, CA, Santa Clara | Summer 2027 dates not stated | $62/hr |  | ? | 2026-12-15 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Developer-Relations-Intern--Physical-AI---Summer-2027_JR2031603) |
| **NVIDIA** | Developer Relations Intern, Physical AI | Santa Clara, CA | Summer 2027 dates not stated |  |  | ✓ | 2026-12-15 | [Apply](https://nvidia.eightfold.ai/careers/job/893399263418) |
| **NVIDIA** | Developer Relations Manager Intern - CSP Team - Summer 2027 | Santa Clara, CA; US, CA, Santa Clara | Summer 2027 dates not stated | $62/hr |  | ? | 2026-12-29 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Developer-Relations-Manager-Intern--CSP-Team---Summer-2027_JR2032048) |
| **NVIDIA** | Software Engineer Intern, AI Agent Platform - Summer 2027 | 2 Locations | Summer 2027 dates not stated |  |  | ? | 2026-12-11 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Vietnam-Ho-Chi-Minh-City/Software-Engineer-Intern--AI-Agent-Platform---Summer-2027_JR2031453) |
| **NVIDIA** | Software Engineering Intern, AI Inference Systems - Summer 2027 | 2 Locations | Summer 2027 dates not stated |  |  | ? | 2026-12-02 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Canada-Toronto/Software-Engineering-Intern--AI-Inference-Systems---Summer-2027_JR2030447) |
| **Palantir** | Forward Deployed Software Engineer Intern, US Government | Washington, DC | Summer 2027 dates not stated | $58/hr | ✓ |  | 2026-12-03 | [Apply](https://jobs.lever.co/palantir/e6ff8bf2-135e-474d-ad37-24f490ae1dd2) |
| **Palantir** | Software Engineer Intern, Production Infrastructure | Seattle, WA; Washington, DC | Summer 2027 dates not stated | $61/hr | ✓ |  | 2026-12-03 | [Apply](https://jobs.lever.co/palantir/373367a9-3160-49d8-b7af-2efec062fad1) |
| **Pinterest** | Software Engineer Intern | Remote in USA | Summer 2027 dates not stated | $52/hr | ✓ | ✓ | 2026-12-07 | [Apply](https://www.pinterestcareers.com/jobs/?gh_jid=8443043) |
| **Pinterest** | Software Engineer Intern, AI Enablement | San Francisco, CA; Seattle, WA | Summer 2027 dates not stated | $48-64/hr | ✓ | ✓ | 2026-12-07 | [Apply](https://www.pinterestcareers.com/jobs/8443043/software-engineer-intern-ai-enablement-usa/) |
| **Salesforce** | DevOps Engineer Intern, Security & Government | San Francisco, CA; Bellevue, WA | Summer 2027 dates not stated |  |  | ? | 2026-12-10 | [Apply](https://salesforce.wd12.myworkdayjobs.com/Futureforce_Internships/job/California---San-Francisco/Summer-2027-Intern---DevOps-Engineer---Security---Government_JR364927-1) |
| **Samsung** | Generative AI Software Engineer Intern | San Jose, CA | term dates not stated | $28-68/hr | ✓ | ✓ | 2026-12-08 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8227801003) |
| **Snap** | Software Engineer Intern - Summer 2027 | LA; NYC +3 | Summer 2027 dates not stated | $67/hr |  | ? | 2026-12-14 | [Apply](https://snapchat.wd1.myworkdayjobs.com/sourced/job/Los-Angeles-California/Software-Engineer-Intern--Summer-2027_H127SWEI) |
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
| **TikTok** | Software Engineer Project Intern, AI Agent Security | San Jose, CA | Summer 2027 dates not stated | $60/hr | ✓ | ✓ | 2026-12-24 | [Apply](https://joinbytedance.com/search/7721601232116353333) |
| **Uber** | Software Engineer Intern | Seattle, WA; SF +4 | term dates not stated | $52/hr | ✓ | ✓ | 2026-10-21 | [Apply](https://iaziqy.fa.ocs.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CX_1/job/303922) |
| **Anduril** | Software Engineer Intern - Connected Warfare | Washington, DC | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October |  | ✓ | ✓ | 2026-12-17 | [Apply](https://boards.greenhouse.io/andurilindustries/jobs/5275839007) |
| **Figure** | Developer Productivity Intern | San Jose, CA | Summer 2027 dates not stated | $40-45/hr | ✓ | ✓ | 2026-12-16 | [Apply](https://job-boards.greenhouse.io/figureai/jobs/4736955006) |
| **Figure** | Middleware Intern | San Jose, CA | Summer 2027 dates not stated | $40-45/hr | ✓ | ✓ | 2026-12-16 | [Apply](https://job-boards.greenhouse.io/figureai/jobs/4736967006) |
| **Figure** | Test Automation Intern | San Jose, CA | Summer 2027 dates not stated; 10-week program | $40-45/hr | ✓ | ✓ | 2026-12-16 | [Apply](https://job-boards.greenhouse.io/figureai/jobs/4736958006) |
| **Shield AI** | 2027 Summer Intern - Supplier Development Engineer - 6463 | Dallas, TX, US | Summer 2027 dates not stated | $35-75/hr |  |  | 2026-12-18 | [Apply](https://jobs.ashbyhq.com/shield/463966b6-fd51-47ef-b9b1-cb53c47cc275) |
| **Skydio** | Camera Systems Engineering Intern - Summer 2027 | San Mateo, California, United States | Summer 2027 dates not stated | $47/hr | ✓ | ✓ | 2026-12-15 | [Apply](https://jobs.ashbyhq.com/skydio/d0434556-f668-45f5-a20f-8cebc9565a52) |
| **Skydio** | Systems Engineering Intern | San Mateo, California, United States | term dates not stated | $47/hr | ✓ | ✓ | 2026-12-11 | [Apply](https://jobs.ashbyhq.com/skydio/33f1f123-8cec-4e6a-b125-e8831603a62a) |
| **Skydio** | Wireless Software Engineer Intern | San Mateo, CA | Summer 2027 dates not stated | $47/hr | ✓ | ✓ | 2026-12-14 | [Apply](https://jobs.ashbyhq.com/skydio/2282be30-b1b5-41d5-b0b3-d72215338639/application?embed=true) |
| **Schonfeld** | Software Engineer Intern | Greenwich, CT | Summer 2027 dates not stated; 10-week program | $106/hr |  | ✓ | 2026-12-18 | [Apply](https://job-boards.greenhouse.io/schonfeld/jobs/8498389) |
| **Schonfeld** | Software Engineering Intern | Greenwich, CT | Summer 2027 dates not stated; 10-week program | $43/hr |  | ✓ | 2026-12-17 | [Apply](https://job-boards.greenhouse.io/schonfeld/jobs/8498389) |
| **Verition** | Technology Intern | Chicago, CT | Summer 2027 dates not stated; 10-week program | $72-96/hr | ✓ | ✓ | 2026-12-02 | [Apply](https://job-boards.greenhouse.io/veritiongroupllcinternships/jobs/5260449007) |
| **Ally** | Technology Intern, Software Engineering | Detroit, MI; Charlotte, NC | Summer 2027 dates not stated |  |  | ? | 2026-12-07 | [Apply](https://ally.wd1.myworkdayjobs.com/Ally/job/Charlotte-NC/Summer-2027-Internship---Technology---Software-Engineering_R2600501) |
| **Fannie Mae** | Cybersecurity Program Intern, Enterprise | Reston, VA | Summer 2027 dates not stated |  |  | ? | 2026-12-24 | [Apply](https://fanniemae.wd1.myworkdayjobs.com/en-US/fanniemaecareers/job/Reston-VA/Enterprise---Cybersecurity-Program---Intern_JR2812-1) |
| **Freddie Mac** | Software Engineering and Data Intern | McLean, VA | Summer 2027 dates not stated |  |  | ? | 2026-12-14 | [Apply](https://freddiemac.wd5.myworkdayjobs.com/External/job/McLean-VA/Software-Engineering-and-Data-Intern---Summer-2027_JR17892) |
| **Freddie Mac** | Software Engineering and Data Intern - Summer 2027 | McLean, VA | Summer 2027 dates not stated | $32/hr | ✓ | ✓ | 2026-12-14 | [Apply](https://freddiemac.wd5.myworkdayjobs.com/en-US/external/job/McLean-VA/Software-Engineering-and-Data-Intern---Summer-2027_JR17892) |
| **GEICO** | Software and AI Intern | Palo Alto, CA; New York, NY +1 | Summer 2027 dates not stated |  |  | ? | 2026-12-08 | [Apply](https://geico.wd1.myworkdayjobs.com/en-US/External/job/Bethesda-MD/TDP-Software-and-AI-Internship_R0067024) |

_+163 more in the full list._

</details>

<details>
<summary><strong>📱 Product Management</strong> (24)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Adobe** | GTM AI Product Management Intern | San Jose, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-23 | [Apply](https://adobe.wd5.myworkdayjobs.com/external_experienced/job/San-Jose/XMLNAME-2027-Intern---GTM-AI-Product-Management-Intern_R173510) |
| **IBM** | Product Management Intern | Yorktown Heights, NY | term dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=136426) |
| **IBM** | Product Manager Intern | Austin, TX; San Jose, CA +2 | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=128509) |
| **NVIDIA** | Technical Program Management Intern - Summer 2027 | US, CA, Santa Clara | Summer 2027 dates not stated |  |  | ? | 2026-12-03 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Technical-Program-Management-Intern---Summer-2027_JR2026667) |
| **NVIDIA** | Technical Program Management Intern, Nemotron - Summer 2027 | US, CA, Santa Clara | Summer 2027 dates not stated |  |  | ? | 2026-12-18 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Technical-Program-Management-Intern--Nemotron---Summer-2027_JR2031578) |
| **NVIDIA** | Technical Program Management Intern, Tools Automation and Agentic Workflows - Summer 2027 | US, CA, Santa Clara | Summer 2027 dates not stated |  |  | ? | 2026-12-11 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Technical-Program-Management-Intern--Tools-Automation-and-Agentic-Workflows---Summer-2027_JR2031055) |
| **Pinterest** | Product Manager Intern | SF | Summer 2027 dates not stated | $43-58/hr |  | ✓ | 2026-12-12 | [Apply](https://www.pinterestcareers.com/jobs/?gh_jid=8443069) |
| **Roblox** | Analytics Data Product Intern | San Mateo, CA | term dates not stated | $62/hr | ✓ | ✓ | 2026-12-18 | [Apply](https://careers.roblox.com/jobs/8347779?gh_jid=8347779) |
| **Salesforce** | Product & Program Management Intern | SF; NYC +2 | Summer 2027 dates not stated | $57/hr |  | ✓ | 2026-12-18 | [Apply](https://salesforce.wd12.myworkdayjobs.com/Futureforce_Internships/job/California---San-Francisco/Summer-2027-Intern---Product---Program-Management_JR372808) |
| **Salesforce** | Product Management Intern - Enterprise Security | Seattle, WA; SF +5 | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $43-52/hr |  | ✓ | 2026-12-29 | [Apply](https://salesforce.wd12.myworkdayjobs.com/External_Career_Site/job/California---San-Francisco/Summer-2027-Intern---Product-Management--Enterprise-Security_JR353085) |
| **Samsung** | Product Management Intern | Plano, TX | term dates not stated |  |  | ? | 2026-12-15 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/6625-Excellence-Way-Plano-TX-USA/Product-Management-Intern_R122859) |
| **TikTok** | AI Product Manager Intern | San Jose, CA | Summer 2027 dates not stated | $35/hr |  | ✓ | 2026-12-11 | [Apply](https://lifeattiktok.com/search/7717548092419442949) |
| **Anduril** | 2027 Program Manager Intern | Honolulu, Hawaii, United States | term dates not stated; 12+ weeks, so a late-July start would run into October |  |  | ✓ | 2026-12-15 | [Apply](https://boards.greenhouse.io/andurilindustries/jobs/5286702007?gh_jid=5286702007) |
| **Santander** | Digital Product Management Intern | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-12-21 | [Apply](https://santander.wd3.myworkdayjobs.com/SantanderCareers/job/Boston/XMLNAME-2027-Digital-Product-Management-Summer-Intern_Req1643005) |
| **Oscar Health** | Technical Product Manager Intern | NYC | term dates not stated | $55/hr |  | ✓ | 2026-12-15 | [Apply](https://oscarhealth.com/careers/jobs?gh_jid=8484122) |
| **CoStar Group** | Product Intern | Richmond, VA | Summer 2027 dates not stated; 10-week program | $26-30/hr |  | ✓ | 2026-12-07 | [Apply](https://costar.wd1.myworkdayjobs.com/confidential/job/US-VA-Richmond---CoStar-Tower/Product-Intern---Richmond--VA--Summer-2027-_R39900-1) |
| **DocuSign** | Product Manager Intern - Abuse Protection | Seattle, WA; SF +1 | term dates not stated |  |  |  | 2026-12-12 | [Apply](https://careers.docusign.com/jobs/32212?icims=1&lang=en-us) |
| **Motorola Solutions** | Public Safety Product Operations Intern - Summer 2027 Internship | Chicago, IL, More... | Summer 2027 dates not stated |  |  | ? | 2026-12-29 | [Apply](https://motorolasolutions.wd5.myworkdayjobs.com/Careers/job/Chicago-IL/Public-Safety-Product-Operations-Intern---Summer-2027-Internship_R70225) |
| **Trimble** | Product Management Intern | Westminster, CO | Summer 2027 dates not stated |  |  | ? | 2026-12-17 | [Apply](https://trimble.wd1.myworkdayjobs.com/en-US/TrimbleCareers/job/US---CO-Westminster/Product-Management-Intern_R58192-1) |
| **Trimble** | Software Product Manager Intern | Westminster, CO | Summer 2027 dates not stated |  |  | ? | 2026-12-16 | [Apply](https://trimble.wd1.myworkdayjobs.com/en-US/TrimbleCareers/job/US---CO-Westminster/Software-Product-Manager--Summer-2027-_R58286) |
| **GE** | Product Management Leadership Program Intern | Schenectady, NY | Summer 2027 dates not stated |  |  | ? | 2026-12-15 | [Apply](https://gevernova.wd5.myworkdayjobs.com/vernova_externalsite/job/Schenectady/Product-Management-Leadership-Program---Summer-Internship_R5061936-3) |
| **iHeartMedia** | Digital Product Management Intern | NYC | Summer 2027 dates not stated |  |  | ? | 2026-12-04 | [Apply](https://iheartmedia.wd5.myworkdayjobs.com/External_iHM/job/New-York-NY-55th-St/Digital-Product-Management-Intern_Req39758-3) |
| **Stellantis** | Brands Student Program Intern - Jeep | Auburn Hills, MI; Remote in USA | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://myjobs.adp.com/stellantisexternalcx/cx/job-details?reqId=5001227206500) |
| **Stellantis** | North America Planning Student Program Intern - Feature Planning | Auburn Hills, MI; Remote in USA | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://myjobs.adp.com/stellantisexternalcx/cx/job-details?reqId=5001227188200) |

</details>

<details>
<summary><strong>📊 Data / Analytics / ML</strong> (136)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Adobe** | 2027 Intern - GTM AI Engineer Intern | San Jose, CA | term dates not stated | $55/hr |  | ? | 2026-12-23 | [Apply](https://adobe.wd5.myworkdayjobs.com/en-US/external_experienced/job/San-Jose/XMLNAME-2027-Intern---GTM-AI-Engineer-Intern_R173509) |
| **Adobe** | GTM AI Engineer Intern | San Jose, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-23 | [Apply](https://adobe.wd5.myworkdayjobs.com/external_experienced/job/San-Jose/XMLNAME-2027-Intern---GTM-AI-Engineer-Intern_R173509) |
| **Atlassian** | Financial Data Analyst Intern | SF; San Francisco, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-02 | [Apply](https://careers-americas.icims.com/jobs/27403/financial-data-analyst-intern%2c-2027-summer-u.s./job) |
| **IBM** | Data Engineer Intern - AI & Analytics | Baton Rouge, LA | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=128818) |
| **IBM** | Quantum Algorithms and Quantum Machine Learning Intern | Chicago, IL | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=132433) |
| **IBM** | Quantum Data Scientist Intern | Yorktown Heights, NY | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=132776) |
| **Microsoft** | Research Intern, Azure Research - Systems 🆕 | Redmond, WA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $33-65/hr |  | ✓ | 2026-12-31 | [Apply](https://apply.careers.microsoft.com/careers/job/1970393557168499) |
| **Microsoft** | Security Research Intern, SPEAR Team | Redmond, WA | Summer 2027 dates not stated | $33/hr |  | ✓ | 2026-12-16 | [Apply](https://apply.careers.microsoft.com/careers/job/1970393557114594) |
| **NVIDIA** | Agentic AI Engineer Intern - Summer 2027 | Canada; Santa Clara, CA +2 | Summer 2027 dates not stated | $62/hr |  | ? | 2026-12-04 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Agentic-AI-Engineer-Intern---Summer-2027_JR2028524) |
| **NVIDIA** | AI Factory Digital Twin Intern - Summer 2027 | Remote - Santa Clara, CA +2 | Summer 2027 dates not stated | $62/hr |  | ? | 2026-12-16 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/AI-Factory-Digital-Twin-Intern---Summer-2027_JR2031587) |
| **NVIDIA** | Surrogate Modeling Intern - AI Thermals - Fluids and Materials - Summer 2027 | Remote - Santa Clara, CA +1; 2 Locations | Summer 2027 dates not stated | $62/hr |  | ? | 2026-12-16 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Surrogate-Modeling-Intern--AI-Thermals--Fluids-and-Materials---Summer-2027_JR2031670) |
| **Qualcomm** | Machine Learning / AI Engineer Intern, Government Technologies | Boulder, CO; San Diego, CA | Summer 2027 dates not stated; 11-week program |  | ✓ | ✓ | 2026-12-29 | [Apply](https://careers.qualcomm.com/careers/job/446723037891) |
| **Qualcomm** | Qualcomm Government Technologies - QGOV Machine Learning & Artificial Intelligence - ML/AIInternship - Summer 2027 - San Diego or Boulder - US CITIZENSHIP REQUIRED | San Diego, CA | Summer 2027 dates not stated; 11-week program |  | ✓ | ✓ | 2026-12-29 | [Apply](https://careers.qualcomm.com/careers/job/446723037891) |
| **Salesforce** | AI Builder Intern | New York, NY | Summer 2027 dates not stated |  |  | ? | 2026-12-14 | [Apply](https://salesforce.wd12.myworkdayjobs.com/Futureforce_Internships/job/New-York---New-York/Summer-2027-Intern---AI-Builder_JR372300) |
| **Salesforce** | Summer 2027 Intern - Slack Research, Undergrad | California - San Francisco | Summer 2027 dates not stated | $57/hr |  | ✓ | 2026-12-22 | [Apply](https://salesforce.wd12.myworkdayjobs.com/External_Career_Site/job/California---San-Francisco/Summer-2027-Intern---Slack-Research--Undergrad_JR371631-2) |
| **Samsung** | AI Storage Systems Engineering Intern | San Jose, CA | Summer 2027 dates not stated | $28-68/hr | ✓ | ✓ | 2026-12-02 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8221383003) |
| **Samsung** | Intern - AI Storage Systems Engineering | San Jose, CA | term dates not stated | $28-68/hr | ✓ | ✓ | 2026-12-02 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8221383003) |
| **Snap** | Machine Learning Engineer Intern | LA; Bellevue, WA +1 | Summer 2027 dates not stated |  |  | ? | 2026-12-14 | [Apply](https://snapchat.wd1.myworkdayjobs.com/sourced/job/Los-Angeles-California/Machine-Learning-Engineer-Intern--Summer-2027_H127SWEMLEI) |
| **Snap** | Machine Learning Engineer Intern - Summer 2027 | Los Angeles, CA +2 | Summer 2027 dates not stated | $67/hr |  | ? | 2026-12-08 | [Apply](https://snapchat.wd1.myworkdayjobs.com/en-US/sourced/job/Los-Angeles-California/Machine-Learning-Engineer-Intern--Summer-2027_H127SWEMLEI) |
| **Tesla** | Computer Vision Engineer Intern - Cell Qualification | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-18 | [Apply](https://www.tesla.com/careers/search/job/293236) |
| **Tesla** | Data Engineer Intern - Fleet Data, Self-Driving | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-19 | [Apply](https://www.tesla.com/careers/search/job/293527) |
| **TikTok** | Machine Learning Engineer Intern - TikTok Privacy and Security | San Jose, CA | Summer 2027 dates not stated | $60/hr | ✓ |  | 2026-12-11 | [Apply](https://lifeattiktok.com/search/7717552744619428101) |
| **TikTok** | Machine Learning Engineer Intern, Global Monetization Product and Technology | San Jose, CA | Summer 2027 dates not stated | $45-60/hr | ✓ | ✓ | 2026-12-11 | [Apply](https://lifeattiktok.com/search/7716921021072296245) |
| **TikTok** | Machine Learning Engineer Project Intern - Global Monetization Product and Technology | San Jose, CA | Summer 2027 dates not stated | $60/hr | ✓ | ✓ | 2026-12-11 | [Apply](https://lifeattiktok.com/search/7716921021072296245) |
| **Workday** | Data Scientist Intern | Pleasanton, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-14 | [Apply](https://workday.wd5.myworkdayjobs.com/Workday_Early_Career/job/USA-CA-Pleasanton/Data-Scientist-Intern_JR-0112541) |
| **Baird** | Finance Data & Analytics Intern | Milwaukee, WI | Summer 2027 dates not stated |  |  | ? | 2026-12-09 | [Apply](https://baird.wd1.myworkdayjobs.com/careers/job/WI-Milwaukee/Internship---Finance-Data---Analytics--Year-Roud--Immediate-Start-_R20261394-2) |
| **Baird** | Internship - Business Automation & AI Solutions - Year-Round | Milwaukee, WI | term dates not stated |  |  | ? | 2026-12-22 | [Apply](https://baird.wd1.myworkdayjobs.com/en-US/hidden/job/WI-Milwaukee/Internship---Business-Automation---AI-Solutions--Year-Round-_R20261262) |
| **Baird** | Internship - Finance Data & Analytics - Year-Roud - Immediate Start | Milwaukee, WI | term dates not stated |  |  | ? | 2026-12-09 | [Apply](https://baird.wd1.myworkdayjobs.com/en-US/careers/job/WI-Milwaukee/Internship---Finance-Data---Analytics--Year-Roud--Immediate-Start-_R20261394-2) |
| **UBS** | AI & Automation Intern 🆕 | Birmingham, MI | term dates not stated |  |  |  | 2026-12-31 | [Apply](https://jobs.ubs.com/TGnewUI/Search/home/HomeWithPreLoad?partnerid=25008&siteid=5012&PageType=JobDetails&jobid=355773) |
| **CME Group** | Data & Analytics Intern | Chicago, IL | Summer 2027 dates not stated |  |  | ? | 2026-12-07 | [Apply](https://cmegroup.wd1.myworkdayjobs.com/en-US/cme_careers/job/Chicago---20-S-Wacker/Data---Analytics-Intern---Summer-2027_35094) |
| **GEICO** | AI Applied Research & Machine Learning Intern | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-21 | [Apply](https://geico.wd1.myworkdayjobs.com/en-US/External/job/Palo-Alto-CA/AI-Applied-Research---Machine-Learning-Internship--PhD-_R0067025) |
| **M&T Bank** | Corporate Summer Internship Program - Mortgage Servicing Analytics Intern | Amherst, NY | Summer 2027 dates not stated |  |  | ? | 2026-12-15 | [Apply](https://mtb.wd5.myworkdayjobs.com/Campus/job/Amherst-NY/XMLNAME-2027-Corporate-Summer-Internship-Program--Mortgage-Servicing-Analytics_R92326) |
| **M&T Bank** | Mortgage Servicing Analytics Intern | Amherst, NY | Summer 2027 dates not stated |  |  | ? | 2026-12-15 | [Apply](https://mtb.wd5.myworkdayjobs.com/Campus/job/Amherst-NY/XMLNAME-2027-Corporate-Summer-Internship-Program--Mortgage-Servicing-Analytics_R92326) |
| **The Hartford** | Intern - Model & AI Risk Management | Hartford, CT | term dates not stated |  |  | ? | 2026-12-02 | [Apply](https://thehartford.wd5.myworkdayjobs.com/en-US/careers_external/job/Hartford-CT/Intern--Model---AI-Risk-Management_R2627969) |
| **Travelers** | Business Insurance Underwriting Professional Development Program (BI UPDP) Internship 🆕 | GA - Alpharetta; TN - Franklin +2 | term dates not stated |  |  | ? | 2026-12-23 | [Apply](https://travelers.wd5.myworkdayjobs.com/External/job/GA---Alpharetta/Business-Insurance-Underwriting-Professional-Development-Program--BI-UPDP--Internship_R-53017) |
| **Travelers** | Business Insurance Underwriting Professional Development Program Internship (BI UPDP Intern) 🆕 | CA - Diamond Bar; WA - Spokane Valley | term dates not stated |  |  | ? | 2026-12-17 | [Apply](https://travelers.wd5.myworkdayjobs.com/External/job/CA---Diamond-Bar/Business-Insurance-Underwriting-Professional-Development-Program-Internship--BI-UPDP-Intern-_R-53094) |
| **Blackstone** | Investment Data Science Analyst Intern | New York, NY | Summer 2027 dates not stated |  |  | ? | 2026-12-28 | [Apply](https://blackstone.wd1.myworkdayjobs.com/Blackstone_Campus_Careers/job/New-York/XMLNAME-2028-Blackstone-Investment-Data-Science-Summer-Analyst_46788) |
| **Lucid Motors** | ADAS Product Benchmarking & Analytics Intern | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $53-72/hr | ✓ | ✓ | 2026-12-11 | [Apply](https://lucidmotors.com/careers/search/5290782007?gh_jid=5290782007) |
| **Lucid Motors** | IT AI Engineering Intern | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $41-57/hr | ✓ | ✓ | 2026-12-08 | [Apply](https://lucidmotors.com/careers/search/5290776007?gh_jid=5290776007) |
| **Planet** | Edge AI Intern | SF | Summer 2027 dates not stated; 10-week program | $40/hr | ✓ | ✓ | 2026-12-18 | [Apply](https://job-boards.greenhouse.io/planetlabs/jobs/8458821) |
| **Planet** | Machine Learning & AI Intern | SF | Summer 2027 dates not stated; 10-week program | $42/hr | ✓ | ✓ | 2026-12-17 | [Apply](https://job-boards.greenhouse.io/planetlabs/jobs/8458657) |
| **Rivian** | Data Engineering Intern - AI & Analytics | Palo Alto, CA; Irvine, CA +2 | Summer 2027 dates not stated | $40-51/hr | ✓ | ✓ | 2026-10-23 | [Apply](https://jobs.ashbyhq.com/rivianvw.tech/7967cd44-5469-48b8-b69f-f036e4098464/application?embed=true) |
| **Rivian** | UIUC Research Park Intern - Data Analytics Intern | Champaign, IL | term dates not stated | $51/hr |  | ? | 2026-12-10 | [Apply](https://us-careers-rivian.icims.com/jobs/41266/job) |
| **Rivian** | UIUC Research Park Intern - ML AI Motor Controls Algorithm | Champaign, IL | term dates not stated | $51/hr |  | ? | 2026-12-09 | [Apply](https://us-careers-rivian.icims.com/jobs/40046/job) |
| **Tanium** | AI Data Scientist Intern | Emeryville, CA; Durham, NC | Summer 2027 dates not stated | $55/hr | ✓ |  | 2026-12-18 | [Apply](https://job-boards.greenhouse.io/tanium/jobs/8176472) |
| **Analog Devices** | AI and Agentic Engineering Intern | San Jose, CA; Canada +2 | term dates not stated |  |  | ? | 2026-12-23 | [Apply](https://analogdevices.wd1.myworkdayjobs.com/External/job/US-CA-San-Jose-Rio-Robles/AI-and-Agentic-Engineering-Intern--PhD-_R2610126) |
| **Applied Materials** | AI/Machine Learning Engineering Intern | Santa Clara, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-16 | [Apply](https://amat.wd1.myworkdayjobs.com/External/job/Santa-ClaraCA/Summer-2027-AI-Machine-Learning-Engineering-Intern--Master-s-PhD--Santa-Clara--CA-_R2635961) |
| **Applied Materials** | Product Line Management Intern | Santa Clara, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-04 | [Apply](https://amat.wd1.myworkdayjobs.com/External/job/Santa-ClaraCA/Summer-2027-Product-Line-Management-Intern--Bachelor-s--Santa-Clara--CA-_R2632872) |
| **ASML** | Algorithm/Deep Learning Intern | San Jose, CA | term dates not stated |  | ✓ | ✓ | 2026-12-09 | [Apply](https://asml.wd3.myworkdayjobs.com/asmlext1/job/San-Jose-CA-USA/Internship-Algorithm-Deep-Learning_J-00359297) |
| **ASML** | Diagnostics and Data Intelligence Intern - Diagnostics and Data Intelligence | Austin, TX | Summer 2027 dates not stated |  | ✓ | ✓ | 2026-12-15 | [Apply](https://asml.wd3.myworkdayjobs.com/asmlext1/job/Austin-TX-USA/Internship---Diagnostics-and-Data-Intelligence_J-00361195) |
| **ASML** | E-Beam Inspection Algorithm Intern | San Jose, CA | term dates not stated |  | ✓ | ✓ | 2026-12-16 | [Apply](https://asml.wd3.myworkdayjobs.com/asmlext1/job/San-Jose-CA-USA/Internship---E-Beam-Inspection-Algorithm_J-00360937) |
| **ASML** | EUV End to End Industrialization Intern | Hillsboro, OR | term dates not stated |  |  | ✓ | 2026-12-11 | [Apply](https://asml.wd3.myworkdayjobs.com/asmlext1/job/Hillsboro-OR-USA/Internship---EUV-End-to-End-Industrialization_J-00360929) |
| **ASML** | Internship - Production Data Analyst | Wilton, CT | term dates not stated |  |  | ? | 2026-12-07 | [Apply](https://asml.wd3.myworkdayjobs.com/en-US/asmlext1/job/Wilton-CT-USA/Internship---Production-Data-Analyst_J-00358884) |
| **ASML** | Internship-Algorithm/Deep Learning | San Jose, CA | term dates not stated |  |  | ? | 2026-12-09 | [Apply](https://asml.wd3.myworkdayjobs.com/en-US/asmlext1/job/San-Jose-CA-USA/Internship-Algorithm-Deep-Learning_J-00359297) |
| **Bloomberg Industry Group** | Engineer Intern - AI Enablement | Arlington County, Arlington, VA; Arlington, VA | term dates not stated |  | ✓ |  | 2026-12-02 | [Apply](https://bloomberg.wd1.myworkdayjobs.com/Bloombergindustrygroup_External_Career_Site/job/Arlington-VA---1801-S-Bell-INDG/Engineering-Intern---AI-Enablement_145846) |
| **Bloomberg Industry Group** | Engineering Intern - AI Enablement | Arlington, VA | term dates not stated |  |  | ? | 2026-12-02 | [Apply](https://bloomberg.wd1.myworkdayjobs.com/en-US/bloombergindustrygroup_external_career_site/job/Arlington-VA---1801-S-Bell-INDG/Engineering-Intern---AI-Enablement_145846) |
| **Charter Communications** | AI & Automation Development Intern | United States | Summer 2027 dates not stated |  | ✓ | ✓ | 2026-12-19 | [Apply](https://emea5-foc.lumessetalentlink.com/syndicated/lay/jsoutputinitrapido.cfm?component=lay9999_jdesc100a&ID=Q7BFK026203F3VBQB8N7V68J4&nPostingTargetID=91515) |
| **Copart** | AI Engineer Intern | Dallas, TX | term dates not stated |  | ✓ | ✓ | 2026-12-16 | [Apply](https://copart.wd12.myworkdayjobs.com/copart/job/Dallas-TX---Headquarters/AI-Engineer-Intern_JR113247) |
| **Copart** | Strategic Analyst Intern | Dallas, TX | term dates not stated |  | ✓ | ✓ | 2026-12-22 | [Apply](https://copart.wd12.myworkdayjobs.com/copart/job/Dallas-TX---Headquarters/Strategic-Analyst-Intern---Remote_JR111446) |
| **Hewlett Packard Enterprise** | AI Efficiency Intern | San Jose, CA | term dates not stated |  |  | ? | 2026-12-10 | [Apply](https://hpe.wd5.myworkdayjobs.com/en-US/jobsathpe/job/San-Jose-California-United-States-of-America/AI-Efficiency-Intern_1216068) |

_+76 more in the full list._

</details>

<details>
<summary><strong>📈 Finance / Investment / Quant</strong> (9)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **IBM** | Quantum Error Correction Theory Intern | Yorktown Heights, NY | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=131910) |
| **IBM** | Quantum Performance and Demonstrations Intern | Cambridge, MA; San Jose, CA +1 | Summer 2027 dates not stated |  |  | ? | 2026-12-25 | [Apply](https://careers.ibm.com/en_US/careers/JobDetail?jobId=133798) |
| **Teza Technologies** | Quantitative Research Intern | London, UK; Austin, TX +2 | Summer 2027 dates not stated |  | ✓ | ✓ | 2026-12-04 | [Apply](https://jobs.ashbyhq.com/teza-technologies/97aa06da-19b6-4baf-b8e4-4cd3b7f229b8/application?embed=true) |
| **Jain Global** | Commodities Quantitative Research Extern Intern | London, UK; Houston, TX | term dates not stated |  |  | ? | 2026-12-17 | [Apply](https://jainglobal.wd5.myworkdayjobs.com/ExternalSite/job/Houston-Texas/Commodities-Extern_JR100684) |
| **Schonfeld** | Quantitative Research Intern | Greenwich, CT | Summer 2027 dates not stated; 10-week program | $106/hr |  | ✓ | 2026-12-18 | [Apply](https://job-boards.greenhouse.io/schonfeld/jobs/8498386) |
| **JPMorgan Chase** | 2027 Quantitative Research - Markets - Summer Internship - Analyst - United States | New York City, NY | Summer 2027 dates not stated |  | ✓ | ✓ | 2026-12-07 | [Apply](https://jpmc.fa.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CX_1001/job/210774038) |
| **Santander** | Risk Model Development Intern | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-12-21 | [Apply](https://santander.wd3.myworkdayjobs.com/SantanderCareers/job/Boston/XMLNAME-2027-Risk-Model-Development-Summer-Intern_Req1643055) |
| **CME Group** | Market Regulation - Data Investigations Intern - Summer 2027 | Chicago - 20 S. Wacker | Summer 2027 dates not stated |  |  | ? | 2026-12-23 | [Apply](https://cmegroup.wd1.myworkdayjobs.com/cme_careers/job/Chicago---20-S-Wacker/Market-Regulation---Data-Investigations-Intern---Summer-2027_35165) |
| **Marsh McLennan** | Government Health Consulting Financial Intern | Seattle, WA; Phoenix, AZ +1 | Summer 2027 dates not stated |  |  | ? | 2026-12-21 | [Apply](https://mmc.wd1.myworkdayjobs.com/mmc/job/Minneapolis---South-Seventh/Government-Health-Consulting-Financial-Summer-Intern---College-Program-2027_R_362071) |

</details>

---

## 🆕 New since last scan

| Company | Role | Track | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|---|
| **United Airlines** | Digital Technology Intern 🆕 | Software | Houston, TX; Chicago, IL +2 | Summer 2027 dates not stated | $30/hr | ✓ | ✓ | 2026-12-30 | [Apply](https://united.wd108.myworkdayjobs.com/Direct_Apply/job/WHQ---Corporate-Support-Center-Willis-Tower/Intern---Digital-Technology--Summer-2027-_WHQ00026602) |
| **Microsoft** | Research Intern, Azure Research - Systems 🆕 | Data | Redmond, WA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $33-65/hr |  | ✓ | 2026-12-31 | [Apply](https://apply.careers.microsoft.com/careers/job/1970393557168499) |
| **UBS** | AI & Automation Intern 🆕 | Data | Birmingham, MI | term dates not stated |  |  |  | 2026-12-31 | [Apply](https://jobs.ubs.com/TGnewUI/Search/home/HomeWithPreLoad?partnerid=25008&siteid=5012&PageType=JobDetails&jobid=355773) |
| **Travelers** | Business Insurance Underwriting Professional Development Program (BI UPDP) Internship 🆕 | Data | GA - Alpharetta; TN - Franklin +2 | term dates not stated |  |  | ? | 2026-12-23 | [Apply](https://travelers.wd5.myworkdayjobs.com/External/job/GA---Alpharetta/Business-Insurance-Underwriting-Professional-Development-Program--BI-UPDP--Internship_R-53017) |
| **Travelers** | Business Insurance Underwriting Professional Development Program Internship (BI UPDP Intern) 🆕 | Data | CA - Diamond Bar; WA - Spokane Valley | term dates not stated |  |  | ? | 2026-12-17 | [Apply](https://travelers.wd5.myworkdayjobs.com/External/job/CA---Diamond-Bar/Business-Insurance-Underwriting-Professional-Development-Program-Internship--BI-UPDP-Intern-_R-53094) |
| **AbbVie** | 2027 RDQA AI Tools Intern 🆕 | Data | North Chicago, IL | term dates not stated |  |  | ✓ | 2026-12-08 | [Apply](https://jobs.smartrecruiters.com/AbbVie/3743990017319561-2027-rdqa-ai-tools-intern?oga=true) |


<details>
<summary>46 roles no longer found this scan</summary>

- Microsoft — Software Engineer Intern, Fullstack Product (Web + Services) (ask; first seen 2026-11-03)
- RTX — Software Engineering Intern (ask; first seen 2026-11-03)
- Skydio — Autonomy Engineer Intern - Autonomy Infrastructure - Systems and Tools - 2027 - HQ (ask; first seen 2026-11-03)
- RTX — Digital Technology Intern (ask; first seen 2026-11-07)
- Amazon — Data Scientist Intern (ask; first seen 2026-11-15)
- Honeywell — Software Engineer Intern (ask; first seen 2026-11-20)
- Keysight — Signal Monitoring & Signal Intelligence Intern (ask; first seen 2026-12-01)
- Keysight — Applied AI Intern - RAG & Agents (ask; first seen 2026-12-01)
- AT&T — Cybersecurity Intern (ask; first seen 2026-12-01)
- BlackRock — CUNY Sophomore Intern - Technology - Data Analytics & Modeling (ask; first seen 2026-12-02)
- ASML — Virtual Training Simulation Engineering Intern - Virtual Training Development (ask; first seen 2026-12-02)
- ASML — Operational Efficiency Engineer Intern (ask; first seen 2026-12-02)
- TikTok — Software Engineer Intern, CIS (ask; first seen 2026-12-02)
- Caterpillar — Information Technology Intern (ask; first seen 2026-12-02)
- CME Group — Cyber Defense Monitoring Intern (ask; first seen 2026-12-02)
- CACI — Digital Signal Processing Intern (ask; first seen 2026-12-02)
- Lucid Motors — IT Infrastructure Intern (ask; first seen 2026-12-02)
- Robinhood — Capital Markets Intern (Summer 2027) (ask; first seen 2026-12-02)
- Robinhood — Investor Relations Intern (Summer 2027) (ask; first seen 2026-12-02)
- The Hartford — Model & AI Risk Management Intern (ask; first seen 2026-12-03)
- KLA — Computer Vision / Algorithm Engineering Intern (ask; first seen 2026-12-03)
- Booz Allen Hamilton — Corporate Growth AI & Data Intelligence Intern (ask; first seen 2026-12-08)
- Bristol Myers Squibb — Summer Intern - AI for Single-Cell & Spatial Genomics in Neurodegeneration (ask; first seen 2026-12-10)
- AstraZeneca — Process Development AI & Data Science Engineer Intern (ask; first seen 2026-12-11)
- Asana — Software Engineer Intern (ask; first seen 2026-12-11)
- Elevance Health — Commercial Product Development Intern (ask; first seen 2026-12-12)
- ASML — EUV Software Engineer Intern (ask; first seen 2026-12-12)
- CarMax — Software Engineer Intern - HR Platform (ask; first seen 2026-12-12)
- Lockheed Martin — Software Engineer Intern, OOP (ask; first seen 2026-12-12)
- ASML — Internship-EUV Software Engineer (ask; first seen 2026-12-13)
- ASML — Internship - AI Supply Planning Intern (ask; first seen 2026-12-13)
- Nationwide — Summer 2027 E-Risk Cyber Underwriting Intern (ask; first seen 2026-12-13)
- ASML — Engineering Intern - Data Science & Computer Vision (ask; first seen 2026-12-17)
- ASML — Internship - Data Science & Computer Vision (ask; first seen 2026-12-17)
- Invesco — Early Career Intern – Offensive Security (ask; first seen 2026-12-18)
- Cloudflare — Intern Program Manager (12 month contract) (ask; first seen 2026-12-20)
- Cisco — Site Reliability Engineer I - Intern - United States (ask; first seen 2026-12-22)
- Bosch — Software Engineering Intern - Agentic AI Platform (ask; first seen 2026-12-23)
- IBM — Data Engineer Intern - Data Services (ask; first seen 2026-12-25)
- IBM — Application Developer Intern (ask; first seen 2026-12-25)
- IBM — Application Developer Intern - Oracle (ask; first seen 2026-12-25)
- Motional — Research Engineering Intern - Behaviors (ask; first seen 2026-12-28)
- Motional — Research Engineering Intern - Actions, Motion Planning (ask; first seen 2026-12-28)
- Motional — Research Engineer Intern - Infrastructure, ML Evaluation (ask; first seen 2026-12-28)
- Nuro — Scenario Reconstruction Intern (ask; first seen 2026-12-28)
- Nationwide — Summer 2027 E-Risk E&O Underwriting Intern (ask; first seen 2026-12-30)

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

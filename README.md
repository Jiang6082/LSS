# LSS — Late-Summer Internship Scanner

Scans for **US internships at well-known firms** in **software engineering, product management, data/analytics and finance/investment** that can run **after an early-summer internship: starting mid/late July 2027 and ending by 2027-09-30**. Sister project of [QJS](https://github.com/Jiang6082/QJS), [PTS](https://github.com/Jiang6082/PTS) and [ECS](https://github.com/Jiang6082/ECS).

**Filters:** US only (incl. US-remote) · known firms only ([list](inputs/known_firms.json)) · pay ≥ $30/hr when the posting states pay · undergrad roles (PhD / MBA / master's-only excluded) · titles naming C++, Java, iOS/Android, embedded or hardware skipped (Python-friendly) · posted in the last 30 days (undated postings kept) · window 2027-07-13 → 2027-09-30 ([config](inputs/config.json))

> **Last scan:** 2026-12-17 &nbsp;•&nbsp; **0 dates fit** &nbsp;•&nbsp; **0 flexible / near miss** &nbsp;•&nbsp; **463 summer, dates not stated** &nbsp;•&nbsp; **54 new** &nbsp;•&nbsp; 3 closed postings dropped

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

463 roles. The first 60 per track are below; the full list is in [reports/summer_dates_not_stated.md](reports/summer_dates_not_stated.md).

<details>
<summary><strong>💻 Software Engineering</strong> (265)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Activision Blizzard** | Site Reliability Engineering Intern | Irvine, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://xboxgaming.wd1.myworkdayjobs.com/Blizzard_External_Careers/job/Irvine---Blizzard---Blizzard-Way/Blizzard-2027-Summer-Internships---Site-Reliability-Engineering_R028427) |
| **Amazon** | Associate Engagement Manager Intern- National Security, AWS Professional Services | Arlington, Virginia, USA | term dates not stated; 12+ weeks, so a late-July start would run into October |  |  | ✓ | 2026-12-11 | [Apply](https://www.amazon.jobs/en/jobs/10627155/associate-engagement-manager-intern-national-security-aws-professional-services) |
| **Amazon** | Software Developer Engineer Intern | San Jose, CA; San José Province, San José, Costa Rica | term dates not stated |  | ✓ | ✓ | 2026-11-30 | [Apply](https://amazon.jobs/en/jobs/10617199/software-dev-engineer-intern) |
| **Amazon** | Software Engineer Intern | San Francisco, CA | Summer 2027 dates not stated |  |  | ✓ | 2026-12-16 | [Apply](https://atoz.amazon/en-us/jobs/job/10621263) |
| **Amazon** | Software Engineering Intern | San Francisco, CA; San Francisco, California, USA | Summer 2027 dates not stated | $53/hr |  | ✓ | 2026-12-15 | [Apply](https://atoz.amazon/en-us/jobs/job/10619681) |
| **Intel** | Software Engineer Intern | Hillsboro, OR | Summer 2027 dates not stated |  |  | ? | 2026-12-14 | [Apply](https://intel.wd1.myworkdayjobs.com/en-us/external/job/US-Oregon-Hillsboro/Software-Engineer-Undergraduate-Intern_JR0290009) |
| **Microsoft** | Information Security Engineering Intern, Detection and Response | Sunnyvale, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $45/hr | ✓ | ✓ | 2026-12-08 | [Apply](https://jobs.smartrecruiters.com/LinkedIn3/744000166069249) |
| **Microsoft** | Software Engineer Intern - CoreAI | SF; Redmond, WA +3 | Summer 2027 dates not stated | $52/hr |  | ✓ | 2026-12-07 | [Apply](https://apply.careers.microsoft.com/careers/job/1970393557114913) |
| **Microsoft** | Software Engineer Intern, Fullstack Product (Web + Services) | Multiple Locations, United States; Redmond, WA | Summer 2027 dates not stated | $33/hr | ✓ | ✓ | 2026-12-01 | [Apply](https://apply.careers.microsoft.com/careers?query=intern&start=0&location=untied+states&sort_by=relevance&filter_include_remote=1&filter_include_relocation=0&pid=1970393556922922) |
| **NVIDIA** | Developer Relations Intern - Physical AI - Summer 2027 | Santa Clara, CA | Summer 2027 dates not stated | $62/hr |  | ? | 2026-12-15 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Developer-Relations-Intern--Physical-AI---Summer-2027_JR2031603) |
| **NVIDIA** | Developer Relations Intern, Physical AI 🆕 | Santa Clara, CA | Summer 2027 dates not stated |  |  | ✓ | 2026-12-15 | [Apply](https://nvidia.eightfold.ai/careers/job/893399263418) |
| **NVIDIA** | Developer Relationship Management Intern - NVIDIA DRIVE Automotive - Summer 2027 | Santa Clara, CA | Summer 2027 dates not stated | $62/hr |  | ? | 2026-11-30 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Developer-Relationship-Management-Intern--NVIDIA-DRIVE-Automotive---Summer-2027_JR2029332) |
| **NVIDIA** | Developer Technology Intern | Santa Clara, CA; Canada +1 | Summer 2027 dates not stated |  |  | ? | 2026-11-25 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Developer-Technology-Intern--AI---Summer-2027_JR2030178) |
| **NVIDIA** | Developer Technology Intern, AI | Santa Clara, CA | Summer 2027 dates not stated |  |  | ✓ | 2026-11-24 | [Apply](https://jobs.nvidia.com/careers/job/893398824101) |
| **NVIDIA** | NVIDIA 2027 Internships: Systems Software Engineering | US, CA, Santa Clara | term dates not stated; 12+ weeks, so a late-July start would run into October |  | ✗ c++ | ✓ | 2026-11-25 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/NVIDIA-2027-Internships--Systems-Software-Engineering_JR2023492) |
| **NVIDIA** | Software Engineer Intern, Simulation Technology | Santa Clara, CA; Canada +1 | Summer 2027 dates not stated |  |  | ? | 2026-11-25 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Software-Engineering-Intern--Simulation-Technology---Summer-2027_JR2029531) |
| **NVIDIA** | Software Engineering Intern | Canada; Santa Clara, CA +1 | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October |  | ✓ | ✓ | 2026-11-25 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/NVIDIA-2027-Internships--Software-Engineering_JR2023495) |
| **NVIDIA** | Software Engineering Intern, Simulation Technology | Santa Clara, CA | Summer 2027 dates not stated |  | ✓ | ✓ | 2026-11-25 | [Apply](https://jobs.nvidia.com/careers/job/893398660005) |
| **Palantir** | Forward Deployed Software Engineer Intern, US Government | Washington, DC | Summer 2027 dates not stated | $58/hr | ✓ |  | 2026-12-03 | [Apply](https://jobs.lever.co/palantir/e6ff8bf2-135e-474d-ad37-24f490ae1dd2) |
| **Palantir** | Software Engineer Intern, Production Infrastructure | Seattle, WA; Washington, DC | Summer 2027 dates not stated | $61/hr | ✓ |  | 2026-12-03 | [Apply](https://jobs.lever.co/palantir/373367a9-3160-49d8-b7af-2efec062fad1) |
| **Pinterest** | Software Engineer Intern | Remote in USA | Summer 2027 dates not stated | $52/hr | ✓ | ✓ | 2026-12-07 | [Apply](https://www.pinterestcareers.com/jobs/?gh_jid=8443043) |
| **Pinterest** | Software Engineer Intern, AI Enablement | San Francisco, CA; Seattle, WA | Summer 2027 dates not stated | $48-64/hr | ✓ | ✓ | 2026-12-07 | [Apply](https://www.pinterestcareers.com/jobs/8443043/software-engineer-intern-ai-enablement-usa/) |
| **Salesforce** | DevOps Engineer Intern, Security & Government | San Francisco, CA; Bellevue, WA | Summer 2027 dates not stated | $43-52/hr | ✓ |  | 2026-12-10 | [Apply](https://salesforce.wd12.myworkdayjobs.com/Futureforce_Internships/job/California---San-Francisco/Summer-2027-Intern---DevOps-Engineer---Security---Government_JR364927-1) |
| **Salesforce** | Summer 2027 Intern - DevOps Engineer - Security & Government | California, USA +2; California - San Francisco +1 | Summer 2027 dates not stated | $54/hr | ✓ |  | 2026-12-10 | [Apply](https://salesforce.wd12.myworkdayjobs.com/en-US/external_career_site/job/California---San-Francisco/Summer-2027-Intern---DevOps-Engineer---Security---Government_JR364927-2) |
| **Salesforce** | Summer 2027 Intern - Software Engineer | California, USA +9; California - San Francisco +7 | Summer 2027 dates not stated | $54/hr | ✗ java | ✓ | 2026-11-16 | [Apply](https://salesforce.wd12.myworkdayjobs.com/en-US/external_career_site/job/California---San-Francisco/Summer-2027-Intern---Software-Engineer_JR340771-1) |
| **Samsung** | 5G vRAN Automation Intern | Plano, TX | term dates not stated |  |  | ? | 2026-11-23 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/6555-Excellence-Way-Plano-TX-USA/XMLNAME-5G-vRAN-Automation-Intern_R122025) |
| **Samsung** | Architecture Research Engineer Intern - MoE Placement for Serving at Scale | San Jose, CA | term dates not stated | $28-68/hr |  |  | 2026-11-18 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8208494003) |
| **Samsung** | Generative AI Software Engineer Intern | San Jose, CA | term dates not stated | $28-68/hr | ✓ | ✓ | 2026-12-08 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8227801003) |
| **Samsung** | Software Development Engineer Intern | Mountain View, CA | term dates not stated |  | ✓ | ✓ | 2026-11-24 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/645-Clyde-Avenue-Mountain-View-CA-USA/Software-Development-Engineer---Intern_R122018) |
| **Snap** | Software Engineer Intern - Summer 2027 | LA; NYC +3 | Summer 2027 dates not stated | $67/hr |  | ? | 2026-12-14 | [Apply](https://snapchat.wd1.myworkdayjobs.com/sourced/job/Los-Angeles-California/Software-Engineer-Intern--Summer-2027_H127SWEI) |
| **Tesla** | CAE Engineer Intern - Drive Systems | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-02 | [Apply](https://www.tesla.com/careers/search/job/291767) |
| **Tesla** | Machine Learning Software Engineer Intern - Information Security 🆕 | Bellevue, WA | Summer 2027 dates not stated |  |  | ? | 2026-12-17 | [Apply](https://www.tesla.com/careers/search/job/293242) |
| **Tesla** | Manufacturing Test and Engineering Software Intern - Manufacturing Test Engineering - Software | Palo Alto, CA; Houston, TX +4 | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://www.tesla.com/careers/search/job/291706) |
| **Tesla** | Product Engineer Intern - Applications Engineering | Fremont, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-12 | [Apply](https://www.tesla.com/careers/search/job/292724) |
| **Tesla** | Software Engineer Intern - Engineering Automation Software Engineer - Vehicle Engineering | Palo Alto, CA; Fremont, CA +1 | Summer 2027 dates not stated |  |  | ? | 2026-12-08 | [Apply](https://www.tesla.com/careers/search/job/291577) |
| **Tesla** | Software Engineer Intern - Robotaxi | Austin, TX | Summer 2027 dates not stated |  |  | ? | 2026-12-04 | [Apply](https://www.tesla.com/careers/search/job/291830) |
| **Tesla** | Software Engineer Intern - Service Engineering Toolbox Team 🆕 | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-17 | [Apply](https://www.tesla.com/careers/search/job/293239) |
| **Tesla** | Software Engineer Intern - SI Infrastructure | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-15 | [Apply](https://www.tesla.com/careers/search/job/293013) |
| **TikTok** | Software Engineer Intern - Infrastructure Distributed Storage | San Jose, CA | term dates not stated | $45/hr |  | ✓ | 2026-12-08 | [Apply](https://jobs.bytedance.com/en/position/7714139341548554501/detail) |
| **TikTok** | Software Engineer Intern - Video-on-Demand Algorithm | San Jose, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $45/hr |  | ✓ | 2026-12-16 | [Apply](https://lifeattiktok.com/search/7670281449669790005) |
| **TikTok** | Software Engineer Intern, CIS | San Jose, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $45/hr | ✓ | ✓ | 2026-12-01 | [Apply](https://joinbytedance.com/search/7713877957139810613) |
| **Waymo** | Infrastructure Software Engineer Intern, Simulation | Mountain View, CA | Summer 2027 dates not stated | $60/hr | ✓ | ✓ | 2026-12-09 | [Apply](https://careers.withwaymo.com/jobs/2027-summer-intern-bs-infrastructure-software-engineer-simulation-mountain-view-california-united-states?gh_jid=8465430) |
| **Waymo** | Software Engineer Intern - Multiple Teams | Mountain View, CA | Summer 2027 dates not stated | $60/hr | ✓ | ✓ | 2026-12-10 | [Apply](https://careers.withwaymo.com/jobs?gh_jid=8465430) |
| **Anduril** | 2027 Engineering Systems Intern | Costa Mesa, California, United States | term dates not stated; 12+ weeks, so a late-July start would run into October | $34-50/hr | ✓ | ✓ | 2026-11-19 | [Apply](https://boards.greenhouse.io/andurilindustries/jobs/5302147007?gh_jid=5302147007) |
| **Anduril** | Business Systems Engineer Intern | Costa Mesa, CA; Costa Mesa, California, United States | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $28-45/hr | ✓ | ✓ | 2026-11-30 | [Apply](https://boards.greenhouse.io/andurilindustries/jobs/5300647007) |
| **Anduril** | Business Systems Engineer Intern, AES | Costa Mesa, CA; Costa Mesa, California, United States | Summer 2027 dates not stated |  | ✓ |  | 2026-11-30 | [Apply](https://job-boards.greenhouse.io/andurilindustries/jobs/5275848007) |
| **Anduril** | Software Engineer Intern - Connected Warfare 🆕 | Washington, DC | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October |  | ✓ | ✓ | 2026-12-17 | [Apply](https://boards.greenhouse.io/andurilindustries/jobs/5275839007) |
| **Cerebras** | System Engineer Intern | Sunnyvale, CA | term dates not stated |  | ✓ | ✓ | 2026-12-09 | [Apply](https://jobs.ashbyhq.com/cerebras/088ea695-e264-447a-a5ce-b1534b0bac6b) |
| **Figure** | Developer Productivity Intern 🆕 | San Jose, CA | Summer 2027 dates not stated | $40-45/hr | ✓ | ✓ | 2026-12-16 | [Apply](https://job-boards.greenhouse.io/figureai/jobs/4736955006) |
| **Figure** | Middleware Intern 🆕 | San Jose, CA | Summer 2027 dates not stated | $40-45/hr | ✓ | ✓ | 2026-12-16 | [Apply](https://job-boards.greenhouse.io/figureai/jobs/4736967006) |
| **Figure** | Test Automation Intern 🆕 | San Jose, CA | Summer 2027 dates not stated; 10-week program | $40-45/hr | ✓ | ✓ | 2026-12-16 | [Apply](https://job-boards.greenhouse.io/figureai/jobs/4736958006) |
| **SambaNova** | Cloud Platform Engineer Intern | San Jose, CA | Summer 2027 dates not stated |  |  |  | 2026-11-25 | [Apply](https://sambanova.ai/company/careers/job-openings?gh_jid=6271352004) |
| **SambaNova** | Cloud Platform Engineer Intern - San Jose | San Jose, CA | term dates not stated |  |  |  | 2026-11-26 | [Apply](https://sambanova.ai/sambanova-available-positions/?gh_jid=6271352004) |
| **SambaNova** | DFT Engineer Intern | Austin, TX; San Jose, CA | Summer 2027 dates not stated |  |  |  | 2026-11-25 | [Apply](https://sambanova.ai/company/careers/job-openings?gh_jid=6271345004) |
| **SambaNova** | ML Infrastructure Engineer Intern | Austin, TX; San Jose, CA +1 | Summer 2027 dates not stated |  |  |  | 2026-11-25 | [Apply](https://sambanova.ai/company/careers/job-openings?gh_jid=6271289004) |
| **SambaNova** | Runtime Engineer Intern | Austin, TX; San Jose, CA +1 | Summer 2027 dates not stated |  |  |  | 2026-11-24 | [Apply](https://sambanova.ai/sambanova-available-positions/?gh_jid=6270727004) |
| **Shield AI** | 2027 Summer Intern - X-BAT Engineering Avionics - 5923 | Dallas, TX, US | Summer 2027 dates not stated | $35-75/hr |  |  | 2026-11-25 | [Apply](https://jobs.ashbyhq.com/shield/aa894b5e-8101-4980-a716-785ce34e1286) |
| **Skydio** | Autonomy Engineer Intern - Autonomy Infrastructure - Systems and Tools - 2027 - HQ | San Mateo, CA | term dates not stated | $47/hr | ✓ | ✓ | 2026-12-01 | [Apply](https://jobs.ashbyhq.com/skydio/ec82eb16-a5b4-46e7-827a-326b33d7d2cb) |
| **Skydio** | Camera Systems Engineering Intern - Summer 2027 | San Mateo, California, United States | Summer 2027 dates not stated | $47/hr | ✓ | ✓ | 2026-12-15 | [Apply](https://jobs.ashbyhq.com/skydio/d0434556-f668-45f5-a20f-8cebc9565a52) |
| **Skydio** | Systems Engineering Intern | San Mateo, California, United States | term dates not stated | $47/hr | ✓ | ✓ | 2026-12-11 | [Apply](https://jobs.ashbyhq.com/skydio/33f1f123-8cec-4e6a-b125-e8831603a62a) |

_+205 more in the full list._

</details>

<details>
<summary><strong>📱 Product Management</strong> (19)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **NVIDIA** | Technical Program Management Intern - Summer 2027 | US, CA, Santa Clara | Summer 2027 dates not stated |  | ✓ | ✓ | 2026-12-03 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Technical-Program-Management-Intern---Summer-2027_JR2026667) |
| **Pinterest** | Product Manager Intern | SF | Summer 2027 dates not stated | $43-58/hr |  | ✓ | 2026-12-12 | [Apply](https://www.pinterestcareers.com/jobs/?gh_jid=8443069) |
| **Samsung** | Product Management Intern | Plano, TX | term dates not stated |  |  | ? | 2026-12-15 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/6625-Excellence-Way-Plano-TX-USA/Product-Management-Intern_R122859) |
| **TikTok** | AI Product Manager Intern | San Jose, CA | Summer 2027 dates not stated | $35/hr |  | ✓ | 2026-12-11 | [Apply](https://lifeattiktok.com/search/7717548092419442949) |
| **Anduril** | 2027 Program Manager Intern | Honolulu, Hawaii, United States | term dates not stated; 12+ weeks, so a late-July start would run into October |  |  | ✓ | 2026-12-15 | [Apply](https://boards.greenhouse.io/andurilindustries/jobs/5286702007?gh_jid=5286702007) |
| **PNC** | Product Innovation Intern | Philadelphia, PA; Pittsburgh, PA | Summer 2027 dates not stated |  |  | ? | 2026-12-07 | [Apply](https://pnc.wd5.myworkdayjobs.com/External/job/PA---Pittsburgh-15222/Product-Innovation-Undergraduate-Intern_R243716-1) |
| **State Street** | Data Engineering & Product Intern | Boston, MA; Quincy, MA | Summer 2027 dates not stated |  |  | ? | 2026-11-18 | [Apply](https://statestreet.wd1.myworkdayjobs.com/Global/job/Boston-Massachusetts/Data-Engineering---Product--Technology-Intern---Full-time-Internship--Jan---June-2027-_R-801274) |
| **State Street** | Product Intern - Data Intelligence 🆕 | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-12-17 | [Apply](https://statestreet.wd1.myworkdayjobs.com/Global/job/Boston-Massachusetts/State-Street-Product-Team---Data-Intelligence---Summer-Internship-2027_R-802496) |
| **CrowdStrike** | IT Launch Intern | Austin, TX; Redmond, WA +1 | Summer 2027 dates not stated |  |  | ? | 2026-12-10 | [Apply](https://crowdstrike.wd5.myworkdayjobs.com/crowdstrikecareers/job/USA---Sunnyvale-CA/IT-Launch-Intern--Summer-2027-_R31046) |
| **Oscar Health** | Technical Product Manager Intern | NYC | term dates not stated | $52/hr |  | ✓ | 2026-12-15 | [Apply](https://oscarhealth.com/careers/jobs?gh_jid=8484122) |
| **CoStar Group** | Product Intern | Richmond, VA | Summer 2027 dates not stated |  |  | ? | 2026-12-07 | [Apply](https://costar.wd1.myworkdayjobs.com/confidential/job/US-VA-Richmond---CoStar-Tower/Product-Intern---Richmond--VA--Summer-2027-_R39900-1) |
| **DocuSign** | Product Manager Intern | Seattle, WA; SF +2 | term dates not stated |  |  | ? | 2026-11-25 | [Apply](https://careers.docusign.com/jobs/32541?icims=1&lang=en-us) |
| **DocuSign** | Product Manager Intern - Abuse Protection | Seattle, WA; SF +1 | term dates not stated |  |  | ? | 2026-12-12 | [Apply](https://careers.docusign.com/jobs/32212?icims=1&lang=en-us) |
| **Trimble** | Product Management Intern | Westminster, CO | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://trimble.wd1.myworkdayjobs.com/en-US/TrimbleCareers/job/US---CO-Westminster/Product-Management-Intern_R58296) |
| **Trimble** | Software Product Manager Intern 🆕 | Westminster, CO | Summer 2027 dates not stated |  |  | ? | 2026-12-16 | [Apply](https://trimble.wd1.myworkdayjobs.com/en-US/TrimbleCareers/job/US---CO-Westminster/Software-Product-Manager--Summer-2027-_R58286) |
| **Zebra Technologies** | Product Management Intern, Gen AI | Holtsville, NY | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://zebra.wd501.myworkdayjobs.com/Zebra_careers/job/Holtsville-New-York/XMLNAME-2027-Summer-Internship--US----Gen-AI--Product-Management_JR103655) |
| **Elevance Health** | Commercial Product Development Intern | Atlanta, GA | Summer 2027 dates not stated |  |  | ? | 2026-12-11 | [Apply](https://elevancehealth.wd1.myworkdayjobs.com/ELV-ET/job/GA-ATLANTA-740-W-PEACHTREE-ST-NW/Commercial-Product-Development-Intern--Summer-2027_JR214994) |
| **GE** | Product Management Leadership Program Intern | Schenectady, NY | Summer 2027 dates not stated |  |  | ? | 2026-12-15 | [Apply](https://gevernova.wd5.myworkdayjobs.com/vernova_externalsite/job/Schenectady/Product-Management-Leadership-Program---Summer-Internship_R5061936-3) |
| **iHeartMedia** | Digital Product Management Intern | NYC | Summer 2027 dates not stated |  |  | ? | 2026-12-04 | [Apply](https://iheartmedia.wd5.myworkdayjobs.com/External_iHM/job/New-York-NY-55th-St/Digital-Product-Management-Intern_Req39758-3) |

</details>

<details>
<summary><strong>📊 Data / Analytics / ML</strong> (173)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Adobe** | 2027 Intern - Applied and Research Scientist/Engineer | San Jose; College Park +4 | term dates not stated | $45-61/hr |  | ✓ | 2026-11-23 | [Apply](https://adobe.wd5.myworkdayjobs.com/external_experienced/job/San-Jose/XMLNAME-2027-Intern---Applied-and-Research-Scientist-Engineer_R172064) |
| **Amazon** | Data Scientist Intern | Seattle, WA; Foster City, CA | term dates not stated |  | ✓ | ✓ | 2026-12-17 | [Apply](https://amazon.jobs/en/jobs/10631567/data-scientist) |
| **Atlassian** | Financial Data Analyst Intern | SF; San Francisco, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-02 | [Apply](https://careers-americas.icims.com/jobs/27403/financial-data-analyst-intern%2c-2027-summer-u.s./job) |
| **Cisco** | Data Engineer I - Intern - United States | North Carolina, USA | term dates not stated |  |  | ? | 2026-12-16 | [Apply](https://cisco.wd5.myworkdayjobs.com/en-US/cisco_careers/job/RTP-North-Carolina-US/Data-Engineer-I--Intern----United-States_2030131) |
| **Cisco** | Data Engineer I Intern | Research Triangle Park, NC | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://cisco.wd5.myworkdayjobs.com/Cisco_Careers/job/RTP-North-Carolina-US/Data-Engineer-I--Intern----United-States_2030131) |
| **Microsoft** | Applied Scientist: Internship Opportunities - Turing | Redmond, WA | term dates not stated | $52/hr |  | ✓ | 2026-12-01 | [Apply](https://apply.careers.microsoft.com/careers/job/1970393557050150) |
| **Microsoft** | Security Research Intern, SPEAR Team 🆕 | Redmond, WA | Summer 2027 dates not stated | $33/hr |  | ✓ | 2026-12-16 | [Apply](https://apply.careers.microsoft.com/careers/job/1970393557114594) |
| **Microsoft** | Security Research: Internship Opportunities, SPEAR Team 🆕 | United States, Washington, Redmond | term dates not stated | $33/hr |  | ✓ | 2026-12-16 | [Apply](https://apply.careers.microsoft.com/careers/job/1970393557114594) |
| **NVIDIA** | Agentic AI Engineer Intern - Summer 2027 | Canada; Santa Clara, CA +2 | Summer 2027 dates not stated | $62/hr |  | ? | 2026-12-04 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Agentic-AI-Engineer-Intern---Summer-2027_JR2028524) |
| **NVIDIA** | AI and Quant Devtech Engineering Intern | Canada; Santa Clara, CA +1 | Summer 2027 dates not stated |  |  | ? | 2026-11-25 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/AI-and-Quant-DevTech-Engineering-Intern---Summer-2027_JR2030517) |
| **NVIDIA** | AI and Quant DevTech Engineering Intern - Summer 2027 | Santa Clara, CA | Summer 2027 dates not stated | $62/hr |  | ? | 2026-11-24 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/AI-and-Quant-DevTech-Engineering-Intern---Summer-2027_JR2030517) |
| **NVIDIA** | AI Factory Digital Twin Intern - Summer 2027 🆕 | Remote - Santa Clara, CA +2 | Summer 2027 dates not stated | $62/hr |  | ? | 2026-12-16 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/AI-Factory-Digital-Twin-Intern---Summer-2027_JR2031587) |
| **NVIDIA** | Finance AI Engineering Intern | Santa Clara, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-19 | [Apply](https://nvidia.wd5.myworkdayjobs.com/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Finance-AI-Engineering-Intern---Summer-2027_JR2029131) |
| **NVIDIA** | NVIDIA 2027 Internships: Deep Learning | US, CA, Santa Clara | term dates not stated; 12+ weeks, so a late-July start would run into October |  | ✓ | ✓ | 2026-11-25 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/NVIDIA-2027-Internships--Deep-Learning_JR2023497-1) |
| **NVIDIA** | NVIDIA 2027 Internships: Deep Learning Computer Architecture | US, CA, Santa Clara | term dates not stated; 12+ weeks, so a late-July start would run into October |  |  | ✓ | 2026-11-25 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/NVIDIA-2027-Internships--Deep-Learning-Computer-Architecture_JR2023491) |
| **NVIDIA** | Surrogate Modeling Intern - AI Thermals - Fluids and Materials - Summer 2027 🆕 | Remote - Santa Clara, CA +1 | Summer 2027 dates not stated | $62/hr |  | ? | 2026-12-16 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Surrogate-Modeling-Intern--AI-Thermals--Fluids-and-Materials---Summer-2027_JR2031670) |
| **Salesforce** | AI Builder Intern | NYC; New York, NY | Summer 2027 dates not stated | $47-57/hr | ✓ |  | 2026-12-14 | [Apply](https://salesforce.wd12.myworkdayjobs.com/External_Career_Site/job/New-York---New-York/Summer-2027-Intern---AI-Builder_JR372300-1) |
| **Salesforce** | Summer 2027 Intern - AI Builder | New York City, NY | Summer 2027 dates not stated | $54/hr | ✓ |  | 2026-12-14 | [Apply](https://salesforce.wd12.myworkdayjobs.com/en-US/external_career_site/job/New-York---New-York/Summer-2027-Intern---AI-Builder_JR372300-1) |
| **Samsung** | AI Storage Systems Engineering Intern | San Jose, CA | Summer 2027 dates not stated | $28-68/hr | ✓ | ✓ | 2026-12-02 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8221383003) |
| **Samsung** | Architecture Research Engineer Intern, Agentic AI Workload Characterization | San Jose, CA | Summer 2027 dates not stated | $28-68/hr |  |  | 2026-11-18 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8208600003) |
| **Samsung** | Data Engineer Intern | Plano, TX | term dates not stated |  |  | ? | 2026-11-24 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/6555-Excellence-Way-Plano-TX-USA/Data-Engineer-Intern_R122374) |
| **Samsung** | Intern - AI Storage Systems Engineering | San Jose, CA | term dates not stated | $28-68/hr | ✓ | ✓ | 2026-12-02 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8221383003) |
| **Samsung** | Intern - Architecture Research Engineer - Agentic AI Workload Characterization | San Jose, CA | term dates not stated | $28-68/hr |  |  | 2026-11-19 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8208600003) |
| **Samsung** | LLM Inference Acceleration Architecture Intern - Moe & Attention-FFN Disaggregation | San Jose, CA | term dates not stated | $28-68/hr | ✓ |  | 2026-11-25 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8216717003) |
| **Snap** | Machine Learning Engineer Intern | LA; Bellevue, WA +1 | Summer 2027 dates not stated |  |  | ? | 2026-12-14 | [Apply](https://snapchat.wd1.myworkdayjobs.com/sourced/job/Los-Angeles-California/Machine-Learning-Engineer-Intern--Summer-2027_H127SWEMLEI) |
| **Snap** | Machine Learning Engineer Intern - Summer 2027 | Los Angeles, CA +2 | Summer 2027 dates not stated | $67/hr |  | ? | 2026-12-14 | [Apply](https://snapchat.wd1.myworkdayjobs.com/en-US/sourced/job/Los-Angeles-California/Machine-Learning-Engineer-Intern--Summer-2027_H127SWEMLEI) |
| **TikTok** | Machine Learning Engineer Intern - TikTok Privacy and Security | San Jose, CA | Summer 2027 dates not stated | $60/hr | ✓ |  | 2026-12-11 | [Apply](https://lifeattiktok.com/search/7717552744619428101) |
| **TikTok** | Machine Learning Engineer Intern, Global Monetization Product and Technology | San Jose, CA | Summer 2027 dates not stated | $45-60/hr | ✓ | ✓ | 2026-12-11 | [Apply](https://lifeattiktok.com/search/7716921021072296245) |
| **TikTok** | Machine Learning Engineer Project Intern - Global Monetization Product and Technology | San Jose, CA | Summer 2027 dates not stated | $60/hr | ✓ | ✓ | 2026-12-11 | [Apply](https://lifeattiktok.com/search/7716921021072296245) |
| **Waymo** | Intern | Mountain View, CA | Summer 2027 dates not stated | $60/hr | ✓ | ✓ | 2026-12-09 | [Apply](https://careers.withwaymo.com/jobs?gh_jid=8464008) |
| **Waymo** | Machine Learning Engineer Intern | Mountain View, CA | Summer 2027 dates not stated | $60/hr | ✓ | ✓ | 2026-12-08 | [Apply](https://careers.withwaymo.com/jobs/2027-summer-intern-bs-ms-machine-learning-engineer-mountain-view-california-united-states?gh_jid=8464008) |
| **Workday** | Data Scientist Intern | Pleasanton, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-14 | [Apply](https://workday.wd5.myworkdayjobs.com/Workday_Early_Career/job/USA-CA-Pleasanton/Data-Scientist-Intern_JR-0112541) |
| **Anduril** | Machine Learning Engineer Intern | Santa Ana, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $42-60/hr | ✓ | ✓ | 2026-11-18 | [Apply](https://boards.greenhouse.io/andurilindustries/jobs/5274037007) |
| **SambaNova** | AI Performance Engineer Intern | Austin, TX; San Jose, CA +1 | Summer 2027 dates not stated |  |  |  | 2026-11-25 | [Apply](https://sambanova.ai/company/careers/job-openings?gh_jid=6271183004) |
| **SambaNova** | Machine Learning Engineer Intern | Austin, TX; San Jose, CA +1 | Summer 2027 dates not stated |  |  |  | 2026-11-26 | [Apply](https://sambanova.ai/company/careers/job-openings?gh_jid=6271395004) |
| **Baird** | Finance Data & Analytics Intern | Milwaukee, WI | Summer 2027 dates not stated |  |  | ? | 2026-12-09 | [Apply](https://baird.wd1.myworkdayjobs.com/careers/job/WI-Milwaukee/Internship---Finance-Data---Analytics--Year-Roud--Immediate-Start-_R20261394-2) |
| **Piper Sandler** | Data Engineering Intern | Minneapolis, MN | Summer 2027 dates not stated |  |  | ? | 2026-11-19 | [Apply](https://pipersandler.wd501.myworkdayjobs.com/Piper_Sandler_Careers/job/Minneapolis-MN---HQ/XMLNAME-2027-Summer-Internship-Program---Data-Engineering_R-100805) |
| **CME Group** | Data & Analytics Intern | Chicago, IL | Summer 2027 dates not stated |  |  | ? | 2026-12-07 | [Apply](https://cmegroup.wd1.myworkdayjobs.com/en-US/cme_careers/job/Chicago---20-S-Wacker/Data---Analytics-Intern---Summer-2027_35094) |
| **Fannie Mae** | Campus - Data Science Intern - Analytics & Modeling Program | Washington, DC | term dates not stated |  |  | ? | 2026-12-15 | [Apply](https://fanniemae.wd1.myworkdayjobs.com/en-US/fanniemaecareers/job/Washington-DC/Campus---Data-Science-Intern--Analytics---Modeling-Program-_JR2815) |
| **M&T Bank** | Corporate Summer Internship Program - Mortgage Servicing Analytics Intern | Amherst, NY | Summer 2027 dates not stated |  |  | ? | 2026-12-15 | [Apply](https://mtb.wd5.myworkdayjobs.com/Campus/job/Amherst-NY/XMLNAME-2027-Corporate-Summer-Internship-Program--Mortgage-Servicing-Analytics_R92326) |
| **M&T Bank** | Mortgage Servicing Analytics Intern | Amherst, NY | Summer 2027 dates not stated |  |  | ? | 2026-12-15 | [Apply](https://mtb.wd5.myworkdayjobs.com/Campus/job/Amherst-NY/XMLNAME-2027-Corporate-Summer-Internship-Program--Mortgage-Servicing-Analytics_R92326) |
| **Nasdaq** | Data Engineering Intern | Denver, CO | Summer 2027 dates not stated |  |  | ? | 2026-11-24 | [Apply](https://nasdaq.wd1.myworkdayjobs.com/Global_External_Site/job/Denver-18-Street/Data-Engineering-Intern---2027-Summer-Internship_R0027379) |
| **PNC** | Data, Modeling, and Analytics Intern - Modeling | Tysons, VA; Pittsburgh, PA +1 | Summer 2027 dates not stated |  |  | ? | 2026-12-07 | [Apply](https://pnc.wd5.myworkdayjobs.com/External/job/NJ---East-Brunswick/Data--Modeling--and-Analytics-Undergraduate-Intern_R243877-1) |
| **State Street** | Agentic AI Engineer Intern | Quincy, MA; Burlington, MA | Summer 2027 dates not stated |  |  | ? | 2026-11-18 | [Apply](https://statestreet.wd1.myworkdayjobs.com/Global/job/Burlington-Massachusetts/Agentic-AI-Engineering--Technology-Intern---Full-time-Internship--Jan---June-2027-_R-801277) |
| **State Street** | AI Engineer Intern | Cambridge, MA | Summer 2027 dates not stated |  |  | ? | 2026-11-18 | [Apply](https://statestreet.wd1.myworkdayjobs.com/Global/job/Cambridge-Massachusetts/AI-Engineering-Intern---Full-time-Internship--Jan---June-2027-_R-801273) |
| **The Hartford** | Model & AI Risk Management Intern | Hartford, CT | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://thehartford.wd5.myworkdayjobs.com/Careers_External/job/Hartford-CT/Intern--Model---AI-Risk-Management_R2627969) |
| **Travelers** | Data Science Leadership Development Program Intern | Hartford, CT; St Paul, MN | term dates not stated |  |  | ? | 2026-11-30 | [Apply](https://travelers.wd5.myworkdayjobs.com/External/job/CT---Hartford/Data-Science-Leadership-Development-Program--DSLDP--Intern_R-53886-1) |
| **BlackRock** | CUNY Sophomore Intern - Technology - Data Analytics & Modeling | NYC | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://blackrock.wd1.myworkdayjobs.com/BlackRock_Early_Careers_Program/job/New-York-NY/XMLNAME-2027-CUNY-Sophomore-Internship-Program---Technology---Data-Analytics---Modeling---New-York_R267344) |
| **Calamos** | Data Engineering Intern | Naperville, IL | Summer 2027 dates not stated |  |  |  | 2026-11-21 | [Apply](https://recruiting2.ultipro.com/cal1001cala/JobBoard/46b96419-fba6-4dd0-a5fa-715bdfcf845b/OpportunityDetail?opportunityId=fcc43164-f08a-4252-aa1b-4707337a92d4) |
| **Cambridge Associates** | Data Science & AI Engineer Intern | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-12-03 | [Apply](https://cambridgeassociates.wd5.myworkdayjobs.com/Handshake/job/Boston/Data-Science---AI-Engineer-Internship-Program_JR0000493) |
| **Cambridge Associates** | Data Science & AI Engineer Internship Program | Boston, MA | term dates not stated |  |  | ? | 2026-12-15 | [Apply](https://cambridgeassociates.wd5.myworkdayjobs.com/en-US/handshake/job/Boston/Data-Science---AI-Engineer-Internship-Program_JR0000493) |
| **DraftKings** | Data Engineer Intern | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-11-19 | [Apply](https://draftkings.wd1.myworkdayjobs.com/Campus_Career_Portal/job/Boston-MA/Data-Engineer-Intern--Summer-2027-_JR15464) |
| **DraftKings** | Data Engineer Intern - Summer 2027 | Boston, MA | Summer 2027 dates not stated |  | ✓ | ✓ | 2026-11-30 | [Apply](https://draftkings.wd1.myworkdayjobs.com/en-US/campus_career_portal/job/Boston-MA/Data-Engineer-Intern--Summer-2027-_JR15464) |
| **Lucid Motors** | ADAS Product Benchmarking & Analytics Intern | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $53-72/hr | ✓ | ✓ | 2026-12-11 | [Apply](https://lucidmotors.com/careers/search/5290782007?gh_jid=5290782007) |
| **Lucid Motors** | AI/ML Intern - Vehicle Infotainment - Summer 2027 | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $53-72/hr | ✓ | ✓ | 2026-11-20 | [Apply](https://lucidmotors.com/careers/search/5290923007?gh_jid=5290923007) |
| **Lucid Motors** | AI/ML Intern, Vehicle Infotainment | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $53-72/hr | ✓ | ✓ | 2026-11-20 | [Apply](https://lucidmotors.com/careers/search/5290923007?gh_jid=5290923007) |
| **Lucid Motors** | Intern, IT Strategy Analyst, Summer 2027 🆕 | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $41-57/hr |  | ✓ | 2026-12-17 | [Apply](https://lucidmotors.com/careers/search/5290756007?gh_jid=5290756007) |
| **Lucid Motors** | IT AI Engineering Intern | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $41-57/hr | ✓ | ✓ | 2026-12-09 | [Apply](https://lucidmotors.com/careers/search/5290776007?gh_jid=5290776007) |
| **Planet** | Machine Learning & AI Intern 🆕 | SF | Summer 2027 dates not stated; 10-week program | $42/hr | ✓ | ✓ | 2026-12-17 | [Apply](https://job-boards.greenhouse.io/planetlabs/jobs/8458657) |
| **Rivian** | Data Engineering Intern - AI & Analytics | Palo Alto, CA; Irvine, CA +2 | Summer 2027 dates not stated | $40-51/hr | ✓ | ✓ | 2026-10-23 | [Apply](https://jobs.ashbyhq.com/rivianvw.tech/7967cd44-5469-48b8-b69f-f036e4098464/application?embed=true) |

_+113 more in the full list._

</details>

<details>
<summary><strong>📈 Finance / Investment / Quant</strong> (6)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Teza Technologies** | Quantitative Research Intern | London, UK; Austin, TX +2 | Summer 2027 dates not stated |  | ✓ | ✓ | 2026-12-04 | [Apply](https://jobs.ashbyhq.com/teza-technologies/97aa06da-19b6-4baf-b8e4-4cd3b7f229b8/application?embed=true) |
| **Citi** | Markets Analyst Intern, Quantitative Analysis | New York, NY | Summer 2027 dates not stated |  |  | ? | 2026-11-28 | [Apply](https://citi.wd5.myworkdayjobs.com/2/job/New-York-New-York-United-States/Markets---Quantitative-Analysis--Summer-Analyst---New-York-City---US--2027_25928747) |
| **Goldman Sachs** | Summer Analyst Intern - Multiple Teams | Albany, NY | Summer 2027 dates not stated; 9-week program |  |  | ✓ | 2026-11-18 | [Apply](https://higher.gs.com/roles/189373?type=students) |
| **Charles Schwab** | Treasury Modeling Intern | Lone Tree, CO | Summer 2027 dates not stated |  |  | ? | 2026-11-24 | [Apply](https://career-schwab.icims.com/jobs/126255/job?mobile=true&needsRedirect=false) |
| **State Street** | Enterprise Risk Management – Interest Rate Risk Intern | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://statestreet.wd1.myworkdayjobs.com/Global/job/Boston-Massachusetts/State-Street-Enterprise-Risk-Management---Interest-Rate-Risk-Internship---Summer-2027_R-801738) |
| **PACCAR** | Product & Market Intelligence Intern 🆕 | Renton, WA | Summer 2027 dates not stated |  |  | ? | 2026-12-08 | [Apply](https://jobs.paccar.com/job/Renton-Summer-Internship-Product-&-Market-Intelligence-WA-98055/1464397233/?ats=successfactors) |

</details>

---

## 🆕 New since last scan

| Company | Role | Track | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|---|
| **NVIDIA** | Developer Relations Intern, Physical AI 🆕 | Software | Santa Clara, CA | Summer 2027 dates not stated |  |  | ✓ | 2026-12-15 | [Apply](https://nvidia.eightfold.ai/careers/job/893399263418) |
| **Tesla** | Machine Learning Software Engineer Intern - Information Security 🆕 | Software | Bellevue, WA | Summer 2027 dates not stated |  |  | ? | 2026-12-17 | [Apply](https://www.tesla.com/careers/search/job/293242) |
| **Tesla** | Software Engineer Intern - Service Engineering Toolbox Team 🆕 | Software | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-17 | [Apply](https://www.tesla.com/careers/search/job/293239) |
| **Anduril** | Software Engineer Intern - Connected Warfare 🆕 | Software | Washington, DC | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October |  | ✓ | ✓ | 2026-12-17 | [Apply](https://boards.greenhouse.io/andurilindustries/jobs/5275839007) |
| **Figure** | Developer Productivity Intern 🆕 | Software | San Jose, CA | Summer 2027 dates not stated | $40-45/hr | ✓ | ✓ | 2026-12-16 | [Apply](https://job-boards.greenhouse.io/figureai/jobs/4736955006) |
| **Figure** | Middleware Intern 🆕 | Software | San Jose, CA | Summer 2027 dates not stated | $40-45/hr | ✓ | ✓ | 2026-12-16 | [Apply](https://job-boards.greenhouse.io/figureai/jobs/4736967006) |
| **Figure** | Test Automation Intern 🆕 | Software | San Jose, CA | Summer 2027 dates not stated; 10-week program | $40-45/hr | ✓ | ✓ | 2026-12-16 | [Apply](https://job-boards.greenhouse.io/figureai/jobs/4736958006) |
| **Charles Schwab** | 2027 Model Risk Software Engineering Intern - Southlake Only 🆕 | Software | Southlake, TX | term dates not stated |  |  | ? | 2026-12-16 | [Apply](https://career-schwab.icims.com/jobs/126262/2027-model-risk-software-engineering-intern-%28southlake-only%29/job) |
| **Handshake** | Software Engineer Intern 🆕 | Software | SF; San Francisco, CA | Summer 2027 dates not stated; 10-week program | $49/hr | ✓ | ✓ | 2026-12-17 | [Apply](https://jobs.ashbyhq.com/handshake/6741d7db-47e5-4ccf-835c-0abb2d03d774/application?embed=true) |
| **Lucid Motors** | Intern, IT Applications Engineering, Summer 2027 🆕 | Software | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $41-57/hr | ✓ | ✓ | 2026-12-16 | [Apply](https://lucidmotors.com/careers/search/5290760007?gh_jid=5290760007) |
| **Rivian** | Software Engineer Intern - AI Platform, Autonomy 🆕 | Software | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-20 | [Apply](https://careers.rivian.com/jobs/37339?icims=1&lang=en-us) |
| **Rivian** | Software Engineer Intern - Connected Systems 🆕 | Software | Palo Alto, CA; Irvine, CA | Summer 2027 dates not stated | $40-51/hr | ✓ | ✓ | 2026-10-23 | [Apply](https://jobs.ashbyhq.com/rivianvw.tech/62e45b20-cbdc-4d16-9466-00bc158b7a7f/application?embed=true) |
| **Rivian** | Software Engineer Intern - Vehicle Controls 🆕 | Software | Palo Alto, CA; Irvine, CA | Summer 2027 dates not stated | $40-51/hr | ✓ | ✓ | 2026-10-23 | [Apply](https://jobs.ashbyhq.com/rivianvw.tech/cb3559f0-2514-45f1-8d36-a11fa1dded0c/application?embed=true) |
| **Garmin** | Software Engineer Intern, Aviation Web Development 🆕 | Software | Middlebury, CT | Summer 2027 dates not stated |  |  | ? | 2026-11-23 | [Apply](https://go.vansh.nyc/1H0) |
| **HP** | Personal Systems Engineer Intern 🆕 | Software | Spring, TX | Summer 2027 dates not stated |  |  | ? | 2026-11-23 | [Apply](https://hp.wd5.myworkdayjobs.com/externalcareersite/job/Spring-Texas-United-States-of-America/Personal-Systems-Engineering-Internship_3171404-1) |
| **HP** | Personal Systems Engineering Intern 🆕 | Software | Spring, TX | Summer 2027 dates not stated |  |  | ? | 2026-11-23 | [Apply](https://hp.wd5.myworkdayjobs.com/EXTEU-AC-CareerSite/job/Spring-Texas-United-States-of-America/Personal-Systems-Engineering-Internship_3171404) |
| **PTC** | Onshape Security Engineering Intern 🆕 | Software | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-12-17 | [Apply](https://ptc.wd1.myworkdayjobs.com/en-US/ptc/job/Boston-MA-USA/Onshape-Security-Engineering-Intern--Summer-2027-_JR113303) |
| **Constellation Energy** | IT Software Developer Intern 🆕 | Software | San Diego, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-17 | [Apply](https://jobs.constellationenergy.com/jobs/143150?icims=1&lang=en-us) |
| **General Dynamics** | Cybersecurity Intern Engineer 🆕 | Software | Huntsville, AL | Summer 2027 dates not stated |  |  | ? | 2026-12-16 | [Apply](https://careers-gdms.icims.com/jobs/91272/cybersecurity-intern-engineer/job) |
| **General Dynamics** | Enterprise Software Asset Management Data Quality Intern 🆕 | Software | McLeansville, NC; Chantilly, VA +7 | term dates not stated |  |  | ? | 2026-12-11 | [Apply](https://careers-gdms.icims.com/jobs/76212/job?mobile=true&needsRedirect=false) |
| **General Dynamics** | Software Intern Engineer 🆕 | Software | Dedham, MA | term dates not stated |  |  | ? | 2026-12-15 | [Apply](https://careers-gdms.icims.com/jobs/90612/software-intern-engineer/job) |
| **Johns Hopkins Applied Physics Laboratory** | Neural Engineering Intern - Neural Engineering 🆕 | Software | Laurel, MD | term dates not stated |  |  | ? | 2026-12-08 | [Apply](https://careers.jhuapl.edu/jobs/61116?icims=1&lang=en-us) |
| **Johns Hopkins Applied Physics Laboratory** | Software Development Intern, Multi-Mission Planning Development 🆕 | Software | Laurel, MD | Summer 2027 dates not stated |  |  | ? | 2026-12-12 | [Apply](https://go.vansh.nyc/1Yr) |
| **Lockheed Martin** | Software Engineer - Cyber - Intern 🆕 | Software | Hanover, MD | term dates not stated |  | ✓ | ✓ | 2026-12-17 | [Apply](https://lockheedmartin.eightfold.ai/careers/job/996478571656) |
| **PACCAR** | Vehicle Software and Diagnostics Engineer Intern 🆕 | Software | Mount Vernon, WA | Summer 2027 dates not stated |  |  | ? | 2026-12-10 | [Apply](https://go.vansh.nyc/1Z3) |
| **Schneider Electric** | Digital Security Intern 🆕 | Software | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://go.vansh.nyc/1OI) |
| **Schneider Electric** | Software Engineer Intern 🆕 | Software | Irvine, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-16 | [Apply](https://se.jibeapply.com/jobs/149665?icims=1&lang=en-us) |
| **State Street** | Product Intern - Data Intelligence 🆕 | Product | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-12-17 | [Apply](https://statestreet.wd1.myworkdayjobs.com/Global/job/Boston-Massachusetts/State-Street-Product-Team---Data-Intelligence---Summer-Internship-2027_R-802496) |
| **Trimble** | Software Product Manager Intern 🆕 | Product | Westminster, CO | Summer 2027 dates not stated |  |  | ? | 2026-12-16 | [Apply](https://trimble.wd1.myworkdayjobs.com/en-US/TrimbleCareers/job/US---CO-Westminster/Software-Product-Manager--Summer-2027-_R58286) |
| **Microsoft** | Security Research Intern, SPEAR Team 🆕 | Data | Redmond, WA | Summer 2027 dates not stated | $33/hr |  | ✓ | 2026-12-16 | [Apply](https://apply.careers.microsoft.com/careers/job/1970393557114594) |
| **Microsoft** | Security Research: Internship Opportunities, SPEAR Team 🆕 | Data | United States, Washington, Redmond | term dates not stated | $33/hr |  | ✓ | 2026-12-16 | [Apply](https://apply.careers.microsoft.com/careers/job/1970393557114594) |
| **NVIDIA** | AI Factory Digital Twin Intern - Summer 2027 🆕 | Data | Remote - Santa Clara, CA +2 | Summer 2027 dates not stated | $62/hr |  | ? | 2026-12-16 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/AI-Factory-Digital-Twin-Intern---Summer-2027_JR2031587) |
| **NVIDIA** | Surrogate Modeling Intern - AI Thermals - Fluids and Materials - Summer 2027 🆕 | Data | Remote - Santa Clara, CA +1 | Summer 2027 dates not stated | $62/hr |  | ? | 2026-12-16 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Surrogate-Modeling-Intern--AI-Thermals--Fluids-and-Materials---Summer-2027_JR2031670) |
| **Lucid Motors** | Intern, IT Strategy Analyst, Summer 2027 🆕 | Data | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $41-57/hr |  | ✓ | 2026-12-17 | [Apply](https://lucidmotors.com/careers/search/5290756007?gh_jid=5290756007) |
| **Planet** | Machine Learning & AI Intern 🆕 | Data | SF | Summer 2027 dates not stated; 10-week program | $42/hr | ✓ | ✓ | 2026-12-17 | [Apply](https://job-boards.greenhouse.io/planetlabs/jobs/8458657) |
| **Applied Materials** | AI/Machine Learning Engineering Intern 🆕 | Data | Santa Clara, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-16 | [Apply](https://amat.wd1.myworkdayjobs.com/External/job/Santa-ClaraCA/Summer-2027-AI-Machine-Learning-Engineering-Intern--Master-s-PhD--Santa-Clara--CA-_R2635961) |
| **ASML** | E-Beam Inspection Algorithm Intern 🆕 | Data | San Jose, CA | term dates not stated |  | ✓ | ✓ | 2026-12-16 | [Apply](https://asml.wd3.myworkdayjobs.com/asmlext1/job/San-Jose-CA-USA/Internship---E-Beam-Inspection-Algorithm_J-00360937) |
| **ASML** | Engineering Intern - Data Science & Computer Vision 🆕 | Data | San Diego, CA | term dates not stated |  |  | ? | 2026-12-16 | [Apply](https://asml.wd3.myworkdayjobs.com/asmlext1/job/San-Diego-CA-USA/Internship---Data-Science---Computer-Vision_J-00361796) |
| **ASML** | Internship - Data Science & Computer Vision 🆕 | Data | San Diego, CA | term dates not stated |  |  | ? | 2026-12-16 | [Apply](https://asml.wd3.myworkdayjobs.com/en-US/asmlext1/job/San-Diego-CA-USA/Internship---Data-Science---Computer-Vision_J-00361796) |
| **Copart** | AI Engineer Intern 🆕 | Data | Dallas, TX | term dates not stated |  | ✓ | ✓ | 2026-12-16 | [Apply](https://copart.wd12.myworkdayjobs.com/copart/job/Dallas-TX---Headquarters/AI-Engineer-Intern_JR113247) |
| **McGraw Hill** | Data Scientist Intern 🆕 | Data | Remote - USA | term dates not stated |  |  | ? | 2026-12-15 | [Apply](https://confidential-mheducation.icims.com/jobs/8860/data-scientist-intern/job) |
| **T-Mobile** | AI Engineering Intern 🆕 | Data | Overland Park, KS | Summer 2027 dates not stated |  |  | ? | 2026-12-16 | [Apply](https://tmobile.wd1.myworkdayjobs.com/External/job/Overland-Park-Kansas/Summer-2027-AI-Engineering-Intern_REQ385419) |
| **T-Mobile** | Summer 2027 AI Engineering Intern 🆕 | Data | Overland Park, KS | Summer 2027 dates not stated |  |  | ? | 2026-12-16 | [Apply](https://tmobile.wd1.myworkdayjobs.com/en-US/external/job/Overland-Park-Kansas/Summer-2027-AI-Engineering-Intern_REQ385419) |
| **Clorox** | Data Analytics Intern 🆕 | Data | Spring Hill, KS | term dates not stated |  |  | ? | 2026-12-16 | [Apply](https://clorox.wd1.myworkdayjobs.com/InviteClorox/job/Spring-Hill-KS---USA/Data-Analytics-Intern--Part-time-days-_JR24283) |
| **Constellation Energy** | Powerfolio Data Analyst Intern 🆕 | Data | Houston, TX | Summer 2027 dates not stated |  |  | ? | 2026-11-20 | [Apply](https://jobs.constellationenergy.com/jobs/143909?icims=1&lang=en-us) |
| **CVS Health** | Data Engineer - UG Intern Conversion 🆕 | Data | New York City, NY +3 | term dates not stated |  |  | ✓ | 2026-12-16 | [Apply](https://cvshealth.wd1.myworkdayjobs.com/en-US/private_postings_intern_conversion_only/job/NY---New-York/Data-Engineer---UG-Intern-Conversion_R1055224) |
| **CVS Health** | Data Engineer Intern 🆕 | Data | Hartford, CT; NYC +2 | term dates not stated |  |  | ? | 2026-12-14 | [Apply](https://cvshealth.wd1.myworkdayjobs.com/Private_Postings_Intern_Conversion_ONLY/job/NY---New-York/Data-Engineer---UG-Intern-Conversion_R1055224) |
| **Genentech** | 2027 Summer Intern - Agentic AI & Digital Pathology 🆕 | Data | South San Francisco, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-16 | [Apply](https://roche.wd3.myworkdayjobs.com/en-US/rog-a2o-gene/job/South-San-Francisco/XMLNAME-2027-Summer-Intern---Agentic-AI---Digital-Pathology_202612-132323) |
| **Genentech** | Computational Sciences Center of Excellence Intern - Analytics and Workflows 🆕 | Data | South SF | Summer 2027 dates not stated |  |  | ? | 2026-12-16 | [Apply](https://roche.wd3.myworkdayjobs.com/ROG-A2O-GENE/job/South-San-Francisco/XMLNAME-2027-Summer-Intern---Computational-Sciences-Center-of-Excellence--CsCOE----Analytics-and-Workflows--A-W-_202612-132040) |
| **Johns Hopkins Applied Physics Laboratory** | Artificial Intelligence and Complex Systems Intern 🆕 | Data | Laurel, MD | Summer 2027 dates not stated |  |  | ? | 2026-11-24 | [Apply](https://careers.jhuapl.edu/jobs/60935?icims=1&lang=en-us) |
| **Johns Hopkins Applied Physics Laboratory** | Security Analyst Intern 🆕 | Data | Laurel, MD | Summer 2027 dates not stated |  |  | ? | 2026-12-08 | [Apply](https://go.vansh.nyc/1W5) |
| **Panasonic** | Data Analytics and AI Intern - Cloud Applications 🆕 | Data | Newark, NJ | term dates not stated |  |  | ? | 2026-12-16 | [Apply](https://careers.na.panasonic.com/jobs/56831?icims=1&lang=en-us) |
| **Schneider Electric** | Security Analyst Co-op 🆕 | Data | Andover, MA | Summer 2027 dates not stated |  |  | ? | 2026-12-07 | [Apply](https://go.vansh.nyc/1VL) |
| **PACCAR** | Product & Market Intelligence Intern 🆕 | Finance | Renton, WA | Summer 2027 dates not stated |  |  | ? | 2026-12-08 | [Apply](https://jobs.paccar.com/job/Renton-Summer-Internship-Product-&-Market-Intelligence-WA-98055/1464397233/?ats=successfactors) |


<details>
<summary>72 roles no longer found this scan</summary>

- Waymo — Intern - Multiple Teams (ask; first seen 2026-11-03)
- Waymo — Summer Intern - Multiple Teams (ask; first seen 2026-11-03)
- NVIDIA — NVIDIA 2027 Internships: Software Engineering (ask; first seen 2026-11-03)
- Motorola Solutions — COEE Presales System Engineer (2027 Internship) (ask; first seen 2026-11-03)
- Zebra Technologies — 2027 Summer Internship - US - Software Engineer (ask; first seen 2026-11-04)
- Cisco — Software Engineer Full Stack Backend I - Intern - United States (ask; first seen 2026-11-10)
- Bloomberg — Engineering Intern (ask; first seen 2026-11-13)
- Motorola Solutions — Software System Technologist Intern - Summer 2027 Internship (ask; first seen 2026-11-14)
- Schonfeld — Platform Engineering Intern (ask; first seen 2026-11-17)
- Shield AI — Program Manager, Intern Experience (ask; first seen 2026-11-17)
- PTC — Onshape Performance Engineering Intern (ask; first seen 2026-11-17)
- CACI — Cybersecurity Intern (ask; first seen 2026-11-18)
- Motorola Solutions — Mission Critical Networks Software Engineer Intern (ask; first seen 2026-11-23)
- Marvell — AI Infrastructure Engineer Intern (ask; first seen 2026-11-28)
- ABB — AI Engineering - Business Systems Intern- Summer 2027 (ask; first seen 2026-11-30)
- ABB — AI Engineering - ERP Intern- Summer 2027 (ask; first seen 2026-11-30)
- Genentech — Summer Intern - AI for Drug Discovery (ask; first seen 2026-12-01)
- State Street — Agentic AI Engineering Intern (ask; first seen 2026-12-02)
- McKesson — CMM Technology Intern (ask; first seen 2026-12-02)
- ASML — Data Analyst Intern (ask; first seen 2026-12-02)
- Hewlett Packard Enterprise — AI Enablement Intern (ask; first seen 2026-12-02)
- CVS Health — Store Brands Corporate Internship (ask; first seen 2026-12-02)
- ASML — AI & Computational Science Intern (ask; first seen 2026-12-02)
- Leidos — Cybersecurity Intern (ask; first seen 2026-12-02)
- TransUnion — Data Science & Analytics Intern (ask; first seen 2026-12-02)
- Activision Blizzard — Data Platform Engineering Intern (ask; first seen 2026-12-02)
- The Hartford — Intern - Model & AI Risk Management (ask; first seen 2026-12-02)
- ASML — Internship: AI & Computational Science- Virtual Source (ask; first seen 2026-12-02)
- Travelers — Data Science Leadership Development Program - DSLDP Intern (ask; first seen 2026-12-02)
- Hewlett Packard Enterprise — HPE Labs - Business Analyst Intern - AI and Data Science (ask; first seen 2026-12-02)
- TransUnion — Data Science & Analytics Internship - Summer 2027 (ask; first seen 2026-12-02)
- Marsh McLennan — Data Science Intern (ask; first seen 2026-12-02)
- Hewlett Packard Enterprise — HPE Labs - AI Enablement Intern (ask; first seen 2026-12-02)
- Robinhood — Capital Markets Intern (Summer 2027) (ask; first seen 2026-12-02)
- Robinhood — Investor Relations Intern (Summer 2027) (ask; first seen 2026-12-02)
- State Street — Liquidity Product Intern - Liquidity Product Team (ask; first seen 2026-12-03)
- Roche — Product Definition Intern - Multiple Teams (ask; first seen 2026-12-03)
- General Dynamics — Software Development Intern (ask; first seen 2026-12-04)
- Waymo — Summer Intern - Driver Understanding and Evaluation - Large Model Evaluation (ask; first seen 2026-12-05)
- Roche — Computational Science and Informatics Intern - Computational Science and Informatics - Pathology Lab Solution (ask; first seen 2026-12-05)
- JPMorgan Chase — 2027 Quantitative Research – Markets – Summer Internship - Analyst – United States (ask; first seen 2026-12-08)
- Booz Allen Hamilton — University - 2027 Summer Games Software Developer Intern - Honolulu - HI (ask; first seen 2026-12-08)
- ASML — Internship - Production Data Analyst (ask; first seen 2026-12-08)
- Tesla — Automated Diagnostics Intern (ask; first seen 2026-12-10)
- GEICO — TDP Software and AI Intern (ask; first seen 2026-12-10)
- Sanofi — Operational Excellence Digital Analytics Co-op (ask; first seen 2026-12-10)
- ASML — Internship - DevOps AI Engineer (ask; first seen 2026-12-10)
- GEICO — TDP Software and AI Internship (ask; first seen 2026-12-10)
- Genentech — 2027 Summer Intern - Multimodal AI - Lab Automation (ask; first seen 2026-12-11)
- Genentech — AI for Drug Discovery Intern (ask; first seen 2026-12-11)
- General Dynamics — Artificial Intelligence/Machine Learning Associate Intern (ask; first seen 2026-12-11)
- General Dynamics — Data Analytics Associate Internship (ask; first seen 2026-12-11)
- Cisco — Software Engineer Data & AI I - Intern - United States (ask; first seen 2026-12-11)
- Genentech — Scientific Reasoning & Agents Intern (ask; first seen 2026-12-12)
- Genentech — Technical Development Intern - Pharma - Engineering and Computer Science Focus (ask; first seen 2026-12-12)
- Genentech — 2027 Summer Intern - AIBT (ask; first seen 2026-12-12)
- SAIC — SOC AI Cybersecurity Intern (ask; first seen 2026-12-12)
- DocuSign — Product Manager Intern, Innovation (ask; first seen 2026-12-13)
- Motorola Solutions — Test Engineering Summer Internship 2027 (ask; first seen 2026-12-13)
- Motorola Solutions — Cyber Security - 2027 Summer Internship (Chicago Hybrid) (ask; first seen 2026-12-13)
- Intel — Software Engineer Undergraduate Intern (ask; first seen 2026-12-15)
- Northrop Grumman — 2027 Software Engineer Intern - Baltimore MD (ask; first seen 2026-12-15)
- Oracle — Intern Conversion - Platform Software Engineer (ask; first seen 2026-12-15)
- Genentech — 2027 Summer Intern - AIBT CsCoE - Agentic AI for Drug Discovery (ask; first seen 2026-12-15)
- State Street — State Street Enterprise Risk Management - AI Risk Governance - Summer Internship 2027 (ask; first seen 2026-12-15)
- Genentech — Computational Sciences Intern - Center of Excellence (ask; first seen 2026-12-16)
- Genentech — 2027 Summer Intern - Agentic AI for Drug Discovery (ask; first seen 2026-12-16)
- Motorola Solutions — Public Safety Product Operations Intern - Summer 2027 Internship (ask; first seen 2026-12-16)
- T-Mobile — AI Product Innovation Intern (ask; first seen 2026-12-16)
- Johnson & Johnson — Quality Data Science Co-Op - Summer 2027 (ask; first seen 2026-12-16)
- Blackstone — 2027 Blackstone Private Wealth Summer Analyst (ask; first seen 2026-12-16)
- Motorola Solutions — SOC Analyst Intern (2027 Internship Program) (ask; first seen 2026-12-16)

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

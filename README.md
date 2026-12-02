# LSS — Late-Summer Internship Scanner

Scans for **US internships at well-known firms** in **software engineering, product management, data/analytics and finance/investment** that can run **after an early-summer internship: starting mid/late July 2027 and ending by 2027-09-30**. Sister project of [QJS](https://github.com/Jiang6082/QJS), [PTS](https://github.com/Jiang6082/PTS) and [ECS](https://github.com/Jiang6082/ECS).

**Filters:** US only (incl. US-remote) · known firms only ([list](inputs/known_firms.json)) · pay ≥ $30/hr when the posting states pay · undergrad roles (PhD / MBA / master's-only excluded) · titles naming C++, Java, iOS/Android, embedded or hardware skipped (Python-friendly) · posted in the last 30 days (undated postings kept) · window 2027-07-13 → 2027-09-30 ([config](inputs/config.json))

> **Last scan:** 2026-12-02 &nbsp;•&nbsp; **0 dates fit** &nbsp;•&nbsp; **2 flexible / near miss** &nbsp;•&nbsp; **392 summer, dates not stated** &nbsp;•&nbsp; **112 new** &nbsp;•&nbsp; 6 closed postings dropped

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

### 💻 Software Engineering (2)

<details open>
<summary>2 roles</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Epic Games** | AI Programmer Intern | Cary, NC | flexible — posting says "flexible start" |  | ✓ | ✓ | 2026-11-10 | [Apply](https://epicgames.com/careers/jobs/6251540004?gh_jid=6251540004) |
| **RTX** | Software Engineering Co-op - Summer /Fall 2027 🆕 | Cedar Rapids, IA | posting mentions "Summer /Fall" |  |  | ? | 2026-12-01 | [Apply](https://globalhr.wd5.myworkdayjobs.com/en-US/rec_rtx_ext_gateway/job/US-IA-CEDAR-RAPIDS-131--5450-C-Ave-NE--BLDG-131/Software-Engineering-Co-op--Summer--Fall-2027-_01879739) |

</details>

---

## ⚪ Summer 2027 — dates not stated

392 roles. The first 60 per track are below; the full list is in [reports/summer_dates_not_stated.md](reports/summer_dates_not_stated.md).

<details>
<summary><strong>💻 Software Engineering</strong> (237)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Activision Blizzard** | Data Platform Engineering Intern 🆕 | Irvine, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-21 | [Apply](https://xboxgaming.wd1.myworkdayjobs.com/Blizzard_External_Careers/job/Irvine---Blizzard---Blizzard-Way/Blizzard-2027-Summer-Internships---Data-Platform-Engineering_R028358) |
| **Activision Blizzard** | Data Platform Engineering Intern - Data Platform Engineering 🆕 | Irvine, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-16 | [Apply](https://xboxgaming.wd1.myworkdayjobs.com/Blizzard_External_Careers/job/Irvine---Blizzard---Blizzard-Way/Blizzard-2027-Summer-Internships---Data-Platform-Engineering_R028358) |
| **Activision Blizzard** | Game Systems Engineering Intern 🆕 | United States | Summer 2027 dates not stated |  |  | ? | 2026-11-13 | [Apply](https://xboxgaming.wd1.myworkdayjobs.com/External/job/Middleton/Activision-2027-Summer-Internships---Game-Systems-Engineering_R028106) |
| **Activision Blizzard** | Site Reliability Engineering Intern 🆕 | Irvine, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://xboxgaming.wd1.myworkdayjobs.com/Blizzard_External_Careers/job/Irvine---Blizzard---Blizzard-Way/Blizzard-2027-Summer-Internships---Site-Reliability-Engineering_R028427) |
| **Amazon** | Software Developer Engineer Intern | San Jose, CA; San José Province, San José, Costa Rica | term dates not stated |  | ✓ | ✓ | 2026-11-30 | [Apply](https://amazon.jobs/en/jobs/10617199/software-dev-engineer-intern) |
| **Electronic Arts** | Anticheat Engineer Intern | Austin, TX | Summer 2027 dates not stated |  |  |  | 2026-11-03 | [Apply](https://jobs.ea.com/en_US/careers/SearchJobs) |
| **Intel** | Signal Integrity Engineering Intern | US, Arizona, Phoenix | term dates not stated |  |  | ? | 2026-11-20 | [Apply](https://intel.wd1.myworkdayjobs.com/External/job/US-Arizona-Phoenix/Signal-Integrity-Engineering-Intern_JR0289449) |
| **Microsoft** | Software Engineer Intern | Aliso Viejo, CA | Summer 2027 dates not stated | $33/hr |  | ✓ | 2026-11-02 | [Apply](https://apply.careers.microsoft.com/careers/job/1970393557044764) |
| **Microsoft** | Software Engineer Intern, CoreAI | Multiple Locations, United States; Redmond, WA | Summer 2027 dates not stated | $33/hr |  | ✓ | 2026-11-02 | [Apply](https://apply.careers.microsoft.com/careers?query=intern&start=0&location=untied+states&sort_by=relevance&filter_include_remote=1&filter_include_relocation=0) |
| **Microsoft** | Software Engineer Intern, Fullstack Product (Web + Services) | Multiple Locations, United States; Redmond, WA | Summer 2027 dates not stated | $33/hr | ✓ | ✓ | 2026-12-01 | [Apply](https://apply.careers.microsoft.com/careers?query=intern&start=0&location=untied+states&sort_by=relevance&filter_include_remote=1&filter_include_relocation=0&pid=1970393556922922) |
| **Microsoft** | Software Engineer Intern, Teamwork Experiences | Redmond, WA | Summer 2027 dates not stated | $33/hr | ✓ | ✓ | 2026-11-03 | [Apply](https://apply.careers.microsoft.com/careers/job/1970393557037859) |
| **NVIDIA** | Business Operations Innovation Intern - Software and Services Operations - 2027 🆕 | Santa Clara, CA | term dates not stated | $62/hr |  | ? | 2026-11-30 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Business-Operations-Innovation-Intern--Software-and-Services-Operations---2027_JR2029794) |
| **NVIDIA** | Developer Relationship Management Intern - NVIDIA DRIVE Automotive - Summer 2027 🆕 | Santa Clara, CA | Summer 2027 dates not stated | $62/hr | ✓ | ✓ | 2026-11-30 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Developer-Relationship-Management-Intern--NVIDIA-DRIVE-Automotive---Summer-2027_JR2029332) |
| **NVIDIA** | Developer Technology Intern | Canada; Santa Clara, CA +4 | Summer 2027 dates not stated |  |  | ? | 2026-11-25 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Developer-Technology-Intern--AI---Summer-2027_JR2030178) |
| **NVIDIA** | Developer Technology Intern - AI - Summer 2027 | Santa Clara, CA | Summer 2027 dates not stated | $62/hr |  | ? | 2026-11-24 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Developer-Technology-Intern--AI---Summer-2027_JR2030178) |
| **NVIDIA** | Developer Technology Intern, AI | Santa Clara, CA | Summer 2027 dates not stated |  |  | ✓ | 2026-11-24 | [Apply](https://jobs.nvidia.com/careers/job/893398824101) |
| **NVIDIA** | Research and Engineering Intern - Agentic Systems Intelligence 🆕 | Austin, TX; Redmond, WA +1 | Summer 2027 dates not stated |  |  | ? | 2026-11-05 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Research-and-Engineering-Intern--Agentic-Systems-Intelligence---Summer-2027_JR2028260) |
| **NVIDIA** | Software Engineer Intern - Simulation Technology | Canada; Santa Clara, CA +4 | Summer 2027 dates not stated |  | ✓ | ✓ | 2026-11-25 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Software-Engineering-Intern--Simulation-Technology---Summer-2027_JR2029531) |
| **NVIDIA** | Software Engineering Intern - Simulation Technology - Summer 2027 | Santa Clara, CA | Summer 2027 dates not stated | $62/hr |  | ? | 2026-11-24 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Software-Engineering-Intern--Simulation-Technology---Summer-2027_JR2029531) |
| **NVIDIA** | Software Engineering Intern, Simulation Technology | Santa Clara, CA | Summer 2027 dates not stated |  | ✓ | ✓ | 2026-11-25 | [Apply](https://jobs.nvidia.com/careers/job/893398660005) |
| **Palantir** | Software Engineer Intern - Connectivity Platform - Product | Denver, CO | term dates not stated | $61/hr | ✓ | ✓ | 2026-11-11 | [Apply](https://jobs.lever.co/palantir/eb496d6a-a960-43d3-a09b-e3843052f54e/apply) |
| **Palantir** | Software Engineer Intern - Connectivity Platform and Product | NYC; Denver, CO +1 | term dates not stated | $61/hr | ✓ | ✓ | 2026-11-10 | [Apply](https://jobs.lever.co/palantir/130ee501-bd22-4d44-b651-39581ef97743/apply) |
| **Palantir** | Software Engineer Intern - Data Connectors | NYC; New York, NY | term dates not stated | $61/hr | ✓ | ✓ | 2026-11-10 | [Apply](https://jobs.lever.co/palantir/45e4617d-d658-4b30-8dc9-378ca84a027a/apply) |
| **Palantir** | Software Engineer Intern - Sovereign AI Systems | NYC; New York, NY | term dates not stated | $61/hr | ✓ | ✓ | 2026-11-06 | [Apply](https://jobs.lever.co/palantir/cd64bcd4-50bb-4aeb-a135-4e0487ffd312/apply) |
| **PayPal** | Cybersecurity Intern | San Jose, CA; Scottsdale, AZ +2 | Summer 2027 dates not stated | $32-55/hr | ✓ | ✓ | 2026-11-05 | [Apply](https://paypal.eightfold.ai/careers/job/274922982812) |
| **PayPal** | Software Engineer Intern | Austin, TX; San Jose, CA +8 | Summer 2027 dates not stated | $32-55/hr | ✓ | ✓ | 2026-11-05 | [Apply](https://paypal.eightfold.ai/careers/job/274922982814) |
| **PayPal** | Software Engineer Intern - Summer 2027 | San Jose, CA +4 | Summer 2027 dates not stated |  |  | ? | 2026-11-05 | [Apply](https://paypal.wd1.myworkdayjobs.com/en-US/jobs/job/San-Jose-California-United-States-of-America/Software-Engineer-Intern---Summer-2027_R0138586) |
| **Pinterest** | Software Engineer Intern | SF; Remote in USA +1 | Summer 2027 dates not stated | $48-64/hr | ✓ | ✓ | 2026-11-28 | [Apply](https://www.pinterestcareers.com/jobs/?gh_jid=7838577) |
| **Samsung** | 5G Network Intelligence and Automation Intern 🆕 | Plano, TX | term dates not stated |  |  | ? | 2026-11-10 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/6555-Excellence-Way-Plano-TX-USA/XMLNAME-5G-Network-Intelligence-and-Automation-Intern_R121959) |
| **Samsung** | 5G vRAN Automation Intern 🆕 | Plano, TX | term dates not stated |  |  | ? | 2026-11-23 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/6555-Excellence-Way-Plano-TX-USA/XMLNAME-5G-vRAN-Automation-Intern_R122025) |
| **Samsung** | AI Application Engineer Intern | San Jose, CA; Folsom, CA | term dates not stated | $28-68/hr | ✓ |  | 2026-11-02 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8163994003) |
| **Samsung** | Architecture Research Engineer Intern - MoE Placement for Serving at Scale | San Jose, CA | term dates not stated | $28-68/hr |  |  | 2026-11-18 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8208494003) |
| **Samsung** | Software Development Engineer Intern | Mountain View, CA | term dates not stated |  |  | ? | 2026-11-24 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/645-Clyde-Avenue-Mountain-View-CA-USA/Software-Development-Engineer---Intern_R122018) |
| **ServiceNow** | AI Security Engineer Intern | San Diego, CA | term dates not stated |  |  | ✓ | 2026-11-14 | [Apply](https://jobs.smartrecruiters.com/ServiceNow/744000161548289-ai-security-engineer-intern?oga=true) |
| **ServiceNow** | Associate Detection Engineering Intern | Kirkland, WA | Summer 2027 dates not stated |  |  | ✓ | 2026-11-12 | [Apply](https://jobs.smartrecruiters.com/ServiceNow/744000161210069) |
| **ServiceNow** | Associate Information Security Engineer Intern | San Diego, CA | Summer 2027 dates not stated |  |  | ✓ | 2026-11-12 | [Apply](https://jobs.smartrecruiters.com/ServiceNow/744000161204235) |
| **ServiceNow** | Associate Security Engineering & Automation Intern | Santa Clara, CA | Summer 2027 dates not stated |  |  | ✓ | 2026-11-12 | [Apply](https://jobs.smartrecruiters.com/ServiceNow/744000161209810) |
| **Tesla** | Manufacturing Test and Engineering Software Intern - Manufacturing Test Engineering - Software 🆕 | Palo Alto, CA; Houston, TX +4 | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://www.tesla.com/careers/search/job/291706) |
| **Tesla** | Physics Engine Development Engineer Intern, Optimus | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-02 | [Apply](https://www.tesla.com/careers/search/job/282147) |
| **Tesla** | Software Engineer Intern - Energy Engineering | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-13 | [Apply](https://www.tesla.com/careers/search/job/289796) |
| **Tesla** | Software Engineer Intern - SI Reinforcement Learning | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-07 | [Apply](https://www.tesla.com/careers/search/job/289241) |
| **Tesla** | Software Engineering Intern, People Products | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-02 | [Apply](https://www.tesla.com/careers/search/job/284004) |
| **TikTok** | Site Reliability Engineer Intern, Data Platform, Computer Platform | San Jose, CA | Summer 2027 dates not stated | $45/hr | ✓ | ✓ | 2026-11-10 | [Apply](https://joinbytedance.com/search/7678104426079799557) |
| **TikTok** | Software Engineer Intern | San Jose, CA; Seattle, WA | Summer 2027 dates not stated | $45-60/hr | ✓ | ✓ | 2026-08-22 | [Apply](https://lifeattiktok.com/search/7668581636242016565) |
| **TikTok** | Software Engineer Intern, CIS 🆕 | San Jose, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $45/hr | ✓ | ✓ | 2026-12-01 | [Apply](https://joinbytedance.com/search/7713877957139810613) |
| **Waymo** | Software Engineer Intern | SF | Summer 2027 dates not stated | $60/hr | ✓ | ✓ | 2026-11-07 | [Apply](https://careers.withwaymo.com/jobs?gh_jid=8350832) |
| **Waymo** | Software Engineer Intern, Multiverse | San Francisco, CA | Summer 2027 dates not stated | $60/hr | ✓ | ✓ | 2026-11-09 | [Apply](https://careers.withwaymo.com/jobs/2027-summer-intern-bs-ms-software-engineer-multiverse-san-francisco-california-united-states?gh_jid=8350832) |
| **Anduril** | 2027 Engineering Systems Intern | Costa Mesa, California, United States | term dates not stated; 12+ weeks, so a late-July start would run into October | $34-50/hr | ✓ | ✓ | 2026-11-19 | [Apply](https://boards.greenhouse.io/andurilindustries/jobs/5302147007?gh_jid=5302147007) |
| **Anduril** | Business Systems Engineer Intern | Costa Mesa, CA; Costa Mesa, California, United States | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $28-45/hr | ✓ | ✓ | 2026-11-30 | [Apply](https://boards.greenhouse.io/andurilindustries/jobs/5300647007) |
| **Anduril** | Business Systems Engineer Intern, AES | Costa Mesa, CA; Costa Mesa, California, United States | Summer 2027 dates not stated |  | ✓ |  | 2026-11-30 | [Apply](https://job-boards.greenhouse.io/andurilindustries/jobs/5275848007) |
| **DataRobot** | Software Design Engineer Intern 🆕 | Boston, MA; Seattle, WA +3 | term dates not stated |  |  | ? | 2026-11-06 | [Apply](https://datarobot.wd1.myworkdayjobs.com/en-US/DataRobot_External_Careers/job/Boston-Massachusetts-US/Software-Design-Engineer-Intern_R-102764) |
| **SambaNova** | Cloud Platform Engineer Intern | San Jose, CA | Summer 2027 dates not stated |  |  |  | 2026-11-25 | [Apply](https://sambanova.ai/company/careers/job-openings?gh_jid=6271352004) |
| **SambaNova** | Cloud Platform Engineer Intern - San Jose | San Jose, CA | term dates not stated |  |  |  | 2026-11-26 | [Apply](https://sambanova.ai/sambanova-available-positions/?gh_jid=6271352004) |
| **SambaNova** | DFT Engineer Intern | Austin, TX; San Jose, CA | Summer 2027 dates not stated |  |  |  | 2026-11-25 | [Apply](https://sambanova.ai/company/careers/job-openings?gh_jid=6271345004) |
| **SambaNova** | ML Infrastructure Engineer Intern | Austin, TX; San Jose, CA +1 | Summer 2027 dates not stated |  |  |  | 2026-11-26 | [Apply](https://sambanova.ai/company/careers/job-openings?gh_jid=6271289004) |
| **SambaNova** | Runtime Engineer Intern | Austin, TX; San Jose, CA +1 | Summer 2027 dates not stated |  |  |  | 2026-11-24 | [Apply](https://sambanova.ai/sambanova-available-positions/?gh_jid=6270727004) |
| **Shield AI** | 2027 Summer Intern - Solution Systems Engineer (6537, 6540, 6541) | San Diego, CA, US; Arlington, VA, US | Summer 2027 dates not stated |  |  | ✓ | 2026-11-12 | [Apply](https://jobs.ashbyhq.com/shield/354d464d-ca91-4ce3-bd3f-d811b13755be) |
| **Shield AI** | 2027 Summer Intern - X-BAT Engineering Avionics - 5923 | Dallas, TX, US | Summer 2027 dates not stated | $35-75/hr |  |  | 2026-11-25 | [Apply](https://jobs.ashbyhq.com/shield/aa894b5e-8101-4980-a716-785ce34e1286) |
| **Shield AI** | Perception Software Engineering Intern - Hardware Test - Software Engineering 🆕 | Seattle, WA | Summer 2027 dates not stated | $35-75/hr | ✓ | ✓ | 2026-11-06 | [Apply](https://jobs.ashbyhq.com/shield/35c4e10c-ec77-46dd-b587-e847c9618a29/application?embed=true) |
| **Shield AI** | Software Engineer Intern | San Diego, CA | Summer 2027 dates not stated; 10-week program |  | ✓ | ✓ | 2026-11-12 | [Apply](https://jobs.ashbyhq.com/shield/db04c516-d21a-449c-8bfd-1cf830eafb5a/application?embed=true) |

_+177 more in the full list._

</details>

<details>
<summary><strong>📱 Product Management</strong> (10)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Adobe** | Product Manager Intern - Adobe.com - AI Acquisition Growth 🆕 | SF; San Jose, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://adobe.wd5.myworkdayjobs.com/external_experienced/job/San-Jose/XMLNAME-2027-Intern---Product-Manager--Adobecom--AI-Acquisition-Growth-_R173408) |
| **Shield AI** | Program Manager, Intern Experience | Seattle, WA, US | term dates not stated |  |  |  | 2026-11-17 | [Apply](https://jobs.ashbyhq.com/shield/af061c1a-f291-4540-be30-2df5adc22cc5) |
| **State Street** | Data Engineering & Product Intern 🆕 | Boston, MA; Quincy, MA | Summer 2027 dates not stated |  |  | ? | 2026-11-18 | [Apply](https://statestreet.wd1.myworkdayjobs.com/Global/job/Boston-Massachusetts/Data-Engineering---Product--Technology-Intern---Full-time-Internship--Jan---June-2027-_R-801274) |
| **DocuSign** | Product Manager Intern | SF; Seattle, WA +1 | term dates not stated; 13+ weeks, so a late-July start would run into October | $38-44/hr |  | ✓ | 2026-11-25 | [Apply](https://careers.docusign.com/jobs/30625?icims=1&lang=en-us) |
| **DocuSign** | Product Manager Intern - Abuse Protection | Seattle, WA; SF | term dates not stated; 13+ weeks, so a late-July start would run into October | $48/hr |  |  | 2026-11-25 | [Apply](https://careers.docusign.com/jobs/32212?icims=1&lang=en-us) |
| **Trimble** | Product Management Intern | Westminster, CO; San Diego, CA +1 | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://trimble.wd1.myworkdayjobs.com/en-US/TrimbleCareers/job/US---CO-Westminster/Product-Management-Intern_R57675-1) |
| **Zebra Technologies** | 2027 Summer Internship - US - Gen AI - Product Management 🆕 | Holtsville, NY +1 | Summer 2027 dates not stated | $45/hr |  | ✓ | 2026-11-30 | [Apply](https://zebra.wd501.myworkdayjobs.com/en-US/zebra_careers/job/Holtsville-New-York/XMLNAME-2027-Summer-Internship--US----Gen-AI--Product-Management_JR103655) |
| **Zebra Technologies** | Product Management Intern - Gen AI 🆕 | Holtsville, NY | Summer 2027 dates not stated | $45/hr |  | ✓ | 2026-11-30 | [Apply](https://zebra.wd501.myworkdayjobs.com/Zebra_careers/job/Holtsville-New-York/XMLNAME-2027-Summer-Internship--US----Gen-AI--Product-Management_JR103655) |
| **CVS Health** | Store Brands Corporate Internship 🆕 | Woonsocket, RI | Summer 2027 dates not stated |  |  | ? | 2026-11-18 | [Apply](https://cvshealth.wd1.myworkdayjobs.com/CVS_Health_Careers/job/RI---Woonsocket/Store-Brands-Corporate-Internship---Summer-2027_R1106847) |
| **Philips** | Upstream Product Management Intern 🆕 | Bedford, MA | Summer 2027 dates not stated |  |  | ? | 2026-11-15 | [Apply](https://philips.wd3.myworkdayjobs.com/jobs-and-careers/job/Bedford-Massachusetts-United-States/Intern---Upstream-Product-Management--MBA---PhD----Bedford--MA---Summer-2027_593145) |

</details>

<details>
<summary><strong>📊 Data / Analytics / ML</strong> (132)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Cisco** | AI Researcher II - Intern - United States | San Francisco, CA +2 | term dates not stated |  |  | ? | 2026-11-30 | [Apply](https://cisco.wd5.myworkdayjobs.com/en-US/cisco_careers/job/San-Francisco-California-US/AI-Researcher-II--Intern----United-States_2032589) |
| **Cisco** | Data Engineer I - Intern - United States 🆕 | North Carolina, USA | term dates not stated |  |  | ? | 2026-11-30 | [Apply](https://cisco.wd5.myworkdayjobs.com/en-US/cisco_careers/job/RTP-North-Carolina-US/Data-Engineer-I--Intern----United-States_2030131) |
| **Cisco** | Data Engineer I Intern | Research Triangle Park, NC | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://cisco.wd5.myworkdayjobs.com/Cisco_Careers/job/RTP-North-Carolina-US/Data-Engineer-I--Intern----United-States_2030131) |
| **NVIDIA** | AI and Quant Devtech Engineering Intern 🆕 | Canada; Santa Clara, CA +1 | Summer 2027 dates not stated |  |  | ? | 2026-11-25 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/AI-and-Quant-DevTech-Engineering-Intern---Summer-2027_JR2030517) |
| **NVIDIA** | AI and Quant DevTech Engineering Intern - Summer 2027 🆕 | Santa Clara, CA | Summer 2027 dates not stated | $62/hr |  | ? | 2026-11-24 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/AI-and-Quant-DevTech-Engineering-Intern---Summer-2027_JR2030517) |
| **NVIDIA** | Finance AI Engineer Intern | Canada; Santa Clara, CA +1 | Summer 2027 dates not stated |  |  | ? | 2026-11-25 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Finance-AI-Engineering-Intern---Summer-2027_JR2029131) |
| **NVIDIA** | Finance AI Engineering Intern | Santa Clara, CA | Summer 2027 dates not stated |  | ✓ | ✓ | 2026-11-19 | [Apply](https://nvidia.wd5.myworkdayjobs.com/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Finance-AI-Engineering-Intern---Summer-2027_JR2029131) |
| **NVIDIA** | Finance AI Engineering Intern - Summer 2027 | Santa Clara, CA | Summer 2027 dates not stated | $62/hr |  | ? | 2026-11-19 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Finance-AI-Engineering-Intern---Summer-2027_JR2029131) |
| **PayPal** | Data Scientist Intern | San Jose, CA | Summer 2027 dates not stated | $32-55/hr | ✓ | ✓ | 2026-11-05 | [Apply](https://paypal.eightfold.ai/careers/job/274922982821) |
| **PayPal** | Data Scientist Intern - Summer 2027 | San Jose, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-05 | [Apply](https://paypal.wd1.myworkdayjobs.com/en-US/jobs/job/San-Jose-California-United-States-of-America/Data-Scientist-Intern---Summer-2027_R0138582) |
| **PayPal** | Machine Learning Engineer Intern | San Jose, CA | Summer 2027 dates not stated | $50-59/hr | ✓ | ✓ | 2026-11-05 | [Apply](https://paypal.eightfold.ai/careers/job/274922983149) |
| **PayPal** | Machine Learning Engineer Intern - Summer 2027 | San Jose, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-05 | [Apply](https://paypal.wd1.myworkdayjobs.com/en-US/jobs/job/San-Jose-California-United-States-of-America/Machine-Learning-Engineer-Intern---Summer-2027_R0138581) |
| **Samsung** | AI Data Analyst Intern | Plano, TX | term dates not stated |  | ✓ | ✓ | 2026-11-06 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/6625-Excellence-Way-Plano-TX-USA/Samsung-Care-AI-Data-Analytic-Intern_R121971-1) |
| **Samsung** | AI Storage Systems Engineering Intern 🆕 | San Jose, CA | Summer 2027 dates not stated | $28-68/hr | ✓ | ✓ | 2026-12-02 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8221383003) |
| **Samsung** | Business Intelligence & Data Analytics Intern | Plano, TX | Summer 2027 dates not stated |  |  | ? | 2026-11-06 | [Apply](https://sec.wd3.myworkdayjobs.com/en-US/Samsung_Careers/job/6625-Excellence-Way-Plano-TX-USA/Business-Intelligence---Data-Analytics-Intern_R121949) |
| **Samsung** | Care AI Data Analytic Intern | Plano, TX | Summer 2027 dates not stated |  |  | ? | 2026-11-06 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/6625-Excellence-Way-Plano-TX-USA/Samsung-Care-AI-Data-Analytic-Intern_R121971-1) |
| **Samsung** | Data Engineer Intern | Plano, TX | term dates not stated |  |  | ? | 2026-11-24 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/6555-Excellence-Way-Plano-TX-USA/Data-Engineer-Intern_R122374) |
| **Samsung** | ePro Business & Data Analyst Intern | Plano, TX | term dates not stated |  |  | ✓ | 2026-11-08 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/6625-Excellence-Way-Plano-TX-USA/ePro-Business---Data-Analyst-Intern_R121996) |
| **Samsung** | Intern - AI Storage Systems Engineering 🆕 | San Jose, CA | term dates not stated | $28-68/hr | ✓ | ✓ | 2026-12-02 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8221383003) |
| **Samsung** | Intern - Architecture Research Engineer - Agentic AI Workload Characterization | San Jose, CA | term dates not stated | $28-68/hr |  |  | 2026-11-19 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8208600003) |
| **Samsung** | Intern - LLM Inference Acceleration Architecture - Distributed Memory-Centric Accelerators | San Jose, CA | term dates not stated | $28-68/hr | ✓ |  | 2026-11-19 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8208641003) |
| **Samsung** | LLM Inference Acceleration Architecture Intern - Moe & Attention-FFN Disaggregation | San Jose, CA | term dates not stated | $28-68/hr | ✓ |  | 2026-11-25 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8216717003) |
| **Samsung** | LLM Inference Acceleration Architecture Intern, Distributed Memory-Centric Accelerators | San Jose, CA | Summer 2027 dates not stated | $28-68/hr | ✓ |  | 2026-11-18 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8208641003) |
| **Samsung** | Samsung Care AI Data Analytic Intern | Plano, TX | term dates not stated |  |  | ? | 2026-11-06 | [Apply](https://sec.wd3.myworkdayjobs.com/en-US/samsung_careers/job/6625-Excellence-Way-Plano-TX-USA/Samsung-Care-AI-Data-Analytic-Intern_R121971-1) |
| **ServiceNow** | AI Identity Intern | Kirkland, WA | term dates not stated |  |  | ✓ | 2026-11-14 | [Apply](https://jobs.smartrecruiters.com/ServiceNow/744000161594249-ai-identity-intern?oga=true) |
| **ServiceNow** | Assoc AI Engineering - Cloud Security Automation Intern | Santa Clara, CA | term dates not stated |  |  | ✓ | 2026-11-12 | [Apply](https://jobs.smartrecruiters.com/ServiceNow/744000161209600-assoc-ai-engineering-cloud-security-automation-intern?oga=true) |
| **ServiceNow** | Associate AI Engineering Intern, Cloud Security Automation | Santa Clara, CA | Summer 2027 dates not stated |  |  | ✓ | 2026-11-12 | [Apply](https://jobs.smartrecruiters.com/ServiceNow/744000161209600) |
| **TikTok** | Machine Learning Engineer Intern | San Jose, CA | Summer 2027 dates not stated | $45-60/hr | ✓ | ✓ | 2026-11-13 | [Apply](https://lifeattiktok.com/search/7667338938890930437) |
| **TikTok** | Machine Learning Engineer Intern - E-Commerce Recommendation Mall | Seattle, WA; San Jose, CA | Summer 2027 dates not stated | $43/hr | ✓ | ✓ | 2026-11-11 | [Apply](https://lifeattiktok.com/search/7694362229701069109) |
| **TikTok** | Machine Learning Engineer Intern, Data-Global E-Commerce-Search | San Jose, CA | Summer 2027 dates not stated | $45/hr | ✓ | ✓ | 2026-11-13 | [Apply](https://lifeattiktok.com/search/7698822572474583301) |
| **Anduril** | Machine Learning Engineer Intern | Santa Ana, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $42-60/hr | ✓ | ✓ | 2026-11-18 | [Apply](https://boards.greenhouse.io/andurilindustries/jobs/5274037007) |
| **SambaNova** | AI Performance Engineer Intern | Austin, TX; San Jose, CA +1 | Summer 2027 dates not stated |  |  |  | 2026-11-26 | [Apply](https://sambanova.ai/company/careers/job-openings?gh_jid=6271183004) |
| **SambaNova** | Machine Learning Engineer Intern | Austin, TX; San Jose, CA +1 | Summer 2027 dates not stated |  |  |  | 2026-11-26 | [Apply](https://sambanova.ai/company/careers/job-openings?gh_jid=6271395004) |
| **Baird** | Automation & AI Solutions Intern 🆕 | Milwaukee, WI | Summer 2027 dates not stated |  |  | ? | 2026-11-04 | [Apply](https://baird.wd1.myworkdayjobs.com/careers/job/WI-Milwaukee/Internship---Automation---AI-Solutions--Milwaukee--WI-_R20261262-1) |
| **Baird** | IT Data & Analytics Intern 🆕 | Madison, WI; Milwaukee, WI +2 | Summer 2027 dates not stated |  |  | ? | 2026-11-06 | [Apply](https://baird.wd1.myworkdayjobs.com/careers/job/WI-Milwaukee/Internship---IT-Data---Analytics--Year-Round-_R20261012-1) |
| **Piper Sandler** | 2027 Summer Internship Program - Data Engineering 🆕 | Minneapolis, MN | Summer 2027 dates not stated |  |  | ? | 2026-11-19 | [Apply](https://pipersandler.wd501.myworkdayjobs.com/en-US/piper_sandler_careers/job/Minneapolis-MN---HQ/XMLNAME-2027-Summer-Internship-Program---Data-Engineering_R-100805) |
| **Piper Sandler** | Data Engineering Intern 🆕 | Minneapolis, MN | Summer 2027 dates not stated |  |  | ? | 2026-11-19 | [Apply](https://pipersandler.wd501.myworkdayjobs.com/Piper_Sandler_Careers/job/Minneapolis-MN---HQ/XMLNAME-2027-Summer-Internship-Program---Data-Engineering_R-100805) |
| **CME Group** | Quantitative Data & AI Analytics Intern 🆕 | NYC | term dates not stated |  |  | ? | 2026-11-18 | [Apply](https://cmegroup.wd1.myworkdayjobs.com/en-US/cme_careers/job/New-York---300-Vesey-Street/Quantitative-Data---AI-Analytics-Intern---Year-Round_35061) |
| **Federal Reserve** | Data Science Intern 🆕 | Chicago, IL; Minneapolis, MN | Summer 2027 dates not stated |  |  | ? | 2026-11-09 | [Apply](https://rb.wd5.myworkdayjobs.com/en-US/FRS/job/Chicago-IL/Summer-2027-Intern--PhD-Data-Science-or-Computer-Science_R-0000033634) |
| **Marsh McLennan** | Data Science Intern 🆕 | Raleigh, NC +1 | term dates not stated |  |  | ? | 2026-11-18 | [Apply](https://mmc.wd1.myworkdayjobs.com/en-US/careers/job/Raleigh---Sugar-Bush/Data-Science-Intern_R_373306) |
| **Nasdaq** | Data Engineer Intern | Denver, CO | Summer 2027 dates not stated |  |  | ? | 2026-11-24 | [Apply](https://nasdaq.wd1.myworkdayjobs.com/Global_External_Site/job/Denver-18-Street/Data-Engineering-Intern---2027-Summer-Internship_R0027379) |
| **Nasdaq** | Data Engineering Intern | Denver, CO | Summer 2027 dates not stated |  |  | ? | 2026-11-24 | [Apply](https://nasdaq.wd1.myworkdayjobs.com/Global_External_Site/job/Denver-18-Street/Data-Engineering-Intern---2027-Summer-Internship_R0027379) |
| **S&P Global** | Managed Data Services Intern - Ilevel - GP Mds 🆕 | Dallas, TX | Summer 2027 dates not stated |  |  | ? | 2026-11-06 | [Apply](https://spgi.wd5.myworkdayjobs.com/en-US/SPGI_Careers/job/Dallas-TX/Summer-intern--iLevel---GP-MDS_332651-1) |
| **State Street** | Agentic AI Engineer Intern 🆕 | Quincy, MA; Burlington, MA | Summer 2027 dates not stated |  |  | ? | 2026-11-18 | [Apply](https://statestreet.wd1.myworkdayjobs.com/Global/job/Burlington-Massachusetts/Agentic-AI-Engineering--Technology-Intern---Full-time-Internship--Jan---June-2027-_R-801277) |
| **State Street** | Agentic AI Engineering Intern 🆕 | Quincy, MA; Burlington, MA | Summer 2027 dates not stated |  |  | ? | 2026-11-18 | [Apply](https://statestreet.wd1.myworkdayjobs.com/Global/job/Burlington-Massachusetts/Agentic-AI-Engineering--Technology-Intern---Full-time-Internship--Jan---June-2027-_R-801282) |
| **State Street** | AI Engineer Intern | Cambridge, MA | Summer 2027 dates not stated |  |  | ? | 2026-11-18 | [Apply](https://statestreet.wd1.myworkdayjobs.com/Global/job/Cambridge-Massachusetts/AI-Engineering-Intern---Full-time-Internship--Jan---June-2027-_R-801273) |
| **The Hartford** | Intern - Model & AI Risk Management 🆕 | Hartford, CT | term dates not stated |  |  | ? | 2026-12-01 | [Apply](https://thehartford.wd5.myworkdayjobs.com/en-US/careers_external/job/Hartford-CT/Intern--Model---AI-Risk-Management_R2627969) |
| **Travelers** | Data Science Leadership Development Program - DSLDP Intern 🆕 | Hartford, CT +1 | term dates not stated |  |  | ? | 2026-11-30 | [Apply](https://travelers.wd5.myworkdayjobs.com/en-US/external/job/CT---Hartford/Data-Science-Leadership-Development-Program--DSLDP--Intern_R-53886-1) |
| **Travelers** | Data Science Leadership Development Program Intern 🆕 | Hartford, CT; St Paul, MN | term dates not stated |  |  | ? | 2026-11-30 | [Apply](https://travelers.wd5.myworkdayjobs.com/External/job/CT---Hartford/Data-Science-Leadership-Development-Program--DSLDP--Intern_R-53886-1) |
| **Voya** | Summer Student Intern - Risk Analytics and Reporting 🆕 | Atlanta, GA | Summer 2027 dates not stated |  |  | ? | 2026-11-05 | [Apply](https://godirect.wd5.myworkdayjobs.com/voya_jobs/job/Atlanta-GA/Summer-Student---Risk-Analytics-and-Reporting_JR0033364) |
| **BlackRock** | CUNY Sophomore Intern - Technology - Data Analytics & Modeling 🆕 | NYC | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://blackrock.wd1.myworkdayjobs.com/BlackRock_Early_Careers_Program/job/New-York-NY/XMLNAME-2027-CUNY-Sophomore-Internship-Program---Technology---Data-Analytics---Modeling---New-York_R267344) |
| **Calamos** | Data Engineering Intern | Naperville, IL | Summer 2027 dates not stated |  |  |  | 2026-11-21 | [Apply](https://recruiting2.ultipro.com/cal1001cala/JobBoard/46b96419-fba6-4dd0-a5fa-715bdfcf845b/OpportunityDetail?opportunityId=fcc43164-f08a-4252-aa1b-4707337a92d4) |
| **DraftKings** | Data Engineer Intern | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-11-19 | [Apply](https://draftkings.wd1.myworkdayjobs.com/Campus_Career_Portal/job/Boston-MA/Data-Engineer-Intern--Summer-2027-_JR15464) |
| **DraftKings** | Data Engineer Intern - Summer 2027 | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://draftkings.wd1.myworkdayjobs.com/en-US/campus_career_portal/job/Boston-MA/Data-Engineer-Intern--Summer-2027-_JR15464) |
| **Lucid Motors** | AI & Data Intern - Applied AI/Machine Learning | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $53-72/hr | ✓ | ✓ | 2026-11-20 | [Apply](https://lucidmotors.com/careers/search/5290919007?gh_jid=5290919007) |
| **Lucid Motors** | AI/ML Intern - Vehicle Infotainment - Summer 2027 | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $53-72/hr | ✓ | ✓ | 2026-11-21 | [Apply](https://lucidmotors.com/careers/search/5290923007?gh_jid=5290923007) |
| **Lucid Motors** | AI/ML Intern, Vehicle Infotainment | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $53-72/hr | ✓ | ✓ | 2026-11-20 | [Apply](https://lucidmotors.com/careers/search/5290923007?gh_jid=5290923007) |
| **Rivian** | ML AI Motor Controls Algorithm Intern | Champaign, IL | Summer 2027 dates not stated |  |  |  | 2026-11-06 | [Apply](https://us-careers-rivian.icims.com/jobs/35896/login) |
| **Rivian** | UIUC Research Park Intern - ML AI Motor Controls Algorithm | Champaign, IL | term dates not stated | $51/hr | ✓ | ✓ | 2026-11-07 | [Apply](https://us-careers-rivian.icims.com/jobs/35896/job) |
| **Zynga** | Ad Research & Measurement Intern | San Mateo, CA | term dates not stated | $38/hr |  |  | 2026-11-25 | [Apply](https://job-boards.greenhouse.io/zyngaearlycareers/jobs/6266006004) |

_+72 more in the full list._

</details>

<details>
<summary><strong>📈 Finance / Investment / Quant</strong> (13)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Tower Research Capital** | Finance Intern | New York | term dates not stated |  |  | ✓ | 2026-11-10 | [Apply](https://www.tower-research.com/open-positions/?gh_jid=8372658) |
| **Citi** | Markets Analyst Intern - Quantitative Analysis | NYC; New York, NY | Summer 2027 dates not stated | $53/hr | ✓ | ✓ | 2026-11-28 | [Apply](https://citi.wd5.myworkdayjobs.com/2/job/New-York-New-York-United-States/Markets---Quantitative-Analysis--Summer-Analyst---New-York-City---US--2027_25928747) |
| **Goldman Sachs** | Summer Analyst Intern - Multiple Teams | Albany, NY | Summer 2027 dates not stated; 9-week program |  |  | ✓ | 2026-11-18 | [Apply](https://higher.gs.com/roles/189373?type=students) |
| **State Street** | Enterprise Risk Management – Interest Rate Risk Intern 🆕 | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://statestreet.wd1.myworkdayjobs.com/Global/job/Boston-Massachusetts/State-Street-Enterprise-Risk-Management---Interest-Rate-Risk-Internship---Summer-2027_R-801738) |
| **Voya** | Summer Student Intern - Mortgage Derivatives 🆕 | Atlanta, GA | Summer 2027 dates not stated |  |  | ? | 2026-11-09 | [Apply](https://godirect.wd5.myworkdayjobs.com/voya_jobs/job/Atlanta-GA/Summer-Student---Mortgage-Derivatives_JR0033396) |
| **Vanguard** | Investment Management Fintech Strategies Intern 🆕 | Malvern, PA | term dates not stated |  |  | ? | 2026-12-01 | [Apply](https://vanguard.wd5.myworkdayjobs.com/en-US/contractors_restricted/job/Malvern-PA/Investment-Management-Fintech-Strategies--IMFS--Internship_183331) |
| **GCM Grosvenor** | 2027 Credit Summer Intern | Chicago, Illinois, United States | Summer 2027 dates not stated; 10-week program | $34-35/hr |  | ✓ | 2026-11-20 | [Apply](https://job-boards.greenhouse.io/gcmgrosvenor/jobs/8208687003) |
| **GCM Grosvenor** | 2027 Treasury Summer Intern | Chicago, Illinois, United States | Summer 2027 dates not stated | $31-34/hr |  | ✓ | 2026-11-04 | [Apply](https://job-boards.greenhouse.io/gcmgrosvenor/jobs/8004540003) |
| **GCM Grosvenor** | 2027 Valuation Summer Intern | Chicago, Illinois, United States | Summer 2027 dates not stated | $31-34/hr |  | ✓ | 2026-11-03 | [Apply](https://job-boards.greenhouse.io/gcmgrosvenor/jobs/8004539003) |
| **Ramp** | Risk Strategy Intern | New York, NY (HQ) | term dates not stated; 12+ weeks, so a late-July start would run into October | $46/hr | ✓ | ✓ | 2026-11-13 | [Apply](https://jobs.ashbyhq.com/ramp/b87e898f-8d8b-447d-b3d5-9073ccf7d109) |
| **Robinhood** | Capital Markets Intern (Summer 2027) 🆕 | New York, NY | Summer 2027 dates not stated | $33/hr |  | ✓ | 2026-12-01 | [Apply](https://boards.greenhouse.io/robinhood/jobs/8417892?t=gh_src=&gh_jid=8417892) |
| **Robinhood** | Corporate Finance Intern (Summer 2027) | New York, NY | Summer 2027 dates not stated | $33/hr |  |  | 2026-11-13 | [Apply](https://boards.greenhouse.io/robinhood/jobs/8357464?t=gh_src=&gh_jid=8357464) |
| **Robinhood** | Investor Relations Intern (Summer 2027) 🆕 | New York, NY | Summer 2027 dates not stated | $33/hr |  | ✓ | 2026-12-01 | [Apply](https://boards.greenhouse.io/robinhood/jobs/8421891?t=gh_src=&gh_jid=8421891) |

</details>

---

## 🆕 New since last scan

| Company | Role | Track | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|---|
| **Activision Blizzard** | Data Platform Engineering Intern 🆕 | Software | Irvine, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-21 | [Apply](https://xboxgaming.wd1.myworkdayjobs.com/Blizzard_External_Careers/job/Irvine---Blizzard---Blizzard-Way/Blizzard-2027-Summer-Internships---Data-Platform-Engineering_R028358) |
| **Activision Blizzard** | Data Platform Engineering Intern - Data Platform Engineering 🆕 | Software | Irvine, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-16 | [Apply](https://xboxgaming.wd1.myworkdayjobs.com/Blizzard_External_Careers/job/Irvine---Blizzard---Blizzard-Way/Blizzard-2027-Summer-Internships---Data-Platform-Engineering_R028358) |
| **Activision Blizzard** | Game Systems Engineering Intern 🆕 | Software | United States | Summer 2027 dates not stated |  |  | ? | 2026-11-13 | [Apply](https://xboxgaming.wd1.myworkdayjobs.com/External/job/Middleton/Activision-2027-Summer-Internships---Game-Systems-Engineering_R028106) |
| **Activision Blizzard** | Site Reliability Engineering Intern 🆕 | Software | Irvine, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://xboxgaming.wd1.myworkdayjobs.com/Blizzard_External_Careers/job/Irvine---Blizzard---Blizzard-Way/Blizzard-2027-Summer-Internships---Site-Reliability-Engineering_R028427) |
| **NVIDIA** | Business Operations Innovation Intern - Software and Services Operations - 2027 🆕 | Software | Santa Clara, CA | term dates not stated | $62/hr |  | ? | 2026-11-30 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Business-Operations-Innovation-Intern--Software-and-Services-Operations---2027_JR2029794) |
| **NVIDIA** | Developer Relationship Management Intern - NVIDIA DRIVE Automotive - Summer 2027 🆕 | Software | Santa Clara, CA | Summer 2027 dates not stated | $62/hr | ✓ | ✓ | 2026-11-30 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Developer-Relationship-Management-Intern--NVIDIA-DRIVE-Automotive---Summer-2027_JR2029332) |
| **NVIDIA** | Research and Engineering Intern - Agentic Systems Intelligence 🆕 | Software | Austin, TX; Redmond, WA +1 | Summer 2027 dates not stated |  |  | ? | 2026-11-05 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Research-and-Engineering-Intern--Agentic-Systems-Intelligence---Summer-2027_JR2028260) |
| **Samsung** | 5G Network Intelligence and Automation Intern 🆕 | Software | Plano, TX | term dates not stated |  |  | ? | 2026-11-10 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/6555-Excellence-Way-Plano-TX-USA/XMLNAME-5G-Network-Intelligence-and-Automation-Intern_R121959) |
| **Samsung** | 5G vRAN Automation Intern 🆕 | Software | Plano, TX | term dates not stated |  |  | ? | 2026-11-23 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/6555-Excellence-Way-Plano-TX-USA/XMLNAME-5G-vRAN-Automation-Intern_R122025) |
| **Tesla** | Manufacturing Test and Engineering Software Intern - Manufacturing Test Engineering - Software 🆕 | Software | Palo Alto, CA; Houston, TX +4 | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://www.tesla.com/careers/search/job/291706) |
| **TikTok** | Software Engineer Intern, CIS 🆕 | Software | San Jose, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $45/hr | ✓ | ✓ | 2026-12-01 | [Apply](https://joinbytedance.com/search/7713877957139810613) |
| **DataRobot** | Software Design Engineer Intern 🆕 | Software | Boston, MA; Seattle, WA +3 | term dates not stated |  |  | ? | 2026-11-06 | [Apply](https://datarobot.wd1.myworkdayjobs.com/en-US/DataRobot_External_Careers/job/Boston-Massachusetts-US/Software-Design-Engineer-Intern_R-102764) |
| **Shield AI** | Perception Software Engineering Intern - Hardware Test - Software Engineering 🆕 | Software | Seattle, WA | Summer 2027 dates not stated | $35-75/hr | ✓ | ✓ | 2026-11-06 | [Apply](https://jobs.ashbyhq.com/shield/35c4e10c-ec77-46dd-b587-e847c9618a29/application?embed=true) |
| **Verition** | Technology Intern 🆕 | Software | Chicago, CT | Summer 2027 dates not stated; 10-week program | $72-96/hr | ✓ | ✓ | 2026-12-02 | [Apply](https://job-boards.greenhouse.io/veritiongroupllcinternships/jobs/5260449007) |
| **Baird** | Quality Assurance Automation Engineer Intern 🆕 | Software | Milwaukee, WI | Summer 2027 dates not stated |  |  | ? | 2026-11-03 | [Apply](https://baird.wd1.myworkdayjobs.com/careers/job/WI-Milwaukee/Internship---Quality-Assurance-Automation-Engineer--Year-Round-_R20261143-1) |
| **Cboe** | DevOps Intern 🆕 | Software | Overland Park, KS | Summer 2027 dates not stated |  |  | ? | 2026-11-12 | [Apply](https://cboe.wd1.myworkdayjobs.com/external_career_cboe/job/Overland-Park-OPX/Trade-Desk-Intern_R-4659) |
| **CME Group** | Cyber Defense Monitoring Intern 🆕 | Software | Chicago, IL | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://cmegroup.wd1.myworkdayjobs.com/cme_careers/job/Chicago---20-S-Wacker/Cyber-Defense-Monitoring-Internship---Summer-2027_35072) |
| **Lucid Motors** | Intern, IT Infrastructure, Summer 2027 🆕 | Software | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $41-57/hr | ✓ | ✓ | 2026-12-01 | [Apply](https://lucidmotors.com/careers/search/5290758007?gh_jid=5290758007) |
| **Lucid Motors** | IT Infrastructure Intern 🆕 | Software | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $41-57/hr | ✓ | ✓ | 2026-12-01 | [Apply](https://lucidmotors.com/careers/search/5290758007?gh_jid=5290758007) |
| **Analog Devices** | Robot Learning Engineer Intern 🆕 | Software | San Jose, CA; United States | term dates not stated |  |  | ? | 2026-11-23 | [Apply](https://analogdevices.wd1.myworkdayjobs.com/External/job/US-CA-San-Jose-Rio-Robles/Robot-Learning-Engineer-Intern_R269543) |
| **ASML** | Operational Efficiency Engineer Intern 🆕 | Software | San Diego, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://asml.wd3.myworkdayjobs.com/asmlext1/job/San-Diego-CA-USA/Internship-Operational-Efficiency-Engineer_J-00358669) |
| **ASML** | Virtual Training Simulation Engineering Intern - Virtual Training Development 🆕 | Software | San Diego, CA | term dates not stated |  |  | ? | 2026-12-01 | [Apply](https://asml.wd3.myworkdayjobs.com/asmlext1/job/San-Diego-CA-USA/Internship---Virtual-Training-Development_J-00359208) |
| **Cadence** | Software Engineer Intern - Circuit Simulation 🆕 | Software | Austin, TX | term dates not stated |  |  | ? | 2026-11-23 | [Apply](https://cadence.wd1.myworkdayjobs.com/Univ_Careers/job/AUSTIN/Software-Engineering-Intern---Circuit-Simulation_R57251) |
| **Cadence** | Software Engineering Intern - Circuit Simulation 🆕 | Software | Austin, TX | term dates not stated |  |  | ? | 2026-11-23 | [Apply](https://cadence.wd1.myworkdayjobs.com/en-US/external_careers/job/AUSTIN/Software-Engineering-Intern---Circuit-Simulation_R57251-1) |
| **KLA** | Software Quality Engineering Intern 🆕 | Software | Milpitas, CA | term dates not stated |  |  | ? | 2026-11-30 | [Apply](https://kla.wd1.myworkdayjobs.com/en-US/search/job/Milpitas-CA/Software-Quality-Engineering-Intern_2642233-2) |
| **Proofpoint** | Software Engineer Intern 🆕 | Software | Pittsburgh, PA | term dates not stated |  | ✓ |  | 2026-12-01 | [Apply](https://proofpoint.wd5.myworkdayjobs.com/proofpointcareers/job/Pittsburgh-PA/Software-Engineer-Intern_R15069) |
| **Proofpoint** | Software Engineer Intern - Agentic Security 🆕 | Software | Sunnyvale, CA | term dates not stated |  |  | ? | 2026-12-01 | [Apply](https://proofpoint.wd5.myworkdayjobs.com/proofpointcareers/job/Sunnyvale-CA/Software-Engineering-Intern--Agentic-Security_R15072) |
| **Proofpoint** | Software Engineering Intern, Agentic Security 🆕 | Software | Sunnyvale, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://proofpoint.wd5.myworkdayjobs.com/proofpointcareers/job/Sunnyvale-CA/Software-Engineering-Intern--Agentic-Security_R15072) |
| **T-Mobile** | AI Platform Engineering Intern 🆕 | Software | Atlanta, GA; Frisco, TX | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://tmobile.wd1.myworkdayjobs.com/external/job/Atlanta-Georgia/Summer-2027-AI-Platform-Engineering-Internship_REQ383829) |
| **T-Mobile** | Summer 2027 AI Platform Engineering Internship 🆕 | Software | Atlanta, GA +1 | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://tmobile.wd1.myworkdayjobs.com/en-US/external/job/Atlanta-Georgia/Summer-2027-AI-Platform-Engineering-Internship_REQ383829) |
| **Trimble** | AI Software Developer Engineer in Test Intern 🆕 | Software | Lake Oswego, OR | Summer 2027 dates not stated |  |  | ? | 2026-11-24 | [Apply](https://trimble.wd1.myworkdayjobs.com/trimblecareers/job/US---OR-Lake-Oswego/AI-Software-Developer-Engineer-in-Test-Intern_R58210) |
| **CACI** | Digital Signal Processing Intern 🆕 | Software | Sterling, VA | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://caci.wd1.myworkdayjobs.com/External/job/Sterling-VA-US/Digital-Signal-Processing-Intern---Summer-2027_335610) |
| **Caterpillar** | Information Technology Intern 🆕 | Software | Nashville, TN | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://cat.wd5.myworkdayjobs.com/caterpillarcareers/job/Nashville-Tennessee/XMLNAME-2027-Summer-Intern---Information-Technology_R0000387802) |
| **Centene** | Undergraduate Firewall Security Engineer Intern 🆕 | Software | Remote; United States | Summer 2027 dates not stated |  |  | ✓ | 2026-12-01 | [Apply](https://centene.wd5.myworkdayjobs.com/Centene_External/job/Remote-MO/XMLNAME-2027-Firewall-Security-Engineer-Intern--Undergraduate-_1667745-1) |
| **Centene** | Undergraduate Security Engineering Intern, AI & Automation 🆕 | Software | Remote; United States | Summer 2027 dates not stated |  |  | ✓ | 2026-12-01 | [Apply](https://centene.wd5.myworkdayjobs.com/Centene_External/job/Remote-MO/XMLNAME-2027-Security-Engineering-Intern---AI---Automation--Undergraduate-_1667743) |
| **Centene** | Undergraduate Software Engineer Intern 🆕 | Software | Remote; United States | Summer 2027 dates not stated |  |  | ✓ | 2026-12-01 | [Apply](https://centene.wd5.myworkdayjobs.com/Centene_External/job/Remote-MO/XMLNAME-2027-Software-Engineer-Intern--Undergraduate-_1667716-1) |
| **Elevance Health** | Innovation Intern 🆕 | Software | Indianapolis, IN | Summer 2027 dates not stated |  |  | ? | 2026-11-19 | [Apply](https://elevancehealth.wd1.myworkdayjobs.com/ELV-ET/job/IN-INDIANAPOLIS-220-VIRGINIA-AVE/Innovation-Intern--Summer-2027_JR210979) |
| **Genentech** | 2027 Summer Intern - Software Engineer - Robotics - Lab Automation 🆕 | Software | South San Francisco, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-23 | [Apply](https://roche.wd3.myworkdayjobs.com/en-US/rog-a2o-gene/job/South-San-Francisco/XMLNAME-2027-Summer-Intern---Software-Engineer--Robotics----Lab-Automation_202611-129832) |
| **Genentech** | Software Engineer Intern - Robotics - Lab Automation 🆕 | Software | South SF; South San Francisco, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-24 | [Apply](https://roche.wd3.myworkdayjobs.com/ROG-A2O-GENE/job/South-San-Francisco/XMLNAME-2027-Summer-Intern---Software-Engineer--Robotics----Lab-Automation_202611-129832) |
| **General Motors** | 2027 Summer Intern - Software Verification Engineer - AV/AI Platform 🆕 | Software | Warren, MI | Summer 2027 dates not stated |  |  | ? | 2026-11-24 | [Apply](https://generalmotors.wd5.myworkdayjobs.com/en-US/careers_gm/job/Warren-Michigan-United-States-of-America/XMLNAME-2027-Summer-Intern---Software-Verification-Engineer--AV-AI-Platform_JR-202621697) |
| **General Motors** | Software Verification Engineer Intern, AV/AI Platform 🆕 | Software | Warren, MI | Summer 2027 dates not stated |  |  | ? | 2026-11-24 | [Apply](https://generalmotors.wd5.myworkdayjobs.com/Careers_GM/job/Warren-Michigan-United-States-of-America/XMLNAME-2027-Summer-Intern---Software-Verification-Engineer--AV-AI-Platform_JR-202621697) |
| **Leidos** | Aviation Software Engineer Intern 🆕 | Software | Huntsville, AL | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://leidos.wd5.myworkdayjobs.com/External/job/Huntsville-AL/Aviation-Software-Engineer-Intern_R-00197802-1) |
| **Leidos** | Cybersecurity Intern 🆕 | Software | Fort Belvoir, VA | Summer 2027 dates not stated |  |  | ? | 2026-11-17 | [Apply](https://leidos.wd5.myworkdayjobs.com/en-US/External/job/Fort-Belvoir-VA/Cybersecurity-Intern_R-00197087) |
| **Leidos** | Software Developer Intern 🆕 | Software | Fort Belvoir, VA | term dates not stated |  |  | ? | 2026-11-19 | [Apply](https://leidos.wd5.myworkdayjobs.com/External/job/Fort-Belvoir-VA/Software-Developer-Intern_R-00197399-1) |
| **Leidos** | Software Engineering & AI Intern 🆕 | Software | Remote in USA; Shiloh, IL +2 | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://leidos.wd5.myworkdayjobs.com/External/job/6314-RemoteTeleworker-US/Software-Engineering---AI-Intern_R-00196220) |
| **McKesson** | CMM Technology Intern 🆕 | Software | Columbus, OH | Summer 2027 dates not stated |  |  | ? | 2026-11-17 | [Apply](https://mckesson.wd3.myworkdayjobs.com/sourcer_on_req/job/USA-OH-Columbus/CMM-Technology-Intern---Summer-2027_JR0157549) |
| **RTX** | Software Engineering Co-op - Summer /Fall 2027 🆕 | Software | Cedar Rapids, IA | posting mentions "Summer /Fall" |  |  | ? | 2026-12-01 | [Apply](https://globalhr.wd5.myworkdayjobs.com/en-US/rec_rtx_ext_gateway/job/US-IA-CEDAR-RAPIDS-131--5450-C-Ave-NE--BLDG-131/Software-Engineering-Co-op--Summer--Fall-2027-_01879739) |
| **Walmart** | Summer 2027 Intern:: Software Engineer II 🆕 | Software | USA | Summer 2027 dates not stated; 11-week program | $21-40/hr | ✓ | ✓ | 2026-11-30 | [Apply](https://walmart.wd504.myworkdayjobs.com/en-US/walmartexternal/job/USA-ISD-Office---DGTC-AR-BENTONVILLE-Home-Office/Summer-2027-Intern---Software-Engineer-II_R-2630029-1) |
| **Adobe** | Product Manager Intern - Adobe.com - AI Acquisition Growth 🆕 | Product | SF; San Jose, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://adobe.wd5.myworkdayjobs.com/external_experienced/job/San-Jose/XMLNAME-2027-Intern---Product-Manager--Adobecom--AI-Acquisition-Growth-_R173408) |
| **State Street** | Data Engineering & Product Intern 🆕 | Product | Boston, MA; Quincy, MA | Summer 2027 dates not stated |  |  | ? | 2026-11-18 | [Apply](https://statestreet.wd1.myworkdayjobs.com/Global/job/Boston-Massachusetts/Data-Engineering---Product--Technology-Intern---Full-time-Internship--Jan---June-2027-_R-801274) |
| **Zebra Technologies** | 2027 Summer Internship - US - Gen AI - Product Management 🆕 | Product | Holtsville, NY +1 | Summer 2027 dates not stated | $45/hr |  | ✓ | 2026-11-30 | [Apply](https://zebra.wd501.myworkdayjobs.com/en-US/zebra_careers/job/Holtsville-New-York/XMLNAME-2027-Summer-Internship--US----Gen-AI--Product-Management_JR103655) |
| **Zebra Technologies** | Product Management Intern - Gen AI 🆕 | Product | Holtsville, NY | Summer 2027 dates not stated | $45/hr |  | ✓ | 2026-11-30 | [Apply](https://zebra.wd501.myworkdayjobs.com/Zebra_careers/job/Holtsville-New-York/XMLNAME-2027-Summer-Internship--US----Gen-AI--Product-Management_JR103655) |
| **CVS Health** | Store Brands Corporate Internship 🆕 | Product | Woonsocket, RI | Summer 2027 dates not stated |  |  | ? | 2026-11-18 | [Apply](https://cvshealth.wd1.myworkdayjobs.com/CVS_Health_Careers/job/RI---Woonsocket/Store-Brands-Corporate-Internship---Summer-2027_R1106847) |
| **Philips** | Upstream Product Management Intern 🆕 | Product | Bedford, MA | Summer 2027 dates not stated |  |  | ? | 2026-11-15 | [Apply](https://philips.wd3.myworkdayjobs.com/jobs-and-careers/job/Bedford-Massachusetts-United-States/Intern---Upstream-Product-Management--MBA---PhD----Bedford--MA---Summer-2027_593145) |
| **Cisco** | Data Engineer I - Intern - United States 🆕 | Data | North Carolina, USA | term dates not stated |  |  | ? | 2026-11-30 | [Apply](https://cisco.wd5.myworkdayjobs.com/en-US/cisco_careers/job/RTP-North-Carolina-US/Data-Engineer-I--Intern----United-States_2030131) |
| **NVIDIA** | AI and Quant Devtech Engineering Intern 🆕 | Data | Canada; Santa Clara, CA +1 | Summer 2027 dates not stated |  |  | ? | 2026-11-25 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/AI-and-Quant-DevTech-Engineering-Intern---Summer-2027_JR2030517) |
| **NVIDIA** | AI and Quant DevTech Engineering Intern - Summer 2027 🆕 | Data | Santa Clara, CA | Summer 2027 dates not stated | $62/hr |  | ? | 2026-11-24 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/AI-and-Quant-DevTech-Engineering-Intern---Summer-2027_JR2030517) |
| **Samsung** | AI Storage Systems Engineering Intern 🆕 | Data | San Jose, CA | Summer 2027 dates not stated | $28-68/hr | ✓ | ✓ | 2026-12-02 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8221383003) |
| **Samsung** | Intern - AI Storage Systems Engineering 🆕 | Data | San Jose, CA | term dates not stated | $28-68/hr | ✓ | ✓ | 2026-12-02 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8221383003) |
| **Baird** | Automation & AI Solutions Intern 🆕 | Data | Milwaukee, WI | Summer 2027 dates not stated |  |  | ? | 2026-11-04 | [Apply](https://baird.wd1.myworkdayjobs.com/careers/job/WI-Milwaukee/Internship---Automation---AI-Solutions--Milwaukee--WI-_R20261262-1) |
| **Baird** | IT Data & Analytics Intern 🆕 | Data | Madison, WI; Milwaukee, WI +2 | Summer 2027 dates not stated |  |  | ? | 2026-11-06 | [Apply](https://baird.wd1.myworkdayjobs.com/careers/job/WI-Milwaukee/Internship---IT-Data---Analytics--Year-Round-_R20261012-1) |
| **Piper Sandler** | 2027 Summer Internship Program - Data Engineering 🆕 | Data | Minneapolis, MN | Summer 2027 dates not stated |  |  | ? | 2026-11-19 | [Apply](https://pipersandler.wd501.myworkdayjobs.com/en-US/piper_sandler_careers/job/Minneapolis-MN---HQ/XMLNAME-2027-Summer-Internship-Program---Data-Engineering_R-100805) |
| **Piper Sandler** | Data Engineering Intern 🆕 | Data | Minneapolis, MN | Summer 2027 dates not stated |  |  | ? | 2026-11-19 | [Apply](https://pipersandler.wd501.myworkdayjobs.com/Piper_Sandler_Careers/job/Minneapolis-MN---HQ/XMLNAME-2027-Summer-Internship-Program---Data-Engineering_R-100805) |
| **CME Group** | Quantitative Data & AI Analytics Intern 🆕 | Data | NYC | term dates not stated |  |  | ? | 2026-11-18 | [Apply](https://cmegroup.wd1.myworkdayjobs.com/en-US/cme_careers/job/New-York---300-Vesey-Street/Quantitative-Data---AI-Analytics-Intern---Year-Round_35061) |
| **Federal Reserve** | Data Science Intern 🆕 | Data | Chicago, IL; Minneapolis, MN | Summer 2027 dates not stated |  |  | ? | 2026-11-09 | [Apply](https://rb.wd5.myworkdayjobs.com/en-US/FRS/job/Chicago-IL/Summer-2027-Intern--PhD-Data-Science-or-Computer-Science_R-0000033634) |
| **Marsh McLennan** | Data Science Intern 🆕 | Data | Raleigh, NC +1 | term dates not stated |  |  | ? | 2026-11-18 | [Apply](https://mmc.wd1.myworkdayjobs.com/en-US/careers/job/Raleigh---Sugar-Bush/Data-Science-Intern_R_373306) |
| **S&P Global** | Managed Data Services Intern - Ilevel - GP Mds 🆕 | Data | Dallas, TX | Summer 2027 dates not stated |  |  | ? | 2026-11-06 | [Apply](https://spgi.wd5.myworkdayjobs.com/en-US/SPGI_Careers/job/Dallas-TX/Summer-intern--iLevel---GP-MDS_332651-1) |
| **State Street** | Agentic AI Engineer Intern 🆕 | Data | Quincy, MA; Burlington, MA | Summer 2027 dates not stated |  |  | ? | 2026-11-18 | [Apply](https://statestreet.wd1.myworkdayjobs.com/Global/job/Burlington-Massachusetts/Agentic-AI-Engineering--Technology-Intern---Full-time-Internship--Jan---June-2027-_R-801277) |
| **State Street** | Agentic AI Engineering Intern 🆕 | Data | Quincy, MA; Burlington, MA | Summer 2027 dates not stated |  |  | ? | 2026-11-18 | [Apply](https://statestreet.wd1.myworkdayjobs.com/Global/job/Burlington-Massachusetts/Agentic-AI-Engineering--Technology-Intern---Full-time-Internship--Jan---June-2027-_R-801282) |
| **The Hartford** | Intern - Model & AI Risk Management 🆕 | Data | Hartford, CT | term dates not stated |  |  | ? | 2026-12-01 | [Apply](https://thehartford.wd5.myworkdayjobs.com/en-US/careers_external/job/Hartford-CT/Intern--Model---AI-Risk-Management_R2627969) |
| **Travelers** | Data Science Leadership Development Program - DSLDP Intern 🆕 | Data | Hartford, CT +1 | term dates not stated |  |  | ? | 2026-11-30 | [Apply](https://travelers.wd5.myworkdayjobs.com/en-US/external/job/CT---Hartford/Data-Science-Leadership-Development-Program--DSLDP--Intern_R-53886-1) |
| **Travelers** | Data Science Leadership Development Program Intern 🆕 | Data | Hartford, CT; St Paul, MN | term dates not stated |  |  | ? | 2026-11-30 | [Apply](https://travelers.wd5.myworkdayjobs.com/External/job/CT---Hartford/Data-Science-Leadership-Development-Program--DSLDP--Intern_R-53886-1) |
| **Voya** | Summer Student Intern - Risk Analytics and Reporting 🆕 | Data | Atlanta, GA | Summer 2027 dates not stated |  |  | ? | 2026-11-05 | [Apply](https://godirect.wd5.myworkdayjobs.com/voya_jobs/job/Atlanta-GA/Summer-Student---Risk-Analytics-and-Reporting_JR0033364) |
| **BlackRock** | CUNY Sophomore Intern - Technology - Data Analytics & Modeling 🆕 | Data | NYC | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://blackrock.wd1.myworkdayjobs.com/BlackRock_Early_Careers_Program/job/New-York-NY/XMLNAME-2027-CUNY-Sophomore-Internship-Program---Technology---Data-Analytics---Modeling---New-York_R267344) |
| **ASML** | AI & Computational Science Intern 🆕 | Data | San Diego, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://asml.wd3.myworkdayjobs.com/asmlext1/job/San-Diego-CA-USA/Internship--AI---Computational-Science--Virtual-Source_J-00359008) |
| **ASML** | Data Analyst Intern 🆕 | Data | San Jose, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-24 | [Apply](https://asml.wd3.myworkdayjobs.com/asmlext1/job/San-Jose-CA-USA/Internship---Data-Analyst_J-00355833) |
| **ASML** | Data Scientist Intern 🆕 | Data | Wilton, CT | Summer 2027 dates not stated |  |  | ? | 2026-11-13 | [Apply](https://asml.wd3.myworkdayjobs.com/asmlext1/job/Wilton-CT-USA/Internship---Data-Scientist_J-00356462) |
| **ASML** | Internship - Data Analyst 🆕 | Data | San Jose, CA | term dates not stated |  |  | ? | 2026-11-23 | [Apply](https://asml.wd3.myworkdayjobs.com/en-US/asmlext1/job/San-Jose-CA-USA/Internship---Data-Analyst_J-00355833) |
| **ASML** | Internship: AI & Computational Science- Virtual Source 🆕 | Data | San Diego, CA | term dates not stated |  |  | ? | 2026-11-30 | [Apply](https://asml.wd3.myworkdayjobs.com/en-US/asmlext1/job/San-Diego-CA-USA/Internship--AI---Computational-Science--Virtual-Source_J-00359008) |
| **Hewlett Packard Enterprise** | AI Enablement Intern 🆕 | Data | Milpitas, CA | term dates not stated |  |  | ? | 2026-11-17 | [Apply](https://hpe.wd5.myworkdayjobs.com/jobsathpe/job/Milpitas-California-United-States-of-America/HPE-Labs---AI-Enablement-Intern_1217939) |
| **Hewlett Packard Enterprise** | HPE Labs - AI Enablement Intern 🆕 | Data | Milpitas, CA | term dates not stated |  |  | ? | 2026-11-17 | [Apply](https://hpe.wd5.myworkdayjobs.com/en-US/jobsathpe/job/Milpitas-California-United-States-of-America/HPE-Labs---AI-Enablement-Intern_1217939) |
| **Hewlett Packard Enterprise** | HPE Labs - Business Analyst Intern - AI and Data Science 🆕 | Data | Milpitas, CA +1 | term dates not stated |  |  | ? | 2026-11-19 | [Apply](https://hpe.wd5.myworkdayjobs.com/en-US/jobsathpe/job/Milpitas-California-United-States-of-America/HPE-Labs---Business-Analyst-Intern---AI-and-Data-Science_1217924) |
| **Motorola Solutions** | SOC Analyst Intern 🆕 | Data | San Antonio, TX | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://motorolasolutions.wd5.myworkdayjobs.com/Careers/job/San-Antonio-TX/SOC-Analyst-Intern--2027-Internship-Program-_R70855) |
| **SurveyMonkey** | Data Science Intern - Enterprise Reporting & Analytics 🆕 | Data | Niskayuna, NY | Summer 2027 dates not stated |  |  | ? | 2026-11-03 | [Apply](https://momentive.wd1.myworkdayjobs.com/MC/job/US-NY-Niskayuna/Summer-2027-Intern---Enterprise-Reporting---Analytics---Data-Science_R9807-1) |
| **TransUnion** | Data Analyst Intern 🆕 | Data | Chicago, IL | Summer 2027 dates not stated |  |  | ? | 2026-11-16 | [Apply](https://transunion.wd5.myworkdayjobs.com/en-US/TransUnion/job/Chicago-Illinois/Data-Analysis-Internship---Summer-2027_19042654) |
| **TransUnion** | Data Science & Analytics Intern 🆕 | Data | Chicago, IL | Summer 2027 dates not stated |  |  | ? | 2026-11-20 | [Apply](https://transunion.wd5.myworkdayjobs.com/TransUnion/job/Chicago-Illinois/Data-Science---Analytics-Internship---Summer-2027_19043450) |
| **TransUnion** | Data Science & Analytics Internship - Summer 2027 🆕 | Data | Chicago, IL | Summer 2027 dates not stated |  |  | ? | 2026-11-19 | [Apply](https://transunion.wd5.myworkdayjobs.com/en-US/transunion/job/Chicago-Illinois/Data-Science---Analytics-Internship---Summer-2027_19043450) |
| **TransUnion** | Data Science and Analytics Intern 🆕 | Data | Chicago, IL | Summer 2027 dates not stated |  |  | ? | 2026-11-19 | [Apply](https://transunion.wd5.myworkdayjobs.com/en-US/TransUnion/job/Chicago-Illinois/Data-Science---Analytics-Internship---Summer-2027_19043450) |
| **Trimble** | AI Automation Intern 🆕 | Data | Dayton, OH; Westminster, CO +1 | term dates not stated |  |  | ? | 2026-11-06 | [Apply](https://trimble.wd1.myworkdayjobs.com/en-US/TrimbleCareers/job/US---OH-Dayton/AI-Automation-Intern_R58148) |
| **AstraZeneca** | Network Planning & Data Analytics Intern 🆕 | Data | Tarzana, LA; USA | Summer 2027 dates not stated |  |  | ? | 2026-11-09 | [Apply](https://astrazeneca.wd3.myworkdayjobs.com/en-US/Careers/job/US--Tarzana--CA/Network-Planning---Data-Analytics-Intern_R-263845) |
| **Centene** | Data Analyst Intern 🆕 | Data | Missouri | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://centene.wd5.myworkdayjobs.com/Centene_External/job/Remote-MO/Undergraduate-Summer-Intern_1667793-1) |
| **Centene** | Undergraduate AI Security & Security Architecture Intern 🆕 | Data | Remote; United States | Summer 2027 dates not stated |  |  | ✓ | 2026-12-01 | [Apply](https://centene.wd5.myworkdayjobs.com/Centene_External/job/Remote-MO/AI-Security---Security-Architecture-Intern_1667750-1) |
| **Centene** | Undergraduate Data Analyst Intern 🆕 | Data | Remote; United States | Summer 2027 dates not stated |  |  | ✓ | 2026-12-01 | [Apply](https://centene.wd5.myworkdayjobs.com/Centene_External/job/Remote-MO/Undergraduate-Summer-Intern_1667793-1) |
| **GE** | Enterprise Optimization Intern 🆕 | Data | Niskayuna, NY | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://geaerospace.wd5.myworkdayjobs.com/ge_externalsite/job/Niskayuna/GE-Aerospace-Research---2027-Internship--Enterprise-Optimization_R5044005-1) |
| **Genentech** | 2027 Summer Intern - AI for Drug Discovery - AIDD 🆕 | Data | New York City, NY | Summer 2027 dates not stated |  |  | ? | 2026-11-19 | [Apply](https://roche.wd3.myworkdayjobs.com/en-US/rog-a2o-gene/job/New-York-City/XMLNAME-2027-Summer-Intern---AI-for-Drug-Discovery--AIDD-_202611-129550-1) |
| **Genentech** | AI for Drug Discovery Intern - AI for Drug Discovery - AIDD 🆕 | Data | NYC | Summer 2027 dates not stated |  |  | ? | 2026-11-19 | [Apply](https://roche.wd3.myworkdayjobs.com/ROG-A2O-GENE/job/New-York-City/XMLNAME-2027-Summer-Intern---AI-for-Drug-Discovery--AIDD-_202611-129550-1) |
| **Genentech** | Service Data and Analytics Intern 🆕 | Data | Indianapolis, IN | Summer 2027 dates not stated |  |  | ? | 2026-11-23 | [Apply](https://roche.wd3.myworkdayjobs.com/roche-ext/job/Indianapolis/XMLNAME-2027-Summer-Intern---Service-Data-and-Analytics_202611-129686) |
| **General Dynamics** | AI/ML Business Intelligence Development Intern 🆕 | Data | Bossier City, LA | Summer 2027 dates not stated |  |  | ? | 2026-11-10 | [Apply](https://gdit.wd5.myworkdayjobs.com/gdit_earlytalent/job/USA-LA-Bossier-City/GDIT-Summer-Internship-Program---Summer-2027-AI-ML-Business-Intelligence-Development-Internship_RQ228935) |
| **General Dynamics** | AI/ML Data Science and Engineering Intern 🆕 | Data | Bossier City, LA | Summer 2027 dates not stated |  |  | ? | 2026-11-05 | [Apply](https://gdit.wd5.myworkdayjobs.com/gdit_earlytalent/job/USA-LA-Bossier-City/GDIT-Summer-Internship-Program---Summer-2027-AI-ML-Data-Science-and-Engineering-Internship_RQ228936) |
| **Intuitive Surgical** | Data Science & Analytics Engineering Intern 🆕 | Data | Sunnyvale, CA | term dates not stated |  | ✓ | ✓ | 2026-12-02 | [Apply](https://jobs.smartrecruiters.com/Intuitive/744000164668224) |
| **John Deere** | Part-Time Student Intern, Data Science and Analytics 🆕 | Data | Urbandale, IA; Austin, TX | Summer 2027 dates not stated | $15-40/hr | ✓ | ✓ | 2026-12-02 | [Apply](https://johndeere.eightfold.ai/careers/job/137481983166) |
| **Nike** | Computational Materials Innovation Intern - Apparel - Innovation 🆕 | Data | Beaverton, OR | term dates not stated |  |  | ? | 2026-11-18 | [Apply](https://nike.wd1.myworkdayjobs.com/nke/job/Beaverton-Oregon/NIKE-Inc-Nike-Computational-Materials-Innovation--Apparel--Innovation--Graduate-Internship_R-97647) |
| **Regeneron** | Environment Intern - Health & Safety Training & Analytics 🆕 | Data | Tarrytown, NY | Summer 2027 dates not stated |  |  | ? | 2026-11-16 | [Apply](https://regeneron.wd1.myworkdayjobs.com/en-US/Careers/job/TARRYTOWN/XMLNAME-2027-Summer-Intern-Environment--Health---Safety-Training---Analytics_R53151-2) |
| **Regeneron** | Workplace Strategy & Planning Analytics Intern 🆕 | Data | Tarrytown, NY | Summer 2027 dates not stated |  |  | ? | 2026-11-16 | [Apply](https://regeneron.wd1.myworkdayjobs.com/en-US/Careers/job/TARRYTOWN/XMLNAME-2027-Summer-Intern-Workplace-Strategy---Planning-Analytics_R53154-1) |
| **Roche** | Computational Science Intern 🆕 | Data | Santa Clara, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://roche.wd3.myworkdayjobs.com/roche-ext/job/Santa-Clara/XMLNAME-2027-Summer-Intern---Computational-Science_202611-130266) |
| **Roche** | Service Data and Analytics Intern 🆕 | Data | Indianapolis, IN | Summer 2027 dates not stated |  |  | ? | 2026-11-23 | [Apply](https://roche.wd3.myworkdayjobs.com/roche-ext/job/Indianapolis/XMLNAME-2027-Summer-Intern---Service-Data-and-Analytics_202611-129686) |
| **Sanofi** | Smart Factory Intern 🆕 | Data | Swiftwater, PA | Summer 2027 dates not stated; 8-week program | $27-40/hr |  | ✓ | 2026-12-01 | [Apply](https://sanofi.wd3.myworkdayjobs.com/SanofiCareers/job/Swiftwater-PA/XMLNAME-2027-Summer-Intern-Smart-Factory-Swiftwater-PA_R2866242) |
| **State Street** | Enterprise Risk Management – Interest Rate Risk Intern 🆕 | Finance | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://statestreet.wd1.myworkdayjobs.com/Global/job/Boston-Massachusetts/State-Street-Enterprise-Risk-Management---Interest-Rate-Risk-Internship---Summer-2027_R-801738) |
| **Voya** | Summer Student Intern - Mortgage Derivatives 🆕 | Finance | Atlanta, GA | Summer 2027 dates not stated |  |  | ? | 2026-11-09 | [Apply](https://godirect.wd5.myworkdayjobs.com/voya_jobs/job/Atlanta-GA/Summer-Student---Mortgage-Derivatives_JR0033396) |
| **Vanguard** | Investment Management Fintech Strategies Intern 🆕 | Finance | Malvern, PA | term dates not stated |  |  | ? | 2026-12-01 | [Apply](https://vanguard.wd5.myworkdayjobs.com/en-US/contractors_restricted/job/Malvern-PA/Investment-Management-Fintech-Strategies--IMFS--Internship_183331) |
| **Robinhood** | Capital Markets Intern (Summer 2027) 🆕 | Finance | New York, NY | Summer 2027 dates not stated | $33/hr |  | ✓ | 2026-12-01 | [Apply](https://boards.greenhouse.io/robinhood/jobs/8417892?t=gh_src=&gh_jid=8417892) |
| **Robinhood** | Investor Relations Intern (Summer 2027) 🆕 | Finance | New York, NY | Summer 2027 dates not stated | $33/hr |  | ✓ | 2026-12-01 | [Apply](https://boards.greenhouse.io/robinhood/jobs/8421891?t=gh_src=&gh_jid=8421891) |


<details>
<summary>121 roles no longer found this scan</summary>

- TikTok — Machine Learning Engineer Intern, Recommendation (ask; first seen 2026-11-03)
- TikTok — Machine Learning Engineer Intern - Search Quality (ask; first seen 2026-11-03)
- TikTok — Research Engineer Intern - Monetization Technology - Business Integrity (ask; first seen 2026-11-03)
- TikTok — Research Scientist Intern - Monetization Technology - Business Integrity (ask; first seen 2026-11-03)
- TikTok — Machine Learning Engineer Intern - Ads Signal & Measurement (ask; first seen 2026-11-03)
- TikTok — Machine Learning Engineer Intern - Performance Monetization (ask; first seen 2026-11-03)
- TikTok — Machine Learning Engineer Intern - Search Ads (ask; first seen 2026-11-03)
- TikTok — Data Scientist Intern - VOD Data (ask; first seen 2026-11-03)
- TikTok — Backend Software Engineer Intern - Creation Platform (ask; first seen 2026-11-03)
- TikTok — Software Engineer Intern - Media Engine (ask; first seen 2026-11-03)
- TikTok — Software Engineer Intern - Foundation Platform (ask; first seen 2026-11-03)
- TikTok — Fullstack Software Engineer Intern, Global E-Commerce (ask; first seen 2026-11-03)
- TikTok — Frontend Engineer Intern - Ads Interface (ask; first seen 2026-11-03)
- TikTok — Data Engineer Intern - Monetization Data (ask; first seen 2026-11-03)
- TikTok — Software Engineer Intern - Global E-commerce-Search (ask; first seen 2026-11-03)
- TikTok — Self-Built Engineer Intern - CDN Platform (ask; first seen 2026-11-03)
- TikTok — Software Engineer Intern - Global Payment Infra and SRE (ask; first seen 2026-11-03)
- TikTok — Software Engineer Intern - Global Traffic Architecture (ask; first seen 2026-11-03)
- TikTok — Data Engineer Intern - Data Platform Global Live (ask; first seen 2026-11-03)
- TikTok — Software Engineer Intern - Global Payment (ask; first seen 2026-11-03)
- TikTok — Software Engineer Intern - TikTok Search Data Infra (ask; first seen 2026-11-03)
- NVIDIA — Software Engineering Intern (ask; first seen 2026-11-03)
- TikTok — Software Engineer Intern - Recommendation Infra - Performance Efficiency (ask; first seen 2026-11-03)
- TikTok — Software Engineer Intern - Recommendation Architecture - Feeds Infrastructure (ask; first seen 2026-11-03)
- TikTok — Software Engineer Intern - Relational Database (ask; first seen 2026-11-03)
- TikTok — Multi-Cloud CDN Scheduling Platform Engineer Intern, CDN Platform (ask; first seen 2026-11-03)
- Booz Allen Hamilton — 2027 Summer Games Data Scientist Intern (ask; first seen 2026-11-03)
- NVIDIA — Math Libraries Intern (ask; first seen 2026-11-03)
- TikTok — Student Researcher Intern, Seed Model - AI Foundation Model Infrastructure (ask; first seen 2026-11-03)
- TikTok — Student Researcher Intern, Seed Model - Speech (ask; first seen 2026-11-03)
- TikTok — Student Researcher Intern, Seed Model - LLM (ask; first seen 2026-11-03)
- TikTok — Machine Learning Engineer Intern, AML-Engine-Orchestration (ask; first seen 2026-11-03)
- TikTok — Site Reliability Engineer Intern, Data Infra (ask; first seen 2026-11-03)
- TikTok — Software Engineer Intern, Traffic Infrastructure (ask; first seen 2026-11-03)
- TikTok — Visual Generation & Multimodal Evaluation Machine Learning Engineer Intern, AML-Ark-US (ask; first seen 2026-11-03)
- TikTok — Agent Evaluation & Evolution Machine Learning Engineer Intern, AML-Ark-US (ask; first seen 2026-11-03)
- TikTok — Software Engineer Project Intern, Developer Infrastructure (ask; first seen 2026-11-03)
- TikTok — Software Engineer Intern, AML-Engine-Orchestration (ask; first seen 2026-11-03)
- TikTok — Software Engineer Intern, Global Payment - Risk & Compliance (ask; first seen 2026-11-03)
- TikTok — AI Infrastructure Engineer Intern, Compute Efficiency & Scheduling (ask; first seen 2026-11-03)
- TikTok — Network Software Development Engineer Intern, Network Observation (ask; first seen 2026-11-03)
- TikTok — Network Software Development Engineer Intern, Network Switch (ask; first seen 2026-11-03)
- TikTok — Machine Learning Engineer Project Intern, Security-Data (ask; first seen 2026-11-03)
- TikTok — Security Software Engineer Project Intern, Network Security (ask; first seen 2026-11-03)
- TikTok — Software Engineer Project Intern, Security-Data (ask; first seen 2026-11-03)
- TikTok — Student Researcher Intern, Seed Model: Multimodal Interaction & World Model (ask; first seen 2026-11-03)
- TikTok — Backend Development Engineer Intern, Infrastructure Platform Delivery (ask; first seen 2026-11-03)
- TikTok — Software Development Engineer Intern, Network Automation (ask; first seen 2026-11-03)
- TikTok — Data Science Intern, TikTok Integrity and Safety (ask; first seen 2026-11-03)
- TikTok — Machine Learning MLOps Intern, Global SRE (ask; first seen 2026-11-03)
- TikTok — Research Engineer Intern, Agentic Systems & AI Infrastructure - TikTok-Generalized Arch (ask; first seen 2026-11-03)
- TikTok — ML Infra Engineer Intern, Ads Infra (ask; first seen 2026-11-03)
- TikTok — Machine Learning Engineer Intern, Commerce Ads (ask; first seen 2026-11-03)
- TikTok — Software Engineer Intern, TikTok AI Search & Visual Search Infra Team (ask; first seen 2026-11-03)
- TikTok — Data Engineering Project Intern, Ads Targeting (ask; first seen 2026-11-03)
- TikTok — Data Engineer Intern, Data Platform TikTok BP (ask; first seen 2026-11-03)
- TikTok — Data Scientist Project Intern, TikTok Integrity and Safety (ask; first seen 2026-11-03)
- TikTok — Recommendation Architecture AI/ML Infrastructure Engineer Intern, Data-Arch-TikTok Live (ask; first seen 2026-11-03)
- TikTok — Data Science Project Intern, Advertisement (ask; first seen 2026-11-03)
- TikTok — Machine Learning Engineer Intern, Recommendation Global E-Commerce (ask; first seen 2026-11-03)
- TikTok — Software Engineer Intern, Ads Infrastructure (ask; first seen 2026-11-03)
- TikTok — Machine Learning Engineer Intern, Global E-Commerce Search (ask; first seen 2026-11-03)
- TikTok — Software Engineer Project Intern, Content AI Infrastructure (ask; first seen 2026-11-03)
- Siemens — Strategic Student Program Digital Enterprise Software Applications Intern (ask; first seen 2026-11-03)
- TikTok — Student Researcher Intern, Seed Model - Vision (ask; first seen 2026-11-03)
- RTX — Cyber Research Intern (ask; first seen 2026-11-03)
- NVIDIA — NVIDIA 2027 Internships: Software Engineering (ask; first seen 2026-11-03)
- NVIDIA — NVIDIA 2027 Internships: Systems Software Engineering (ask; first seen 2026-11-03)
- Trimble — Hardware/Software Testing Intern (ask; first seen 2026-11-03)
- Adobe — 2027 Intern - Applied and Research Scientist/Engineer (ask; first seen 2026-11-03)
- NVIDIA — NVIDIA 2027 Internships: Deep Learning Computer Architecture (ask; first seen 2026-11-03)
- NVIDIA — NVIDIA 2027 Internships: Deep Learning (ask; first seen 2026-11-03)
- Amazon — Associate Engagement Manager Intern- National Security, AWS Professional Services (ask; first seen 2026-11-03)
- Motorola Solutions — Program Manager Intern - Summer 2027 (ask; first seen 2026-11-03)
- Motorola Solutions — COEE Presales System Engineer (2027 Internship) (ask; first seen 2026-11-03)
- KLA — Software Engineer Intern - AI/ML (ask; first seen 2026-11-03)
- Microsoft — First-Year Explore Program Engineering Intern (ask; first seen 2026-11-03)
- CACI — Software Development Intern - Summer 2027 (ask; first seen 2026-11-04)
- Micron — Intern - Front End Materials Category Supplier Manager - CSM (ask; first seen 2026-11-04)
- T-Mobile — Summer 2027 Software Engineering Internship (ask; first seen 2026-11-04)
- Booz Allen Hamilton — University - 2027 Summer Games Data Scientist Intern - Royal Oak - MI (ask; first seen 2026-11-04)
- PayPal — Cybersecurity Intern - Summer 2027 (ask; first seen 2026-11-05)
- Motorola Solutions — Software Presales Enablement Intern - Summer Internship 2027 (ask; first seen 2026-11-06)
- Samsara — Software Engineer Intern (ask; first seen 2026-11-07)
- Nationwide — Summer 2027 State Product Analyst Intern - Personal Lines (ask; first seen 2026-11-09)
- Booz Allen Hamilton — Quantum Computing Research Intern (ask; first seen 2026-11-10)
- Hewlett Packard Enterprise — Systems Architecture Research Associate Intern - Systems Architecture Lab (ask; first seen 2026-11-12)
- Hewlett Packard Enterprise — Research Associate Intern, Systems Architecture Lab (ask; first seen 2026-11-12)
- Bloomberg — Engineering Intern (ask; first seen 2026-11-13)
- CrowdStrike — Insider Risk Engineering Intern (ask; first seen 2026-11-14)
- Arrowstreet Capital — Quantitative Developer Intern, Summer 2027 (ask; first seen 2026-11-15)
- T-Mobile — Software Engineer Intern (ask; first seen 2026-11-17)
- State Street — State Street Global Credit Finance - Client Strategy - 2027 Summer Internship (ask; first seen 2026-11-17)
- State Street — State Street Investment Management- Client Portfolio Management - 2027 Summer Internship (ask; first seen 2026-11-17)
- CrowdStrike — AI Research Launch Intern (ask; first seen 2026-11-18)
- State Street — Data Scientist Intern (ask; first seen 2026-11-18)
- Lucid Software — Product Management Intern (ask; first seen 2026-11-19)
- S&P Global — Summer Intern, Fixed Income Pricing (ask; first seen 2026-11-19)
- State Street — State Street Model Risk Management - Quantitative Analyst - 2027 Summer Internship (ask; first seen 2026-11-20)
- State Street — State Street’s Model Risk Management - Quantitative Analyst - 2027 Summer Internship (ask; first seen 2026-11-20)
- Raymond James — 2027 Investment Banking Summer Analyst Private Capital Advisory New York, NY (ask; first seen 2026-11-20)
- State Street — State Street Investment Management - Business Architecture - 2027 Summer Internship (ask; first seen 2026-11-20)
- State Street — State Street Product Management Team - Business Analyst - Summer Internship 2027 (ask; first seen 2026-11-20)
- Federal Reserve — 2027 Summer Internship Program - Credit Risk Management Intern (ask; first seen 2026-11-20)
- ASML — Internship - Contract Management and AI (ask; first seen 2026-11-22)
- Sanofi — 2027 Summer Intern NCES statistician expert in AI Cambridge MA (ask; first seen 2026-11-24)
- Micron — Intern - Advanced Modeling and AI Solutions (ask; first seen 2026-11-24)
- Charles Schwab — Treasury Modeling Intern (ask; first seen 2026-11-25)
- Sanofi — NCES Statistician Expert Intern, AI (ask; first seen 2026-11-27)
- State Street — Quantitative Analyst Intern (ask; first seen 2026-11-28)
- State Street — Data Scientist Intern - Data Scientist (ask; first seen 2026-11-28)
- State Street — Product Internship - Data Intelligence (ask; first seen 2026-11-28)
- Sanofi — NCES Statistician Intern (ask; first seen 2026-11-28)
- T-Mobile — Summer 2027 Database Platform Engineering Site Reliability Engineering - SRE- Internship (ask; first seen 2026-11-30)
- PACCAR — Advanced Controls Automated Vehicle Diagnostics Intern 1 (ask; first seen 2026-12-01)
- PACCAR — Summer Internship - Advanced Controls - Automated Vehicle Diagnostics (ask; first seen 2026-12-01)
- CrowdStrike — AI Research Intern - Launch (ask; first seen 2026-12-01)
- Amazon — Software Engineer Intern, Software Platforms & Product (ask; first seen 2026-12-01)
- Genentech — 2027 Summer Intern - AI for Drug Discovery (ask; first seen 2026-12-01)
- Salesforce — Summer 2027 Intern - Product Solutions & Strategy: Financial Services (ask; first seen 2026-12-01)
- Visa — Systems Engineer Intern - Summer 2027, Austin, TX (ask; first seen 2026-12-01)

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

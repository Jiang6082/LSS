# LSS — Late-Summer Internship Scanner

Scans for **US internships at well-known firms** in **software engineering, product management, data/analytics and finance/investment** that can run **after an early-summer internship: starting mid/late July 2027 and ending by 2027-09-30**. Sister project of [QJS](https://github.com/Jiang6082/QJS), [PTS](https://github.com/Jiang6082/PTS) and [ECS](https://github.com/Jiang6082/ECS).

**Filters:** US only (incl. US-remote) · known firms only ([list](inputs/known_firms.json)) · pay ≥ $30/hr when the posting states pay · undergrad roles (PhD / MBA / master's-only excluded) · titles naming C++, Java, iOS/Android, embedded or hardware skipped (Python-friendly) · posted in the last 30 days (undated postings kept) · window 2027-07-13 → 2027-09-30 ([config](inputs/config.json))

> **Last scan:** 2026-12-05 &nbsp;•&nbsp; **0 dates fit** &nbsp;•&nbsp; **1 flexible / near miss** &nbsp;•&nbsp; **377 summer, dates not stated** &nbsp;•&nbsp; **28 new** &nbsp;•&nbsp; 3 closed postings dropped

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
| **Epic Games** | AI Programmer Intern | Cary, NC | flexible — posting says "flexible start" |  | ✓ | ✓ | 2026-11-10 | [Apply](https://epicgames.com/careers/jobs/6251540004?gh_jid=6251540004) |

</details>

---

## ⚪ Summer 2027 — dates not stated

377 roles. The first 60 per track are below; the full list is in [reports/summer_dates_not_stated.md](reports/summer_dates_not_stated.md).

<details>
<summary><strong>💻 Software Engineering</strong> (222)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Activision Blizzard** | Data Platform Engineering Intern | Irvine, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-21 | [Apply](https://xboxgaming.wd1.myworkdayjobs.com/Blizzard_External_Careers/job/Irvine---Blizzard---Blizzard-Way/Blizzard-2027-Summer-Internships---Data-Platform-Engineering_R028358) |
| **Activision Blizzard** | Data Platform Engineering Intern - Data Platform Engineering | Irvine, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-16 | [Apply](https://xboxgaming.wd1.myworkdayjobs.com/Blizzard_External_Careers/job/Irvine---Blizzard---Blizzard-Way/Blizzard-2027-Summer-Internships---Data-Platform-Engineering_R028358) |
| **Activision Blizzard** | Site Reliability Engineering Intern | Irvine, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://xboxgaming.wd1.myworkdayjobs.com/Blizzard_External_Careers/job/Irvine---Blizzard---Blizzard-Way/Blizzard-2027-Summer-Internships---Site-Reliability-Engineering_R028427) |
| **Amazon** | Software Developer Engineer Intern | San Jose, CA; San José Province, San José, Costa Rica | term dates not stated |  | ✓ | ✓ | 2026-11-30 | [Apply](https://amazon.jobs/en/jobs/10617199/software-dev-engineer-intern) |
| **Amazon** | Software Engineer Intern | San Francisco, CA | Summer 2027 dates not stated |  |  | ✓ | 2026-12-04 | [Apply](https://amazon.jobs/en/jobs/10621263/software-engineering-intern) |
| **Amazon** | Software Engineering Intern | San Francisco, CA; San Francisco, California, USA | Summer 2027 dates not stated | $53/hr |  | ✓ | 2026-12-04 | [Apply](https://www.amazon.jobs/en/jobs/10619681/software-engineering-intern) |
| **Microsoft** | Software Engineer Intern, Fullstack Product (Web + Services) | Multiple Locations, United States; Redmond, WA | Summer 2027 dates not stated | $33/hr | ✓ | ✓ | 2026-12-01 | [Apply](https://apply.careers.microsoft.com/careers?query=intern&start=0&location=untied+states&sort_by=relevance&filter_include_remote=1&filter_include_relocation=0&pid=1970393556922922) |
| **NVIDIA** | AI Developer Technology Engineering Intern - 2027 🆕 | 3 Locations | term dates not stated |  |  | ? | 2026-11-06 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shenzhen/AI-Developer-Technology-Engineering-Intern---2027_JR2024818) |
| **NVIDIA** | Business Operations Innovation Intern - Software and Services Operations - 2027 | Santa Clara, CA | term dates not stated | $62/hr |  | ? | 2026-11-30 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Business-Operations-Innovation-Intern--Software-and-Services-Operations---2027_JR2029794) |
| **NVIDIA** | Developer Relationship Management Intern - NVIDIA DRIVE Automotive - Summer 2027 | Santa Clara, CA | Summer 2027 dates not stated | $62/hr |  | ? | 2026-11-30 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Developer-Relationship-Management-Intern--NVIDIA-DRIVE-Automotive---Summer-2027_JR2029332) |
| **NVIDIA** | Developer Technology Intern | Canada; Santa Clara, CA +4 | Summer 2027 dates not stated |  |  | ? | 2026-11-25 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Developer-Technology-Intern--AI---Summer-2027_JR2030178) |
| **NVIDIA** | Developer Technology Intern - AI - Summer 2027 | Santa Clara, CA | Summer 2027 dates not stated | $62/hr |  | ? | 2026-11-24 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Developer-Technology-Intern--AI---Summer-2027_JR2030178) |
| **NVIDIA** | Developer Technology Intern, AI | Santa Clara, CA | Summer 2027 dates not stated |  |  | ✓ | 2026-11-24 | [Apply](https://jobs.nvidia.com/careers/job/893398824101) |
| **NVIDIA** | NVIDIA 2027 Internships: Software Engineering | Santa Clara, CA | term dates not stated | $62/hr |  | ? | 2026-08-19 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/NVIDIA-2027-Internships--Software-Engineering_JR2023495) |
| **NVIDIA** | NVIDIA 2027 Internships: Systems Software Engineering | Santa Clara, CA; US, CA, Santa Clara | term dates not stated | $62/hr |  | ? | 2026-11-25 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/NVIDIA-2027-Internships--Systems-Software-Engineering_JR2023492) |
| **NVIDIA** | Software Engineer Intern - Simulation Technology | Canada; Santa Clara, CA +4 | Summer 2027 dates not stated |  |  | ? | 2026-11-25 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Software-Engineering-Intern--Simulation-Technology---Summer-2027_JR2029531) |
| **NVIDIA** | Software Engineering Intern | Canada; Santa Clara, CA +2 | Summer 2027 dates not stated |  | ✓ | ✓ | 2026-11-25 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/NVIDIA-2027-Internships--Software-Engineering_JR2023495) |
| **NVIDIA** | Software Engineering Intern - Simulation Technology - Summer 2027 | Santa Clara, CA | Summer 2027 dates not stated | $62/hr |  | ? | 2026-11-24 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Software-Engineering-Intern--Simulation-Technology---Summer-2027_JR2029531) |
| **NVIDIA** | Software Engineering Intern, Simulation Technology | Santa Clara, CA | Summer 2027 dates not stated |  | ✓ | ✓ | 2026-11-25 | [Apply](https://jobs.nvidia.com/careers/job/893398660005) |
| **Palantir** | Forward Deployed Software Engineer Intern, US Government | Washington, DC | Summer 2027 dates not stated | $58/hr | ✓ |  | 2026-12-03 | [Apply](https://jobs.lever.co/palantir/e6ff8bf2-135e-474d-ad37-24f490ae1dd2) |
| **Palantir** | Software Engineer Intern - Connectivity Platform - Product | Denver, CO | term dates not stated | $61/hr | ✓ | ✓ | 2026-11-10 | [Apply](https://jobs.lever.co/palantir/eb496d6a-a960-43d3-a09b-e3843052f54e/apply) |
| **Palantir** | Software Engineer Intern - Connectivity Platform and Product | NYC; Denver, CO +1 | term dates not stated | $61/hr | ✓ | ✓ | 2026-11-10 | [Apply](https://jobs.lever.co/palantir/130ee501-bd22-4d44-b651-39581ef97743/apply) |
| **Palantir** | Software Engineer Intern - Data Connectors | NYC; New York, NY | term dates not stated | $61/hr | ✓ | ✓ | 2026-11-10 | [Apply](https://jobs.lever.co/palantir/45e4617d-d658-4b30-8dc9-378ca84a027a/apply) |
| **Palantir** | Software Engineer Intern - Sovereign AI Systems | NYC; New York, NY | term dates not stated | $61/hr | ✓ | ✓ | 2026-11-05 | [Apply](https://jobs.lever.co/palantir/cd64bcd4-50bb-4aeb-a135-4e0487ffd312/apply) |
| **Palantir** | Software Engineer Intern, Production Infrastructure | Seattle, WA; Washington, DC | Summer 2027 dates not stated | $61/hr | ✓ |  | 2026-12-03 | [Apply](https://jobs.lever.co/palantir/373367a9-3160-49d8-b7af-2efec062fad1) |
| **Samsung** | Architecture Research Engineer Intern - MoE Placement for Serving at Scale | San Jose, CA | term dates not stated | $28-68/hr |  |  | 2026-11-18 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8208494003) |
| **Samsung** | Software Development Engineer Intern | Mountain View, CA | term dates not stated |  | ✓ | ✓ | 2026-11-24 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/645-Clyde-Avenue-Mountain-View-CA-USA/Software-Development-Engineer---Intern_R122018) |
| **Tesla** | CAE Engineer Intern - Drive Systems | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-02 | [Apply](https://www.tesla.com/careers/search/job/291767) |
| **Tesla** | Manufacturing Test and Engineering Software Intern - Manufacturing Test Engineering - Software | Palo Alto, CA; Houston, TX +4 | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://www.tesla.com/careers/search/job/291706) |
| **Tesla** | Software Engineer Intern - Energy Engineering | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-13 | [Apply](https://www.tesla.com/careers/search/job/289796) |
| **Tesla** | Software Engineer Intern - Robotaxi | Austin, TX | Summer 2027 dates not stated |  |  | ? | 2026-12-04 | [Apply](https://www.tesla.com/careers/search/job/291830) |
| **Tesla** | Software Engineer Intern - SI Reinforcement Learning | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-07 | [Apply](https://www.tesla.com/careers/search/job/289241) |
| **TikTok** | Site Reliability Engineer Intern, Data Platform, Computer Platform | San Jose, CA | Summer 2027 dates not stated | $45/hr | ✓ | ✓ | 2026-11-10 | [Apply](https://joinbytedance.com/search/7678104426079799557) |
| **TikTok** | Software Engineer Intern | San Jose, CA; Seattle, WA | Summer 2027 dates not stated | $45-60/hr | ✓ | ✓ | 2026-08-22 | [Apply](https://lifeattiktok.com/search/7668581636242016565) |
| **TikTok** | Software Engineer Intern, CIS | San Jose, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $45/hr | ✓ | ✓ | 2026-12-01 | [Apply](https://joinbytedance.com/search/7713877957139810613) |
| **Waymo** | Software Engineer Intern | SF | Summer 2027 dates not stated | $60/hr | ✓ | ✓ | 2026-11-06 | [Apply](https://careers.withwaymo.com/jobs?gh_jid=8350832) |
| **Waymo** | Software Engineer Intern, Multiverse | San Francisco, CA | Summer 2027 dates not stated | $60/hr | ✓ | ✓ | 2026-11-09 | [Apply](https://careers.withwaymo.com/jobs?gh_jid=8350832) |
| **Anduril** | 2027 Engineering Systems Intern | Costa Mesa, California, United States | term dates not stated; 12+ weeks, so a late-July start would run into October | $34-50/hr | ✓ | ✓ | 2026-11-19 | [Apply](https://boards.greenhouse.io/andurilindustries/jobs/5302147007?gh_jid=5302147007) |
| **Anduril** | Business Systems Engineer Intern | Costa Mesa, CA; Costa Mesa, California, United States | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $28-45/hr | ✓ | ✓ | 2026-11-30 | [Apply](https://boards.greenhouse.io/andurilindustries/jobs/5300647007) |
| **Anduril** | Business Systems Engineer Intern, AES | Costa Mesa, CA; Costa Mesa, California, United States | Summer 2027 dates not stated |  | ✓ |  | 2026-11-30 | [Apply](https://job-boards.greenhouse.io/andurilindustries/jobs/5275848007) |
| **DataRobot** | Software Design Engineer Intern | Boston, MA; Seattle, WA +3 | term dates not stated |  |  | ? | 2026-11-06 | [Apply](https://datarobot.wd1.myworkdayjobs.com/en-US/DataRobot_External_Careers/job/Boston-Massachusetts-US/Software-Design-Engineer-Intern_R-102764) |
| **SambaNova** | Cloud Platform Engineer Intern | San Jose, CA | Summer 2027 dates not stated |  |  |  | 2026-11-25 | [Apply](https://sambanova.ai/company/careers/job-openings?gh_jid=6271352004) |
| **SambaNova** | Cloud Platform Engineer Intern - San Jose | San Jose, CA | term dates not stated |  |  |  | 2026-11-25 | [Apply](https://sambanova.ai/sambanova-available-positions/?gh_jid=6271352004) |
| **SambaNova** | DFT Engineer Intern | Austin, TX; San Jose, CA | Summer 2027 dates not stated |  |  |  | 2026-11-25 | [Apply](https://sambanova.ai/company/careers/job-openings?gh_jid=6271345004) |
| **SambaNova** | ML Infrastructure Engineer Intern | Austin, TX; San Jose, CA +1 | Summer 2027 dates not stated |  |  |  | 2026-11-25 | [Apply](https://sambanova.ai/company/careers/job-openings?gh_jid=6271289004) |
| **SambaNova** | Runtime Engineer Intern | Austin, TX; San Jose, CA +1 | Summer 2027 dates not stated |  |  |  | 2026-11-24 | [Apply](https://sambanova.ai/sambanova-available-positions/?gh_jid=6270727004) |
| **Shield AI** | 2027 Summer Intern - Solution Systems Engineer (6537, 6540, 6541) | San Diego, CA, US; Arlington, VA, US | Summer 2027 dates not stated |  |  | ✓ | 2026-11-12 | [Apply](https://jobs.ashbyhq.com/shield/354d464d-ca91-4ce3-bd3f-d811b13755be) |
| **Shield AI** | 2027 Summer Intern - X-BAT Engineering Avionics - 5923 | Dallas, TX, US | Summer 2027 dates not stated | $35-75/hr |  |  | 2026-11-25 | [Apply](https://jobs.ashbyhq.com/shield/aa894b5e-8101-4980-a716-785ce34e1286) |
| **Shield AI** | Perception Software Engineering Intern - Hardware Test - Software Engineering | Seattle, WA | Summer 2027 dates not stated | $35-75/hr | ✓ | ✓ | 2026-11-06 | [Apply](https://jobs.ashbyhq.com/shield/35c4e10c-ec77-46dd-b587-e847c9618a29/application?embed=true) |
| **Shield AI** | Software Engineer Intern | San Diego, CA | Summer 2027 dates not stated; 10-week program |  | ✓ | ✓ | 2026-11-12 | [Apply](https://jobs.ashbyhq.com/shield/db04c516-d21a-449c-8bfd-1cf830eafb5a/application?embed=true) |
| **Shield AI** | Software Engineering Intern | Dallas, TX | Summer 2027 dates not stated | $35-75/hr | ✓ | ✓ | 2026-12-01 | [Apply](https://jobs.ashbyhq.com/shield/f96617c2-a120-4b3b-844d-790fcda42503/application?embed=true) |
| **Skydio** | Autonomy Engineer Intern - Autonomy Infrastructure - Systems and Tools - 2027 - HQ | San Mateo, CA | term dates not stated | $47/hr | ✓ | ✓ | 2026-12-01 | [Apply](https://jobs.ashbyhq.com/skydio/ec82eb16-a5b4-46e7-827a-326b33d7d2cb) |
| **Skydio** | Middleware Software Engineer Intern | San Mateo, CA | Summer 2027 dates not stated | $47/hr | ✓ | ✓ | 2026-11-11 | [Apply](https://jobs.ashbyhq.com/skydio/c85af510-9fe4-4167-a914-c3ab344bef03/application?embed=true) |
| **Skydio** | Systems Engineering Intern | San Mateo, California, United States | term dates not stated | $47/hr | ✓ | ✓ | 2026-11-09 | [Apply](https://jobs.ashbyhq.com/skydio/33f1f123-8cec-4e6a-b125-e8831603a62a) |
| **Schonfeld** | Platform Engineering Intern | New York, NY; New York, New York, United States | Summer 2027 dates not stated | $48/hr | ✓ |  | 2026-11-16 | [Apply](https://job-boards.greenhouse.io/schonfeld/jobs/8171699) |
| **Verition** | Technology Intern | Chicago, CT | Summer 2027 dates not stated; 10-week program | $72-96/hr | ✓ | ✓ | 2026-12-02 | [Apply](https://job-boards.greenhouse.io/veritiongroupllcinternships/jobs/5260449007) |
| **CME Group** | Cyber Defense Monitoring Intern | Chicago, IL | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://cmegroup.wd1.myworkdayjobs.com/cme_careers/job/Chicago---20-S-Wacker/Cyber-Defense-Monitoring-Internship---Summer-2027_35072) |
| **CME Group** | Cyber Defense Response Intern - Summer 2027 🆕 | 2 Locations | Summer 2027 dates not stated |  |  | ? | 2026-11-18 | [Apply](https://cmegroup.wd1.myworkdayjobs.com/cme_careers/job/Chicago---20-S-Wacker/Cyber-Defense-Response-Intern---Summer-2026_35062-1) |
| **CME Group** | Software Engineering Fellowship - Summer 2027 🆕 | Chicago - 20 S. Wacker | Summer 2027 dates not stated |  |  | ? | 2026-11-12 | [Apply](https://cmegroup.wd1.myworkdayjobs.com/cme_careers/job/Chicago---20-S-Wacker/Software-Engineering-Fellowship---Summer-2027_34824) |
| **Intercontinental Exchange** | Application Security Intern | Jacksonville, FL | Summer 2027 dates not stated |  | ✓ | ✓ | 2026-11-06 | [Apply](https://careers-ice.icims.com/jobs/14082/summer-internship-program-2027---application-security-intern/job) |

_+162 more in the full list._

</details>

<details>
<summary><strong>📱 Product Management</strong> (10)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Shield AI** | Program Manager, Intern Experience | Seattle, WA, US | term dates not stated |  |  |  | 2026-11-17 | [Apply](https://jobs.ashbyhq.com/shield/af061c1a-f291-4540-be30-2df5adc22cc5) |
| **State Street** | Liquidity Product Intern - Liquidity Product Team | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-12-02 | [Apply](https://statestreet.wd1.myworkdayjobs.com/Global/job/Boston-Massachusetts/State-Street-Product-Office---Liquidity-Product-Team--Summer-Internship-2027_R-801794) |
| **DocuSign** | Product Manager Intern | Seattle, WA; SF +2 | term dates not stated; 13+ weeks, so a late-July start would run into October | $38-44/hr |  | ✓ | 2026-11-25 | [Apply](https://careers.docusign.com/jobs/32541?icims=1&lang=en-us) |
| **DocuSign** | Product Manager Intern - Abuse Protection | Seattle, WA; SF | term dates not stated; 13+ weeks, so a late-July start would run into October | $38-44/hr |  | ✓ | 2026-11-25 | [Apply](https://careers.docusign.com/jobs/32212?icims=1&lang=en-us) |
| **Trimble** | Product Management Intern | Westminster, CO | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://trimble.wd1.myworkdayjobs.com/en-US/TrimbleCareers/job/US---CO-Westminster/Product-Management-Intern_R58296) |
| **Zebra Technologies** | Product Management Intern, Gen AI | Holtsville, NY | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://zebra.wd501.myworkdayjobs.com/Zebra_careers/job/Holtsville-New-York/XMLNAME-2027-Summer-Internship--US----Gen-AI--Product-Management_JR103655) |
| **CVS Health** | Store Brands Corporate Internship | Woonsocket, RI | Summer 2027 dates not stated |  |  | ? | 2026-11-18 | [Apply](https://cvshealth.wd1.myworkdayjobs.com/CVS_Health_Careers/job/RI---Woonsocket/Store-Brands-Corporate-Internship---Summer-2027_R1106847) |
| **Elevance Health** | Behavioral Health Product Management Intern | Atlanta, GA | Summer 2027 dates not stated |  |  | ? | 2026-12-03 | [Apply](https://elevancehealth.wd1.myworkdayjobs.com/ELV-ET/job/GA-ATLANTA-740-W-PEACHTREE-ST-NW/Behavioral-Health-Product-Management-Intern--Summer-2027_JR211600-1) |
| **Philips** | Upstream Product Management Intern | Bedford, MA | Summer 2027 dates not stated |  |  | ? | 2026-11-15 | [Apply](https://philips.wd3.myworkdayjobs.com/jobs-and-careers/job/Bedford-Massachusetts-United-States/Intern---Upstream-Product-Management--MBA---PhD----Bedford--MA---Summer-2027_593145) |
| **Roche** | Product Definition Intern - Multiple Teams | Santa Clara, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-02 | [Apply](https://roche.wd3.myworkdayjobs.com/roche-ext/job/Santa-Clara/XMLNAME-2027-Summer-Intern---Product-Definition----Roche-Diagnostic-Solution--RDS---Computational-Science-and-Informatics--CSI----Pathology-Lab-Solution_202611-130687) |

</details>

<details>
<summary><strong>📊 Data / Analytics / ML</strong> (129)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Amazon** | Data Scientist Intern | Foster City, CA | Summer 2027 dates not stated; 13+ weeks, so a late-July start would run into October |  | ✓ | ✓ | 2026-11-18 | [Apply](https://jobs.lever.co/zoox/c6d372ce-1203-4d34-bd3e-f637e7d23483) |
| **Atlassian** | Financial Data Analyst Intern | SF; San Francisco, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $53/hr |  |  | 2026-12-02 | [Apply](https://careers-americas.icims.com/jobs/27403/financial-data-analyst-intern%2c-2027-summer-u.s./job) |
| **Cisco** | Data Engineer I Intern | Research Triangle Park, NC | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://cisco.wd5.myworkdayjobs.com/Cisco_Careers/job/RTP-North-Carolina-US/Data-Engineer-I--Intern----United-States_2030131) |
| **NVIDIA** | Agentic AI Engineer Intern - Summer 2027 🆕 | Canada; Santa Clara, CA +2 | Summer 2027 dates not stated | $62/hr |  | ? | 2026-12-04 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Agentic-AI-Engineer-Intern---Summer-2027_JR2028524) |
| **NVIDIA** | AI and Quant DevTech Engineering Intern - Summer 2027 | Santa Clara, CA | Summer 2027 dates not stated | $62/hr |  | ? | 2026-11-24 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/AI-and-Quant-DevTech-Engineering-Intern---Summer-2027_JR2030517) |
| **NVIDIA** | Finance AI Engineer Intern | Canada; Santa Clara, CA +1 | Summer 2027 dates not stated |  |  | ? | 2026-11-25 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Finance-AI-Engineering-Intern---Summer-2027_JR2029131) |
| **NVIDIA** | Finance AI Engineering Intern | Santa Clara, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-19 | [Apply](https://nvidia.wd5.myworkdayjobs.com/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Finance-AI-Engineering-Intern---Summer-2027_JR2029131) |
| **NVIDIA** | Finance AI Engineering Intern - Summer 2027 | Santa Clara, CA | Summer 2027 dates not stated | $62/hr |  | ? | 2026-11-19 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Finance-AI-Engineering-Intern---Summer-2027_JR2029131) |
| **NVIDIA** | NVIDIA 2027 Internships: Deep Learning | Santa Clara, CA; US, CA, Santa Clara | term dates not stated | $62/hr |  | ? | 2026-11-25 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/NVIDIA-2027-Internships--Deep-Learning_JR2023497-1) |
| **NVIDIA** | NVIDIA 2027 Internships: Deep Learning Computer Architecture | Santa Clara, CA; US, CA, Santa Clara | term dates not stated | $62/hr |  | ? | 2026-11-25 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/NVIDIA-2027-Internships--Deep-Learning-Computer-Architecture_JR2023491) |
| **Samsung** | AI Data Analyst Intern | Plano, TX | term dates not stated |  |  | ? | 2026-11-06 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/6625-Excellence-Way-Plano-TX-USA/Samsung-Care-AI-Data-Analytic-Intern_R121971-1) |
| **Samsung** | AI Storage Systems Engineering Intern | San Jose, CA | Summer 2027 dates not stated | $28-68/hr | ✓ | ✓ | 2026-12-02 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8221383003) |
| **Samsung** | Architecture Research Engineer Intern, Agentic AI Workload Characterization | San Jose, CA | Summer 2027 dates not stated | $28-68/hr |  |  | 2026-11-18 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8208600003) |
| **Samsung** | Business Intelligence & Data Analytics Intern | Plano, TX | Summer 2027 dates not stated; 10-week program |  | ✓ |  | 2026-11-06 | [Apply](https://sec.wd3.myworkdayjobs.com/en-US/Samsung_Careers/job/6625-Excellence-Way-Plano-TX-USA/Business-Intelligence---Data-Analytics-Intern_R121949) |
| **Samsung** | Care AI Data Analytic Intern | Plano, TX | Summer 2027 dates not stated |  | ✓ | ✓ | 2026-11-06 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/6625-Excellence-Way-Plano-TX-USA/Samsung-Care-AI-Data-Analytic-Intern_R121971-1) |
| **Samsung** | Data Engineer Intern | Plano, TX | term dates not stated |  | ✓ | ✓ | 2026-11-24 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/6555-Excellence-Way-Plano-TX-USA/Data-Engineer-Intern_R122374) |
| **Samsung** | ePro Business & Data Analyst Intern | Plano, TX | term dates not stated |  |  | ✓ | 2026-11-08 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/6625-Excellence-Way-Plano-TX-USA/ePro-Business---Data-Analyst-Intern_R121996) |
| **Samsung** | Intern - AI Storage Systems Engineering | San Jose, CA | term dates not stated | $28-68/hr | ✓ | ✓ | 2026-12-02 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8221383003) |
| **Samsung** | Intern - Architecture Research Engineer - Agentic AI Workload Characterization | San Jose, CA | term dates not stated | $28-68/hr |  |  | 2026-11-19 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8208600003) |
| **Samsung** | Intern - LLM Inference Acceleration Architecture - Distributed Memory-Centric Accelerators | San Jose, CA | term dates not stated | $28-68/hr | ✓ |  | 2026-11-19 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8208641003) |
| **Samsung** | LLM Inference Acceleration Architecture Intern - Moe & Attention-FFN Disaggregation | San Jose, CA | term dates not stated | $28-68/hr | ✓ |  | 2026-11-25 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8216717003) |
| **Samsung** | LLM Inference Acceleration Architecture Intern, Distributed Memory-Centric Accelerators | San Jose, CA | Summer 2027 dates not stated | $28-68/hr | ✓ |  | 2026-11-18 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8208641003) |
| **Samsung** | Samsung Care AI Data Analytic Intern | Plano, TX | term dates not stated |  |  | ? | 2026-11-06 | [Apply](https://sec.wd3.myworkdayjobs.com/en-US/samsung_careers/job/6625-Excellence-Way-Plano-TX-USA/Samsung-Care-AI-Data-Analytic-Intern_R121971-1) |
| **TikTok** | Machine Learning Engineer Intern | San Jose, CA | Summer 2027 dates not stated | $45-60/hr | ✓ | ✓ | 2026-11-13 | [Apply](https://lifeattiktok.com/search/7667338938890930437) |
| **TikTok** | Machine Learning Engineer Intern - E-Commerce Recommendation Mall | Seattle, WA; San Jose, CA | Summer 2027 dates not stated | $43/hr | ✓ | ✓ | 2026-11-11 | [Apply](https://lifeattiktok.com/search/7694362229701069109) |
| **TikTok** | Machine Learning Engineer Intern, Data-Global E-Commerce-Search | San Jose, CA | Summer 2027 dates not stated | $45/hr | ✓ | ✓ | 2026-11-13 | [Apply](https://lifeattiktok.com/search/7698822572474583301) |
| **Waymo** | Intern - Multiple Teams | Mountain View, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://careers.withwaymo.com/jobs?gh_jid=8292367) |
| **Waymo** | Machine Learning Intern - Generative World Models & Controllable Simulation | Mountain View, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-06 | [Apply](https://careers.withwaymo.com/jobs?gh_jid=8351210) |
| **Anduril** | Machine Learning Engineer Intern | Santa Ana, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $42-60/hr | ✓ | ✓ | 2026-11-17 | [Apply](https://boards.greenhouse.io/andurilindustries/jobs/5274037007) |
| **SambaNova** | AI Performance Engineer Intern | Austin, TX; San Jose, CA +1 | Summer 2027 dates not stated |  |  |  | 2026-11-25 | [Apply](https://sambanova.ai/company/careers/job-openings?gh_jid=6271183004) |
| **SambaNova** | Machine Learning Engineer Intern | Austin, TX; San Jose, CA +1 | Summer 2027 dates not stated |  |  |  | 2026-11-25 | [Apply](https://sambanova.ai/company/careers/job-openings?gh_jid=6271395004) |
| **Jane Street** | Formal Methods Research and Development Intern | NYC | term dates not stated |  | ✗ rust | ✓ | 2026-11-09 | [Apply](https://www.janestreet.com/join-jane-street/apply/8927083002?gh_jid=8927083002) |
| **Baird** | IT Data & Analytics Intern | Madison, WI; Milwaukee, WI +2 | Summer 2027 dates not stated |  |  | ? | 2026-11-06 | [Apply](https://baird.wd1.myworkdayjobs.com/careers/job/WI-Milwaukee/Internship---IT-Data---Analytics--Year-Round-_R20261012-1) |
| **CME Group** | Data & Analytics Intern 🆕 | Chicago, IL | Summer 2027 dates not stated |  |  | ? | 2026-12-03 | [Apply](https://cmegroup.wd1.myworkdayjobs.com/en-US/cme_careers/job/Chicago---20-S-Wacker/Data---Analytics-Intern---Summer-2027_35094) |
| **CME Group** | Data & Analytics Intern - Summer 2027 🆕 | Chicago - 20 S. Wacker | Summer 2027 dates not stated |  |  | ? | 2026-12-03 | [Apply](https://cmegroup.wd1.myworkdayjobs.com/cme_careers/job/Chicago---20-S-Wacker/Data---Analytics-Intern---Summer-2027_35094) |
| **CME Group** | Quantitative Data & AI Analytics Intern | NYC | term dates not stated |  |  | ? | 2026-11-18 | [Apply](https://cmegroup.wd1.myworkdayjobs.com/en-US/cme_careers/job/New-York---300-Vesey-Street/Quantitative-Data---AI-Analytics-Intern---Year-Round_35061) |
| **Federal Reserve** | Data Science Intern | Chicago, IL | Summer 2027 dates not stated |  |  | ? | 2026-10-01 | [Apply](https://rb.wd5.myworkdayjobs.com/en-US/FRS/job/Chicago-IL/Summer-2027-Intern--PhD-Data-Science-or-Computer-Science_R-0000033634) |
| **KeyBank** | 2027 Summer Analytics and Quantitative Modeling Internship- Cleveland 🆕 | Cleveland, OH | Summer 2027 dates not stated |  |  | ? | 2026-12-04 | [Apply](https://keybank.wd5.myworkdayjobs.com/en-US/invite-only_career_site/job/Cleveland-OH/XMLNAME-2027-Summer-Analytics-and-Quantitative-Modeling-Internship--Cleveland_R-41380-1) |
| **Nasdaq** | Data Engineering Intern | Denver, CO | Summer 2027 dates not stated |  |  | ? | 2026-11-24 | [Apply](https://nasdaq.wd1.myworkdayjobs.com/Global_External_Site/job/Denver-18-Street/Data-Engineering-Intern---2027-Summer-Internship_R0027379) |
| **The Hartford** | Intern - Model & AI Risk Management | Hartford, CT | term dates not stated |  |  | ? | 2026-12-01 | [Apply](https://thehartford.wd5.myworkdayjobs.com/en-US/careers_external/job/Hartford-CT/Intern--Model---AI-Risk-Management_R2627969) |
| **The Hartford** | Model & AI Risk Management Intern | Hartford, CT | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://thehartford.wd5.myworkdayjobs.com/Careers_External/job/Hartford-CT/Intern--Model---AI-Risk-Management_R2627969) |
| **The Hartford** | Tech & Data Program Summer 2027 - Data Engineer Intern - Charlotte | Charlotte, NC | Summer 2027 dates not stated |  |  | ? | 2026-12-03 | [Apply](https://thehartford.wd5.myworkdayjobs.com/en-US/careers_restricted/job/Charlotte-NC/Tech---Data-Program-Summer-2027---Data-Engineer-Intern--Charlotte-_R2626648-1) |
| **Travelers** | Data Science Leadership Development Program - DSLDP Intern | Hartford, CT +1 | term dates not stated |  |  | ? | 2026-11-30 | [Apply](https://travelers.wd5.myworkdayjobs.com/en-US/external/job/CT---Hartford/Data-Science-Leadership-Development-Program--DSLDP--Intern_R-53886-1) |
| **Travelers** | Data Science Leadership Development Program Intern | Hartford, CT; St Paul, MN | term dates not stated |  |  | ? | 2026-11-30 | [Apply](https://travelers.wd5.myworkdayjobs.com/External/job/CT---Hartford/Data-Science-Leadership-Development-Program--DSLDP--Intern_R-53886-1) |
| **BlackRock** | CUNY Sophomore Intern - Technology - Data Analytics & Modeling | NYC | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://blackrock.wd1.myworkdayjobs.com/BlackRock_Early_Careers_Program/job/New-York-NY/XMLNAME-2027-CUNY-Sophomore-Internship-Program---Technology---Data-Analytics---Modeling---New-York_R267344) |
| **Calamos** | Data Engineering Intern | Naperville, IL | Summer 2027 dates not stated |  |  |  | 2026-11-21 | [Apply](https://recruiting2.ultipro.com/cal1001cala/JobBoard/46b96419-fba6-4dd0-a5fa-715bdfcf845b/OpportunityDetail?opportunityId=fcc43164-f08a-4252-aa1b-4707337a92d4) |
| **Cambridge Associates** | Data Science & AI Engineer Intern | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-12-03 | [Apply](https://cambridgeassociates.wd5.myworkdayjobs.com/Handshake/job/Boston/Data-Science---AI-Engineer-Internship-Program_JR0000493) |
| **Cambridge Associates** | Data Science & AI Engineer Internship Program 🆕 | Boston, MA | term dates not stated |  |  | ? | 2026-12-03 | [Apply](https://cambridgeassociates.wd5.myworkdayjobs.com/en-US/handshake/job/Boston/Data-Science---AI-Engineer-Internship-Program_JR0000493) |
| **Fidelity** | Quantitative Development & Data Science Internship | Boston, MA +1 | term dates not stated |  |  | ? | 2026-12-03 | [Apply](https://fmr.wd1.myworkdayjobs.com/en-US/targeted/job/200-Seaport-Blvd-Boston-MA/Quantitative-Development---Data-Science-Internship_2134404) |
| **DraftKings** | Data Engineer Intern | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-11-19 | [Apply](https://draftkings.wd1.myworkdayjobs.com/Campus_Career_Portal/job/Boston-MA/Data-Engineer-Intern--Summer-2027-_JR15464) |
| **DraftKings** | Data Engineer Intern - Summer 2027 | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://draftkings.wd1.myworkdayjobs.com/en-US/campus_career_portal/job/Boston-MA/Data-Engineer-Intern--Summer-2027-_JR15464) |
| **Lucid Motors** | AI & Data Intern - Applied AI/Machine Learning | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $53-72/hr | ✓ | ✓ | 2026-11-20 | [Apply](https://lucidmotors.com/careers/search/5290919007?gh_jid=5290919007) |
| **Lucid Motors** | AI/ML Intern - Vehicle Infotainment - Summer 2027 | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $53-72/hr | ✓ | ✓ | 2026-11-20 | [Apply](https://lucidmotors.com/careers/search/5290923007?gh_jid=5290923007) |
| **Lucid Motors** | AI/ML Intern, Vehicle Infotainment | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $53-72/hr | ✓ | ✓ | 2026-11-20 | [Apply](https://lucidmotors.com/careers/search/5290923007?gh_jid=5290923007) |
| **Rivian** | ML AI Motor Controls Algorithm Intern | Champaign, IL | Summer 2027 dates not stated |  |  |  | 2026-11-06 | [Apply](https://us-careers-rivian.icims.com/jobs/35896/login) |
| **Rivian** | UIUC Research Park Intern - ML AI Motor Controls Algorithm | Champaign, IL | term dates not stated | $51/hr | ✓ | ✓ | 2026-11-06 | [Apply](https://us-careers-rivian.icims.com/jobs/35896/job) |
| **Zynga** | Ad Research & Measurement Intern | San Mateo, CA | term dates not stated | $38/hr |  |  | 2026-11-25 | [Apply](https://job-boards.greenhouse.io/zyngaearlycareers/jobs/6266006004) |
| **Zynga** | Yield Analyst Intern | San Mateo, CA | term dates not stated | $40/hr |  | ✓ | 2026-11-25 | [Apply](https://job-boards.greenhouse.io/zyngaearlycareers/jobs/6255459004) |
| **Applied Materials** | Data Analyst Intern | Santa Clara, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-28 | [Apply](https://amat.wd1.myworkdayjobs.com/External/job/Santa-ClaraCA/Summer-2027-Data-Finance-Analyst-Intern--Bachelor-s--Santa-Clara--CA-_R2626652) |
| **Applied Materials** | Product Line Management Intern 🆕 | Santa Clara, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-04 | [Apply](https://amat.wd1.myworkdayjobs.com/External/job/Santa-ClaraCA/Summer-2027-Product-Line-Management-Intern--Bachelor-s--Santa-Clara--CA-_R2632872) |

_+69 more in the full list._

</details>

<details>
<summary><strong>📈 Finance / Investment / Quant</strong> (16)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Adobe** | 2027 Intern - FP&A Finance & Reporting 🆕 | San Jose | term dates not stated |  |  | ? | 2026-11-10 | [Apply](https://adobe.wd5.myworkdayjobs.com/external_experienced/job/San-Jose/XMLNAME-2027-Intern---FP-A-Finance---Reporting_R173005) |
| **Salesforce** | Summer 2027 Intern - Product Solutions & Strategy: Financial Services | California - San Francisco | Summer 2027 dates not stated | $54-57/hr | ✓ | ✓ | 2026-11-30 | [Apply](https://salesforce.wd12.myworkdayjobs.com/External_Career_Site/job/California---San-Francisco/Summer-2027-Intern---Product-Solutions---Strategy--Financial-Services_JR369852-1) |
| **Waymo** | Summer Intern - Driver Understanding and Evaluation - Large Model Evaluation 🆕 | Mountain View, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-25 | [Apply](https://careers.withwaymo.com/jobs?gh_jid=8415223) |
| **Teza Technologies** | Quantitative Research Intern 🆕 | London, UK; Austin, TX +2 | Summer 2027 dates not stated |  | ✓ | ✓ | 2026-12-04 | [Apply](https://jobs.ashbyhq.com/teza-technologies/97aa06da-19b6-4baf-b8e4-4cd3b7f229b8/application?embed=true) |
| **Tower Research Capital** | Finance Intern | New York | term dates not stated |  |  | ✓ | 2026-11-10 | [Apply](https://www.tower-research.com/open-positions/?gh_jid=8372658) |
| **Citi** | Markets Analyst Intern - Quantitative Analysis | NYC; New York, NY | Summer 2027 dates not stated |  |  | ? | 2026-11-28 | [Apply](https://citi.wd5.myworkdayjobs.com/2/job/New-York-New-York-United-States/Markets---Quantitative-Analysis--Summer-Analyst---New-York-City---US--2027_25928747) |
| **Goldman Sachs** | Summer Analyst Intern - Multiple Teams | Albany, NY | Summer 2027 dates not stated; 9-week program |  |  | ✓ | 2026-11-18 | [Apply](https://higher.gs.com/roles/189373?type=students) |
| **CME Group** | IT Asset Management Intern - Summer 2027 🆕 | Chicago - 20 S. Wacker | Summer 2027 dates not stated |  |  | ? | 2026-11-13 | [Apply](https://cmegroup.wd1.myworkdayjobs.com/cme_careers/job/Chicago---20-S-Wacker/IT-Asset-Management-Intern---Summer-2027_34985-1) |
| **Nasdaq** | Market Intelligence Desk Intern - Capital Markets, 2027 Summer Internship 🆕 | USA - New York City - New York | Summer 2027 dates not stated |  |  | ? | 2026-12-02 | [Apply](https://nasdaq.wd1.myworkdayjobs.com/Global_External_Site/job/USA---New-York-City---New-York/Market-Intelligence-Desk-Intern---Capital-Markets--2027-Summer-Internship_R0027331) |
| **State Street** | Enterprise Risk Management – Interest Rate Risk Intern | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://statestreet.wd1.myworkdayjobs.com/Global/job/Boston-Massachusetts/State-Street-Enterprise-Risk-Management---Interest-Rate-Risk-Internship---Summer-2027_R-801738) |
| **Vanguard** | Investment Management Fintech Strategies Intern | Malvern, PA | term dates not stated |  |  | ? | 2026-12-01 | [Apply](https://vanguard.wd5.myworkdayjobs.com/en-US/contractors_restricted/job/Malvern-PA/Investment-Management-Fintech-Strategies--IMFS--Internship_183331) |
| **GCM Grosvenor** | 2027 Credit Summer Intern | Chicago, Illinois, United States | Summer 2027 dates not stated; 10-week program | $34-35/hr |  | ✓ | 2026-11-20 | [Apply](https://job-boards.greenhouse.io/gcmgrosvenor/jobs/8208687003) |
| **Ramp** | Risk Strategy Intern | New York, NY (HQ) | term dates not stated; 12+ weeks, so a late-July start would run into October | $46/hr | ✓ | ✓ | 2026-11-13 | [Apply](https://jobs.ashbyhq.com/ramp/b87e898f-8d8b-447d-b3d5-9073ccf7d109) |
| **Robinhood** | Capital Markets Intern (Summer 2027) | New York, NY | Summer 2027 dates not stated | $33/hr |  | ✓ | 2026-12-01 | [Apply](https://boards.greenhouse.io/robinhood/jobs/8417892?t=gh_src=&gh_jid=8417892) |
| **Robinhood** | Corporate Finance Intern (Summer 2027) | New York, NY | Summer 2027 dates not stated | $33/hr |  |  | 2026-11-13 | [Apply](https://boards.greenhouse.io/robinhood/jobs/8357464?t=gh_src=&gh_jid=8357464) |
| **Robinhood** | Investor Relations Intern (Summer 2027) | New York, NY | Summer 2027 dates not stated | $33/hr |  | ✓ | 2026-12-01 | [Apply](https://boards.greenhouse.io/robinhood/jobs/8421891?t=gh_src=&gh_jid=8421891) |

</details>

---

## 🆕 New since last scan

| Company | Role | Track | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|---|
| **NVIDIA** | AI Developer Technology Engineering Intern - 2027 🆕 | Software | 3 Locations | term dates not stated |  |  | ? | 2026-11-06 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shenzhen/AI-Developer-Technology-Engineering-Intern---2027_JR2024818) |
| **CME Group** | Cyber Defense Response Intern - Summer 2027 🆕 | Software | 2 Locations | Summer 2027 dates not stated |  |  | ? | 2026-11-18 | [Apply](https://cmegroup.wd1.myworkdayjobs.com/cme_careers/job/Chicago---20-S-Wacker/Cyber-Defense-Response-Intern---Summer-2026_35062-1) |
| **CME Group** | Software Engineering Fellowship - Summer 2027 🆕 | Software | Chicago - 20 S. Wacker | Summer 2027 dates not stated |  |  | ? | 2026-11-12 | [Apply](https://cmegroup.wd1.myworkdayjobs.com/cme_careers/job/Chicago---20-S-Wacker/Software-Engineering-Fellowship---Summer-2027_34824) |
| **T-Mobile** | Software Engineering AI & Data Intelligence Intern 🆕 | Software | Bellevue, WA | Summer 2027 dates not stated |  |  | ? | 2026-12-04 | [Apply](https://tmobile.wd1.myworkdayjobs.com/External/job/Bellevue-Washington/Summer-2027-Software-Engineering--AI---Data-Intelligence-Internship_REQ384364) |
| **T-Mobile** | Summer 2027 Software Engineering - AI & Data Intelligence Internship 🆕 | Software | Bellevue, WA | Summer 2027 dates not stated |  |  | ? | 2026-12-04 | [Apply](https://tmobile.wd1.myworkdayjobs.com/en-US/external/job/Bellevue-Washington/Summer-2027-Software-Engineering--AI---Data-Intelligence-Internship_REQ384364) |
| **T-Mobile** | Summer 2027 Software Engineering Intern 🆕 | Software | Atlanta, GA | Summer 2027 dates not stated |  |  | ? | 2026-12-04 | [Apply](https://tmobile.wd1.myworkdayjobs.com/en-US/external/job/Atlanta-Georgia/Summer-2027-Software-Engineering-Intern_REQ384169) |
| **Carrier** | Digital Technology Intern 🆕 | Software | Palm Beach Gardens, FL; Atlanta, GA | Summer 2027 dates not stated |  |  | ? | 2026-11-25 | [Apply](https://carrier.wd5.myworkdayjobs.com/jobs/job/CAF77-CCS---CIB-13995-Pasteur-Boulevard-Palm-Beach-Gardens-FL-33418-USA/Digital-Technology-Intern---Summer_30222631) |
| **General Dynamics** | Security Technical Intern 🆕 | Software | Windsor Mill, MD | Summer 2027 dates not stated |  |  | ? | 2026-12-05 | [Apply](https://gdit.wd5.myworkdayjobs.com/en-US/external_career_site/job/USA-MD-Windsor-Mill----2270-Rolling-Run-Dr-MDS070/Security-Technical-Intern_RQ231525-1) |
| **RTX** | Engineering Intern Summer 2027 - Agile Software Development - Onsite 🆕 | Software | East Hartford, CT | Summer 2027 dates not stated |  |  | ? | 2026-12-02 | [Apply](https://globalhr.wd5.myworkdayjobs.com/en-US/rec_rtx_ext_gateway/job/US-CT-EAST-HARTFORD-ETC--400-Main-St--BLDG-ETC/Engineering-Intern-Summer-2027---Agile-Software-Development---Onsite_01885359) |
| **RTX** | Intern Summer 2027 - Engineering - Agile Software Development - Onsite 🆕 | Software | East Hartford, CT | Summer 2027 dates not stated |  |  | ? | 2026-12-03 | [Apply](https://globalhr.wd5.myworkdayjobs.com/en-US/rec_rtx_ext_gateway/job/US-CT-EAST-HARTFORD-ETC--400-Main-St--BLDG-ETC/Intern-Summer-2027----Engineering---Agile-Software-Development---Onsite_01884052) |
| **NVIDIA** | Agentic AI Engineer Intern - Summer 2027 🆕 | Data | Canada; Santa Clara, CA +2 | Summer 2027 dates not stated | $62/hr |  | ? | 2026-12-04 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Agentic-AI-Engineer-Intern---Summer-2027_JR2028524) |
| **CME Group** | Data & Analytics Intern 🆕 | Data | Chicago, IL | Summer 2027 dates not stated |  |  | ? | 2026-12-03 | [Apply](https://cmegroup.wd1.myworkdayjobs.com/en-US/cme_careers/job/Chicago---20-S-Wacker/Data---Analytics-Intern---Summer-2027_35094) |
| **CME Group** | Data & Analytics Intern - Summer 2027 🆕 | Data | Chicago - 20 S. Wacker | Summer 2027 dates not stated |  |  | ? | 2026-12-03 | [Apply](https://cmegroup.wd1.myworkdayjobs.com/cme_careers/job/Chicago---20-S-Wacker/Data---Analytics-Intern---Summer-2027_35094) |
| **KeyBank** | 2027 Summer Analytics and Quantitative Modeling Internship- Cleveland 🆕 | Data | Cleveland, OH | Summer 2027 dates not stated |  |  | ? | 2026-12-04 | [Apply](https://keybank.wd5.myworkdayjobs.com/en-US/invite-only_career_site/job/Cleveland-OH/XMLNAME-2027-Summer-Analytics-and-Quantitative-Modeling-Internship--Cleveland_R-41380-1) |
| **Cambridge Associates** | Data Science & AI Engineer Internship Program 🆕 | Data | Boston, MA | term dates not stated |  |  | ? | 2026-12-03 | [Apply](https://cambridgeassociates.wd5.myworkdayjobs.com/en-US/handshake/job/Boston/Data-Science---AI-Engineer-Internship-Program_JR0000493) |
| **Applied Materials** | Product Line Management Intern 🆕 | Data | Santa Clara, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-04 | [Apply](https://amat.wd1.myworkdayjobs.com/External/job/Santa-ClaraCA/Summer-2027-Product-Line-Management-Intern--Bachelor-s--Santa-Clara--CA-_R2632872) |
| **ASML** | Repair and Reuse Database Intern 🆕 | Data | San Diego, CA | term dates not stated |  |  | ? | 2026-12-04 | [Apply](https://asml.wd3.myworkdayjobs.com/asmlext1/job/San-Diego-CA-USA/Internship--Repair---Reuse-Database_J-00358614) |
| **Keysight** | Machine Learning Engineer - Internship 🆕 | Data | Santa Rosa, CA | term dates not stated | $64-69/hr | ✓ | ✓ | 2026-12-04 | [Apply](https://careers-keysight.icims.com/jobs/60404/job) |
| **Motorola Solutions** | Data Scientist Intern - Summer 2027 Internship Program 🆕 | Data | Schaumburg, IL | Summer 2027 dates not stated |  |  | ? | 2026-12-03 | [Apply](https://motorolasolutions.wd5.myworkdayjobs.com/en-US/careers/job/Schaumburg-IL/Data-Scientist-Intern--Summer-2027-Internship-Program-_R71024) |
| **T-Mobile** | Summer 2027 Data Science Internship 🆕 | Data | Frisco, TX +1 | Summer 2027 dates not stated |  |  | ? | 2026-12-03 | [Apply](https://tmobile.wd1.myworkdayjobs.com/en-US/external/job/Frisco-Texas/Summer-2027-Data-Science-Internship_REQ384028) |
| **General Motors** | 2027 Summer Intern - AI Acceleration Engineering 🆕 | Data | Warren, MI | Summer 2027 dates not stated |  |  | ? | 2026-12-04 | [Apply](https://generalmotors.wd5.myworkdayjobs.com/en-US/careers_gm/job/Warren-Michigan-United-States-of-America/XMLNAME-2027-Summer-Intern---AI-Acceleration-Engineering_JR-202625048) |
| **General Motors** | AI Acceleration Engineering Intern 🆕 | Data | Warren, MI | Summer 2027 dates not stated |  |  | ? | 2026-12-04 | [Apply](https://generalmotors.wd5.myworkdayjobs.com/Careers_GM/job/Warren-Michigan-United-States-of-America/XMLNAME-2027-Summer-Intern---AI-Acceleration-Engineering_JR-202625048) |
| **Roche** | Computational Science and Informatics Intern - Computational Science and Informatics - Pathology Lab Solution 🆕 | Data | Santa Clara, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-04 | [Apply](https://roche.wd3.myworkdayjobs.com/roche-ext/job/Santa-Clara/XMLNAME-2027-Summer-Intern---Roche-Diagnostic-Solution--RDS---Computational-Science-and-Informatics--CSI----Pathology-Lab-Solution_202611-129666) |
| **Adobe** | 2027 Intern - FP&A Finance & Reporting 🆕 | Finance | San Jose | term dates not stated |  |  | ? | 2026-11-10 | [Apply](https://adobe.wd5.myworkdayjobs.com/external_experienced/job/San-Jose/XMLNAME-2027-Intern---FP-A-Finance---Reporting_R173005) |
| **Waymo** | Summer Intern - Driver Understanding and Evaluation - Large Model Evaluation 🆕 | Finance | Mountain View, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-25 | [Apply](https://careers.withwaymo.com/jobs?gh_jid=8415223) |
| **Teza Technologies** | Quantitative Research Intern 🆕 | Finance | London, UK; Austin, TX +2 | Summer 2027 dates not stated |  | ✓ | ✓ | 2026-12-04 | [Apply](https://jobs.ashbyhq.com/teza-technologies/97aa06da-19b6-4baf-b8e4-4cd3b7f229b8/application?embed=true) |
| **CME Group** | IT Asset Management Intern - Summer 2027 🆕 | Finance | Chicago - 20 S. Wacker | Summer 2027 dates not stated |  |  | ? | 2026-11-13 | [Apply](https://cmegroup.wd1.myworkdayjobs.com/cme_careers/job/Chicago---20-S-Wacker/IT-Asset-Management-Intern---Summer-2027_34985-1) |
| **Nasdaq** | Market Intelligence Desk Intern - Capital Markets, 2027 Summer Internship 🆕 | Finance | USA - New York City - New York | Summer 2027 dates not stated |  |  | ? | 2026-12-02 | [Apply](https://nasdaq.wd1.myworkdayjobs.com/Global_External_Site/job/USA---New-York-City---New-York/Market-Intelligence-Desk-Intern---Capital-Markets--2027-Summer-Internship_R0027331) |


<details>
<summary>50 roles no longer found this scan</summary>

- Northrop Grumman — Software Engineer Intern (ask; first seen 2026-11-03)
- Tyler Technologies — Software Development Intern (ask; first seen 2026-11-03)
- RTX — Software Engineering Intern - Summer 2027 (ask; first seen 2026-11-03)
- Northrop Grumman — 2027 Software Engineering Intern - Boulder CO (ask; first seen 2026-11-03)
- Booz Allen Hamilton — University - 2027 Summer Games Software Developer Intern - Dayton - OH (ask; first seen 2026-11-03)
- John Deere — Product Engineering Student Intern - Product Engineering (ask; first seen 2026-11-05)
- PayPal — Machine Learning Engineer Intern (ask; first seen 2026-11-05)
- PayPal — Software Engineer Intern (ask; first seen 2026-11-05)
- PayPal — Data Scientist Intern (ask; first seen 2026-11-05)
- John Deere — Product Engineering Student Intern (ask; first seen 2026-11-05)
- DraftKings — Software Engineer Intern (ask; first seen 2026-11-05)
- PayPal — Cybersecurity Intern (ask; first seen 2026-11-05)
- PayPal — Data Scientist Intern - Summer 2027 (ask; first seen 2026-11-05)
- PayPal — Software Engineer Intern - Summer 2027 (ask; first seen 2026-11-05)
- PayPal — Machine Learning Engineer Intern - Summer 2027 (ask; first seen 2026-11-05)
- Shield AI — Software Engineer Intern Co-op (ask; first seen 2026-11-06)
- Walmart — USA Summer 2027 Corporate Intern: Last Mile Delivery Data Science Intern (ask; first seen 2026-11-06)
- Carrier — Data Analytics Intern - Summer (ask; first seen 2026-11-10)
- General Motors — 2027 Summer Intern - Machine Learning Engineer - AV/AI Platform (ask; first seen 2026-11-14)
- RTX — 2027 Summer Intern - Software Engineering - Onsite (ask; first seen 2026-11-17)
- Cisco — AI Researcher II - Intern - United States (ask; first seen 2026-11-20)
- Motorola Solutions — Mission Critical Networks Software Engineer - Summer 2027 Internship (ask; first seen 2026-11-23)
- Leidos — Software Engineering & AI Intern (ask; first seen 2026-12-02)
- NVIDIA — Research and Engineering Intern - Agentic Systems Intelligence (ask; first seen 2026-12-02)
- S&P Global — Managed Data Services Intern - Ilevel - GP Mds (ask; first seen 2026-12-02)
- Voya — Summer Student Intern - Mortgage Derivatives (ask; first seen 2026-12-02)
- Samsung — 5G Network Intelligence and Automation Intern (ask; first seen 2026-12-02)
- TransUnion — Data Science and Analytics Intern (ask; first seen 2026-12-02)
- TransUnion — Data Analyst Intern (ask; first seen 2026-12-02)
- NVIDIA — AI and Quant Devtech Engineering Intern (ask; first seen 2026-12-02)
- Samsung — 5G vRAN Automation Intern (ask; first seen 2026-12-02)
- Voya — Summer Student Intern - Risk Analytics and Reporting (ask; first seen 2026-12-02)
- ASML — AI & Computational Science Intern (ask; first seen 2026-12-02)
- GE — Enterprise Optimization Intern (ask; first seen 2026-12-02)
- General Dynamics — AI/ML Data Science and Engineering Intern (ask; first seen 2026-12-02)
- Cboe — DevOps Intern (ask; first seen 2026-12-02)
- Activision Blizzard — Game Systems Engineering Intern (ask; first seen 2026-12-02)
- RTX — Software Engineering Co-op - Summer /Fall 2027 (flex; first seen 2026-12-02)
- General Motors — 2027 Summer Intern - Software Verification Engineer - AV/AI Platform (ask; first seen 2026-12-02)
- Cisco — Data Engineer I - Intern - United States (ask; first seen 2026-12-02)
- Marsh McLennan — Data Science Intern (ask; first seen 2026-12-02)
- Tapestry — Data Analyst Intern (ask; first seen 2026-12-03)
- Waymo — Depot Automation Intern (ask; first seen 2026-12-04)
- Waymo — Agentic AI Intern (ask; first seen 2026-12-04)
- General Dynamics — Technical Writer / Data Analytics Analyst Intern (ask; first seen 2026-12-04)
- Piper Sandler — Equities Trading Technology Intern (ask; first seen 2026-12-04)
- TikTok — Machine Learning Engineer Intern - E-Commerce Recommendation Mall - 2027 Start (ask; first seen 2026-12-04)
- NVIDIA — Technical Program Management Intern - Summer 2027 (ask; first seen 2026-12-04)
- Teza Technologies — Teza 2027 "Quantitative Research" Internship (ask; first seen 2026-12-04)
- Nuveen — 2027 Intern, Energy Infrastructure Credit (ask; first seen 2026-12-04)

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

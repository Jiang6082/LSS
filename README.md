# LSS — Late-Summer Internship Scanner

Scans for **US internships at well-known firms** in **software engineering, product management, data/analytics and finance/investment** that can run **after an early-summer internship: starting mid/late July 2027 and ending by 2027-09-30**. Sister project of [QJS](https://github.com/Jiang6082/QJS), [PTS](https://github.com/Jiang6082/PTS) and [ECS](https://github.com/Jiang6082/ECS).

**Filters:** US only (incl. US-remote) · known firms only ([list](inputs/known_firms.json)) · pay ≥ $30/hr when the posting states pay · undergrad roles (PhD / MBA / master's-only excluded) · titles naming C++, Java, iOS/Android, embedded or hardware skipped (Python-friendly) · posted in the last 30 days (undated postings kept) · window 2027-07-13 → 2027-09-30 ([config](inputs/config.json))

> **Last scan:** 2026-12-04 &nbsp;•&nbsp; **0 dates fit** &nbsp;•&nbsp; **2 flexible / near miss** &nbsp;•&nbsp; **389 summer, dates not stated** &nbsp;•&nbsp; **34 new** &nbsp;•&nbsp; 6 closed postings dropped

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
| **RTX** | Software Engineering Co-op - Summer /Fall 2027 | Cedar Rapids, IA | posting mentions "Summer /Fall" |  |  | ? | 2026-12-01 | [Apply](https://globalhr.wd5.myworkdayjobs.com/en-US/rec_rtx_ext_gateway/job/US-IA-CEDAR-RAPIDS-131--5450-C-Ave-NE--BLDG-131/Software-Engineering-Co-op--Summer--Fall-2027-_01879739) |

</details>

---

## ⚪ Summer 2027 — dates not stated

389 roles. The first 60 per track are below; the full list is in [reports/summer_dates_not_stated.md](reports/summer_dates_not_stated.md).

<details>
<summary><strong>💻 Software Engineering</strong> (230)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Activision Blizzard** | Data Platform Engineering Intern | Irvine, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-21 | [Apply](https://xboxgaming.wd1.myworkdayjobs.com/Blizzard_External_Careers/job/Irvine---Blizzard---Blizzard-Way/Blizzard-2027-Summer-Internships---Data-Platform-Engineering_R028358) |
| **Activision Blizzard** | Data Platform Engineering Intern - Data Platform Engineering | Irvine, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-16 | [Apply](https://xboxgaming.wd1.myworkdayjobs.com/Blizzard_External_Careers/job/Irvine---Blizzard---Blizzard-Way/Blizzard-2027-Summer-Internships---Data-Platform-Engineering_R028358) |
| **Activision Blizzard** | Game Systems Engineering Intern | United States | Summer 2027 dates not stated |  |  | ? | 2026-11-13 | [Apply](https://xboxgaming.wd1.myworkdayjobs.com/External/job/Middleton/Activision-2027-Summer-Internships---Game-Systems-Engineering_R028106) |
| **Activision Blizzard** | Site Reliability Engineering Intern | Irvine, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://xboxgaming.wd1.myworkdayjobs.com/Blizzard_External_Careers/job/Irvine---Blizzard---Blizzard-Way/Blizzard-2027-Summer-Internships---Site-Reliability-Engineering_R028427) |
| **Amazon** | Software Developer Engineer Intern | San Jose, CA; San José Province, San José, Costa Rica | term dates not stated |  | ✓ | ✓ | 2026-11-30 | [Apply](https://amazon.jobs/en/jobs/10617199/software-dev-engineer-intern) |
| **Amazon** | Software Engineering Intern 🆕 | San Francisco, CA; San Francisco, California, USA | Summer 2027 dates not stated |  |  | ✓ | 2026-12-04 | [Apply](https://www.amazon.jobs/en/jobs/10619681/software-engineering-intern) |
| **Microsoft** | Software Engineer Intern, Fullstack Product (Web + Services) | Multiple Locations, United States; Redmond, WA | Summer 2027 dates not stated | $33/hr | ✓ | ✓ | 2026-12-01 | [Apply](https://apply.careers.microsoft.com/careers?query=intern&start=0&location=untied+states&sort_by=relevance&filter_include_remote=1&filter_include_relocation=0&pid=1970393556922922) |
| **NVIDIA** | Business Operations Innovation Intern - Software and Services Operations - 2027 | Santa Clara, CA | term dates not stated | $62/hr |  | ? | 2026-11-30 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Business-Operations-Innovation-Intern--Software-and-Services-Operations---2027_JR2029794) |
| **NVIDIA** | Developer Relationship Management Intern - NVIDIA DRIVE Automotive - Summer 2027 | Santa Clara, CA | Summer 2027 dates not stated | $62/hr |  | ? | 2026-11-30 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Developer-Relationship-Management-Intern--NVIDIA-DRIVE-Automotive---Summer-2027_JR2029332) |
| **NVIDIA** | Developer Technology Intern | Canada; Santa Clara, CA +4 | Summer 2027 dates not stated |  |  | ? | 2026-11-25 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Developer-Technology-Intern--AI---Summer-2027_JR2030178) |
| **NVIDIA** | Developer Technology Intern - AI - Summer 2027 | Santa Clara, CA | Summer 2027 dates not stated | $62/hr |  | ✓ | 2026-11-24 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Developer-Technology-Intern--AI---Summer-2027_JR2030178) |
| **NVIDIA** | Developer Technology Intern, AI | Santa Clara, CA | Summer 2027 dates not stated |  |  | ✓ | 2026-11-24 | [Apply](https://jobs.nvidia.com/careers/job/893398824101) |
| **NVIDIA** | NVIDIA 2027 Internships: Software Engineering | Santa Clara, CA | term dates not stated | $62/hr |  | ? | 2026-08-19 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/NVIDIA-2027-Internships--Software-Engineering_JR2023495) |
| **NVIDIA** | NVIDIA 2027 Internships: Systems Software Engineering | Santa Clara, CA; US, CA, Santa Clara | term dates not stated | $62/hr |  | ? | 2026-11-25 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/NVIDIA-2027-Internships--Systems-Software-Engineering_JR2023492) |
| **NVIDIA** | Research and Engineering Intern - Agentic Systems Intelligence | Austin, TX; Redmond, WA +1 | Summer 2027 dates not stated |  |  | ? | 2026-11-05 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Research-and-Engineering-Intern--Agentic-Systems-Intelligence---Summer-2027_JR2028260) |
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
| **PayPal** | Cybersecurity Intern | San Jose, CA; Scottsdale, AZ +2 | Summer 2027 dates not stated | $32-55/hr | ✓ | ✓ | 2026-11-05 | [Apply](https://paypal.eightfold.ai/careers/job/274922982812) |
| **PayPal** | Software Engineer Intern | Austin, TX; San Jose, CA +8 | Summer 2027 dates not stated | $32-55/hr | ✓ | ✓ | 2026-11-05 | [Apply](https://paypal.eightfold.ai/careers/job/274922982814) |
| **PayPal** | Software Engineer Intern - Summer 2027 | San Jose, CA +4 | Summer 2027 dates not stated |  |  | ? | 2026-11-05 | [Apply](https://paypal.wd1.myworkdayjobs.com/en-US/jobs/job/San-Jose-California-United-States-of-America/Software-Engineer-Intern---Summer-2027_R0138586) |
| **Samsung** | 5G Network Intelligence and Automation Intern | Plano, TX | term dates not stated |  |  | ? | 2026-11-10 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/6555-Excellence-Way-Plano-TX-USA/XMLNAME-5G-Network-Intelligence-and-Automation-Intern_R121959) |
| **Samsung** | 5G vRAN Automation Intern | Plano, TX | term dates not stated |  |  | ? | 2026-11-23 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/6555-Excellence-Way-Plano-TX-USA/XMLNAME-5G-vRAN-Automation-Intern_R122025) |
| **Samsung** | Architecture Research Engineer Intern - MoE Placement for Serving at Scale | San Jose, CA | term dates not stated | $28-68/hr |  |  | 2026-11-18 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8208494003) |
| **Samsung** | Software Development Engineer Intern | Mountain View, CA | term dates not stated |  |  | ? | 2026-11-24 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/645-Clyde-Avenue-Mountain-View-CA-USA/Software-Development-Engineer---Intern_R122018) |
| **Tesla** | CAE Engineer Intern - Drive Systems | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-02 | [Apply](https://www.tesla.com/careers/search/job/291767) |
| **Tesla** | Manufacturing Test and Engineering Software Intern - Manufacturing Test Engineering - Software | Palo Alto, CA; Houston, TX +4 | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://www.tesla.com/careers/search/job/291706) |
| **Tesla** | Software Engineer Intern - Energy Engineering | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-13 | [Apply](https://www.tesla.com/careers/search/job/289796) |
| **Tesla** | Software Engineer Intern - Robotaxi 🆕 | Austin, TX | Summer 2027 dates not stated |  |  | ? | 2026-12-04 | [Apply](https://www.tesla.com/careers/search/job/291830) |
| **Tesla** | Software Engineer Intern - SI Reinforcement Learning | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-07 | [Apply](https://www.tesla.com/careers/search/job/289241) |
| **TikTok** | Site Reliability Engineer Intern, Data Platform, Computer Platform | San Jose, CA | Summer 2027 dates not stated | $45/hr | ✓ | ✓ | 2026-11-10 | [Apply](https://joinbytedance.com/search/7678104426079799557) |
| **TikTok** | Software Engineer Intern, CIS | San Jose, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $45/hr | ✓ | ✓ | 2026-12-01 | [Apply](https://joinbytedance.com/search/7713877957139810613) |
| **Waymo** | Depot Automation Intern 🆕 | SF | Summer 2027 dates not stated |  |  | ? | 2026-11-05 | [Apply](https://careers.withwaymo.com/jobs?gh_jid=8350687) |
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
| **Shield AI** | Software Engineer Intern Co-op | Dallas, TX | Summer 2027 dates not stated; 10-week program |  | ✓ | ✓ | 2026-11-05 | [Apply](https://jobs.ashbyhq.com/shield/a28e047a-ee12-452c-883b-ecd995d1b6b2/application?embed=true) |
| **Shield AI** | Software Engineering Intern | Dallas, TX | Summer 2027 dates not stated | $35-75/hr | ✓ | ✓ | 2026-12-01 | [Apply](https://jobs.ashbyhq.com/shield/f96617c2-a120-4b3b-844d-790fcda42503/application?embed=true) |
| **Skydio** | Autonomy Engineer Intern - Autonomy Infrastructure - Systems and Tools - 2027 - HQ | San Mateo, CA | term dates not stated | $47/hr | ✓ | ✓ | 2026-12-01 | [Apply](https://jobs.ashbyhq.com/skydio/ec82eb16-a5b4-46e7-827a-326b33d7d2cb) |
| **Skydio** | Middleware Software Engineer Intern | San Mateo, CA | Summer 2027 dates not stated | $47/hr | ✓ | ✓ | 2026-11-11 | [Apply](https://jobs.ashbyhq.com/skydio/c85af510-9fe4-4167-a914-c3ab344bef03/application?embed=true) |
| **Skydio** | Systems Engineering Intern | San Mateo, California, United States | term dates not stated | $47/hr | ✓ | ✓ | 2026-11-09 | [Apply](https://jobs.ashbyhq.com/skydio/33f1f123-8cec-4e6a-b125-e8831603a62a) |

_+170 more in the full list._

</details>

<details>
<summary><strong>📱 Product Management</strong> (11)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **NVIDIA** | Technical Program Management Intern - Summer 2027 🆕 | US, CA, Santa Clara | Summer 2027 dates not stated |  |  | ? | 2026-12-03 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Technical-Program-Management-Intern---Summer-2027_JR2026667) |
| **Shield AI** | Program Manager, Intern Experience | Seattle, WA, US | term dates not stated |  |  |  | 2026-11-17 | [Apply](https://jobs.ashbyhq.com/shield/af061c1a-f291-4540-be30-2df5adc22cc5) |
| **State Street** | Liquidity Product Intern - Liquidity Product Team | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-12-02 | [Apply](https://statestreet.wd1.myworkdayjobs.com/Global/job/Boston-Massachusetts/State-Street-Product-Office---Liquidity-Product-Team--Summer-Internship-2027_R-801794) |
| **DocuSign** | Product Manager Intern | SF; Seattle, WA +1 | term dates not stated; 13+ weeks, so a late-July start would run into October | $38-44/hr |  | ✓ | 2026-11-25 | [Apply](https://careers.docusign.com/jobs/30625?icims=1&lang=en-us) |
| **DocuSign** | Product Manager Intern - Abuse Protection | Seattle, WA; SF | term dates not stated; 13+ weeks, so a late-July start would run into October | $38-44/hr |  | ✓ | 2026-11-25 | [Apply](https://careers.docusign.com/jobs/32212?icims=1&lang=en-us) |
| **Trimble** | Product Management Intern | Westminster, CO | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://trimble.wd1.myworkdayjobs.com/en-US/TrimbleCareers/job/US---CO-Westminster/Product-Management-Intern_R58296) |
| **Zebra Technologies** | Product Management Intern, Gen AI | Holtsville, NY | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://zebra.wd501.myworkdayjobs.com/Zebra_careers/job/Holtsville-New-York/XMLNAME-2027-Summer-Internship--US----Gen-AI--Product-Management_JR103655) |
| **CVS Health** | Store Brands Corporate Internship | Woonsocket, RI | Summer 2027 dates not stated |  |  | ? | 2026-11-18 | [Apply](https://cvshealth.wd1.myworkdayjobs.com/CVS_Health_Careers/job/RI---Woonsocket/Store-Brands-Corporate-Internship---Summer-2027_R1106847) |
| **Elevance Health** | Behavioral Health Product Management Intern 🆕 | Atlanta, GA | Summer 2027 dates not stated |  |  | ? | 2026-12-03 | [Apply](https://elevancehealth.wd1.myworkdayjobs.com/ELV-ET/job/GA-ATLANTA-740-W-PEACHTREE-ST-NW/Behavioral-Health-Product-Management-Intern--Summer-2027_JR211600-1) |
| **Philips** | Upstream Product Management Intern | Bedford, MA | Summer 2027 dates not stated |  |  | ? | 2026-11-15 | [Apply](https://philips.wd3.myworkdayjobs.com/jobs-and-careers/job/Bedford-Massachusetts-United-States/Intern---Upstream-Product-Management--MBA---PhD----Bedford--MA---Summer-2027_593145) |
| **Roche** | Product Definition Intern - Multiple Teams | Santa Clara, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-02 | [Apply](https://roche.wd3.myworkdayjobs.com/roche-ext/job/Santa-Clara/XMLNAME-2027-Summer-Intern---Product-Definition----Roche-Diagnostic-Solution--RDS---Computational-Science-and-Informatics--CSI----Pathology-Lab-Solution_202611-130687) |

</details>

<details>
<summary><strong>📊 Data / Analytics / ML</strong> (135)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Amazon** | Data Scientist Intern | Foster City, CA | Summer 2027 dates not stated; 13+ weeks, so a late-July start would run into October |  | ✓ | ✓ | 2026-11-18 | [Apply](https://jobs.lever.co/zoox/c6d372ce-1203-4d34-bd3e-f637e7d23483) |
| **Atlassian** | Financial Data Analyst Intern | SF; San Francisco, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $53/hr |  |  | 2026-12-02 | [Apply](https://careers-americas.icims.com/jobs/27403/financial-data-analyst-intern%2c-2027-summer-u.s./job) |
| **Cisco** | AI Researcher II - Intern - United States | San Francisco, CA +2 | term dates not stated |  |  | ? | 2026-11-30 | [Apply](https://cisco.wd5.myworkdayjobs.com/en-US/cisco_careers/job/San-Francisco-California-US/AI-Researcher-II--Intern----United-States_2032589) |
| **Cisco** | Data Engineer I - Intern - United States | North Carolina, USA | term dates not stated |  |  | ? | 2026-11-30 | [Apply](https://cisco.wd5.myworkdayjobs.com/en-US/cisco_careers/job/RTP-North-Carolina-US/Data-Engineer-I--Intern----United-States_2030131) |
| **Cisco** | Data Engineer I Intern | Research Triangle Park, NC | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://cisco.wd5.myworkdayjobs.com/Cisco_Careers/job/RTP-North-Carolina-US/Data-Engineer-I--Intern----United-States_2030131) |
| **NVIDIA** | AI and Quant Devtech Engineering Intern | Canada; Santa Clara, CA +1 | Summer 2027 dates not stated |  |  | ? | 2026-11-25 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/AI-and-Quant-DevTech-Engineering-Intern---Summer-2027_JR2030517) |
| **NVIDIA** | AI and Quant DevTech Engineering Intern - Summer 2027 | Santa Clara, CA | Summer 2027 dates not stated | $62/hr |  | ? | 2026-11-24 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/AI-and-Quant-DevTech-Engineering-Intern---Summer-2027_JR2030517) |
| **NVIDIA** | Finance AI Engineer Intern | Canada; Santa Clara, CA +1 | Summer 2027 dates not stated |  |  | ? | 2026-11-25 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Finance-AI-Engineering-Intern---Summer-2027_JR2029131) |
| **NVIDIA** | Finance AI Engineering Intern | Santa Clara, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-19 | [Apply](https://nvidia.wd5.myworkdayjobs.com/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Finance-AI-Engineering-Intern---Summer-2027_JR2029131) |
| **NVIDIA** | Finance AI Engineering Intern - Summer 2027 | Santa Clara, CA | Summer 2027 dates not stated | $62/hr |  | ? | 2026-11-19 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Finance-AI-Engineering-Intern---Summer-2027_JR2029131) |
| **NVIDIA** | NVIDIA 2027 Internships: Deep Learning | Santa Clara, CA; US, CA, Santa Clara | term dates not stated | $62/hr |  | ? | 2026-11-25 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/NVIDIA-2027-Internships--Deep-Learning_JR2023497-1) |
| **NVIDIA** | NVIDIA 2027 Internships: Deep Learning Computer Architecture | Santa Clara, CA; US, CA, Santa Clara | term dates not stated | $62/hr |  | ? | 2026-11-25 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/NVIDIA-2027-Internships--Deep-Learning-Computer-Architecture_JR2023491) |
| **PayPal** | Data Scientist Intern | San Jose, CA | Summer 2027 dates not stated | $32-55/hr | ✓ | ✓ | 2026-11-05 | [Apply](https://paypal.eightfold.ai/careers/job/274922982821) |
| **PayPal** | Data Scientist Intern - Summer 2027 | San Jose, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-05 | [Apply](https://paypal.wd1.myworkdayjobs.com/en-US/jobs/job/San-Jose-California-United-States-of-America/Data-Scientist-Intern---Summer-2027_R0138582) |
| **PayPal** | Machine Learning Engineer Intern | San Jose, CA | Summer 2027 dates not stated | $50-59/hr | ✓ | ✓ | 2026-11-05 | [Apply](https://paypal.eightfold.ai/careers/job/274922983149) |
| **PayPal** | Machine Learning Engineer Intern - Summer 2027 | San Jose, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-05 | [Apply](https://paypal.wd1.myworkdayjobs.com/en-US/jobs/job/San-Jose-California-United-States-of-America/Machine-Learning-Engineer-Intern---Summer-2027_R0138581) |
| **Samsung** | AI Data Analyst Intern | Plano, TX | term dates not stated |  |  | ? | 2026-11-06 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/6625-Excellence-Way-Plano-TX-USA/Samsung-Care-AI-Data-Analytic-Intern_R121971-1) |
| **Samsung** | AI Storage Systems Engineering Intern | San Jose, CA | Summer 2027 dates not stated | $28-68/hr | ✓ | ✓ | 2026-12-02 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8221383003) |
| **Samsung** | Architecture Research Engineer Intern, Agentic AI Workload Characterization | San Jose, CA | Summer 2027 dates not stated | $28-68/hr |  |  | 2026-11-18 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8208600003) |
| **Samsung** | Business Intelligence & Data Analytics Intern | Plano, TX | Summer 2027 dates not stated |  | ✓ |  | 2026-11-06 | [Apply](https://sec.wd3.myworkdayjobs.com/en-US/Samsung_Careers/job/6625-Excellence-Way-Plano-TX-USA/Business-Intelligence---Data-Analytics-Intern_R121949) |
| **Samsung** | Care AI Data Analytic Intern | Plano, TX | Summer 2027 dates not stated |  |  | ? | 2026-11-06 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/6625-Excellence-Way-Plano-TX-USA/Samsung-Care-AI-Data-Analytic-Intern_R121971-1) |
| **Samsung** | Data Engineer Intern | Plano, TX | term dates not stated |  | ✓ | ✓ | 2026-11-24 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/6555-Excellence-Way-Plano-TX-USA/Data-Engineer-Intern_R122374) |
| **Samsung** | ePro Business & Data Analyst Intern | Plano, TX | term dates not stated |  |  | ? | 2026-11-08 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/6625-Excellence-Way-Plano-TX-USA/ePro-Business---Data-Analyst-Intern_R121996) |
| **Samsung** | Intern - AI Storage Systems Engineering | San Jose, CA | term dates not stated | $28-68/hr | ✓ | ✓ | 2026-12-02 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8221383003) |
| **Samsung** | Intern - Architecture Research Engineer - Agentic AI Workload Characterization | San Jose, CA | term dates not stated | $28-68/hr |  |  | 2026-11-19 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8208600003) |
| **Samsung** | Intern - LLM Inference Acceleration Architecture - Distributed Memory-Centric Accelerators | San Jose, CA | term dates not stated | $28-68/hr | ✓ |  | 2026-11-19 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8208641003) |
| **Samsung** | LLM Inference Acceleration Architecture Intern - Moe & Attention-FFN Disaggregation | San Jose, CA | term dates not stated | $28-68/hr | ✓ |  | 2026-11-25 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8216717003) |
| **Samsung** | LLM Inference Acceleration Architecture Intern, Distributed Memory-Centric Accelerators | San Jose, CA | Summer 2027 dates not stated | $28-68/hr | ✓ |  | 2026-11-18 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8208641003) |
| **Samsung** | Samsung Care AI Data Analytic Intern | Plano, TX | term dates not stated |  |  | ? | 2026-11-06 | [Apply](https://sec.wd3.myworkdayjobs.com/en-US/samsung_careers/job/6625-Excellence-Way-Plano-TX-USA/Samsung-Care-AI-Data-Analytic-Intern_R121971-1) |
| **TikTok** | Machine Learning Engineer Intern - E-Commerce Recommendation Mall - 2027 Start 🆕 | San Jose, CA | term dates not stated | $60/hr | ✓ | ✓ | 2026-11-11 | [Apply](https://lifeattiktok.com/search/7706693387932633397) |
| **TikTok** | Machine Learning Engineer Intern, Data-Global E-Commerce-Search | San Jose, CA | Summer 2027 dates not stated | $45/hr | ✓ | ✓ | 2026-11-13 | [Apply](https://lifeattiktok.com/search/7698822572474583301) |
| **TikTok** | Machine Learning Engineer Intern, E-Commerce Recommendation Mall | Seattle, WA; San Jose, CA | Summer 2027 dates not stated | $43/hr | ✓ | ✓ | 2026-11-11 | [Apply](https://lifeattiktok.com/search/7694362229701069109) |
| **Waymo** | Agentic AI Intern 🆕 | Mountain View, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-19 | [Apply](https://careers.withwaymo.com/jobs?gh_jid=8401116) |
| **Waymo** | Intern - Multiple Teams | Mountain View, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-06 | [Apply](https://careers.withwaymo.com/jobs?gh_jid=8306779) |
| **Waymo** | Machine Learning Intern - Generative World Models & Controllable Simulation 🆕 | Mountain View, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-06 | [Apply](https://careers.withwaymo.com/jobs?gh_jid=8351210) |
| **Anduril** | Machine Learning Engineer Intern | Santa Ana, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $42-60/hr | ✓ | ✓ | 2026-11-17 | [Apply](https://boards.greenhouse.io/andurilindustries/jobs/5274037007) |
| **SambaNova** | AI Performance Engineer Intern | Austin, TX; San Jose, CA +1 | Summer 2027 dates not stated |  |  |  | 2026-11-25 | [Apply](https://sambanova.ai/company/careers/job-openings?gh_jid=6271183004) |
| **SambaNova** | Machine Learning Engineer Intern | Austin, TX; San Jose, CA +1 | Summer 2027 dates not stated |  |  |  | 2026-11-25 | [Apply](https://sambanova.ai/company/careers/job-openings?gh_jid=6271395004) |
| **Jane Street** | Formal Methods Research and Development Intern 🆕 | NYC | term dates not stated |  | ✗ rust | ✓ | 2026-11-09 | [Apply](https://www.janestreet.com/join-jane-street/apply/8927083002?gh_jid=8927083002) |
| **Baird** | IT Data & Analytics Intern | Milwaukee, WI; Madison, WI | Summer 2027 dates not stated |  |  | ? | 2026-11-06 | [Apply](https://baird.wd1.myworkdayjobs.com/careers/job/WI-Milwaukee/Internship---IT-Data---Analytics--Year-Round-_R20261012-1) |
| **CME Group** | Quantitative Data & AI Analytics Intern | NYC | term dates not stated |  |  | ? | 2026-11-18 | [Apply](https://cmegroup.wd1.myworkdayjobs.com/en-US/cme_careers/job/New-York---300-Vesey-Street/Quantitative-Data---AI-Analytics-Intern---Year-Round_35061) |
| **Federal Reserve** | Data Science Intern | Chicago, IL; Minneapolis, MN | Summer 2027 dates not stated |  |  | ? | 2026-11-09 | [Apply](https://rb.wd5.myworkdayjobs.com/en-US/FRS/job/Chicago-IL/Summer-2027-Intern--PhD-Data-Science-or-Computer-Science_R-0000033634) |
| **Marsh McLennan** | Data Science Intern | Raleigh, NC +1 | term dates not stated |  |  | ? | 2026-11-18 | [Apply](https://mmc.wd1.myworkdayjobs.com/en-US/careers/job/Raleigh---Sugar-Bush/Data-Science-Intern_R_373306) |
| **Nasdaq** | Data Engineering Intern | Denver, CO | Summer 2027 dates not stated |  |  | ? | 2026-11-24 | [Apply](https://nasdaq.wd1.myworkdayjobs.com/Global_External_Site/job/Denver-18-Street/Data-Engineering-Intern---2027-Summer-Internship_R0027379) |
| **S&P Global** | Managed Data Services Intern - Ilevel - GP Mds | Dallas, TX | Summer 2027 dates not stated |  |  | ? | 2026-11-06 | [Apply](https://spgi.wd5.myworkdayjobs.com/en-US/SPGI_Careers/job/Dallas-TX/Summer-intern--iLevel---GP-MDS_332651-1) |
| **The Hartford** | Intern - Model & AI Risk Management | Hartford, CT | term dates not stated |  |  | ? | 2026-12-01 | [Apply](https://thehartford.wd5.myworkdayjobs.com/en-US/careers_external/job/Hartford-CT/Intern--Model---AI-Risk-Management_R2627969) |
| **The Hartford** | Model & AI Risk Management Intern | Hartford, CT | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://thehartford.wd5.myworkdayjobs.com/Careers_External/job/Hartford-CT/Intern--Model---AI-Risk-Management_R2627969) |
| **The Hartford** | Tech & Data Program Summer 2027 - Data Engineer Intern - Charlotte 🆕 | Charlotte, NC | Summer 2027 dates not stated |  |  | ? | 2026-12-03 | [Apply](https://thehartford.wd5.myworkdayjobs.com/en-US/careers_restricted/job/Charlotte-NC/Tech---Data-Program-Summer-2027---Data-Engineer-Intern--Charlotte-_R2626648-1) |
| **Travelers** | Data Science Leadership Development Program - DSLDP Intern | Hartford, CT +1 | term dates not stated |  |  | ? | 2026-11-30 | [Apply](https://travelers.wd5.myworkdayjobs.com/en-US/external/job/CT---Hartford/Data-Science-Leadership-Development-Program--DSLDP--Intern_R-53886-1) |
| **Travelers** | Data Science Leadership Development Program Intern | Hartford, CT; St Paul, MN | term dates not stated |  |  | ? | 2026-11-30 | [Apply](https://travelers.wd5.myworkdayjobs.com/External/job/CT---Hartford/Data-Science-Leadership-Development-Program--DSLDP--Intern_R-53886-1) |
| **Voya** | Summer Student Intern - Risk Analytics and Reporting | Atlanta, GA | Summer 2027 dates not stated |  |  | ? | 2026-11-05 | [Apply](https://godirect.wd5.myworkdayjobs.com/voya_jobs/job/Atlanta-GA/Summer-Student---Risk-Analytics-and-Reporting_JR0033364) |
| **BlackRock** | CUNY Sophomore Intern - Technology - Data Analytics & Modeling | NYC | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://blackrock.wd1.myworkdayjobs.com/BlackRock_Early_Careers_Program/job/New-York-NY/XMLNAME-2027-CUNY-Sophomore-Internship-Program---Technology---Data-Analytics---Modeling---New-York_R267344) |
| **Calamos** | Data Engineering Intern | Naperville, IL | Summer 2027 dates not stated |  |  |  | 2026-11-21 | [Apply](https://recruiting2.ultipro.com/cal1001cala/JobBoard/46b96419-fba6-4dd0-a5fa-715bdfcf845b/OpportunityDetail?opportunityId=fcc43164-f08a-4252-aa1b-4707337a92d4) |
| **Cambridge Associates** | Data Science & AI Engineer Intern 🆕 | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-12-03 | [Apply](https://cambridgeassociates.wd5.myworkdayjobs.com/Handshake/job/Boston/Data-Science---AI-Engineer-Internship-Program_JR0000493) |
| **Fidelity** | Quantitative Development & Data Science Internship 🆕 | Boston, MA +1 | term dates not stated |  |  | ? | 2026-12-03 | [Apply](https://fmr.wd1.myworkdayjobs.com/en-US/targeted/job/200-Seaport-Blvd-Boston-MA/Quantitative-Development---Data-Science-Internship_2134404) |
| **DraftKings** | Data Engineer Intern | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-11-19 | [Apply](https://draftkings.wd1.myworkdayjobs.com/Campus_Career_Portal/job/Boston-MA/Data-Engineer-Intern--Summer-2027-_JR15464) |
| **DraftKings** | Data Engineer Intern - Summer 2027 | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://draftkings.wd1.myworkdayjobs.com/en-US/campus_career_portal/job/Boston-MA/Data-Engineer-Intern--Summer-2027-_JR15464) |
| **Lucid Motors** | AI & Data Intern - Applied AI/Machine Learning | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $53-72/hr | ✓ | ✓ | 2026-11-20 | [Apply](https://lucidmotors.com/careers/search/5290919007?gh_jid=5290919007) |
| **Lucid Motors** | AI/ML Intern - Vehicle Infotainment - Summer 2027 | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $53-72/hr | ✓ | ✓ | 2026-11-20 | [Apply](https://lucidmotors.com/careers/search/5290923007?gh_jid=5290923007) |
| **Lucid Motors** | AI/ML Intern, Vehicle Infotainment | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $53-72/hr | ✓ | ✓ | 2026-11-20 | [Apply](https://lucidmotors.com/careers/search/5290923007?gh_jid=5290923007) |

_+75 more in the full list._

</details>

<details>
<summary><strong>📈 Finance / Investment / Quant</strong> (13)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Teza Technologies** | Teza 2027 "Quantitative Research" Internship 🆕 | London; Yerevan +1 | term dates not stated |  | ✓ | ✓ | 2026-12-04 | [Apply](https://jobs.ashbyhq.com/teza-technologies/97aa06da-19b6-4baf-b8e4-4cd3b7f229b8) |
| **Tower Research Capital** | Finance Intern | New York | term dates not stated |  |  | ✓ | 2026-11-10 | [Apply](https://www.tower-research.com/open-positions/?gh_jid=8372658) |
| **Citi** | Markets Analyst Intern - Quantitative Analysis | NYC; New York, NY | Summer 2027 dates not stated |  |  | ? | 2026-11-28 | [Apply](https://citi.wd5.myworkdayjobs.com/2/job/New-York-New-York-United-States/Markets---Quantitative-Analysis--Summer-Analyst---New-York-City---US--2027_25928747) |
| **Goldman Sachs** | Summer Analyst Intern - Multiple Teams | Albany, NY | Summer 2027 dates not stated; 9-week program |  |  | ✓ | 2026-11-18 | [Apply](https://higher.gs.com/roles/189373?type=students) |
| **State Street** | Enterprise Risk Management – Interest Rate Risk Intern | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://statestreet.wd1.myworkdayjobs.com/Global/job/Boston-Massachusetts/State-Street-Enterprise-Risk-Management---Interest-Rate-Risk-Internship---Summer-2027_R-801738) |
| **Voya** | Summer Student Intern - Mortgage Derivatives | Atlanta, GA | Summer 2027 dates not stated |  |  | ? | 2026-11-09 | [Apply](https://godirect.wd5.myworkdayjobs.com/voya_jobs/job/Atlanta-GA/Summer-Student---Mortgage-Derivatives_JR0033396) |
| **Nuveen** | 2027 Intern, Energy Infrastructure Credit 🆕 | New York, NY - 730 Third Avenue | term dates not stated |  |  | ? | 2026-12-04 | [Apply](https://tiaa.wd1.myworkdayjobs.com/Search/job/New-York-NY---730-Third-Avenue/XMLNAME-2027-Intern--Energy-Infrastructure-Credit_R261000336-1) |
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
| **Amazon** | Software Engineering Intern 🆕 | Software | San Francisco, CA; San Francisco, California, USA | Summer 2027 dates not stated |  |  | ✓ | 2026-12-04 | [Apply](https://www.amazon.jobs/en/jobs/10619681/software-engineering-intern) |
| **Tesla** | Software Engineer Intern - Robotaxi 🆕 | Software | Austin, TX | Summer 2027 dates not stated |  |  | ? | 2026-12-04 | [Apply](https://www.tesla.com/careers/search/job/291830) |
| **Waymo** | Depot Automation Intern 🆕 | Software | SF | Summer 2027 dates not stated |  |  | ? | 2026-11-05 | [Apply](https://careers.withwaymo.com/jobs?gh_jid=8350687) |
| **Piper Sandler** | Equities Trading Technology Intern 🆕 | Software | Greenwich, CT | Summer 2027 dates not stated |  |  | ? | 2026-11-20 | [Apply](https://pipersandler.wd501.myworkdayjobs.com/en-US/Piper_Sandler_Careers/job/Greenwich-CT/XMLNAME-2027-Summer-Internship-Program---Equities-Trading-Technology_R-100804) |
| **Visa** | Associate Cybersecurity Engineer Intern 🆕 | Software | Ashburn, VA | Summer 2027 dates not stated |  |  | ? | 2026-12-04 | [Apply](https://visa.wd5.myworkdayjobs.com/en-US/visa_early_careers/job/US---Ashburn-VA/Associate-Cybersecurity-Engineer--Intern---2027-Ashburn-VA_REF091284W) |
| **Visa** | Associate Cybersecurity Engineer, Intern - 2027 Ashburn VA 🆕 | Software | US - Ashburn, VA | term dates not stated |  |  | ? | 2026-12-03 | [Apply](https://visa.wd5.myworkdayjobs.com/Visa/job/US---Ashburn-VA/Associate-Cybersecurity-Engineer--Intern---2027-Ashburn-VA_REF091284W-1) |
| **Bloomberg Industry Group** | Engineering Intern - News Automation 🆕 | Software | Arlington County, Arlington, VA | term dates not stated |  |  | ? | 2026-12-04 | [Apply](https://bloomberg.wd1.myworkdayjobs.com/Bloombergindustrygroup_External_Career_Site/job/Arlington-VA---1801-S-Bell-INDG/Engineering-Intern---News-Automation_146017) |
| **HP** | Software and Engineering Intern, Imaging and Print 🆕 | Software | Corvallis, OR | Summer 2027 dates not stated |  |  | ? | 2026-11-13 | [Apply](https://hp.wd5.myworkdayjobs.com/en-US/EXTEU-AC-CareerSite/job/Corvallis-Oregon-United-States-of-America/Software-and-Engineering-Intern-Roles---Imaging-and-Print_3168142) |
| **KLA** | Scanning Electron Microscopy Digital Twin Intern 🆕 | Software | Ann Arbor, MI | term dates not stated |  |  | ? | 2026-12-03 | [Apply](https://kla.wd1.myworkdayjobs.com/AnnArbor/job/Ann-Arbor-MI/Internship--Scanning-Electron-Microscopy-Digital-Twin_2642805-1) |
| **GE** | Digital Systems Engineering Intern 🆕 | Software | Bohemia, NY | Summer 2027 dates not stated |  |  | ? | 2026-11-13 | [Apply](https://geaerospace.wd5.myworkdayjobs.com/GE_ExternalSite/job/Bohemia/Digital-Systems-Engineering-Intern---Bohemia--NY---Summer-2027_R5042961-1) |
| **General Dynamics** | Software Development Intern 🆕 | Software | Falls Church, VA | Summer 2027 dates not stated |  |  | ? | 2026-12-03 | [Apply](https://gdit.wd5.myworkdayjobs.com/gdit_earlytalent/job/USA-VA-Falls-Church/Summer-2027-Software-Development-Internship--_RQ225215-1) |
| **Hyundai** | ADAS Software Engineer Intern 🆕 | Software | Superior Township, MI | Summer 2027 dates not stated |  | ✓ |  | 2026-12-03 | [Apply](https://careers-americas.hyundai.com/hatci/job/Superior-Charter-Township-ADAS-Software-Engineering-Intern-(Internship-Summer-2027)-MI-48198/1455680500/?ats=successfactors) |
| **Illinois Tool Works** | Software Engineering Intern, PWS 🆕 | Software | Appleton, WI | Summer 2027 dates not stated |  |  | ? | 2026-11-20 | [Apply](https://itw.wd5.myworkdayjobs.com/external/job/Appleton-822-Comm/Software-Engineering-Intern---PWS_JR9516) |
| **Johnson Controls** | Digital Engineering Intern 🆕 | Software | New Freedom, PA | Summer 2027 dates not stated |  |  | ? | 2026-12-03 | [Apply](https://jci.wd5.myworkdayjobs.com/JCI/job/New-Freedom-Pennsylvania-United-States-of-America/Digital-Engineering-Intern_WD30286512) |
| **Northrop Grumman** | 2027 Software Engineering Intern - Chandler AZ 🆕 | Software | Chandler, AZ | term dates not stated |  |  | ? | 2026-12-02 | [Apply](https://ngc.wd1.myworkdayjobs.com/en-US/northrop_grumman_external_site/job/United-States-Arizona-Chandler/XMLNAME-2027-Software-Engineering-Intern---Chandler-AZ_R10262806-1) |
| **NVIDIA** | Technical Program Management Intern - Summer 2027 🆕 | Product | US, CA, Santa Clara | Summer 2027 dates not stated |  |  | ? | 2026-12-03 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Technical-Program-Management-Intern---Summer-2027_JR2026667) |
| **Elevance Health** | Behavioral Health Product Management Intern 🆕 | Product | Atlanta, GA | Summer 2027 dates not stated |  |  | ? | 2026-12-03 | [Apply](https://elevancehealth.wd1.myworkdayjobs.com/ELV-ET/job/GA-ATLANTA-740-W-PEACHTREE-ST-NW/Behavioral-Health-Product-Management-Intern--Summer-2027_JR211600-1) |
| **TikTok** | Machine Learning Engineer Intern - E-Commerce Recommendation Mall - 2027 Start 🆕 | Data | San Jose, CA | term dates not stated | $60/hr | ✓ | ✓ | 2026-11-11 | [Apply](https://lifeattiktok.com/search/7706693387932633397) |
| **Waymo** | Agentic AI Intern 🆕 | Data | Mountain View, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-19 | [Apply](https://careers.withwaymo.com/jobs?gh_jid=8401116) |
| **Waymo** | Machine Learning Intern - Generative World Models & Controllable Simulation 🆕 | Data | Mountain View, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-06 | [Apply](https://careers.withwaymo.com/jobs?gh_jid=8351210) |
| **Jane Street** | Formal Methods Research and Development Intern 🆕 | Data | NYC | term dates not stated |  | ✗ rust | ✓ | 2026-11-09 | [Apply](https://www.janestreet.com/join-jane-street/apply/8927083002?gh_jid=8927083002) |
| **The Hartford** | Tech & Data Program Summer 2027 - Data Engineer Intern - Charlotte 🆕 | Data | Charlotte, NC | Summer 2027 dates not stated |  |  | ? | 2026-12-03 | [Apply](https://thehartford.wd5.myworkdayjobs.com/en-US/careers_restricted/job/Charlotte-NC/Tech---Data-Program-Summer-2027---Data-Engineer-Intern--Charlotte-_R2626648-1) |
| **Cambridge Associates** | Data Science & AI Engineer Intern 🆕 | Data | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-12-03 | [Apply](https://cambridgeassociates.wd5.myworkdayjobs.com/Handshake/job/Boston/Data-Science---AI-Engineer-Internship-Program_JR0000493) |
| **Fidelity** | Quantitative Development & Data Science Internship 🆕 | Data | Boston, MA +1 | term dates not stated |  |  | ? | 2026-12-03 | [Apply](https://fmr.wd1.myworkdayjobs.com/en-US/targeted/job/200-Seaport-Blvd-Boston-MA/Quantitative-Development---Data-Science-Internship_2134404) |
| **Bloomberg Industry Group** | Engineering Intern - AI Enablement 🆕 | Data | Arlington, VA | term dates not stated |  |  | ? | 2026-12-02 | [Apply](https://bloomberg.wd1.myworkdayjobs.com/en-US/bloombergindustrygroup_external_career_site/job/Arlington-VA---1801-S-Bell-INDG/Engineering-Intern---AI-Enablement_145846) |
| **Keysight** | Machine Learning Engineer Intern 🆕 | Data | Santa Rosa, CA | Summer 2027 dates not stated | $64-69/hr | ✓ | ✓ | 2026-12-04 | [Apply](https://jobs.keysight.com/jobs/60404?icims=1&lang=en-us) |
| **KLA** | Internship: Machine Learning / AI Intern: Physics-Informed Modeling of Wafer Shape and Bonding-Induced Overlay 🆕 | Data | Ann Arbor, MI | term dates not stated |  |  | ? | 2026-12-03 | [Apply](https://kla.wd1.myworkdayjobs.com/en-US/annarbor/job/Ann-Arbor-MI/Internship--Machine-Learning---AI-Intern--Physics-Informed-Modeling-of-Wafer-Shape-and-Bonding-Induced-Overlay_2642804-1) |
| **KLA** | Machine Learning / AI Intern: Physics-Informed Modeling of Wafer Shape and 🆕 | Data | Ann Arbor, MI | term dates not stated |  |  | ? | 2026-12-03 | [Apply](https://kla.wd1.myworkdayjobs.com/AnnArbor/job/Ann-Arbor-MI/Internship--Machine-Learning---AI-Intern--Physics-Informed-Modeling-of-Wafer-Shape-and-Bonding-Induced-Overlay_2642804-1) |
| **Motorola Solutions** | Data Scientist Intern 🆕 | Data | Schaumburg, IL | Summer 2027 dates not stated |  |  | ? | 2026-12-03 | [Apply](https://motorolasolutions.wd5.myworkdayjobs.com/Careers/job/Schaumburg-IL/Data-Scientist-Intern--Summer-2027-Internship-Program-_R71024) |
| **T-Mobile** | Data Science Intern 🆕 | Data | Frisco, TX; Overland Park, KS | Summer 2027 dates not stated |  |  | ? | 2026-12-03 | [Apply](https://tmobile.wd1.myworkdayjobs.com/External/job/Frisco-Texas/Summer-2027-Data-Science-Internship_REQ384028) |
| **General Dynamics** | Technical Writer / Data Analytics Analyst Intern 🆕 | Data | Bossier City, LA | Summer 2027 dates not stated |  |  | ? | 2026-12-03 | [Apply](https://gdit.wd5.myworkdayjobs.com/gdit_earlytalent/job/USA-LA-Bossier-City/Intern---Technical-Writer---Data-Analytics-Analyst_RQ233170) |
| **Northrop Grumman** | Computer Systems Analyst Intern 🆕 | Data | Linthicum Heights, MD | Summer 2027 dates not stated |  |  | ? | 2026-12-03 | [Apply](https://ngc.wd1.myworkdayjobs.com/Northrop_Grumman_External_Site/job/United-States-Maryland-Linthicum/XMLNAME-2027-Computer-Systems-Analyst-Intern---Baltimore-MD_R10262887) |
| **Teza Technologies** | Teza 2027 "Quantitative Research" Internship 🆕 | Finance | London; Yerevan +1 | term dates not stated |  | ✓ | ✓ | 2026-12-04 | [Apply](https://jobs.ashbyhq.com/teza-technologies/97aa06da-19b6-4baf-b8e4-4cd3b7f229b8) |
| **Nuveen** | 2027 Intern, Energy Infrastructure Credit 🆕 | Finance | New York, NY - 730 Third Avenue | term dates not stated |  |  | ? | 2026-12-04 | [Apply](https://tiaa.wd1.myworkdayjobs.com/Search/job/New-York-NY---730-Third-Avenue/XMLNAME-2027-Intern--Energy-Infrastructure-Credit_R261000336-1) |


<details>
<summary>47 roles no longer found this scan</summary>

- TikTok — Machine Learning Engineer Intern (ask; first seen 2026-11-03)
- TikTok — Software Engineer Intern (ask; first seen 2026-11-03)
- Pinterest — Software Engineer Intern (ask; first seen 2026-11-03)
- Keysight — R&D Software Engineer Intern (ask; first seen 2026-11-03)
- Motorola Solutions — Software Engineer Intern (ask; first seen 2026-11-03)
- Arrowstreet Capital — Software Engineer Intern (ask; first seen 2026-11-03)
- Trimble — AI Developer Intern (ask; first seen 2026-11-03)
- Electronic Arts — Anticheat Engineer Intern (ask; first seen 2026-11-04)
- Microsoft — Software Engineer Intern, Teamwork Experiences (ask; first seen 2026-11-04)
- GCM Grosvenor — 2027 Treasury Summer Intern (ask; first seen 2026-11-04)
- GCM Grosvenor — 2027 Valuation Summer Intern (ask; first seen 2026-11-04)
- KLA — Applications Engineer Intern (ask; first seen 2026-11-05)
- Constellation Energy — Load Forecasting & Analytics Intern (ask; first seen 2026-11-05)
- McKesson — Software Engineer Intern - Summer 2027 (ask; first seen 2026-11-05)
- KLA — Algorithm Engineering Intern (ask; first seen 2026-11-06)
- General Motors — 2027 Summer Intern - Software Engineer - AV/AI Platform (ask; first seen 2026-11-06)
- ServiceNow — Associate Security Engineering & Automation Intern (ask; first seen 2026-11-12)
- ServiceNow — Associate Information Security Engineer Intern (ask; first seen 2026-11-12)
- ServiceNow — Associate AI Engineering Intern, Cloud Security Automation (ask; first seen 2026-11-12)
- ServiceNow — Associate Detection Engineering Intern (ask; first seen 2026-11-12)
- ServiceNow — Assoc AI Engineering - Cloud Security Automation Intern (ask; first seen 2026-11-13)
- ServiceNow — AI Security Engineer Intern (ask; first seen 2026-11-14)
- ServiceNow — AI Identity Intern (ask; first seen 2026-11-14)
- AstraZeneca — Finance AI & Data Analytics Intern - Undergraduate - LIFT Program (ask; first seen 2026-11-17)
- DocuSign — Product Data Science Intern (ask; first seen 2026-11-19)
- Motorola Solutions — Software Engineering Intern - 2027 Internship Program (ask; first seen 2026-11-24)
- Charles Schwab — Treasury Modeling Intern (ask; first seen 2026-11-25)
- State Street — Software Engineer Intern - Integration Services (ask; first seen 2026-11-28)
- State Street — AI Engineer Intern (ask; first seen 2026-11-28)
- State Street — Full Stack Development Intern (ask; first seen 2026-11-28)
- ABB — AI Engineering - Business Systems Intern- Summer 2027 (ask; first seen 2026-11-30)
- PACCAR — Summer Internship - Advanced Controls - Automated Vehicle Diagnostics (ask; first seen 2026-12-01)
- Baird — Automation & AI Solutions Intern (ask; first seen 2026-12-02)
- State Street — Data Engineering & Product Intern (ask; first seen 2026-12-02)
- State Street — Agentic AI Engineering Intern (ask; first seen 2026-12-02)
- Elevance Health — Innovation Intern (ask; first seen 2026-12-02)
- Adobe — Product Manager Intern - Adobe.com - AI Acquisition Growth (ask; first seen 2026-12-02)
- Proofpoint — Software Engineer Intern - Agentic Security (ask; first seen 2026-12-02)
- Baird — Quality Assurance Automation Engineer Intern (ask; first seen 2026-12-02)
- ASML — Internship: AI & Computational Science- Virtual Source (ask; first seen 2026-12-02)
- Zebra Technologies — 2027 Summer Internship - US - Gen AI - Product Management (ask; first seen 2026-12-02)
- Piper Sandler — 2027 Summer Internship Program - Data Engineering (ask; first seen 2026-12-02)
- Chubb — Business Intelligence Intern (ask; first seen 2026-12-03)
- Tapestry — IT, Digital & Data Analytics Intern (ask; first seen 2026-12-03)
- Tapestry — Summer IT - Digital & Data Analytics Internship (ask; first seen 2026-12-03)
- Booz Allen Hamilton — University - AI RAN Telecommunications Engineer Intern (ask; first seen 2026-12-03)
- Bose — DSP/ML Research Engineer Intern - Summer 2027 (ask; first seen 2026-12-03)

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

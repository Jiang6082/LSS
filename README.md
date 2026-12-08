# LSS — Late-Summer Internship Scanner

Scans for **US internships at well-known firms** in **software engineering, product management, data/analytics and finance/investment** that can run **after an early-summer internship: starting mid/late July 2027 and ending by 2027-09-30**. Sister project of [QJS](https://github.com/Jiang6082/QJS), [PTS](https://github.com/Jiang6082/PTS) and [ECS](https://github.com/Jiang6082/ECS).

**Filters:** US only (incl. US-remote) · known firms only ([list](inputs/known_firms.json)) · pay ≥ $30/hr when the posting states pay · undergrad roles (PhD / MBA / master's-only excluded) · titles naming C++, Java, iOS/Android, embedded or hardware skipped (Python-friendly) · posted in the last 30 days (undated postings kept) · window 2027-07-13 → 2027-09-30 ([config](inputs/config.json))

> **Last scan:** 2026-12-08 &nbsp;•&nbsp; **0 dates fit** &nbsp;•&nbsp; **1 flexible / near miss** &nbsp;•&nbsp; **364 summer, dates not stated** &nbsp;•&nbsp; **22 new** &nbsp;•&nbsp; 4 closed postings dropped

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

364 roles. The first 60 per track are below; the full list is in [reports/summer_dates_not_stated.md](reports/summer_dates_not_stated.md).

<details>
<summary><strong>💻 Software Engineering</strong> (213)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Activision Blizzard** | Data Platform Engineering Intern - Data Platform Engineering | Irvine, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-16 | [Apply](https://xboxgaming.wd1.myworkdayjobs.com/Blizzard_External_Careers/job/Irvine---Blizzard---Blizzard-Way/Blizzard-2027-Summer-Internships---Data-Platform-Engineering_R028358) |
| **Activision Blizzard** | Site Reliability Engineering Intern | Irvine, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://xboxgaming.wd1.myworkdayjobs.com/Blizzard_External_Careers/job/Irvine---Blizzard---Blizzard-Way/Blizzard-2027-Summer-Internships---Site-Reliability-Engineering_R028427) |
| **Amazon** | Software Developer Engineer Intern | San Jose, CA; San José Province, San José, Costa Rica | term dates not stated |  | ✓ | ✓ | 2026-11-30 | [Apply](https://amazon.jobs/en/jobs/10617199/software-dev-engineer-intern) |
| **Amazon** | Software Engineer Intern | San Francisco, CA | Summer 2027 dates not stated |  |  | ✓ | 2026-12-04 | [Apply](https://amazon.jobs/en/jobs/10621263/software-engineering-intern) |
| **Amazon** | Software Engineering Intern | San Francisco, CA; San Francisco, California, USA | Summer 2027 dates not stated | $53/hr |  | ✓ | 2026-12-05 | [Apply](https://www.amazon.jobs/en/jobs/10619681/software-engineering-intern) |
| **Microsoft** | Software Engineer Intern - CoreAI | SF; Redmond, WA +3 | Summer 2027 dates not stated | $52/hr |  | ✓ | 2026-12-07 | [Apply](https://apply.careers.microsoft.com/careers/job/1970393557114913) |
| **Microsoft** | Software Engineer Intern, Fullstack Product (Web + Services) | Multiple Locations, United States; Redmond, WA | Summer 2027 dates not stated | $33/hr | ✓ | ✓ | 2026-12-01 | [Apply](https://apply.careers.microsoft.com/careers?query=intern&start=0&location=untied+states&sort_by=relevance&filter_include_remote=1&filter_include_relocation=0&pid=1970393556922922) |
| **Microsoft** | Software Engineer: AI/ML & LLM Intern Opportunities for University Students, Redmond 🆕 | United States, Washington, Redmond | term dates not stated | $33/hr | ✓ | ✓ | 2026-12-01 | [Apply](https://apply.careers.microsoft.com/careers/job/1970393556922929) |
| **Microsoft** | Software Engineer: Cloud & Distributed Backend Intern Opportunities for University Students, Redmond 🆕 | United States, Washington, Redmond | term dates not stated | $33/hr | ✓ | ✓ | 2026-12-01 | [Apply](https://apply.careers.microsoft.com/careers/job/1970393556922923) |
| **Microsoft** | Software Engineer: Fullstack Product (Web + Services) Intern Opportunities for University Students, 🆕 | United States, Washington, Redmond | term dates not stated | $33/hr | ✓ | ✓ | 2026-12-01 | [Apply](https://apply.careers.microsoft.com/careers/job/1970393556922922) |
| **NVIDIA** | Business Operations Innovation Intern - Software and Services Operations - 2027 | Santa Clara, CA | term dates not stated | $62/hr |  | ? | 2026-11-30 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Business-Operations-Innovation-Intern--Software-and-Services-Operations---2027_JR2029794) |
| **NVIDIA** | Developer Relationship Management Intern - NVIDIA DRIVE Automotive - Summer 2027 | Santa Clara, CA | Summer 2027 dates not stated | $62/hr |  | ? | 2026-11-30 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Developer-Relationship-Management-Intern--NVIDIA-DRIVE-Automotive---Summer-2027_JR2029332) |
| **NVIDIA** | Developer Technology Intern | Canada; Santa Clara, CA +4 | Summer 2027 dates not stated |  |  | ✓ | 2026-11-25 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Developer-Technology-Intern--AI---Summer-2027_JR2030178) |
| **NVIDIA** | Developer Technology Intern - AI - Summer 2027 | Santa Clara, CA | Summer 2027 dates not stated | $62/hr |  | ? | 2026-11-24 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Developer-Technology-Intern--AI---Summer-2027_JR2030178) |
| **NVIDIA** | Developer Technology Intern, AI | Santa Clara, CA | Summer 2027 dates not stated |  |  | ✓ | 2026-11-24 | [Apply](https://jobs.nvidia.com/careers/job/893398824101) |
| **NVIDIA** | Software Engineer Intern - Simulation Technology | Canada; Santa Clara, CA +4 | Summer 2027 dates not stated |  | ✓ | ✓ | 2026-11-25 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Software-Engineering-Intern--Simulation-Technology---Summer-2027_JR2029531) |
| **NVIDIA** | Software Engineering Intern | Canada; Santa Clara, CA +1 | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October |  | ✓ | ✓ | 2026-10-31 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/NVIDIA-2027-Internships--Software-Engineering_JR2023495) |
| **NVIDIA** | Software Engineering Intern - Simulation Technology - Summer 2027 | Santa Clara, CA | Summer 2027 dates not stated | $62/hr |  | ? | 2026-11-24 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Software-Engineering-Intern--Simulation-Technology---Summer-2027_JR2029531) |
| **NVIDIA** | Software Engineering Intern, Simulation Technology | Santa Clara, CA | Summer 2027 dates not stated |  | ✓ | ✓ | 2026-11-25 | [Apply](https://jobs.nvidia.com/careers/job/893398660005) |
| **Oracle** | OCI Intern Conversion - Undergrad Software Engineer Full-Time - Nashville - TN - Summer 2027 🆕 | Nashville, TN | Summer 2027 dates not stated |  |  | ✓ | 2026-12-03 | [Apply](https://careers.oracle.com/jobs/#en/sites/jobsearch/job/352642) |
| **Palantir** | Forward Deployed Software Engineer Intern, US Government | Washington, DC | Summer 2027 dates not stated | $58/hr | ✓ |  | 2026-12-03 | [Apply](https://jobs.lever.co/palantir/e6ff8bf2-135e-474d-ad37-24f490ae1dd2) |
| **Palantir** | Software Engineer Intern - Connectivity Platform - Product | Denver, CO | term dates not stated | $61/hr | ✓ | ✓ | 2026-11-11 | [Apply](https://jobs.lever.co/palantir/eb496d6a-a960-43d3-a09b-e3843052f54e/apply) |
| **Palantir** | Software Engineer Intern - Connectivity Platform and Product | NYC; Denver, CO +1 | term dates not stated | $61/hr | ✓ | ✓ | 2026-11-10 | [Apply](https://jobs.lever.co/palantir/130ee501-bd22-4d44-b651-39581ef97743/apply) |
| **Palantir** | Software Engineer Intern - Data Connectors | NYC; New York, NY | term dates not stated | $61/hr | ✓ | ✓ | 2026-11-10 | [Apply](https://jobs.lever.co/palantir/45e4617d-d658-4b30-8dc9-378ca84a027a/apply) |
| **Palantir** | Software Engineer Intern, Production Infrastructure | Seattle, WA; Washington, DC | Summer 2027 dates not stated | $61/hr | ✓ |  | 2026-12-03 | [Apply](https://jobs.lever.co/palantir/373367a9-3160-49d8-b7af-2efec062fad1) |
| **Pinterest** | Software Engineer Intern | Remote in USA | Summer 2027 dates not stated | $48-64/hr | ✓ | ✓ | 2026-12-07 | [Apply](https://www.pinterestcareers.com/jobs/?gh_jid=8443043) |
| **Pinterest** | Software Engineer Intern, AI Enablement 🆕 | San Francisco, CA; Seattle, WA | Summer 2027 dates not stated | $48-64/hr | ✓ | ✓ | 2026-12-07 | [Apply](https://www.pinterestcareers.com/jobs/8443043/software-engineer-intern-ai-enablement-usa/) |
| **Samsung** | 5G Network Intelligence and Automation Intern | Plano, TX | term dates not stated |  |  | ? | 2026-11-10 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/6555-Excellence-Way-Plano-TX-USA/XMLNAME-5G-Network-Intelligence-and-Automation-Intern_R121959) |
| **Samsung** | 5G vRAN Automation Intern | Plano, TX | term dates not stated |  |  | ? | 2026-11-23 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/6555-Excellence-Way-Plano-TX-USA/XMLNAME-5G-vRAN-Automation-Intern_R122025) |
| **Samsung** | Architecture Research Engineer Intern - MoE Placement for Serving at Scale | San Jose, CA | term dates not stated | $28-68/hr |  |  | 2026-11-18 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8208494003) |
| **Samsung** | Software Development Engineer Intern | Mountain View, CA | term dates not stated |  |  | ? | 2026-11-24 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/645-Clyde-Avenue-Mountain-View-CA-USA/Software-Development-Engineer---Intern_R122018) |
| **Tesla** | CAE Engineer Intern - Drive Systems | Palo Alto, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-02 | [Apply](https://www.tesla.com/careers/search/job/291767) |
| **Tesla** | Manufacturing Test and Engineering Software Intern - Manufacturing Test Engineering - Software | Palo Alto, CA; Houston, TX +4 | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://www.tesla.com/careers/search/job/291706) |
| **Tesla** | Software Engineer Intern - Robotaxi | Austin, TX | Summer 2027 dates not stated |  |  | ? | 2026-12-04 | [Apply](https://www.tesla.com/careers/search/job/291830) |
| **TikTok** | Site Reliability Engineer Intern, Data Platform, Computer Platform | San Jose, CA | Summer 2027 dates not stated | $45/hr | ✓ | ✓ | 2026-11-10 | [Apply](https://joinbytedance.com/search/7678104426079799557) |
| **TikTok** | Software Engineer Intern, CIS | San Jose, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $45/hr | ✓ | ✓ | 2026-12-01 | [Apply](https://joinbytedance.com/search/7713877957139810613) |
| **Waymo** | Software Engineer Intern, Multiverse | San Francisco, CA | Summer 2027 dates not stated | $60/hr | ✓ | ✓ | 2026-11-09 | [Apply](https://careers.withwaymo.com/jobs/2027-summer-intern-bs-ms-software-engineer-multiverse-san-francisco-california-united-states?gh_jid=8350832) |
| **Anduril** | 2027 Engineering Systems Intern | Costa Mesa, California, United States | term dates not stated; 12+ weeks, so a late-July start would run into October | $34-50/hr | ✓ | ✓ | 2026-11-19 | [Apply](https://boards.greenhouse.io/andurilindustries/jobs/5302147007?gh_jid=5302147007) |
| **Anduril** | Business Systems Engineer Intern | Costa Mesa, CA; Costa Mesa, California, United States | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $28-45/hr | ✓ | ✓ | 2026-11-30 | [Apply](https://boards.greenhouse.io/andurilindustries/jobs/5300647007) |
| **Anduril** | Business Systems Engineer Intern, AES | Costa Mesa, CA; Costa Mesa, California, United States | Summer 2027 dates not stated |  | ✓ |  | 2026-11-30 | [Apply](https://job-boards.greenhouse.io/andurilindustries/jobs/5275848007) |
| **SambaNova** | Cloud Platform Engineer Intern | San Jose, CA | Summer 2027 dates not stated |  |  |  | 2026-11-25 | [Apply](https://sambanova.ai/company/careers/job-openings?gh_jid=6271352004) |
| **SambaNova** | Cloud Platform Engineer Intern - San Jose | San Jose, CA | term dates not stated |  |  |  | 2026-11-26 | [Apply](https://sambanova.ai/sambanova-available-positions/?gh_jid=6271352004) |
| **SambaNova** | DFT Engineer Intern | Austin, TX; San Jose, CA | Summer 2027 dates not stated |  |  |  | 2026-11-25 | [Apply](https://sambanova.ai/company/careers/job-openings?gh_jid=6271345004) |
| **SambaNova** | ML Infrastructure Engineer Intern | Austin, TX; San Jose, CA +1 | Summer 2027 dates not stated |  |  |  | 2026-11-26 | [Apply](https://sambanova.ai/company/careers/job-openings?gh_jid=6271289004) |
| **SambaNova** | Runtime Engineer Intern | Austin, TX; San Jose, CA +1 | Summer 2027 dates not stated |  |  |  | 2026-11-24 | [Apply](https://sambanova.ai/sambanova-available-positions/?gh_jid=6270727004) |
| **Shield AI** | 2027 Summer Intern - Solution Systems Engineer (6537, 6540, 6541) | San Diego, CA, US; Arlington, VA, US | Summer 2027 dates not stated |  |  | ✓ | 2026-11-12 | [Apply](https://jobs.ashbyhq.com/shield/354d464d-ca91-4ce3-bd3f-d811b13755be) |
| **Shield AI** | 2027 Summer Intern - X-BAT Engineering Avionics - 5923 | Dallas, TX, US | Summer 2027 dates not stated | $35-75/hr |  |  | 2026-11-25 | [Apply](https://jobs.ashbyhq.com/shield/aa894b5e-8101-4980-a716-785ce34e1286) |
| **Shield AI** | Software Engineer Intern | San Diego, CA | Summer 2027 dates not stated; 10-week program |  | ✓ | ✓ | 2026-11-12 | [Apply](https://jobs.ashbyhq.com/shield/db04c516-d21a-449c-8bfd-1cf830eafb5a/application?embed=true) |
| **Shield AI** | Software Engineering Intern | Dallas, TX | Summer 2027 dates not stated | $35-75/hr | ✓ | ✓ | 2026-12-01 | [Apply](https://jobs.ashbyhq.com/shield/f96617c2-a120-4b3b-844d-790fcda42503/application?embed=true) |
| **Skydio** | Autonomy Engineer Intern - Autonomy Infrastructure - Systems and Tools - 2027 - HQ | San Mateo, CA | term dates not stated | $47/hr | ✓ | ✓ | 2026-12-02 | [Apply](https://jobs.ashbyhq.com/skydio/ec82eb16-a5b4-46e7-827a-326b33d7d2cb) |
| **Skydio** | Middleware Software Engineer Intern | San Mateo, CA | Summer 2027 dates not stated | $47/hr | ✓ | ✓ | 2026-11-11 | [Apply](https://jobs.ashbyhq.com/skydio/c85af510-9fe4-4167-a914-c3ab344bef03/application?embed=true) |
| **Skydio** | Systems Engineering Intern | San Mateo, California, United States | term dates not stated | $47/hr | ✓ | ✓ | 2026-11-09 | [Apply](https://jobs.ashbyhq.com/skydio/33f1f123-8cec-4e6a-b125-e8831603a62a) |
| **Schonfeld** | Platform Engineering Intern | New York, NY; New York, New York, United States | Summer 2027 dates not stated | $48/hr | ✓ |  | 2026-11-16 | [Apply](https://job-boards.greenhouse.io/schonfeld/jobs/8171699) |
| **Verition** | Technology Intern | Chicago, CT | Summer 2027 dates not stated; 10-week program | $72-96/hr | ✓ | ✓ | 2026-12-02 | [Apply](https://job-boards.greenhouse.io/veritiongroupllcinternships/jobs/5260449007) |
| **Ally** | Summer 2027 Internship - Technology - Software Engineering 🆕 | Charlotte, NC +1 | Summer 2027 dates not stated |  |  | ? | 2026-12-07 | [Apply](https://ally.wd1.myworkdayjobs.com/en-US/ally/job/Charlotte-NC/Summer-2027-Internship---Technology---Software-Engineering_R2600501) |
| **Ally** | Technology Intern - Software Engineering 🆕 | Detroit, MI; Charlotte, NC | Summer 2027 dates not stated |  |  | ? | 2026-12-07 | [Apply](https://ally.wd1.myworkdayjobs.com/Ally/job/Charlotte-NC/Summer-2027-Internship---Technology---Software-Engineering_R2600501) |
| **Cboe** | DevOps Intern | Overland Park, KS | Summer 2027 dates not stated |  |  | ? | 2026-11-12 | [Apply](https://cboe.wd1.myworkdayjobs.com/external_career_cboe/job/Overland-Park-OPX/Trade-Desk-Intern_R-4659) |
| **CME Group** | Cyber Defense Monitoring Intern | Chicago, IL | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://cmegroup.wd1.myworkdayjobs.com/cme_careers/job/Chicago---20-S-Wacker/Cyber-Defense-Monitoring-Internship---Summer-2027_35072) |
| **CME Group** | Cyber Defense Response Intern - Summer 2027 | 2 Locations | Summer 2027 dates not stated |  |  | ? | 2026-11-19 | [Apply](https://cmegroup.wd1.myworkdayjobs.com/cme_careers/job/Chicago---20-S-Wacker/Cyber-Defense-Response-Intern---Summer-2026_35062-1) |
| **CME Group** | Software Engineering Fellowship - Summer 2027 | Chicago - 20 S. Wacker | Summer 2027 dates not stated |  |  | ? | 2026-11-13 | [Apply](https://cmegroup.wd1.myworkdayjobs.com/cme_careers/job/Chicago---20-S-Wacker/Software-Engineering-Fellowship---Summer-2027_34824) |

_+153 more in the full list._

</details>

<details>
<summary><strong>📱 Product Management</strong> (11)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Shield AI** | Program Manager, Intern Experience | Seattle, WA, US | term dates not stated |  |  |  | 2026-11-17 | [Apply](https://jobs.ashbyhq.com/shield/af061c1a-f291-4540-be30-2df5adc22cc5) |
| **PNC** | Product Innovation Intern 🆕 | Philadelphia, PA; Pittsburgh, PA | Summer 2027 dates not stated |  |  | ? | 2026-12-07 | [Apply](https://pnc.wd5.myworkdayjobs.com/External/job/PA---Pittsburgh-15222/Product-Innovation-Undergraduate-Intern_R243716-1) |
| **State Street** | Liquidity Product Intern - Liquidity Product Team | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-12-02 | [Apply](https://statestreet.wd1.myworkdayjobs.com/Global/job/Boston-Massachusetts/State-Street-Product-Office---Liquidity-Product-Team--Summer-Internship-2027_R-801794) |
| **CoStar Group** | Product Intern 🆕 | Richmond, VA | Summer 2027 dates not stated; 10-week program | $26-30/hr |  | ✓ | 2026-12-07 | [Apply](https://costar.wd1.myworkdayjobs.com/confidential/job/US-VA-Richmond---CoStar-Tower/Product-Intern---Richmond--VA--Summer-2027-_R39900-1) |
| **DocuSign** | Product Manager Intern | Seattle, WA; SF +2 | term dates not stated; 13+ weeks, so a late-July start would run into October | $38-44/hr |  | ✓ | 2026-11-25 | [Apply](https://careers.docusign.com/jobs/32541?icims=1&lang=en-us) |
| **DocuSign** | Product Manager Intern - Abuse Protection | Seattle, WA; SF | term dates not stated; 13+ weeks, so a late-July start would run into October | $38-44/hr |  | ✓ | 2026-11-25 | [Apply](https://careers.docusign.com/jobs/32212?icims=1&lang=en-us) |
| **Trimble** | Product Management Intern | Westminster, CO | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://trimble.wd1.myworkdayjobs.com/en-US/TrimbleCareers/job/US---CO-Westminster/Product-Management-Intern_R58296) |
| **Zebra Technologies** | Product Management Intern, Gen AI | Holtsville, NY | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://zebra.wd501.myworkdayjobs.com/Zebra_careers/job/Holtsville-New-York/XMLNAME-2027-Summer-Internship--US----Gen-AI--Product-Management_JR103655) |
| **CVS Health** | Store Brands Corporate Internship | Woonsocket, RI | Summer 2027 dates not stated |  |  | ? | 2026-11-18 | [Apply](https://cvshealth.wd1.myworkdayjobs.com/CVS_Health_Careers/job/RI---Woonsocket/Store-Brands-Corporate-Internship---Summer-2027_R1106847) |
| **iHeartMedia** | Digital Product Management Intern | NYC | Summer 2027 dates not stated |  |  | ? | 2026-12-04 | [Apply](https://iheartmedia.wd5.myworkdayjobs.com/External_iHM/job/New-York-NY-55th-St/Digital-Product-Management-Intern_Req39758-3) |
| **Philips** | Upstream Product Management Intern | Bedford, MA | Summer 2027 dates not stated |  |  | ? | 2026-11-15 | [Apply](https://philips.wd3.myworkdayjobs.com/jobs-and-careers/job/Bedford-Massachusetts-United-States/Intern---Upstream-Product-Management--MBA---PhD----Bedford--MA---Summer-2027_593145) |

</details>

<details>
<summary><strong>📊 Data / Analytics / ML</strong> (124)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Amazon** | Data Scientist Intern | Foster City, CA | Summer 2027 dates not stated; 13+ weeks, so a late-July start would run into October |  | ✓ | ✓ | 2026-11-18 | [Apply](https://jobs.lever.co/zoox/c6d372ce-1203-4d34-bd3e-f637e7d23483) |
| **Atlassian** | Financial Data Analyst Intern | SF; San Francisco, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $53/hr |  |  | 2026-12-02 | [Apply](https://careers-americas.icims.com/jobs/27403/financial-data-analyst-intern%2c-2027-summer-u.s./job) |
| **Cisco** | Data Engineer I Intern | Research Triangle Park, NC | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://cisco.wd5.myworkdayjobs.com/Cisco_Careers/job/RTP-North-Carolina-US/Data-Engineer-I--Intern----United-States_2030131) |
| **Microsoft** | Applied Scientist: Internship Opportunities - Turing 🆕 | Redmond, WA | term dates not stated | $52/hr |  | ✓ | 2026-12-01 | [Apply](https://apply.careers.microsoft.com/careers/job/1970393557050150) |
| **NVIDIA** | Agentic AI Engineer Intern - Summer 2027 | Canada; Santa Clara, CA +2 | Summer 2027 dates not stated | $62/hr |  | ? | 2026-12-04 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Agentic-AI-Engineer-Intern---Summer-2027_JR2028524) |
| **NVIDIA** | AI and Quant Devtech Engineering Intern | Canada; Santa Clara, CA +1 | Summer 2027 dates not stated |  |  | ? | 2026-11-25 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/AI-and-Quant-DevTech-Engineering-Intern---Summer-2027_JR2030517) |
| **NVIDIA** | AI and Quant DevTech Engineering Intern - Summer 2027 | Santa Clara, CA | Summer 2027 dates not stated | $62/hr |  | ? | 2026-11-24 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/AI-and-Quant-DevTech-Engineering-Intern---Summer-2027_JR2030517) |
| **NVIDIA** | Finance AI Engineer Intern | Canada; Santa Clara, CA +1 | Summer 2027 dates not stated |  |  | ? | 2026-11-25 | [Apply](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Finance-AI-Engineering-Intern---Summer-2027_JR2029131) |
| **NVIDIA** | Finance AI Engineering Intern | Santa Clara, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-19 | [Apply](https://nvidia.wd5.myworkdayjobs.com/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Finance-AI-Engineering-Intern---Summer-2027_JR2029131) |
| **NVIDIA** | Finance AI Engineering Intern - Summer 2027 | Santa Clara, CA | Summer 2027 dates not stated | $62/hr |  | ? | 2026-11-19 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Finance-AI-Engineering-Intern---Summer-2027_JR2029131) |
| **Samsung** | AI Storage Systems Engineering Intern | San Jose, CA | Summer 2027 dates not stated | $28-68/hr | ✓ | ✓ | 2026-12-02 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8221383003) |
| **Samsung** | Architecture Research Engineer Intern, Agentic AI Workload Characterization | San Jose, CA | Summer 2027 dates not stated | $28-68/hr |  |  | 2026-11-18 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8208600003) |
| **Samsung** | Data Engineer Intern | Plano, TX | term dates not stated |  |  | ? | 2026-11-24 | [Apply](https://sec.wd3.myworkdayjobs.com/Samsung_Careers/job/6555-Excellence-Way-Plano-TX-USA/Data-Engineer-Intern_R122374) |
| **Samsung** | Intern - AI Storage Systems Engineering | San Jose, CA | term dates not stated | $28-68/hr | ✓ | ✓ | 2026-12-02 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8221383003) |
| **Samsung** | Intern - Architecture Research Engineer - Agentic AI Workload Characterization | San Jose, CA | term dates not stated | $28-68/hr |  |  | 2026-11-19 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8208600003) |
| **Samsung** | Intern - LLM Inference Acceleration Architecture - Distributed Memory-Centric Accelerators | San Jose, CA | term dates not stated | $28-68/hr | ✓ |  | 2026-11-19 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8208641003) |
| **Samsung** | LLM Inference Acceleration Architecture Intern - Moe & Attention-FFN Disaggregation | San Jose, CA | term dates not stated | $28-68/hr | ✓ |  | 2026-11-25 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8216717003) |
| **Samsung** | LLM Inference Acceleration Architecture Intern, Distributed Memory-Centric Accelerators | San Jose, CA | Summer 2027 dates not stated | $28-68/hr | ✓ |  | 2026-11-18 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8208641003) |
| **TikTok** | Machine Learning Engineer Intern | San Jose, CA | Summer 2027 dates not stated | $45-60/hr | ✓ | ✓ | 2026-11-13 | [Apply](https://lifeattiktok.com/search/7667338938890930437) |
| **TikTok** | Machine Learning Engineer Intern - E-Commerce Recommendation Mall | Seattle, WA; San Jose, CA | Summer 2027 dates not stated | $43/hr | ✓ | ✓ | 2026-11-11 | [Apply](https://lifeattiktok.com/search/7694362229701069109) |
| **TikTok** | Machine Learning Engineer Intern, Data-Global E-Commerce-Search | San Jose, CA | Summer 2027 dates not stated | $45/hr | ✓ | ✓ | 2026-11-13 | [Apply](https://lifeattiktok.com/search/7698822572474583301) |
| **Anduril** | Machine Learning Engineer Intern | Santa Ana, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $42-60/hr | ✓ | ✓ | 2026-11-18 | [Apply](https://boards.greenhouse.io/andurilindustries/jobs/5274037007) |
| **SambaNova** | AI Performance Engineer Intern | Austin, TX; San Jose, CA +1 | Summer 2027 dates not stated |  |  |  | 2026-11-26 | [Apply](https://sambanova.ai/company/careers/job-openings?gh_jid=6271183004) |
| **SambaNova** | Machine Learning Engineer Intern | Austin, TX; San Jose, CA +1 | Summer 2027 dates not stated |  |  |  | 2026-11-26 | [Apply](https://sambanova.ai/company/careers/job-openings?gh_jid=6271395004) |
| **Piper Sandler** | 2027 Summer Internship Program - Data Engineering | Minneapolis, MN | Summer 2027 dates not stated |  |  | ? | 2026-11-19 | [Apply](https://pipersandler.wd501.myworkdayjobs.com/en-US/piper_sandler_careers/job/Minneapolis-MN---HQ/XMLNAME-2027-Summer-Internship-Program---Data-Engineering_R-100805) |
| **Piper Sandler** | Data Engineering Intern | Minneapolis, MN | Summer 2027 dates not stated |  |  | ? | 2026-11-19 | [Apply](https://pipersandler.wd501.myworkdayjobs.com/Piper_Sandler_Careers/job/Minneapolis-MN---HQ/XMLNAME-2027-Summer-Internship-Program---Data-Engineering_R-100805) |
| **CME Group** | Data & Analytics Intern | Chicago, IL | Summer 2027 dates not stated |  |  | ? | 2026-12-07 | [Apply](https://cmegroup.wd1.myworkdayjobs.com/en-US/cme_careers/job/Chicago---20-S-Wacker/Data---Analytics-Intern---Summer-2027_35094) |
| **CME Group** | Data & Analytics Intern - Summer 2027 | Chicago - 20 S. Wacker | Summer 2027 dates not stated |  |  | ? | 2026-12-04 | [Apply](https://cmegroup.wd1.myworkdayjobs.com/cme_careers/job/Chicago---20-S-Wacker/Data---Analytics-Intern---Summer-2027_35094) |
| **CME Group** | Quantitative Data & AI Analytics Intern | NYC | term dates not stated |  |  | ? | 2026-11-18 | [Apply](https://cmegroup.wd1.myworkdayjobs.com/en-US/cme_careers/job/New-York---300-Vesey-Street/Quantitative-Data---AI-Analytics-Intern---Year-Round_35061) |
| **KeyBank** | 2027 Summer Analytics and Quantitative Modeling Internship- Cleveland | Cleveland, OH | Summer 2027 dates not stated |  |  | ? | 2026-12-04 | [Apply](https://keybank.wd5.myworkdayjobs.com/en-US/invite-only_career_site/job/Cleveland-OH/XMLNAME-2027-Summer-Analytics-and-Quantitative-Modeling-Internship--Cleveland_R-41380-1) |
| **Marsh McLennan** | Data Science Intern | Raleigh, NC +1 | term dates not stated |  |  | ? | 2026-11-18 | [Apply](https://mmc.wd1.myworkdayjobs.com/en-US/careers/job/Raleigh---Sugar-Bush/Data-Science-Intern_R_373306) |
| **Nasdaq** | Data Engineering Intern | Denver, CO | Summer 2027 dates not stated |  |  | ? | 2026-11-24 | [Apply](https://nasdaq.wd1.myworkdayjobs.com/Global_External_Site/job/Denver-18-Street/Data-Engineering-Intern---2027-Summer-Internship_R0027379) |
| **PNC** | Data, Modeling, and Analytics Intern - Modeling 🆕 | Tysons, VA; Pittsburgh, PA +1 | Summer 2027 dates not stated |  |  | ✓ | 2026-12-07 | [Apply](https://pnc.wd5.myworkdayjobs.com/External/job/NJ---East-Brunswick/Data--Modeling--and-Analytics-Undergraduate-Intern_R243877-1) |
| **S&P Global** | Machine Learning Engineer - Summer Intern 2027 | Cambridge, MA +1 | Summer 2027 dates not stated |  |  | ? | 2026-12-07 | [Apply](https://spgi.wd5.myworkdayjobs.com/en-US/spgi_careers/job/Cambridge-MA/Machine-Learning-Engineer---Summer-Intern-2027_331714-1) |
| **The Hartford** | Intern - Model & AI Risk Management | Hartford, CT | term dates not stated |  |  | ? | 2026-12-01 | [Apply](https://thehartford.wd5.myworkdayjobs.com/en-US/careers_external/job/Hartford-CT/Intern--Model---AI-Risk-Management_R2627969) |
| **The Hartford** | Model & AI Risk Management Intern | Hartford, CT | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://thehartford.wd5.myworkdayjobs.com/Careers_External/job/Hartford-CT/Intern--Model---AI-Risk-Management_R2627969) |
| **The Hartford** | Tech & Data Program Summer 2027 - Data Engineer Intern - Charlotte | Charlotte, NC | Summer 2027 dates not stated |  | ✓ | ✓ | 2026-12-03 | [Apply](https://thehartford.wd5.myworkdayjobs.com/en-US/careers_restricted/job/Charlotte-NC/Tech---Data-Program-Summer-2027---Data-Engineer-Intern--Charlotte-_R2626648-1) |
| **Travelers** | Data Science Leadership Development Program - DSLDP Intern | Hartford, CT +1 | term dates not stated |  |  | ? | 2026-11-30 | [Apply](https://travelers.wd5.myworkdayjobs.com/en-US/external/job/CT---Hartford/Data-Science-Leadership-Development-Program--DSLDP--Intern_R-53886-1) |
| **Travelers** | Data Science Leadership Development Program Intern | Hartford, CT; St Paul, MN | term dates not stated |  |  | ? | 2026-11-30 | [Apply](https://travelers.wd5.myworkdayjobs.com/External/job/CT---Hartford/Data-Science-Leadership-Development-Program--DSLDP--Intern_R-53886-1) |
| **BlackRock** | CUNY Sophomore Intern - Technology - Data Analytics & Modeling | NYC | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://blackrock.wd1.myworkdayjobs.com/BlackRock_Early_Careers_Program/job/New-York-NY/XMLNAME-2027-CUNY-Sophomore-Internship-Program---Technology---Data-Analytics---Modeling---New-York_R267344) |
| **Calamos** | Data Engineering Intern | Naperville, IL | Summer 2027 dates not stated |  |  |  | 2026-11-21 | [Apply](https://recruiting2.ultipro.com/cal1001cala/JobBoard/46b96419-fba6-4dd0-a5fa-715bdfcf845b/OpportunityDetail?opportunityId=fcc43164-f08a-4252-aa1b-4707337a92d4) |
| **Cambridge Associates** | Data Science & AI Engineer Intern | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-12-03 | [Apply](https://cambridgeassociates.wd5.myworkdayjobs.com/Handshake/job/Boston/Data-Science---AI-Engineer-Internship-Program_JR0000493) |
| **Cambridge Associates** | Data Science & AI Engineer Internship Program | Boston, MA | term dates not stated |  |  | ? | 2026-12-03 | [Apply](https://cambridgeassociates.wd5.myworkdayjobs.com/en-US/handshake/job/Boston/Data-Science---AI-Engineer-Internship-Program_JR0000493) |
| **DraftKings** | Data Engineer Intern | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-11-19 | [Apply](https://draftkings.wd1.myworkdayjobs.com/Campus_Career_Portal/job/Boston-MA/Data-Engineer-Intern--Summer-2027-_JR15464) |
| **DraftKings** | Data Engineer Intern - Summer 2027 | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://draftkings.wd1.myworkdayjobs.com/en-US/campus_career_portal/job/Boston-MA/Data-Engineer-Intern--Summer-2027-_JR15464) |
| **Lucid Motors** | AI/ML Intern - Vehicle Infotainment - Summer 2027 | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $53-72/hr | ✓ | ✓ | 2026-11-21 | [Apply](https://lucidmotors.com/careers/search/5290923007?gh_jid=5290923007) |
| **Lucid Motors** | AI/ML Intern, Vehicle Infotainment | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $53-72/hr | ✓ | ✓ | 2026-11-20 | [Apply](https://lucidmotors.com/careers/search/5290923007?gh_jid=5290923007) |
| **Zynga** | Ad Research & Measurement Intern | San Mateo, CA | term dates not stated | $38/hr |  |  | 2026-11-25 | [Apply](https://job-boards.greenhouse.io/zyngaearlycareers/jobs/6266006004) |
| **Zynga** | Yield Analyst Intern | San Mateo, CA | term dates not stated | $40/hr |  | ✓ | 2026-11-25 | [Apply](https://job-boards.greenhouse.io/zyngaearlycareers/jobs/6255459004) |
| **Applied Materials** | Data Analyst Intern | Santa Clara, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-28 | [Apply](https://amat.wd1.myworkdayjobs.com/External/job/Santa-ClaraCA/Summer-2027-Data-Finance-Analyst-Intern--Bachelor-s--Santa-Clara--CA-_R2626652) |
| **Applied Materials** | Product Line Management Intern | Santa Clara, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-04 | [Apply](https://amat.wd1.myworkdayjobs.com/External/job/Santa-ClaraCA/Summer-2027-Product-Line-Management-Intern--Bachelor-s--Santa-Clara--CA-_R2632872) |
| **ASML** | AI & Computational Science Intern | San Diego, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://asml.wd3.myworkdayjobs.com/asmlext1/job/San-Diego-CA-USA/Internship--AI---Computational-Science--Virtual-Source_J-00359008) |
| **ASML** | Data & AI Intern - Controls | San Diego, CA | term dates not stated |  |  | ? | 2026-11-23 | [Apply](https://asml.wd3.myworkdayjobs.com/asmlext1/job/San-Diego-CA-USA/Internship-Data---AI--Controls_J-00357861) |
| **ASML** | Data Analyst Intern | San Jose, CA | Summer 2027 dates not stated |  |  | ? | 2026-11-24 | [Apply](https://asml.wd3.myworkdayjobs.com/asmlext1/job/San-Jose-CA-USA/Internship---Data-Analyst_J-00355833) |
| **ASML** | Data Scientist Intern | Wilton, CT | Summer 2027 dates not stated |  |  | ? | 2026-11-13 | [Apply](https://asml.wd3.myworkdayjobs.com/asmlext1/job/Wilton-CT-USA/Internship---Data-Scientist_J-00356462) |
| **ASML** | Internship - Data Analyst | San Jose, CA | term dates not stated |  |  | ? | 2026-11-23 | [Apply](https://asml.wd3.myworkdayjobs.com/en-US/asmlext1/job/San-Jose-CA-USA/Internship---Data-Analyst_J-00355833) |
| **ASML** | Internship-Data & AI - Controls | San Diego, CA | term dates not stated |  |  | ? | 2026-11-23 | [Apply](https://asml.wd3.myworkdayjobs.com/en-US/asmlext1/job/San-Diego-CA-USA/Internship-Data---AI--Controls_J-00357861) |
| **ASML** | Internship: AI & Computational Science- Virtual Source | San Diego, CA | term dates not stated |  |  | ? | 2026-11-30 | [Apply](https://asml.wd3.myworkdayjobs.com/en-US/asmlext1/job/San-Diego-CA-USA/Internship--AI---Computational-Science--Virtual-Source_J-00359008) |
| **ASML** | Repair and Reuse Database Intern | San Diego, CA | term dates not stated |  |  | ? | 2026-12-04 | [Apply](https://asml.wd3.myworkdayjobs.com/asmlext1/job/San-Diego-CA-USA/Internship--Repair---Reuse-Database_J-00358614) |
| **Bloomberg Industry Group** | Engineer Intern - AI Enablement | Arlington County, Arlington, VA | term dates not stated |  |  | ? | 2026-12-02 | [Apply](https://bloomberg.wd1.myworkdayjobs.com/Bloombergindustrygroup_External_Career_Site/job/Arlington-VA---1801-S-Bell-INDG/Engineering-Intern---AI-Enablement_145846) |

_+64 more in the full list._

</details>

<details>
<summary><strong>📈 Finance / Investment / Quant</strong> (16)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Salesforce** | Summer 2027 Intern - Product Solutions & Strategy: Financial Services | California - San Francisco | Summer 2027 dates not stated | $54-57/hr | ✓ | ✓ | 2026-12-01 | [Apply](https://salesforce.wd12.myworkdayjobs.com/External_Career_Site/job/California---San-Francisco/Summer-2027-Intern---Product-Solutions---Strategy--Financial-Services_JR369852-1) |
| **Teza Technologies** | Quantitative Research Intern | London, UK; Austin, TX +2 | Summer 2027 dates not stated |  | ✓ | ✓ | 2026-12-04 | [Apply](https://jobs.ashbyhq.com/teza-technologies/97aa06da-19b6-4baf-b8e4-4cd3b7f229b8/application?embed=true) |
| **Tower Research Capital** | Finance Intern | New York | term dates not stated |  |  | ✓ | 2026-11-10 | [Apply](https://www.tower-research.com/open-positions/?gh_jid=8372658) |
| **Citi** | Markets Analyst Intern - Quantitative Analysis | NYC; New York, NY | Summer 2027 dates not stated | $53/hr | ✓ | ✓ | 2026-11-28 | [Apply](https://citi.wd5.myworkdayjobs.com/2/job/New-York-New-York-United-States/Markets---Quantitative-Analysis--Summer-Analyst---New-York-City---US--2027_25928747) |
| **Goldman Sachs** | Summer Analyst Intern - Multiple Teams | Albany, NY | Summer 2027 dates not stated; 9-week program |  |  | ✓ | 2026-11-18 | [Apply](https://higher.gs.com/roles/189373?type=students) |
| **JPMorgan Chase** | 2027 Quantitative Research – Markets – Summer Internship - Analyst – United States 🆕 | New York, NY, United States | Summer 2027 dates not stated |  | ✓ | ✓ | 2026-12-07 | [Apply](https://jpmc.fa.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CX_1001/job/210774038) |
| **CME Group** | IT Asset Management Intern - Summer 2027 | Chicago - 20 S. Wacker | Summer 2027 dates not stated |  |  | ? | 2026-11-14 | [Apply](https://cmegroup.wd1.myworkdayjobs.com/cme_careers/job/Chicago---20-S-Wacker/IT-Asset-Management-Intern---Summer-2027_34985-1) |
| **State Street** | Enterprise Risk Management – Interest Rate Risk Intern | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-12-01 | [Apply](https://statestreet.wd1.myworkdayjobs.com/Global/job/Boston-Massachusetts/State-Street-Enterprise-Risk-Management---Interest-Rate-Risk-Internship---Summer-2027_R-801738) |
| **Travelers** | Risk Control Intern 🆕 | NC - Charlotte; TX - Richardson +4 | term dates not stated |  |  | ? | 2026-11-10 | [Apply](https://travelers.wd5.myworkdayjobs.com/External/job/NC---Charlotte/Risk-Control-Intern_R-53501) |
| **Voya** | Summer Student Intern - Mortgage Derivatives | Atlanta, GA | Summer 2027 dates not stated |  |  | ? | 2026-11-09 | [Apply](https://godirect.wd5.myworkdayjobs.com/voya_jobs/job/Atlanta-GA/Summer-Student---Mortgage-Derivatives_JR0033396) |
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
| **Microsoft** | Software Engineer: AI/ML & LLM Intern Opportunities for University Students, Redmond 🆕 | Software | United States, Washington, Redmond | term dates not stated | $33/hr | ✓ | ✓ | 2026-12-01 | [Apply](https://apply.careers.microsoft.com/careers/job/1970393556922929) |
| **Microsoft** | Software Engineer: Cloud & Distributed Backend Intern Opportunities for University Students, Redmond 🆕 | Software | United States, Washington, Redmond | term dates not stated | $33/hr | ✓ | ✓ | 2026-12-01 | [Apply](https://apply.careers.microsoft.com/careers/job/1970393556922923) |
| **Microsoft** | Software Engineer: Fullstack Product (Web + Services) Intern Opportunities for University Students, 🆕 | Software | United States, Washington, Redmond | term dates not stated | $33/hr | ✓ | ✓ | 2026-12-01 | [Apply](https://apply.careers.microsoft.com/careers/job/1970393556922922) |
| **Oracle** | OCI Intern Conversion - Undergrad Software Engineer Full-Time - Nashville - TN - Summer 2027 🆕 | Software | Nashville, TN | Summer 2027 dates not stated |  |  | ✓ | 2026-12-03 | [Apply](https://careers.oracle.com/jobs/#en/sites/jobsearch/job/352642) |
| **Pinterest** | Software Engineer Intern, AI Enablement 🆕 | Software | San Francisco, CA; Seattle, WA | Summer 2027 dates not stated | $48-64/hr | ✓ | ✓ | 2026-12-07 | [Apply](https://www.pinterestcareers.com/jobs/8443043/software-engineer-intern-ai-enablement-usa/) |
| **Ally** | Summer 2027 Internship - Technology - Software Engineering 🆕 | Software | Charlotte, NC +1 | Summer 2027 dates not stated |  |  | ? | 2026-12-07 | [Apply](https://ally.wd1.myworkdayjobs.com/en-US/ally/job/Charlotte-NC/Summer-2027-Internship---Technology---Software-Engineering_R2600501) |
| **Ally** | Technology Intern - Software Engineering 🆕 | Software | Detroit, MI; Charlotte, NC | Summer 2027 dates not stated |  |  | ? | 2026-12-07 | [Apply](https://ally.wd1.myworkdayjobs.com/Ally/job/Charlotte-NC/Summer-2027-Internship---Technology---Software-Engineering_R2600501) |
| **Textron** | Software Engineer 1 Intern 🆕 | Software | Hunt Valley, Cockeysville, MD; Hunt Valley, MD +1 | term dates not stated |  |  |  | 2026-12-07 | [Apply](https://textron.taleo.net/careersection/textron/jobdetail.ftl?job=346600) |
| **PNC** | Product Innovation Intern 🆕 | Product | Philadelphia, PA; Pittsburgh, PA | Summer 2027 dates not stated |  |  | ? | 2026-12-07 | [Apply](https://pnc.wd5.myworkdayjobs.com/External/job/PA---Pittsburgh-15222/Product-Innovation-Undergraduate-Intern_R243716-1) |
| **CoStar Group** | Product Intern 🆕 | Product | Richmond, VA | Summer 2027 dates not stated; 10-week program | $26-30/hr |  | ✓ | 2026-12-07 | [Apply](https://costar.wd1.myworkdayjobs.com/confidential/job/US-VA-Richmond---CoStar-Tower/Product-Intern---Richmond--VA--Summer-2027-_R39900-1) |
| **Microsoft** | Applied Scientist: Internship Opportunities - Turing 🆕 | Data | Redmond, WA | term dates not stated | $52/hr |  | ✓ | 2026-12-01 | [Apply](https://apply.careers.microsoft.com/careers/job/1970393557050150) |
| **PNC** | Data, Modeling, and Analytics Intern - Modeling 🆕 | Data | Tysons, VA; Pittsburgh, PA +1 | Summer 2027 dates not stated |  |  | ✓ | 2026-12-07 | [Apply](https://pnc.wd5.myworkdayjobs.com/External/job/NJ---East-Brunswick/Data--Modeling--and-Analytics-Undergraduate-Intern_R243877-1) |
| **KLA** | AI and Machine Learning Engineering Intern - Multiple Teams 🆕 | Data | Milpitas, CA | term dates not stated |  |  | ? | 2026-12-07 | [Apply](https://kla.wd1.myworkdayjobs.com/UR/job/Milpitas-CA/AI-ML-Engineering-Intern---Model-Evaluation--Scalability---Agentic-AI_2641389) |
| **KLA** | AI/ML Engineering Intern - Model Evaluation - Scalability & Agentic AI 🆕 | Data | Milpitas, CA | term dates not stated |  |  | ? | 2026-12-07 | [Apply](https://kla.wd1.myworkdayjobs.com/en-US/search/job/Milpitas-CA/AI-ML-Engineering-Intern---Model-Evaluation--Scalability---Agentic-AI_2641389-1) |
| **Proofpoint** | AI Engineer Intern 🆕 | Data | Sunnyvale, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-07 | [Apply](https://proofpoint.wd5.myworkdayjobs.com/proofpointcareers/job/Sunnyvale-CA/AI-Engineer-Intern_R15099) |
| **AbbVie** | RDQA External Partner Oversight Intern 🆕 | Data | North Chicago, IL | Summer 2027 dates not stated |  |  | ✓ | 2026-12-07 | [Apply](https://jobs.smartrecruiters.com/AbbVie/3743990017292445) |
| **Bristol Myers Squibb** | Deep Learning & Foundation Models for Drug Discovery Intern 🆕 | Data | Cambridge, MA | Summer 2027 dates not stated |  |  | ? | 2026-12-07 | [Apply](https://bristolmyerssquibb.wd5.myworkdayjobs.com/bms/job/Cambridge-Crossing---MA---US/Deep-Learning---Foundation-Models-for-Drug-Discovery-Intern--PhD-_R1609297) |
| **Northrop Grumman** | AI and Data Analyst Intern 🆕 | Data | Falls Church, VA | Summer 2027 dates not stated |  |  | ? | 2026-12-07 | [Apply](https://ngc.wd1.myworkdayjobs.com/Northrop_Grumman_External_Site/job/United-States-Virginia-Falls-Church/XMLNAME-2027-AI-and-Data-Analyst-Intern---Falls-Church-VA_R10263262) |
| **RTX** | Engine Diagnostics Analytics and Data Engineer Intern 🆕 | Data | Connecticut; East Hartford, CT | Summer 2027 dates not stated |  |  | ? | 2026-12-06 | [Apply](https://globalhr.wd5.myworkdayjobs.com/rec_rtx_ext_gateway/job/US-CT-EAST-HARTFORD-ETC--400-Main-St--BLDG-ETC/Engine-Diagnostics-Analytics-and-Data-Engineer---Intern-Summer-2027---Onsite-Remote_01888654) |
| **RTX** | Statistics & Data Analytics Intern 🆕 | Data | East Hartford, CT | Summer 2027 dates not stated |  |  | ? | 2026-12-06 | [Apply](https://globalhr.wd5.myworkdayjobs.com/rec_rtx_ext_gateway/job/US-CT-EAST-HARTFORD-ETC--400-Main-St--BLDG-ETC/Statistics---Data-Analytics-Intern---Summer-2027_01891089) |
| **JPMorgan Chase** | 2027 Quantitative Research – Markets – Summer Internship - Analyst – United States 🆕 | Finance | New York, NY, United States | Summer 2027 dates not stated |  | ✓ | ✓ | 2026-12-07 | [Apply](https://jpmc.fa.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CX_1001/job/210774038) |
| **Travelers** | Risk Control Intern 🆕 | Finance | NC - Charlotte; TX - Richardson +4 | term dates not stated |  |  | ? | 2026-11-10 | [Apply](https://travelers.wd5.myworkdayjobs.com/External/job/NC---Charlotte/Risk-Control-Intern_R-53501) |


<details>
<summary>54 roles no longer found this scan</summary>

- TikTok — Software Engineer Intern (ask; first seen 2026-11-03)
- Cadence — Software Engineer Intern (ask; first seen 2026-11-03)
- NVIDIA — NVIDIA 2027 Internships: Software Engineering (ask; first seen 2026-11-03)
- NVIDIA — NVIDIA 2027 Internships: Systems Software Engineering (ask; first seen 2026-11-03)
- NVIDIA — NVIDIA 2027 Internships: Deep Learning Computer Architecture (ask; first seen 2026-11-03)
- NVIDIA — NVIDIA 2027 Internships: Deep Learning (ask; first seen 2026-11-03)
- CoStar Group — Data Science Intern (ask; first seen 2026-11-03)
- KeyBank — 2027 Summer Risk Management Internship Program- Cleveland (ask; first seen 2026-11-04)
- DocuSign — Agentic AI Engineer Intern (ask; first seen 2026-11-07)
- Tesla — Software Engineer Intern - SI Reinforcement Learning (ask; first seen 2026-11-07)
- Samsung — Care AI Data Analytic Intern (ask; first seen 2026-11-07)
- Samsung — ePro Business & Data Analyst Intern (ask; first seen 2026-11-09)
- Tesla — Software Engineer Intern - Energy Engineering (ask; first seen 2026-11-13)
- S&P Global — Summer Intern, Fixed Income Pricing (ask; first seen 2026-11-19)
- Lucid Motors — AI & Data Intern - Applied AI/Machine Learning (ask; first seen 2026-11-20)
- RTX — Software Developer Intern (ask; first seen 2026-12-01)
- Gusto — Software Engineer Intern (ask; first seen 2026-12-01)
- Genentech — Summer Intern - AI for Drug Discovery (ask; first seen 2026-12-01)
- Baird — IT Data & Analytics Intern (ask; first seen 2026-12-02)
- Federal Reserve — Data Science Intern (ask; first seen 2026-12-02)
- Trimble — AI Automation Intern (ask; first seen 2026-12-02)
- AstraZeneca — Network Planning & Data Analytics Intern (ask; first seen 2026-12-02)
- Sanofi — Smart Factory Intern (ask; first seen 2026-12-02)
- Activision Blizzard — Game Systems Engineering Intern (ask; first seen 2026-12-02)
- Activision Blizzard — Data Platform Engineering Intern (ask; first seen 2026-12-02)
- Genentech — 2027 Summer Intern - Software Engineer - Robotics - Lab Automation (ask; first seen 2026-12-02)
- Roche — Product Definition Intern - Multiple Teams (ask; first seen 2026-12-03)
- General Dynamics — Software Development Intern (ask; first seen 2026-12-04)
- Northrop Grumman — Computer Systems Analyst Intern (ask; first seen 2026-12-04)
- Elevance Health — Behavioral Health Product Management Intern (ask; first seen 2026-12-04)
- General Dynamics — Technical Writer / Data Analytics Analyst Intern (ask; first seen 2026-12-04)
- Fidelity — Quantitative Development & Data Science Internship (ask; first seen 2026-12-04)
- NVIDIA — Technical Program Management Intern - Summer 2027 (ask; first seen 2026-12-04)
- Nasdaq — Market Intelligence Desk Intern - Capital Markets, 2027 Summer Internship (ask; first seen 2026-12-05)
- The Hartford — Tech & Data Program Summer 2027 - Data Engineer Intern - Chicago (ask; first seen 2026-12-06)
- KeyBank — 2027 Summer Research & Insights Internship - Cleveland, OH (ask; first seen 2026-12-06)
- KeyBank — Summer 2027 Key Investment Services Internship (Certified Financial Planner Track) - Bellingham, WA (ask; first seen 2026-12-06)
- KeyBank — Summer 2027 Key Investment Services Internship (Certified Financial Planner Track) - Gresham, OR (ask; first seen 2026-12-06)
- KeyBank — Summer 2027 Key Investment Services Internship (Certified Financial Planner Track) - Albany, OR (ask; first seen 2026-12-06)
- KeyBank — 2027 Summer Commercial Bank Internship - Denver (Credit) (ask; first seen 2026-12-06)
- KeyBank — 2027 KeyBank Consumer Analyst Summer Internship - Brooklyn, OH (ask; first seen 2026-12-06)
- KeyBank — 2027 KeyBank Consumer Analyst Summer Internship - Buffalo, NY (ask; first seen 2026-12-06)
- M&T Bank — 2027 Corporate Summer Internship Program- Commercial Banking (ask; first seen 2026-12-06)
- M&T Bank — 2027 Corporate Summer Internship Program- Banking Services: Wilmington Vault (ask; first seen 2026-12-06)
- M&T Bank — 2027 Commercial Credit Internship - SI, Buffalo (ask; first seen 2026-12-06)
- M&T Bank — 2027 Commercial Credit Internship - CRE, NYC (ask; first seen 2026-12-06)
- M&T Bank — 2027 Commercial Credit Internship - CRE, Boston (ask; first seen 2026-12-06)
- M&T Bank — 2027 Commercial Credit Internship - CRE, Buffalo (ask; first seen 2026-12-06)
- M&T Bank — 2027 Commercial Credit Internship - CRE, Radnor (ask; first seen 2026-12-06)
- M&T Bank — 2027 Commercial Credit Internship - SI, Boston (ask; first seen 2026-12-06)
- State Street — State Street Enterprise Risk Management - Market Risk Internship - Summer 2027 (ask; first seen 2026-12-06)
- Federal Reserve — 2027 Summer Internship Program - Events Business Analyst Intern (ask; first seen 2026-12-06)
- CME Group — Cyber Defense Monitoring Internship - Summer 2027 (ask; first seen 2026-12-06)
- CME Group — Quantitative Data & AI Analytics Intern - Year Round (ask; first seen 2026-12-06)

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

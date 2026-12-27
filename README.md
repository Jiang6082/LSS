# LSS — Late-Summer Internship Scanner

Scans for **US internships at well-known firms** in **software engineering, product management, data/analytics and finance/investment** that can run **after an early-summer internship: starting mid/late July 2027 and ending by 2027-09-30**. Sister project of [QJS](https://github.com/Jiang6082/QJS), [PTS](https://github.com/Jiang6082/PTS) and [ECS](https://github.com/Jiang6082/ECS).

**Filters:** US only (incl. US-remote) · known firms only ([list](inputs/known_firms.json)) · pay ≥ $30/hr when the posting states pay · undergrad roles (PhD / MBA / master's-only excluded) · titles naming C++, Java, iOS/Android, embedded or hardware skipped (Python-friendly) · posted in the last 30 days (undated postings kept) · window 2027-07-13 → 2027-09-30 ([config](inputs/config.json))

> **Last scan:** 2026-12-27 &nbsp;•&nbsp; **0 dates fit** &nbsp;•&nbsp; **1 flexible / near miss** &nbsp;•&nbsp; **132 summer, dates not stated** &nbsp;•&nbsp; **15 new** &nbsp;•&nbsp; 0 closed postings dropped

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
| **Rubrik** | Software Engineering Intern - Summer 2027 🆕 | Palo Alto, CA | Jul, 12 wks — start day not stated - confirm it is mid/late month | $60-63/hr | ✓ | ✓ | 2026-12-19 | [Apply](https://www.rubrik.com/company/careers/departments/job.8187334?gh_jid=8187334) |

</details>

---

## ⚪ Summer 2027 — dates not stated

132 roles. The first 60 per track are below; the full list is in [reports/summer_dates_not_stated.md](reports/summer_dates_not_stated.md).

<details>
<summary><strong>💻 Software Engineering</strong> (68)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Amazon** | Associate Engagement Manager Intern- National Security, AWS Professional Services | Arlington, Virginia, USA | term dates not stated; 12+ weeks, so a late-July start would run into October |  |  | ✓ | 2026-12-11 | [Apply](https://www.amazon.jobs/en/jobs/10627155/associate-engagement-manager-intern-national-security-aws-professional-services) |
| **Amazon** | Software Engineering Intern | San Francisco, CA; San Francisco, California, USA | term dates not stated | $53/hr |  | ✓ | 2026-12-15 | [Apply](https://www.amazon.jobs/jobs/10622148/apply) |
| **Cisco** | Site Reliability Engineer I - Intern - United States | North Carolina, USA | term dates not stated |  |  | ? | 2026-12-21 | [Apply](https://cisco.wd5.myworkdayjobs.com/en-US/cisco_careers/job/RTP-North-Carolina-US/Site-Reliability-Engineer-I--Intern----United-States_2029867) |
| **Microsoft** | Software Engineer: Intern Opportunities for University Students - CoreAI - Redmond - WA | Redmond, WA | term dates not stated | $52/hr |  | ✓ | 2026-12-07 | [Apply](https://apply.careers.microsoft.com/careers/job/1970393557114913) |
| **NVIDIA** | Developer Relations Intern - Physical AI - Summer 2027 | Santa Clara, CA | Summer 2027 dates not stated | $62/hr |  | ✓ | 2026-12-15 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Developer-Relations-Intern--Physical-AI---Summer-2027_JR2031603) |
| **NVIDIA** | Developer Relationship Management Intern - NVIDIA DRIVE Automotive - Summer 2027 | Santa Clara, CA | Summer 2027 dates not stated | $62/hr | ✓ | ✓ | 2026-11-30 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Developer-Relationship-Management-Intern--NVIDIA-DRIVE-Automotive---Summer-2027_JR2029332) |
| **Pinterest** | Software Engineer Intern - AI Enablement - USA 🆕 | San Francisco, CA +1 | term dates not stated | $52/hr | ✓ | ✓ | 2026-12-07 | [Apply](https://www.pinterestcareers.com/jobs/?gh_jid=8443043) |
| **Salesforce** | Summer 2027 Intern - DevOps Engineer - Security & Government | California, USA +2 | Summer 2027 dates not stated | $54/hr | ✓ |  | 2026-12-10 | [Apply](https://salesforce.wd12.myworkdayjobs.com/en-US/external_career_site/job/California---San-Francisco/Summer-2027-Intern---DevOps-Engineer---Security---Government_JR364927-2) |
| **Samsung** | Intern - Generative AI Software Engineer 🆕 | San Diego, CA +1 | term dates not stated | $28-68/hr | ✓ | ✓ | 2026-12-08 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8227801003) |
| **Anduril** | 2027 Software Engineer Intern - Connected Warfare | Washington, DC | term dates not stated; 12+ weeks, so a late-July start would run into October |  | ✓ | ✓ | 2026-12-17 | [Apply](https://boards.greenhouse.io/andurilindustries/jobs/5275839007?gh_jid=5275839007) |
| **Shield AI** | 2027 Summer Intern - Supplier Development Engineer - 6463 | Dallas, TX, US | Summer 2027 dates not stated | $35-75/hr |  |  | 2026-12-18 | [Apply](https://jobs.ashbyhq.com/shield/463966b6-fd51-47ef-b9b1-cb53c47cc275) |
| **Skydio** | Autonomy Engineer Intern - Autonomy Infrastructure - Systems and Tools - 2027 - HQ | San Mateo, CA | term dates not stated | $47/hr | ✓ | ✓ | 2026-12-01 | [Apply](https://jobs.ashbyhq.com/skydio/ec82eb16-a5b4-46e7-827a-326b33d7d2cb) |
| **Skydio** | Camera Systems Engineering Intern - Summer 2027 | San Mateo, California, United States | Summer 2027 dates not stated | $47/hr | ✓ | ✓ | 2026-12-15 | [Apply](https://jobs.ashbyhq.com/skydio/d0434556-f668-45f5-a20f-8cebc9565a52) |
| **Skydio** | Systems Engineering Intern | San Mateo, California, United States | term dates not stated | $47/hr | ✓ | ✓ | 2026-12-11 | [Apply](https://jobs.ashbyhq.com/skydio/33f1f123-8cec-4e6a-b125-e8831603a62a) |
| **Skydio** | Wireless Software Engineer Intern - Summer 2027 🆕 | San Mateo, CA | Summer 2027 dates not stated | $47/hr | ✓ | ✓ | 2026-12-15 | [Apply](https://jobs.ashbyhq.com/skydio/2282be30-b1b5-41d5-b0b3-d72215338639) |
| **Schonfeld** | 2027 Software Engineering Intern | Greenwich, CT | term dates not stated; 10-week program | $106/hr |  | ✓ | 2026-12-18 | [Apply](https://job-boards.greenhouse.io/schonfeld/jobs/8498389) |
| **Charles Schwab** | 2027 Model Risk Software Engineering Intern - Southlake Only | Southlake, TX | term dates not stated |  |  | ? | 2026-12-16 | [Apply](https://career-schwab.icims.com/jobs/126262/2027-model-risk-software-engineering-intern-%28southlake-only%29/job) |
| **Freddie Mac** | Software Engineering and Data Intern - Summer 2027 | McLean, VA | Summer 2027 dates not stated | $32/hr | ✓ | ✓ | 2026-12-14 | [Apply](https://freddiemac.wd5.myworkdayjobs.com/en-US/external/job/McLean-VA/Software-Engineering-and-Data-Intern---Summer-2027_JR17892) |
| **Asana** | Software Engineer Intern | Reykjavík | term dates not stated; 12+ weeks, so a late-July start would run into October |  |  | ✓ | 2026-12-10 | [Apply](https://www.asana.com/jobs/apply/8443434?gh_jid=8443434) |
| **Handshake** | Software Engineer Intern | San Francisco, CA | term dates not stated; 10-week program | $49/hr | ✓ | ✓ | 2026-12-17 | [Apply](https://jobs.ashbyhq.com/handshake/6741d7db-47e5-4ccf-835c-0abb2d03d774) |
| **Kodiak Robotics** | Software Internships - General Application | Mountain View, CA | term dates not stated |  |  |  | 2026-12-22 | [Apply](https://job-boards.greenhouse.io/kodiak/jobs/4560162009) |
| **Lucid Motors** | AME Intern - Tech Developmnent | Phoenix, AZ | term dates not stated |  | ✓ | ✓ | 2026-12-18 | [Apply](https://lucidmotors.com/careers/search/5290815007?gh_jid=5290815007) |
| **Lucid Motors** | Intern, IT Applications Engineering, Summer 2027 | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $41-57/hr | ✓ | ✓ | 2026-12-16 | [Apply](https://lucidmotors.com/careers/search/5290760007?gh_jid=5290760007) |
| **Lucid Motors** | Intern, IT Infrastructure, Summer 2027 | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $41-57/hr | ✓ | ✓ | 2026-12-01 | [Apply](https://lucidmotors.com/careers/search/5290758007?gh_jid=5290758007) |
| **Lucid Motors** | Intern, IT Salesforce Engineering, Summer 2027 | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $41-57/hr | ✓ | ✓ | 2026-12-09 | [Apply](https://lucidmotors.com/careers/search/5290774007?gh_jid=5290774007) |
| **Lucid Motors** | Intern, Supplier Industrialization Engineer, Summer 2027 | Southfield, MI | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $29-42/hr |  | ✓ | 2026-12-08 | [Apply](https://lucidmotors.com/careers/search/5321001007?gh_jid=5321001007) |
| **Planet** | Intern - Geometric Software Engineer | San Francisco, CA | term dates not stated; 10-week program | $40/hr | ✓ | ✓ | 2026-12-18 | [Apply](https://job-boards.greenhouse.io/planetlabs/jobs/8458485) |
| **Planet** | Intern - Radiometry Software Engineering - Calibration & Validation 🆕 | San Francisco, CA | term dates not stated; 10-week program | $40/hr | ✓ | ✓ | 2026-12-18 | [Apply](https://job-boards.greenhouse.io/planetlabs/jobs/8496900) |
| **Planet** | Intern - Software Engineer - Enterprise AI 🆕 | San Francisco, CA | term dates not stated; 10-week program | $40/hr | ✓ | ✓ | 2026-12-11 | [Apply](https://job-boards.greenhouse.io/planetlabs/jobs/8448489) |
| **Rivian** | Software Engineering Intern - AI Platform - Autonomy - Summer 2027 | Palo Alto, CA | Summer 2027 dates not stated | $51/hr |  | ? | 2026-12-15 | [Apply](https://us-careers-rivian.icims.com/jobs/37339/job) |
| **ASML** | Internship - DevOps AI Engineer | Wilton, CT | term dates not stated |  |  | ? | 2026-12-09 | [Apply](https://asml.wd3.myworkdayjobs.com/en-US/asmlext1/job/Wilton-CT-USA/Internship---DevOps-AI-Engineer_J-00356311) |
| **ASML** | Internship - Software Engineer | Wilton, CT; San Diego, CA | term dates not stated |  |  | ? | 2026-12-21 | [Apply](https://asml.wd3.myworkdayjobs.com/en-US/asmlext1/job/Wilton-CT-USA/Internship---Software-Engineer_J-00362361) |
| **ASML** | Internship-Algorithm Apps Engineer | San Jose, CA | term dates not stated |  |  | ? | 2026-12-21 | [Apply](https://asml.wd3.myworkdayjobs.com/en-US/asmlext1/job/San-Jose-CA-USA/Internship-Algoritm-Apps-Engineer_J-00361586) |
| **ASML** | Internship-EUV Software Engineer | San Diego, CA | term dates not stated |  |  | ? | 2026-12-11 | [Apply](https://asml.wd3.myworkdayjobs.com/en-US/asmlext1/job/San-Diego-CA-USA/Internship-EUV-Software-Engineer_J-00359439) |
| **Copart** | Software Engineer Intern | Dallas, TX | term dates not stated |  | ✗ java |  | 2026-12-18 | [Apply](https://copart.wd12.myworkdayjobs.com/en-US/copart/job/Dallas-TX---Headquarters/Software-Engineer-Intern_JR113397) |
| **Copart** | Software Engineering Intern | Dallas, TX | term dates not stated |  | ✓ | ✓ | 2026-12-21 | [Apply](https://copart.wd12.myworkdayjobs.com/en-US/copart/job/Dallas-TX---Headquarters/Software-Engineering-Intern_JR113335) |
| **DocuSign** | Software Engineer Intern | Seattle, WA; Chicago, IL | term dates not stated |  |  | ? | 2026-12-15 | [Apply](https://uscareers-docusign.icims.com/jobs/30499/job) |
| **Garmin** | Software Engineer Intern | Olathe, KS; Brea, CA | term dates not stated |  |  | ? | 2026-12-03 | [Apply](https://careers-garmin.icims.com/jobs/23236/job) |
| **Hewlett Packard Enterprise** | Cloud Developer Intern | Sunnyvale, CA | term dates not stated |  |  | ? | 2026-12-10 | [Apply](https://hpe.wd5.myworkdayjobs.com/en-US/jobsathpe/job/Sunnyvale-California-United-States-of-America/Cloud-Developer-Intern_1214074) |
| **Keysight** | R&D Software Engineering - Intern | Santa Rosa, CA | term dates not stated |  |  | ? | 2026-12-17 | [Apply](https://careers-keysight.icims.com/jobs/63801/job) |
| **Keysight** | Software Engineer - Intern | Santa Rosa, CA | term dates not stated |  |  | ? | 2026-12-02 | [Apply](https://careers-keysight.icims.com/jobs/58488/job) |
| **Keysight** | Software Verification Engineering Intern | Santa Rosa, CA | term dates not stated |  |  | ? | 2026-12-16 | [Apply](https://careers-keysight.icims.com/jobs/61986/job) |
| **KLA** | AI/ML Software Engineer - Intern | Ann Arbor, MI | term dates not stated |  |  | ? | 2026-12-15 | [Apply](https://kla.wd1.myworkdayjobs.com/en-US/ur/job/Ann-Arbor-MI/AI-ML-Software-Engineer---Intern_2641701) |
| **KLA** | Software Engineer Intern | Ann Arbor, MI | term dates not stated |  |  | ? | 2026-12-22 | [Apply](https://kla.wd1.myworkdayjobs.com/en-US/ur/job/Ann-Arbor-MI/Software-Engineer-Intern_2643014) |
| **KLA** | Software Engineering Intern | Ann Arbor, MI; Milpitas, CA | term dates not stated |  |  | ? | 2026-12-16 | [Apply](https://kla.wd1.myworkdayjobs.com/en-US/search/job/Ann-Arbor-MI/Software-Engineering-Intern_2641821) |
| **KLA** | Software Intern | Milpitas, CA | term dates not stated |  |  | ? | 2026-12-21 | [Apply](https://kla.wd1.myworkdayjobs.com/en-US/ur/job/Milpitas-CA/Software-Intern_2642700) |
| **Motorola Solutions** | 2027 Software Engineering Summer Internship | Plantation, FL | Summer 2027 dates not stated |  |  | ? | 2026-12-17 | [Apply](https://motorolasolutions.wd5.myworkdayjobs.com/en-US/careers/job/Plantation-FL/XMLNAME-2027-Software-Engineering-Summer-Internship_R68125) |
| **Motorola Solutions** | Software System Technologist Intern - Summer 2027 Internship | Chicago, IL | Summer 2027 dates not stated |  |  | ? | 2026-12-22 | [Apply](https://motorolasolutions.wd5.myworkdayjobs.com/en-US/careers/job/Chicago-IL/Software-System-Technologist-Intern--Summer-2027-Internship-_R70840) |
| **Proofpoint** | AI Platform Engineer Intern - Enterprise AI Enablement | Sunnyvale, CA | term dates not stated |  |  | ? | 2026-12-07 | [Apply](https://proofpoint.wd5.myworkdayjobs.com/en-US/proofpointcareers/job/Sunnyvale-CA/AI-Platform-Engineer-Intern---Enterprise-AI-Enablement_R15092) |
| **Proofpoint** | Software Engineer Intern | Sunnyvale, CA; Draper, UT +2 | term dates not stated |  |  | ? | 2026-12-18 | [Apply](https://proofpoint.wd5.myworkdayjobs.com/en-US/proofpointcareers/job/Sunnyvale-CA/Software-Engineer-Intern_R15177-1) |
| **Trimble** | AI Developer Intern | Dayton, OH +1 | term dates not stated |  |  | ? | 2026-12-08 | [Apply](https://trimble.wd1.myworkdayjobs.com/en-US/trimblecareers/job/US---OH-Dayton/AI-Developer-Intern_R58195) |
| **Trimble** | Hardware/Software Test Engineer Intern | Dayton, OH | term dates not stated |  |  | ? | 2026-12-14 | [Apply](https://trimble.wd1.myworkdayjobs.com/en-US/trimblecareers/job/US---OH-Dayton/Hardware-Software-Test-Engineer-Intern_R58763) |
| **Trimble** | Software Testing Engineer Intern | Westminster, CO | term dates not stated |  |  | ? | 2026-12-10 | [Apply](https://trimble.wd1.myworkdayjobs.com/en-US/trimblecareers/job/US---CO-Westminster/Software-Testing-Engineer-Intern_R58077) |
| **Tyler Technologies** | DevOps Engineer Intern - Summer 2027 🆕 | Plano, TX | Summer 2027 dates not stated |  | ✓ |  | 2026-12-27 | [Apply](https://jobs.jobvite.com/tylertech/job/o5APAfwO) |
| **Tyler Technologies** | Software Development Intern - Summer 2027 | Plano, TX; Overland Park, KS +1 +1 | Summer 2027 dates not stated |  |  | ✓ | 2026-12-27 | [Apply](https://jobs.jobvite.com/tylertech/job/oMAPAfwv) |
| **Booz Allen Hamilton** | University - 2027 Summer Games Software Developer Intern - McLean - VA | McLean, VA | Summer 2027 dates not stated |  |  | ? | 2026-12-09 | [Apply](https://bah.wd1.myworkdayjobs.com/en-US/bah_jobs/job/McLean-VA/University--2027-Summer-Games-Software-Developer-Intern---McLean--VA_R0255033) |
| **Bosch** | Software Engineering Intern - Agentic AI Platform | Sunnyvale, CA | term dates not stated | $36-70/hr | ✓ | ✓ | 2026-12-22 | [Apply](https://jobs.smartrecruiters.com/BoschGroup/744000168532854-software-engineering-intern-agentic-ai-platform?oga=true) |
| **CACI** | Application Developer Intern - Summer 2027 | King George, VA | Summer 2027 dates not stated | $21-42/hr | ✗ java | ✓ | 2026-12-15 | [Apply](https://caci.wd1.myworkdayjobs.com/en-US/external/job/King-George-VA-US/Application-Developer-Intern---Summer-2027_336149) |
| **CACI** | Cleared Software Engineer Intern - Summer 2027 | Denver, CO +1 | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://caci.wd1.myworkdayjobs.com/en-US/external/job/Denver-CO-US/Cleared-Software-Engineer-Intern---Summer-2027_331999) |
| **CACI** | Software Engineering Intern - Summer 2027 | Sarasota, FL | Summer 2027 dates not stated |  |  | ? | 2026-12-07 | [Apply](https://caci.wd1.myworkdayjobs.com/en-US/external/job/Sarasota-FL-US/Software-Engineering-Intern---Summer-2027_332618) |

_+8 more in the full list._

</details>

<details>
<summary><strong>📱 Product Management</strong> (3)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Pinterest** | Product Manager Intern 2027 (USA) 🆕 | San Francisco, CA, US | term dates not stated | $43-58/hr |  | ✓ | 2026-12-12 | [Apply](https://www.pinterestcareers.com/jobs/?gh_jid=8443069) |
| **Roblox** | [2027] Analytics Data Product Intern | San Mateo, CA, United States | term dates not stated | $62/hr | ✓ | ✓ | 2026-12-18 | [Apply](https://careers.roblox.com/jobs/8347779?gh_jid=8347779) |
| **Cloudflare** | Intern Program Manager (12 month contract) | Hybrid | term dates not stated |  |  |  | 2026-12-19 | [Apply](https://boards.greenhouse.io/cloudflare/jobs/8502397?gh_jid=8502397) |

</details>

<details>
<summary><strong>📊 Data / Analytics / ML</strong> (56)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Adobe** | 2027 Intern - GTM AI Engineer Intern | San Jose, CA | term dates not stated | $55/hr |  | ? | 2026-12-23 | [Apply](https://adobe.wd5.myworkdayjobs.com/en-US/external_experienced/job/San-Jose/XMLNAME-2027-Intern---GTM-AI-Engineer-Intern_R173509) |
| **Microsoft** | Applied Scientist: Internship Opportunities - Turing | Redmond, WA | term dates not stated | $52/hr |  | ✓ | 2026-12-01 | [Apply](https://apply.careers.microsoft.com/careers/job/1970393557050150) |
| **NVIDIA** | Agentic AI Engineer Intern - Summer 2027 | Santa Clara, CA | Summer 2027 dates not stated | $62/hr |  | ? | 2026-12-04 | [Apply](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Agentic-AI-Engineer-Intern---Summer-2027_JR2028524) |
| **Samsung** | Intern - AI Storage Systems Engineering | San Jose, CA | term dates not stated | $28-68/hr | ✓ | ✓ | 2026-12-02 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8221383003) |
| **TikTok** | Machine Learning Engineer - Intern - TikTok Privacy and Security - 2027 Start 🆕 | San Jose, CA | term dates not stated | $60/hr | ✓ |  | 2026-12-10 | [Apply](https://lifeattiktok.com/search/7717552744619428101) |
| **TikTok** | Machine Learning Engineer - Project Intern - Global Monetization Product and Technology - 2027 Start 🆕 | San Jose, CA | term dates not stated | $60/hr | ✓ | ✓ | 2026-12-08 | [Apply](https://lifeattiktok.com/search/7716921021072296245) |
| **Santander** | 2027 Data & Analytics Summer Intern | Boston, MA +1 | Summer 2027 dates not stated |  |  | ? | 2026-12-18 | [Apply](https://santander.wd3.myworkdayjobs.com/en-US/santandercareers/job/Boston/XMLNAME-2027-Data---Analytics-Summer-Intern_Req1642833) |
| **Fannie Mae** | Campus - Data Science Intern - Analytics & Modeling Program | Washington, DC | term dates not stated |  |  | ? | 2026-12-15 | [Apply](https://fanniemae.wd1.myworkdayjobs.com/en-US/fanniemaecareers/job/Washington-DC/Campus---Data-Science-Intern--Analytics---Modeling-Program-_JR2815) |
| **State Street** | State Street Enterprise Risk Management - AI Risk Governance - Summer Internship 2027 | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-12-14 | [Apply](https://statestreet.wd1.myworkdayjobs.com/en-US/global/job/Boston-Massachusetts/State-Street-Enterprise-Risk-Management---AI-Risk-Governance---Summer-Internship-2027_R-802324) |
| **The Hartford** | Intern - Model & AI Risk Management | Hartford, CT | term dates not stated |  |  | ? | 2026-12-01 | [Apply](https://thehartford.wd5.myworkdayjobs.com/en-US/careers_external/job/Hartford-CT/Intern--Model---AI-Risk-Management_R2627969) |
| **Travelers** | Data Science Leadership Development Program - DSLDP Intern | Hartford, CT +1 | term dates not stated |  |  | ? | 2026-11-30 | [Apply](https://travelers.wd5.myworkdayjobs.com/en-US/external/job/CT---Hartford/Data-Science-Leadership-Development-Program--DSLDP--Intern_R-53886-1) |
| **DraftKings** | Data Engineer Intern - Summer 2027 | Boston, MA | Summer 2027 dates not stated |  |  | ? | 2026-11-30 | [Apply](https://draftkings.wd1.myworkdayjobs.com/en-US/campus_career_portal/job/Boston-MA/Data-Engineer-Intern--Summer-2027-_JR15464) |
| **Lucid Motors** | Intern - IT AI Engineering - Summer 2027 🆕 | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $41-57/hr | ✓ | ✓ | 2026-12-09 | [Apply](https://lucidmotors.com/careers/search/5290776007?gh_jid=5290776007) |
| **Lucid Motors** | Intern, ADAS Product Benchmarking & Analytics, Summer 2027 🆕 | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $53-72/hr | ✓ | ✓ | 2026-12-11 | [Apply](https://lucidmotors.com/careers/search/5290782007?gh_jid=5290782007) |
| **Lucid Motors** | Intern, IT Strategy Analyst, Summer 2027 | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $41-57/hr |  | ✓ | 2026-12-17 | [Apply](https://lucidmotors.com/careers/search/5290756007?gh_jid=5290756007) |
| **Planet** | Intern - Edge AI 🆕 | San Francisco, CA | term dates not stated; 10-week program | $40/hr | ✓ | ✓ | 2026-12-18 | [Apply](https://job-boards.greenhouse.io/planetlabs/jobs/8458821) |
| **Planet** | Intern - Machine Learning & AI 🆕 | San Francisco, CA | term dates not stated; 10-week program | $42/hr | ✓ | ✓ | 2026-12-17 | [Apply](https://job-boards.greenhouse.io/planetlabs/jobs/8458657) |
| **Rivian** | UIUC Research Park Intern - Data Analytics Intern | Champaign, IL | term dates not stated | $51/hr |  | ? | 2026-12-11 | [Apply](https://us-careers-rivian.icims.com/jobs/41266/job) |
| **Rivian** | UIUC Research Park Intern - ML AI Motor Controls Algorithm | Champaign, IL | term dates not stated | $51/hr |  | ? | 2026-12-09 | [Apply](https://us-careers-rivian.icims.com/jobs/40046/job) |
| **Tanium** | AI Data Scientist Intern - Summer 2027 🆕 | Durham, NC +1 | Summer 2027 dates not stated | $55/hr | ✓ |  | 2026-12-19 | [Apply](https://job-boards.greenhouse.io/tanium/jobs/8176472) |
| **ASML** | Internship - AI Supply Planning Intern | San Diego, CA | term dates not stated |  |  | ? | 2026-12-11 | [Apply](https://asml.wd3.myworkdayjobs.com/en-US/asmlext1/job/San-Diego-CA-USA/Internship---AI-Supply-Planning-Intern_J-00358893) |
| **ASML** | Internship - Data Science & Computer Vision | San Diego, CA | term dates not stated |  |  | ? | 2026-12-16 | [Apply](https://asml.wd3.myworkdayjobs.com/en-US/asmlext1/job/San-Diego-CA-USA/Internship---Data-Science---Computer-Vision_J-00361796) |
| **ASML** | Internship-Algorithm/Deep Learning | San Jose, CA | term dates not stated |  |  | ? | 2026-12-09 | [Apply](https://asml.wd3.myworkdayjobs.com/en-US/asmlext1/job/San-Jose-CA-USA/Internship-Algorithm-Deep-Learning_J-00359297) |
| **Bloomberg Industry Group** | Engineering Intern - AI Enablement | Arlington, VA | term dates not stated |  |  | ? | 2026-12-02 | [Apply](https://bloomberg.wd1.myworkdayjobs.com/en-US/bloombergindustrygroup_external_career_site/job/Arlington-VA---1801-S-Bell-INDG/Engineering-Intern---AI-Enablement_145846) |
| **Copart** | AI Engineer Intern | Dallas, TX | term dates not stated |  | ✓ | ✓ | 2026-12-16 | [Apply](https://copart.wd12.myworkdayjobs.com/en-US/copart/job/Dallas-TX---Headquarters/AI-Engineer-Intern_JR113247) |
| **Hewlett Packard Enterprise** | AI Efficiency Intern | San Jose, CA | term dates not stated |  |  | ✓ | 2026-12-10 | [Apply](https://hpe.wd5.myworkdayjobs.com/en-US/jobsathpe/job/San-Jose-California-United-States-of-America/AI-Efficiency-Intern_1216068) |
| **Keysight** | AI and Business Analytics Intern | Santa Rosa, CA | term dates not stated |  |  | ? | 2026-12-09 | [Apply](https://careers-keysight.icims.com/jobs/58523/job) |
| **Keysight** | Applied AI Intern - RAG & Agents | Santa Rosa, CA | term dates not stated |  |  | ? | 2026-12-01 | [Apply](https://careers-keysight.icims.com/jobs/58554/job) |
| **Keysight** | Machine Learning Engineer - Internship | Santa Rosa, CA | term dates not stated |  |  | ? | 2026-12-10 | [Apply](https://careers-keysight.icims.com/jobs/60402/job) |
| **KLA** | AI/ML Engineering Intern - Model Evaluation - Scalability & Agentic AI | Milpitas, CA | term dates not stated |  |  | ? | 2026-12-07 | [Apply](https://kla.wd1.myworkdayjobs.com/en-US/search/job/Milpitas-CA/AI-ML-Engineering-Intern---Model-Evaluation--Scalability---Agentic-AI_2641389-1) |
| **KLA** | Edge AI / Smart Sensors Intern | Ann Arbor, MI | term dates not stated |  |  | ? | 2026-12-10 | [Apply](https://kla.wd1.myworkdayjobs.com/en-US/search/job/Ann-Arbor-MI/Edge-AI---Smart-Sensors-Intern_2643530-1) |
| **KLA** | Installation OpEx Intern - Systems Modernization & AI Analytics | Ann Arbor, MI | term dates not stated |  |  | ? | 2026-12-08 | [Apply](https://kla.wd1.myworkdayjobs.com/en-US/search/job/Ann-Arbor-MI/Installation-OpEx-Intern---Systems-Modernization---AI-Analytics_2643745-1) |
| **Marvell** | Machine Learning Engineer Intern - BS/MS - Summer 2027 | Santa Clara, CA | Summer 2027 dates not stated |  |  | ✓ | 2026-12-08 | [Apply](https://marvell.wd1.myworkdayjobs.com/en-US/marvellcareers2/job/Santa-Clara-CA/Machine-Learning-Engineer-Intern--BS-MS---Summer-2027_2604989) |
| **McGraw Hill** | Data Scientist Intern | Remote - USA | term dates not stated |  |  | ? | 2026-12-15 | [Apply](https://confidential-mheducation.icims.com/jobs/8860/data-scientist-intern/job) |
| **Motorola Solutions** | Data Scientist - Summer 2027 Internship | Schaumburg, IL | Summer 2027 dates not stated |  |  | ? | 2026-12-23 | [Apply](https://motorolasolutions.wd5.myworkdayjobs.com/en-US/careers/job/Schaumburg-IL/Data-Scientist--Summer-2027-Internship-_R71914) |
| **Motorola Solutions** | Data Scientist Intern - Summer 2027 Internship Program | Schaumburg, IL | Summer 2027 dates not stated |  |  | ? | 2026-12-03 | [Apply](https://motorolasolutions.wd5.myworkdayjobs.com/en-US/careers/job/Schaumburg-IL/Data-Scientist-Intern--Summer-2027-Internship-Program-_R71024) |
| **Motorola Solutions** | Edge AI Engineering Intern - Summer 2027 | Plantation, FL | Summer 2027 dates not stated |  |  | ? | 2026-12-09 | [Apply](https://motorolasolutions.wd5.myworkdayjobs.com/en-US/careers/job/Plantation-FL/Edge-AI-Engineering-Intern--Summer-2027-_R71568) |
| **Proofpoint** | AI Intern — Education | Draper, UT +2 | term dates not stated |  |  | ? | 2026-12-10 | [Apply](https://proofpoint.wd5.myworkdayjobs.com/en-US/proofpointcareers/job/Draper-UT/AI-Intern---Education_R15115) |
| **Booz Allen Hamilton** | Corporate Growth AI & Data Intelligence Intern | McLean, VA | term dates not stated |  |  | ? | 2026-12-08 | [Apply](https://bah.wd1.myworkdayjobs.com/en-US/bah_jobs/job/McLean-VA/Corporate-Growth-AI---Data-Intelligence-Intern_R0254911) |
| **AstraZeneca** | Process Development AI & Data Science Engineering Intern | Santa Monica, CA | term dates not stated |  |  | ? | 2026-12-10 | [Apply](https://astrazeneca.wd3.myworkdayjobs.com/en-US/careers/job/US--Santa-Monica-Colorado-Avenue--CA/Process-Development-AI---Data-Science-Engineering-Intern_R-266331) |
| **Bosch** | AI/ML: Foundation Models - Intern | Sunnyvale, CA | term dates not stated | $27-43/hr | ✓ | ✓ | 2026-12-22 | [Apply](https://jobs.smartrecruiters.com/BoschGroup/744000168328399-ai-ml-foundation-models-intern?oga=true) |
| **Bristol Myers Squibb** | Agentic AI & Knowledge Graphs Intern | San Diego, CA | term dates not stated |  |  | ? | 2026-12-07 | [Apply](https://bristolmyerssquibb.wd5.myworkdayjobs.com/en-US/bms/job/San-Diego---CA---US/Agentic-AI---Knowledge-Graphs-Intern_R1609333) |
| **Bristol Myers Squibb** | Spatial Omics Data Platform & AI Agents Intern | Allston, MA +1 | term dates not stated |  |  | ? | 2026-12-07 | [Apply](https://bristolmyerssquibb.wd5.myworkdayjobs.com/en-US/bms/job/Cambridge-Crossing---MA---US/Spatial-Omics-Data-Platform---AI-Agents-Intern_R1609335) |
| **Genentech** | 2027 Summer Intern - AI Foundational Research - AIBT - DELTA | South San Francisco, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-21 | [Apply](https://roche.wd3.myworkdayjobs.com/en-US/rog-a2o-gene/job/South-San-Francisco/XMLNAME-2027-Summer-Intern---AI-Foundational-Research--AIBT--DELTA-_202612-132642-1) |
| **Genentech** | 2027 Summer Intern - Roche/Genentech AI for Drug Discovery - Small Molecule Team | South San Francisco, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-21 | [Apply](https://roche.wd3.myworkdayjobs.com/en-US/rog-a2o-gene/job/South-San-Francisco/XMLNAME-2027-Summer-Intern---Roche-Genentech-AI-for-Drug-Discovery--Small-Molecule-Team_202612-132649-1) |
| **Genentech** | 2027 Summer Intern / Co-Op - AI Evaluation and Test Engineering - Operational Intelligence | South San Francisco, CA | Summer 2027 dates not stated |  |  | ? | 2026-12-17 | [Apply](https://roche.wd3.myworkdayjobs.com/en-US/rog-a2o-gene/job/South-San-Francisco/XMLNAME-2027-Summer-Intern---Co-Op---AI-Evaluation-and-Test-Engineering--Operational-Intelligence-_202612-132329) |
| **General Dynamics** | Data Engineering and Analytics Intern | Scottsdale, AZ | term dates not stated |  |  | ? | 2026-12-10 | [Apply](https://careers-gdms.icims.com/jobs/78113/data-engineering-and-analytics-intern/job) |
| **General Motors** | 2027 Summer Intern - AI Acceleration Engineering | Warren, MI | Summer 2027 dates not stated |  |  | ? | 2026-12-04 | [Apply](https://generalmotors.wd5.myworkdayjobs.com/en-US/careers_gm/job/Warren-Michigan-United-States-of-America/XMLNAME-2027-Summer-Intern---AI-Acceleration-Engineering_JR-202625048) |
| **Intuitive Surgical** | AI Research Intern | Sunnyvale, CA | term dates not stated; 10-week program |  | ✓ | ✓ | 2026-12-24 | [Apply](https://jobs.smartrecruiters.com/Intuitive/744000168821019-ai-research-intern?oga=true) |
| **Lockheed Martin** | AI Factory Apps team-Intern | Remote - Three, GA +3; Remote - Three, GA | term dates not stated | $25-35/hr | ✓ |  | 2026-12-16 | [Apply](https://lockheedmartin.eightfold.ai/careers/job/996478549532) |
| **Lockheed Martin** | Data Engineer- Intern | Remote - Colorado Springs, CO +1 | term dates not stated | $25-35/hr | ✓ | ✓ | 2026-12-08 | [Apply](https://lockheedmartin.eightfold.ai/careers/job/996478360115) |
| **Lowe's** | Internship - Data Analytics & Analytics | Winston-Salem, NC | term dates not stated |  |  | ? | 2026-12-09 | [Apply](https://careers-lowesfoods.icims.com/jobs/144326/internship---data-analytics-%26-analytics/job) |
| **Lowe's** | Internship - Merchandising - Data Analytics & Trend Development | Winston-Salem, NC | term dates not stated |  |  | ? | 2026-12-09 | [Apply](https://careers-lowesfoods.icims.com/jobs/144324/internship---merchandising-%28data-analytics-%26-trend-development%29/job) |
| **Meijer** | Data Science Intern - Summer 2027 | Grand Rapids, MI | Summer 2027 dates not stated |  |  | ? | 2026-12-24 | [Apply](https://meijer.wd5.myworkdayjobs.com/en-US/meijer/job/Grand-Rapids-MI/Data-Science-Intern---Summer-2027_R000699579) |
| **RTX** | Statistics & Data Analytics Intern - Summer 2027 | East Hartford, CT | Summer 2027 dates not stated |  |  | ? | 2026-12-06 | [Apply](https://globalhr.wd5.myworkdayjobs.com/en-US/rec_rtx_ext_gateway/job/US-CT-EAST-HARTFORD-ETC--400-Main-St--BLDG-ETC/Statistics---Data-Analytics-Intern---Summer-2027_01891089) |
| **The Home Depot** | 2027 Summer Internship - Data Science & Analytics | Atlanta, GA | Summer 2027 dates not stated |  |  | ? | 2026-12-15 | [Apply](https://homedepot.wd5.myworkdayjobs.com/en-US/careerdepot/job/STORE-SUPPORT-CENTER-ATLANTA---9090/XMLNAME-2027-Summer-Internship---Data-Science---Analytics_Req191968) |

</details>

<details>
<summary><strong>📈 Finance / Investment / Quant</strong> (5)</summary>

| Company | Role | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|
| **Teza Technologies** | Teza 2027 "Quantitative Research" Internship | London; Yerevan +1 | term dates not stated |  | ✓ | ✓ | 2026-12-04 | [Apply](https://jobs.ashbyhq.com/teza-technologies/97aa06da-19b6-4baf-b8e4-4cd3b7f229b8) |
| **Schonfeld** | 2027 Quantitative Research Intern | Greenwich, CT | term dates not stated; 10-week program | $106/hr |  | ✓ | 2026-12-18 | [Apply](https://job-boards.greenhouse.io/schonfeld/jobs/8498386) |
| **JPMorgan Chase** | 2027 Quantitative Research - Markets - Summer Internship - Analyst - United States | New York City, NY | Summer 2027 dates not stated |  |  | ? | 2026-12-07 | [Apply](https://jpmc.fa.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CX_1001/job/210774038) |
| **Robinhood** | Capital Markets Intern (Summer 2027) | New York, NY | Summer 2027 dates not stated | $33/hr |  | ✓ | 2026-12-01 | [Apply](https://boards.greenhouse.io/robinhood/jobs/8417892?t=gh_src=&gh_jid=8417892) |
| **Robinhood** | Investor Relations Intern (Summer 2027) | New York, NY | Summer 2027 dates not stated | $33/hr |  | ✓ | 2026-12-01 | [Apply](https://boards.greenhouse.io/robinhood/jobs/8421891?t=gh_src=&gh_jid=8421891) |

</details>

---

## 🆕 New since last scan

| Company | Role | Track | Location | Dates / note | Pay | Py | UG | Posted | Link |
|---|---|---|---|---|---|---|---|---|---|
| **Pinterest** | Software Engineer Intern - AI Enablement - USA 🆕 | Software | San Francisco, CA +1 | term dates not stated | $52/hr | ✓ | ✓ | 2026-12-07 | [Apply](https://www.pinterestcareers.com/jobs/?gh_jid=8443043) |
| **Samsung** | Intern - Generative AI Software Engineer 🆕 | Software | San Diego, CA +1 | term dates not stated | $28-68/hr | ✓ | ✓ | 2026-12-08 | [Apply](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8227801003) |
| **Skydio** | Wireless Software Engineer Intern - Summer 2027 🆕 | Software | San Mateo, CA | Summer 2027 dates not stated | $47/hr | ✓ | ✓ | 2026-12-15 | [Apply](https://jobs.ashbyhq.com/skydio/2282be30-b1b5-41d5-b0b3-d72215338639) |
| **Planet** | Intern - Radiometry Software Engineering - Calibration & Validation 🆕 | Software | San Francisco, CA | term dates not stated; 10-week program | $40/hr | ✓ | ✓ | 2026-12-18 | [Apply](https://job-boards.greenhouse.io/planetlabs/jobs/8496900) |
| **Planet** | Intern - Software Engineer - Enterprise AI 🆕 | Software | San Francisco, CA | term dates not stated; 10-week program | $40/hr | ✓ | ✓ | 2026-12-11 | [Apply](https://job-boards.greenhouse.io/planetlabs/jobs/8448489) |
| **Rubrik** | Software Engineering Intern - Summer 2027 🆕 | Software | Palo Alto, CA | Jul, 12 wks — start day not stated - confirm it is mid/late month | $60-63/hr | ✓ | ✓ | 2026-12-19 | [Apply](https://www.rubrik.com/company/careers/departments/job.8187334?gh_jid=8187334) |
| **Tyler Technologies** | DevOps Engineer Intern - Summer 2027 🆕 | Software | Plano, TX | Summer 2027 dates not stated |  | ✓ |  | 2026-12-27 | [Apply](https://jobs.jobvite.com/tylertech/job/o5APAfwO) |
| **Pinterest** | Product Manager Intern 2027 (USA) 🆕 | Product | San Francisco, CA, US | term dates not stated | $43-58/hr |  | ✓ | 2026-12-12 | [Apply](https://www.pinterestcareers.com/jobs/?gh_jid=8443069) |
| **TikTok** | Machine Learning Engineer - Intern - TikTok Privacy and Security - 2027 Start 🆕 | Data | San Jose, CA | term dates not stated | $60/hr | ✓ |  | 2026-12-10 | [Apply](https://lifeattiktok.com/search/7717552744619428101) |
| **TikTok** | Machine Learning Engineer - Project Intern - Global Monetization Product and Technology - 2027 Start 🆕 | Data | San Jose, CA | term dates not stated | $60/hr | ✓ | ✓ | 2026-12-08 | [Apply](https://lifeattiktok.com/search/7716921021072296245) |
| **Lucid Motors** | Intern - IT AI Engineering - Summer 2027 🆕 | Data | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $41-57/hr | ✓ | ✓ | 2026-12-09 | [Apply](https://lucidmotors.com/careers/search/5290776007?gh_jid=5290776007) |
| **Lucid Motors** | Intern, ADAS Product Benchmarking & Analytics, Summer 2027 🆕 | Data | Newark, CA | Summer 2027 dates not stated; 12+ weeks, so a late-July start would run into October | $53-72/hr | ✓ | ✓ | 2026-12-11 | [Apply](https://lucidmotors.com/careers/search/5290782007?gh_jid=5290782007) |
| **Planet** | Intern - Edge AI 🆕 | Data | San Francisco, CA | term dates not stated; 10-week program | $40/hr | ✓ | ✓ | 2026-12-18 | [Apply](https://job-boards.greenhouse.io/planetlabs/jobs/8458821) |
| **Planet** | Intern - Machine Learning & AI 🆕 | Data | San Francisco, CA | term dates not stated; 10-week program | $42/hr | ✓ | ✓ | 2026-12-17 | [Apply](https://job-boards.greenhouse.io/planetlabs/jobs/8458657) |
| **Tanium** | AI Data Scientist Intern - Summer 2027 🆕 | Data | Durham, NC +1 | Summer 2027 dates not stated | $55/hr | ✓ |  | 2026-12-19 | [Apply](https://job-boards.greenhouse.io/tanium/jobs/8176472) |


<details>
<summary>335 roles no longer found this scan</summary>

- Microsoft — Software Engineer Intern - CoreAI (ask; first seen 2026-11-03)
- AbbVie — Business Technology Solutions Intern - Data & Software Engineering, Undergraduate (ask; first seen 2026-11-03)
- Intel — Software Engineer Intern (ask; first seen 2026-11-03)
- Northrop Grumman — Software Engineer Intern (ask; first seen 2026-11-03)
- RTX — Software Engineer Intern (ask; first seen 2026-11-03)
- Waymo — Intern - Multiple Teams (ask; first seen 2026-11-03)
- Pinterest — Software Engineer Intern (ask; first seen 2026-11-03)
- Keysight — R&D Software Engineer Intern (ask; first seen 2026-11-03)
- Waymo — Intern (ask; first seen 2026-11-03)
- Uber — Software Engineer Intern (ask; first seen 2026-11-03)
- Palantir — Software Engineer Intern, Production Infrastructure (ask; first seen 2026-11-03)
- Microsoft — Software Engineer Intern, Fullstack Product (Web + Services) (ask; first seen 2026-11-03)
- Rivian — Data Engineering Intern - AI & Analytics (ask; first seen 2026-11-03)
- Amazon — Software Engineer Intern (ask; first seen 2026-11-03)
- RTX — Software Engineering Intern (ask; first seen 2026-11-03)
- Trimble — Software Engineering Intern (ask; first seen 2026-11-03)
- West Monroe — Cybersecurity & Cloud and Infrastructure Consulting Intern (ask; first seen 2026-11-03)
- Lockheed Martin — Software Engineer Intern (ask; first seen 2026-11-03)
- Trimble — Product Management Intern (ask; first seen 2026-11-04)
- Zebra Technologies — Software Engineer Intern (ask; first seen 2026-11-04)
- General Dynamics — Engineer Intern (ask; first seen 2026-11-05)
- RTX — Digital Technology Intern (ask; first seen 2026-11-07)
- PACCAR — Data Analyst Intern (ask; first seen 2026-11-09)
- General Dynamics — Software Engineer Intern (ask; first seen 2026-11-10)
- Amazon — Data Scientist Intern (ask; first seen 2026-11-15)
- Anduril — Business Systems Engineer Intern (ask; first seen 2026-11-18)
- Honeywell — Software Engineer Intern (ask; first seen 2026-11-20)
- ASML — Software Engineer Intern (ask; first seen 2026-11-27)
- Applied Materials — Data Analyst Intern (ask; first seen 2026-11-28)
- Citi — Markets Analyst Intern, Quantitative Analysis (ask; first seen 2026-11-28)
- Micron — Product Development AI Intern (ask; first seen 2026-11-30)
- DocuSign — Product Manager Intern - Abuse Protection (ask; first seen 2026-12-01)
- Keysight — Signal Monitoring & Signal Intelligence Intern (ask; first seen 2026-12-01)
- RTX — Software Development Intern (ask; first seen 2026-12-01)
- Cisco — Data Engineer I Intern (ask; first seen 2026-12-01)
- Keysight — R&D Software Engineer Intern, AI Developer Tooling (ask; first seen 2026-12-01)
- Anduril — Business Systems Engineer Intern, AES (ask; first seen 2026-12-01)
- AT&T — Cybersecurity Intern (ask; first seen 2026-12-01)
- Travelers — Data Science Leadership Development Program Intern (ask; first seen 2026-12-02)
- Zebra Technologies — Product Management Intern, Gen AI (ask; first seen 2026-12-02)
- BlackRock — CUNY Sophomore Intern - Technology - Data Analytics & Modeling (ask; first seen 2026-12-02)
- ASML — Virtual Training Simulation Engineering Intern - Virtual Training Development (ask; first seen 2026-12-02)
- GE — Enterprise Optimization Intern (ask; first seen 2026-12-02)
- Tesla — Manufacturing Test and Engineering Software Intern - Manufacturing Test Engineering - Software (ask; first seen 2026-12-02)
- ASML — Operational Efficiency Engineer Intern (ask; first seen 2026-12-02)
- Activision Blizzard — Site Reliability Engineering Intern (ask; first seen 2026-12-02)
- TikTok — Software Engineer Intern, CIS (ask; first seen 2026-12-02)
- Caterpillar — Information Technology Intern (ask; first seen 2026-12-02)
- CME Group — Cyber Defense Monitoring Intern (ask; first seen 2026-12-02)
- CACI — Digital Signal Processing Intern (ask; first seen 2026-12-02)
- Lucid Motors — IT Infrastructure Intern (ask; first seen 2026-12-02)
- Centene — Undergraduate Software Engineer Intern (ask; first seen 2026-12-02)
- Centene — Undergraduate Security Engineering Intern, AI & Automation (ask; first seen 2026-12-02)
- Centene — Undergraduate Firewall Security Engineer Intern (ask; first seen 2026-12-02)
- Centene — Undergraduate AI Security & Security Architecture Intern (ask; first seen 2026-12-02)
- Centene — Undergraduate Data Analyst Intern (ask; first seen 2026-12-02)
- Motorola Solutions — SOC Analyst Intern (ask; first seen 2026-12-02)
- T-Mobile — AI Platform Engineering Intern (ask; first seen 2026-12-02)
- Proofpoint — Software Engineering Intern, Agentic Security (ask; first seen 2026-12-02)
- Samsung — AI Storage Systems Engineering Intern (ask; first seen 2026-12-02)
- Verition — Technology Intern (ask; first seen 2026-12-02)
- John Deere — Part-Time Student Intern, Data Science and Analytics (ask; first seen 2026-12-02)
- M&T Bank — Technology Intern (ask; first seen 2026-12-03)
- RTX — Engineer Intern - Agile Software Development (ask; first seen 2026-12-03)
- Tesla — CAE Engineer Intern - Drive Systems (ask; first seen 2026-12-03)
- Bloomberg Industry Group — Engineer Intern - AI Enablement (ask; first seen 2026-12-03)
- Atlassian — Financial Data Analyst Intern (ask; first seen 2026-12-03)
- KLA — Computer Vision / Algorithm Engineering Intern (ask; first seen 2026-12-03)
- Eli Lilly — Technology Intern (ask; first seen 2026-12-03)
- General Dynamics — Cybersecurity Defense and Resilience Intern (ask; first seen 2026-12-03)
- Palantir — Forward Deployed Software Engineer Intern, US Government (ask; first seen 2026-12-03)
- General Dynamics — Network Developer Intern (ask; first seen 2026-12-03)
- KLA — Scanning Electron Microscopy Digital Twin Intern (ask; first seen 2026-12-04)
- KLA — Machine Learning / AI Intern: Physics-Informed Modeling of Wafer Shape and (ask; first seen 2026-12-04)
- Hyundai — ADAS Software Engineer Intern (ask; first seen 2026-12-04)
- Motorola Solutions — Data Scientist Intern (ask; first seen 2026-12-04)
- Tesla — Software Engineer Intern - Robotaxi (ask; first seen 2026-12-04)
- Keysight — Machine Learning Engineer Intern (ask; first seen 2026-12-04)
- Bloomberg Industry Group — Engineering Intern - News Automation (ask; first seen 2026-12-04)
- Visa — Associate Cybersecurity Engineer Intern (ask; first seen 2026-12-04)
- CME Group — Data & Analytics Intern (ask; first seen 2026-12-05)
- Teza Technologies — Quantitative Research Intern (ask; first seen 2026-12-05)
- Applied Materials — Product Line Management Intern (ask; first seen 2026-12-05)
- General Dynamics — Security Technical Intern (ask; first seen 2026-12-05)
- KLA — Materials Science & Data Analytics R&D Intern (ask; first seen 2026-12-06)
- KeyBank — 2027 Summer Commercial Bank Internship - Denver (Credit) (ask; first seen 2026-12-06)
- RTX — Statistics & Data Analytics Intern (ask; first seen 2026-12-08)
- KLA — AI and Machine Learning Engineering Intern - Multiple Teams (ask; first seen 2026-12-08)
- CoStar Group — Product Intern (ask; first seen 2026-12-08)
- AbbVie — RDQA External Partner Oversight Intern (ask; first seen 2026-12-08)
- Ally — Technology Intern, Software Engineering (ask; first seen 2026-12-08)
- Northrop Grumman — AI and Data Analyst Intern (ask; first seen 2026-12-08)
- Proofpoint — AI Engineer Intern (ask; first seen 2026-12-08)
- Pinterest — Software Engineer Intern, AI Enablement (ask; first seen 2026-12-08)
- Bristol Myers Squibb — Agentic AI & Enterprise Workflow Automation Intern (ask; first seen 2026-12-08)
- TikTok — Software Engineer Intern - Infrastructure Distributed Storage (ask; first seen 2026-12-08)
- Samsung — Generative AI Software Engineer Intern (ask; first seen 2026-12-08)
- Lucid Motors — IT AI Engineering Intern (ask; first seen 2026-12-08)
- Leidos — Site Reliability Engineering Metrics Analyst Intern (ask; first seen 2026-12-08)
- AbbVie — Global Patient Safety Advanced Capabilities & AI Acceleration Intern (ask; first seen 2026-12-08)
- Microsoft — Information Security Engineering Intern, Detection and Response (ask; first seen 2026-12-08)
- Tesla — Software Engineer Intern - Engineering Automation Software Engineer - Vehicle Engineering (ask; first seen 2026-12-10)
- Emerson — Cloud Software Engineer Intern (ask; first seen 2026-12-10)
- General Motors — Summer Intern - Research and Development - Connected Experience and Agentic Systems Research (ask; first seen 2026-12-10)
- Booz Allen Hamilton — Software Developer Intern (ask; first seen 2026-12-10)
- Lowe's — Data Analytics Intern - Merchandising - Trend Development (ask; first seen 2026-12-10)
- Lowe's — Data Analytics & Analytics Intern (ask; first seen 2026-12-10)
- Baird — Finance Data & Analytics Intern (ask; first seen 2026-12-10)
- Motorola Solutions — Edge AI Engineer Intern (ask; first seen 2026-12-10)
- Motorola Solutions — Audio Software Engineering Intern (ask; first seen 2026-12-10)
- ASML — Algorithm/Deep Learning Intern (ask; first seen 2026-12-10)
- T-Mobile — Software Engineering Intern, AI & Data Intelligence (ask; first seen 2026-12-10)
- Lucid Motors — IT Salesforce Engineering Intern (ask; first seen 2026-12-10)
- Leidos — Software Engineering Intern (ask; first seen 2026-12-10)
- Bristol Myers Squibb — Summer Intern - AI for Single-Cell & Spatial Genomics in Neurodegeneration (ask; first seen 2026-12-10)
- Leidos — Software Engineer Intern (ask; first seen 2026-12-11)
- Johnson Controls — Software Engineer Intern (ask; first seen 2026-12-11)
- RTX — Networking Research Engineer Intern (ask; first seen 2026-12-11)
- John Deere — Student Data Science and Engineering Intern - Data Science and Engineering (ask; first seen 2026-12-11)
- General Dynamics — Artificial Intelligence/Machine Learning Intern, Defense Agencies (ask; first seen 2026-12-11)
- General Dynamics — Systems Engineer Intern (ask; first seen 2026-12-11)
- AstraZeneca — Process Development AI & Data Science Engineer Intern (ask; first seen 2026-12-11)
- Hyundai — ADAS Perception & Machine Learning Engineering Intern (ask; first seen 2026-12-11)
- Bosch — AI Integration Intern (ask; first seen 2026-12-11)
- General Dynamics — Cloud Developer Intern (ask; first seen 2026-12-11)
- Lucid Motors — ADAS Product Benchmarking & Analytics Intern (ask; first seen 2026-12-11)
- Planet — Software Engineer Intern - Enterprise AI (ask; first seen 2026-12-11)
- ConocoPhillips — Information Technology Intern (ask; first seen 2026-12-11)
- Lockheed Martin — AI Intern, IT Health Digital Solutions (ask; first seen 2026-12-11)
- Salesforce — DevOps Engineer Intern, Security & Government (ask; first seen 2026-12-11)
- John Deere — Data Science and Engineering Student Intern (ask; first seen 2026-12-11)
- Lockheed Martin — Classified Cyber Security Intern (ask; first seen 2026-12-11)
- Seagate — Software Engineering Intern, Edge Engineering Client Software (ask; first seen 2026-12-11)
- Lockheed Martin — Software Engineer Intern, Simulation (ask; first seen 2026-12-11)
- TikTok — Machine Learning Engineer Intern, Global Monetization Product and Technology (ask; first seen 2026-12-11)
- TikTok — Machine Learning Engineer Project Intern - Global Monetization Product and Technology (ask; first seen 2026-12-12)
- TikTok — Machine Learning Engineer Intern - TikTok Privacy and Security (ask; first seen 2026-12-12)
- BNSF — Tech Intern (ask; first seen 2026-12-12)
- Elevance Health — Commercial Product Development Intern (ask; first seen 2026-12-12)
- TikTok — AI Product Manager Intern (ask; first seen 2026-12-12)
- ASML — EUV End to End Industrialization Intern (ask; first seen 2026-12-12)
- ASML — EUV Software Engineer Intern (ask; first seen 2026-12-12)
- General Dynamics — Artificial Intelligence / Software Developer Intern (ask; first seen 2026-12-12)
- CarMax — Technology Intern (ask; first seen 2026-12-12)
- CarMax — Software Engineer Intern - HR Platform (ask; first seen 2026-12-12)
- CarMax — Software Engineer Intern - Pay Platform (ask; first seen 2026-12-12)
- CarMax — Software Engineering & AI Intern (ask; first seen 2026-12-12)
- Pinterest — Product Manager Intern (ask; first seen 2026-12-12)
- Tesla — Product Engineer Intern - Applications Engineering (ask; first seen 2026-12-12)
- General Dynamics — Data Analytics Associate Intern (ask; first seen 2026-12-12)
- Lockheed Martin — Software Engineer Intern, OOP (ask; first seen 2026-12-12)
- CarMax — Technology Intern, Auto Finance Credit (ask; first seen 2026-12-14)
- Hyundai — ADAS Perception & ML Engineering Intern (ask; first seen 2026-12-14)
- Siemens — Software & Quality Assurance Intern, EBS (ask; first seen 2026-12-14)
- CarMax — Technology Intern, Auto Finance (ask; first seen 2026-12-14)
- Siemens — Strategic Student Program Software Development Intern, Eda Hav (ask; first seen 2026-12-14)
- Siemens — Strategic Student Program Software Development Intern, Lcs (ask; first seen 2026-12-14)
- Siemens — Strategic Student Program Software Development Intern, Eda (ask; first seen 2026-12-14)
- Freddie Mac — Software Engineering and Data Intern (ask; first seen 2026-12-15)
- T-Mobile — AI Engineer Intern (ask; first seen 2026-12-15)
- T-Mobile — AI Engineering Intern, IntentCX AI Agents Team (ask; first seen 2026-12-15)
- Salesforce — AI Builder Intern (ask; first seen 2026-12-15)
- KLA — Software Engineer Intern - Tooling Analytics & Automation (ask; first seen 2026-12-15)
- Skydio — Wireless Software Engineer Intern (ask; first seen 2026-12-15)
- Workday — Data Scientist Intern (ask; first seen 2026-12-15)
- Snap — Software Engineer Intern - Summer 2027 (ask; first seen 2026-12-15)
- Snap — Machine Learning Engineer Intern (ask; first seen 2026-12-15)
- Motorola Solutions — Cyber Security Intern (ask; first seen 2026-12-15)
- General Dynamics — Cloud Services Intern (ask; first seen 2026-12-15)
- CarMax — Software Engineering Intern, HR Platform (ask; first seen 2026-12-15)
- Snap — Machine Learning Engineer Intern - Summer 2027 (ask; first seen 2026-12-15)
- Genentech — Computational Sciences Intern - Center of Excellence (ask; first seen 2026-12-16)
- Genentech — 2027 Summer Intern - Agentic AI for Drug Discovery (ask; first seen 2026-12-16)
- M&T Bank — Corporate Summer Internship Program - Mortgage Servicing Analytics Intern (ask; first seen 2026-12-16)
- CACI — Software Development Engineer Intern (ask; first seen 2026-12-16)
- Motorola Solutions — Software Developer Intern (ask; first seen 2026-12-16)
- GE — Product Management Leadership Program Intern (ask; first seen 2026-12-16)
- Samsung — Product Management Intern (ask; first seen 2026-12-16)
- CACI — Application Developer Intern (ask; first seen 2026-12-16)
- Tesla — Software Engineer Intern - SI Infrastructure (ask; first seen 2026-12-16)
- Oscar Health — Technical Product Manager Intern (ask; first seen 2026-12-16)
- ASML — Diagnostics and Data Intelligence Intern - Diagnostics and Data Intelligence (ask; first seen 2026-12-16)
- GEICO — Software and AI Intern (ask; first seen 2026-12-16)
- Lucid Motors — IT Applications Engineering Intern (ask; first seen 2026-12-16)
- Anduril — 2027 Program Manager Intern (ask; first seen 2026-12-16)
- Keysight — Application Engineer Intern (ask; first seen 2026-12-16)
- TikTok — Software Engineer Intern - Video-on-Demand Algorithm (ask; first seen 2026-12-16)
- M&T Bank — Mortgage Servicing Analytics Intern (ask; first seen 2026-12-16)
- Johns Hopkins Applied Physics Laboratory — Neural Engineering Intern - Neural Engineering (ask; first seen 2026-12-17)
- T-Mobile — AI Engineering Intern (ask; first seen 2026-12-17)
- Schneider Electric — Software Engineer Intern (ask; first seen 2026-12-17)
- Planet — Machine Learning & AI Intern (ask; first seen 2026-12-17)
- Figure — Middleware Intern (ask; first seen 2026-12-17)
- Trimble — Software Product Manager Intern (ask; first seen 2026-12-17)
- ASML — Engineering Intern - Data Science & Computer Vision (ask; first seen 2026-12-17)
- ASML — E-Beam Inspection Algorithm Intern (ask; first seen 2026-12-17)
- Tesla — Software Engineer Intern - Service Engineering Toolbox Team (ask; first seen 2026-12-17)
- Tesla — Machine Learning Software Engineer Intern - Information Security (ask; first seen 2026-12-17)
- Applied Materials — AI/Machine Learning Engineering Intern (ask; first seen 2026-12-17)
- Rivian — Software Engineer Intern - Vehicle Controls (ask; first seen 2026-12-17)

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

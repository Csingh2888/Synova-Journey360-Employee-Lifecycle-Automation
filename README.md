![Header](https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,100:0891B2&height=220&section=header&text=Journey360&fontSize=55&fontColor=FFFFFF&desc=Team%20Synova%20%7C%20GenAI%20Hackathon&descSize=20&descAlignY=65)

<h2 align="center">
Employee Lifecycle Workflows & HR Insights
</h2>

<p align="center">
Connecting People, Processes, Data and AI
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Team-Synova-0891B2?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Project-GenAI_Hackathon-794BC4?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Category-HR_Automation-217346?style=for-the-badge"/>
</p>

<p align="center">
  <a href="https://lovable.dev/preview/5TqpUmPABhtbcsymdXymkf9v157dIQiG">
    <img src="https://img.shields.io/badge/View_Dashboard-FF4785?style=for-the-badge"/>
  </a>
  <a href="https://drive.google.com/drive/folders/1GxORLPGFlKiVnKq8GZnkY5HmB0ycd3Z0">
    <img src="https://img.shields.io/badge/View_My_Workflows-EA4B71?style=for-the-badge&logo=n8n&logoColor=white"/>
  </a>
  <a href="https://docs.google.com/spreadsheets/d/1L6Q-QWCFhgtn_BgKGSOecCiXQlM1ZEe7oc40Z4fBKTg/edit?gid=2135831869#gid=2135831869">
    <img src="https://img.shields.io/badge/View_Dataset-34A853?style=for-the-badge&logo=googlesheets&logoColor=white"/>
  </a>
</p>

---

## 📌 Project Overview

Journey360 is a GenAI hackathon prototype developed by Team Synova to connect employee lifecycle workflows and consolidate findings for HR and manager review. It uses synthetic employee records, n8n automation, Google Sheets reporting and a Lovable dashboard connected to Supabase.

**My focus:** Career Growth, Exit–Thrive, six-module integration, consolidated reporting and dashboard development.

**AI recommends. HR and managers decide.**

---

## 👩‍💻 My Role in Journey360

**Contributor:** Chetana Singh | **Team:** Synova

| Deliverable | My contribution |
|---|---|
| Career Growth | Mentorship, career discussions and succession follow-up |
| Exit–Thrive | Offboarding status checks and pending activities |
| Combined Hero | Integration of six workflow modules |
| Email reporting | Consolidated findings for review |
| Google Sheets | Output master sheet and employee-level findings |
| Supabase | Consolidated reporting data storage |
| Lovable | HR dashboard interface |

---

## 🎯 Business Problem

HR teams must coordinate employee activities across multiple records, departments and stakeholders. Fragmented data, manual tracking and inconsistent handoffs make pending activities difficult to identify and reporting time-consuming.

---

## 💡 Proposed Solution

Journey360 combines record matching, rules-based automation and AI-assisted summaries where configured. It consolidates workflow findings into structured reports and dashboard views for HR and manager review.

---

## 🔄 Employee Lifecycle Coverage

| Stage | Business Focus |
|---|---|
| Recruitment | Candidate-to-employee handover |
| Onboarding | Joining checklist and probation activities |
| Learning & Development | Training progress and learning follow-up |
| Performance Appraisal | Performance reviews and AI-assisted summaries |
| Employee Engagement | Engagement information and follow-up |
| Growth | Mentorship, career development and succession planning |
| Exit–Thrive | Employee offboarding and exit activities |

---

## 🚀 My Individual Contributions

### 1. 🌱 Career Growth Workflow

**Objective**

Identify employee growth and development activities that require HR or manager attention.

**Key Features**

- Identification of mentorship requirements
- Tracking pending career development discussions
- Succession-planning follow-up
- Structured employee-level findings
- Reporting of growth-related activities

**Business Value**

Supports HR teams and managers in identifying employee development conversations and actions requiring follow-up.

![Career Growth Workflow](screenshots/career-growth-workflow.png)

[View Career Growth Workflow Files](https://drive.google.com/drive/folders/1GxORLPGFlKiVnKq8GZnkY5HmB0ycd3Z0)

---

### 2. 🚪 Exit–Thrive Workflow

**Objective**

Improve visibility into pending employee offboarding activities and support timely follow-up.

**Key Features**

- Knowledge transfer tracking
- Asset return monitoring
- Access revocation tracking
- Settlement activity monitoring
- Identification of Open and On Hold cases
- Identification of overdue and upcoming exits
- Flagging missing task statuses for verification
- Preparation of structured follow-up findings
- Gmail draft creation for review

**Business Logic**

- Review Open and On Hold cases.
- Exclude closed cases from the follow-up list.
- Separate overdue cases from today's and upcoming exits.
- Flag missing information instead of assuming activities are complete.

**Business Value**

Provides HR teams with a clearer view of pending offboarding responsibilities and supports coordination across departments.

![Exit–Thrive Workflow](screenshots/exit-thrive-workflow.png)

[View Exit–Thrive Workflow Files](https://drive.google.com/drive/folders/1GxORLPGFlKiVnKq8GZnkY5HmB0ycd3Z0)

---

### 3. 🔗 Combined Hero Workflow

**Objective**

Connect six employee lifecycle workflow modules and consolidate their findings into a centralized reporting system.

**Key Contributions**

- Integration of individual n8n workflow modules
- Common Run ID implementation
- Report date standardization
- Employee ID mapping
- Workflow-wise findings consolidation
- Email reporting
- Google Sheets Output master sheet
- Supabase data storage
- Lovable dashboard integration

**Integration Logic**

| Component | Purpose |
|---|---|
| Common Run ID | Identifies results belonging to the same execution |
| Report Date | Maintains reporting date consistency |
| Employee ID | Connects employee-level findings where applicable |
| Workflow Name | Identifies the originating module |
| Workflow Findings | Preserves individual module results |
| Consolidated Output | Makes combined findings available for review |

**Business Value**

Provides centralized visibility into employee lifecycle findings while preserving the individual requirements of each workflow.

![Combined Hero Workflow](screenshots/combined-hero-workflow.png)

[View Combined Hero Workflow Files](https://drive.google.com/drive/folders/1GxORLPGFlKiVnKq8GZnkY5HmB0ycd3Z0)

---

### 4. 📊 Consolidated Reporting & Dashboard

Developed reporting outputs and a dashboard interface to present combined employee lifecycle findings.

#### Google Sheets Output Master Sheet

Provides a structured view of combined workflow findings.

[View Output Master Sheet](https://docs.google.com/spreadsheets/d/1L6Q-QWCFhgtn_BgKGSOecCiXQlM1ZEe7oc40Z4fBKTg/edit?gid=1178429376#gid=1178429376)

#### Email Reporting

Presents consolidated findings and pending activities for HR and manager review.

#### Supabase Integration

Stores consolidated reporting data used by the connected dashboard.

Database access is restricted to authorised project members.

#### Lovable HR Dashboard

The dashboard presents employee lifecycle information across seven stages.

**Dashboard Features**

- Employee information overview
- Employee lifecycle stage visibility
- Engagement insights
- High-risk cases
- Milestone progress
- Consolidated workflow findings

![Journey360 HR Dashboard](screenshots/journey360-dashboard.png)

[Open Journey360 Dashboard Preview](https://lovable.dev/preview/5TqpUmPABhtbcsymdXymkf9v157dIQiG)

---

## 🏗️ High-Level Workflow Architecture

```mermaid
flowchart TD
    A[Google Sheets Employee Dataset] --> B[Individual n8n Workflows]
    B --> C[Workflow Findings]
    C --> D[Combined Hero Workflow]
    D --> E[Data Standardization and Employee Mapping]
    E --> F[Consolidated Reporting]
    F --> G[Email Report]
    F --> H[Google Sheets Output Master]
    F --> I[Supabase Storage]
    I --> J[Lovable Dashboard]
    G --> K[HR and Manager Review]
    H --> K
    J --> K
```

The project covers seven lifecycle stages, while the Combined Hero integrates six modules. This diagram is a conceptual reporting flow, not an exact execution sequence. Refer to the final workflow exports for module boundaries and execution order.

---

## 📂 Project Resources & Links

### Employee Dataset

The prototype uses synthetic employee information.

![Employee Lifecycle Dataset](screenshots/employee-lifecycle-dataset.png)

| Resource | Access |
|---|---|
| Original synthetic dataset | [View dataset](https://docs.google.com/spreadsheets/d/1L6Q-QWCFhgtn_BgKGSOecCiXQlM1ZEe7oc40Z4fBKTg/edit?gid=2135831869#gid=2135831869) |
| Growth, Exit–Thrive and Combined Hero | [Original workflow files](https://drive.google.com/drive/folders/1GxORLPGFlKiVnKq8GZnkY5HmB0ycd3Z0) |
| Output Master Sheet | [View report](https://docs.google.com/spreadsheets/d/1L6Q-QWCFhgtn_BgKGSOecCiXQlM1ZEe7oc40Z4fBKTg/edit?gid=1178429376#gid=1178429376) |
| Lovable HR Dashboard | [Open preview](https://lovable.dev/preview/5TqpUmPABhtbcsymdXymkf9v157dIQiG) |
| Supabase | Restricted to authorised project members |

### Repository navigation

- `screenshots/` — dataset, workflow and dashboard images.
- `workflows/` — intended location for reviewed n8n exports and import instructions, if published.
- `README.md` — project documentation.

The original team project website was created using Google Stitch and Google AI Studio. Its URL and the original team GitHub repository URL are not yet supplied.

External resources may require team permission.

---

## 👥 Team Synova — Contributions & Workflow Links

Journey360 was developed collaboratively by six team members.

| Team Member | Delivered Responsibility | Project Resources |
|---|---|---|
| Anitha Karanth | Recruitment Workflow | [View Workflow](https://drive.google.com/file/d/1VEvDV3UqIHznNU34le0lYsx5sX9quaOs/view?usp=sharing) |
| Anjali Yadavalli | Onboarding Workflow and Project Website | [View Workflow](https://drive.google.com/drive/folders/1dtQDOkLhiDARMzseikoEusLy3wkuMADf) |
| Mohini Tandel | Learning & Development Workflow and Learning Module Report | [View Workflow](https://drive.google.com/drive/folders/1isOckWPaMucLkrpDBKw-iOb9PBw0AXP9) |
| Aishwarya Sivan | Team Captain and Performance Appraisal Workflow | [View Workflow](https://drive.google.com/drive/folders/1KdBnWT_sObQVkJ12uMFDVKyWw_6UUFsr) |
| Dr. Mrudul Wader | Employee Engagement Workflow | [View Workflow](https://drive.google.com/drive/folders/1_Aj1ZBEV7pvJl-PSAFbYls0GECvqIcFa) |
| Chetana Singh | Growth, Exit–Thrive, Combined Hero Workflow, Reporting, Supabase and Lovable Dashboard | [View Workflows](https://drive.google.com/drive/folders/1GxORLPGFlKiVnKq8GZnkY5HmB0ycd3Z0) |

Responsibility mapping is based on the team's Journey360 KRA presentation.

This personal portfolio repository highlights my individual contributions while acknowledging the collective efforts of Team Synova.

---

## 🛠️ Tools & Technologies

### Workflow Automation & Data Processing

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)

### Database & Dashboard

![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Lovable](https://img.shields.io/badge/Lovable-FF4785?style=for-the-badge)

### Generative AI & Project Website

![GenAI](https://img.shields.io/badge/Generative_AI-794BC4?style=for-the-badge)
![Google Stitch](https://img.shields.io/badge/Google_Stitch-4285F4?style=for-the-badge)
![Google AI Studio](https://img.shields.io/badge/Google_AI_Studio-4285F4?style=for-the-badge&logo=google&logoColor=white)

### Project Technology Usage

| Technology | Project Use |
|---|---|
| n8n | Individual workflow automation and combined orchestration |
| Google Sheets | Employee records and consolidated reporting |
| JavaScript | Data checks, status processing and summary preparation |
| Gmail | Email-based reporting and draft creation |
| Supabase | Consolidated reporting data storage |
| Lovable | HR dashboard interface |
| Google Stitch | Team project website design |
| Google AI Studio | Team project website creation |
| Generative AI | AI-assisted summaries where configured |

The team also listed ChatGPT, Claude, Gemini, Groq, Vercel and Gamma in its broader toolkit; this does not imply that every tool is used in every workflow.

---

## 🤖 GenAI & Rules-Based Automation

Journey360 combines automation, explicit business rules, record matching and AI-assisted summaries.

- Rules-based checks identify pending activities.
- Employee identifiers connect records across workflows.
- Generative AI supports interpretation and summaries where configured.
- Missing data is flagged for verification.
- HR and managers retain responsibility for employee-related decisions.

AI-generated findings do not independently approve or execute employee-related actions.

---

## 📊 Expected Business Benefits

| Business Area | Intended Benefit |
|---|---|
| Operational Efficiency | Reduced manual tracking and reporting effort |
| Employee Lifecycle Visibility | Centralized access to workflow findings |
| HR Reporting | Consistent and structured consolidated reporting |
| Employee Development | Improved visibility into growth follow-up |
| Offboarding | Better tracking of pending exit activities |
| Decision Support | Actionable findings for HR and managers |
| Data Integration | Connected employee records and workflow outputs |

These benefits represent the intended value of the hackathon prototype, not measured production outcomes.

---

## 🧪 Validation Examples

| Workflow | Validation Scenario |
|---|---|
| Growth | Identify mentorship, career discussion and succession follow-up |
| Exit–Thrive | Identify pending tasks and exclude closed cases |
| Missing Data | Flag unknown task statuses for verification |
| Date-Based Reporting | Separate overdue, current and upcoming exits |
| Combined Hero | Verify consistent Run ID and report date |
| Reporting | Preserve employee-level and workflow-wise findings |
| Dashboard | Compare displayed findings with consolidated outputs |

These are demonstration checks rather than formal production testing results.

---

## 📚 Business Analyst Skills & Key Learnings

| Competency | Project application |
|---|---|
| Business process analysis | Identifying growth and offboarding follow-up requirements |
| Business rules | Defining status checks, date-based categories and missing-data handling |
| Data integration | Matching employee IDs and consolidating module outputs |
| Process automation | Building and integrating n8n workflows |
| Reporting and visualization | Preparing email, Google Sheets and Lovable dashboard outputs |
| Data quality and validation | Checking reporting consistency and preserving unknown statuses |
| Collaboration | Coordinating module outputs across Team Synova |

The project strengthened my practical understanding of translating business requirements into automation, JavaScript-based data processing, Supabase integration and AI-assisted business operations.

---

## ⚙️ Running the Prototype

If the required exports, application access and schema are available, use these steps to configure a test instance:

1. Access the synthetic employee lifecycle dataset.
2. Download the relevant n8n workflow exports.
3. Import individual and combined workflows into n8n.
4. Configure your own credentials and Google Sheets references.
5. Configure module connections and field mappings.
6. Create the required Supabase tables and access policies.
7. Connect the Lovable application to the intended Supabase project.
8. Test individual modules before running the Combined Hero Workflow.
9. Verify Run ID, report date and workflow-wise findings.
10. Compare email, Google Sheets and dashboard outputs.
11. Review draft emails before enabling sending operations.

Complete reproduction requires the matching workflow exports, application access, database schema and configuration instructions.

---

## 🔒 Data Privacy & Project Limitations

- Journey360 is a hackathon prototype using synthetic employee data.
- No production accuracy or realised cost savings are claimed.
- AI-assisted findings require human review.
- Credentials, API keys and private database access must not be published.
- Linked project resources may require permission from Team Synova.
- Production implementation would require additional privacy, security, integration and reliability testing.

---

## 🌐 Connect With Me

<p align="center">
  <a href="https://www.linkedin.com/in/chetana-singh-520b1058">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  <a href="https://github.com/Csingh2888">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
  <a href="https://github.com/Csingh2888/Business-Analyst-portfolio">
    <img src="https://img.shields.io/badge/My_Portfolio-0891B2?style=for-the-badge"/>
  </a>
</p>

---

<p align="center">
  <b>Journey360 | Team Synova</b>
</p>

<p align="center">
  <i>Transforming Employee Lifecycle Management through Automation, Analytics and AI.</i>
</p>

<p align="center">
  <b>AI recommends. HR and managers decide.</b>
</p>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,100:0891B2&height=100&section=footer)

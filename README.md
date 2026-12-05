<!-- ===================================================== -->
<!--                  PROFILE BANNER                       -->
<!-- ===================================================== -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&color=EF93C4&height=200&section=header&text=PRABAGAR%20C&fontSize=55&fontColor=ffffff&animation=fadeIn&fontAlignY=35"/>
  <source media="(prefers-color-scheme: light)" srcset="https://capsule-render.vercel.app/api?type=waving&color=F8BBD0&height=200&section=header&text=PRABAGAR%20C&fontSize=55&fontColor=ffffff&animation=fadeIn&fontAlignY=35"/>
  <img alt="Profile Banner" src="https://capsule-render.vercel.app/api?type=waving&color=EF93C4&height=200&section=header&text=PRABAGAR%20C&fontSize=55&fontColor=ffffff&animation=fadeIn&fontAlignY=35"/>
</picture>

<div align="center">

# Hey there, I'm PRABAGAR C 

###  Aspiring Software Developer | Java Developer | Web Developer

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=1000&color=EF93C4&center=true&vCenter=true&width=600&lines=Passionate+Software+Developer;Java+%26+Web+Development+Enthusiast;Building+Projects+and+Learning+Every+Day;Turning+Ideas+Into+Reality!" alt="Typing SVG" />

<br/>

<a href="https://github.com/PRABAGAR-rgb">
  <img src="https://img.shields.io/github/followers/PRABAGAR-rgb?label=Followers&style=for-the-badge&color=EF93C4&labelColor=1a1b27" />
</a>
<a href="https://github.com/PRABAGAR-rgb?tab=repositories">
  <img src="https://img.shields.io/github/stars/PRABAGAR-rgb?label=Stars&style=for-the-badge&color=F8BBD0&labelColor=1a1b27" />
</a>
<img src="https://komarev.com/ghpvc/?username=PRABAGAR-rgb&label=Profile%20Views&color=FF69B4&style=for-the-badge" />

<br/><br/>

---

## 💫 About Me

<table>
<tr>
<td width="65%" valign="middle">

### 👨‍💻 Who Am I?

-  I'm **PRABAGAR C**, an aspiring Software Developer.
-  Passionate about Java Development and Web Technologies.
-  Currently improving my programming and problem-solving skills.
-  Interested in building real-world software applications.
-  Exploring new technologies and development tools.
-  Goal: Become a skilled Full Stack Developer.
-  Fun fact: I believe consistency is the key to success!

### 💡 My Philosophy

> "Great things are done by a series of small things brought together."

</td>
<td width="35%" align="center" valign="middle">

<img src="https://media.giphy.com/media/qgQUggAC3Pfv687qPC/giphy.gif" width="100%" alt="Coding Animation"/>

</td>
</tr>
</table>

---

## 🛠️ Tech Stack & Tools

### 💻 Programming Languages

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,c,cpp,js" />
</p>

### 🌐 Web Development

<p align="center">
  <img src="https://skillicons.dev/icons?i=html,css,js,react,nodejs,express" />
</p>

### 🗄️ Database & Backend

<p align="center">
  <img src="https://skillicons.dev/icons?i=mysql,mongodb,spring,hibernate" />
</p>

### ⚙️ Tools & Platforms

<p align="center">
  <img src="https://skillicons.dev/icons?i=git,github,vscode,eclipse,idea,postman,maven" />
</p>

---

## 📊 GitHub Analytics

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=PRABAGAR-rgb&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=A78BFA&icon_color=8B5CF6&text_color=c9d1d9" width="49%"/>
<img src="https://github-readme-streak-stats.herokuapp.com/?user=PRABAGAR-rgb&theme=tokyonight&hide_border=true&background=0d1117&ring=8B5CF6&fire=A78BFA&currStreakLabel=A78BFA" width="49%"/>

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=PRABAGAR-rgb&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=A78BFA&text_color=c9d1d9" width="49%"/>

</div>

---

<!--
=========================================================
GITHUB ACTION: CONTRIBUTION SNAKE SETUP
=========================================================

1. Create a folder named .github/workflows
2. Create a file named snake.yml
3. Add the following GitHub Action workflow.
4. Enable GitHub Actions in repository settings.
5. Run the workflow to generate the snake animation.

FILE: .github/workflows/snake.yml

name: Generate Contribution Snake

on:
  schedule:
    - cron: "0 */12 * * *"
  workflow_dispatch:

permissions:
  contents: write

jobs:
  generate:
    runs-on: ubuntu-latest

    steps:
      - name: Generate Snake
        uses: Platane/snk@v3
        with:
          github_user_name: PRABAGAR-rgb
          outputs: |
            dist/github-contribution-grid-snake.svg
            dist/github-contribution-grid-snake-dark.svg?palette=github-dark

      - name: Push Snake to Output Branch
        uses: crazy-max/ghaction-github-pages@v3.1.0
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

=========================================================
-->

---

## 🚀 Featured Projects

## 🚀 Featured Projects

<details>
<summary><b>🔹 Reactive IoT Platform – Real-Time Telemetry Monitoring & Processing System</b></summary>

<br/>

A scalable IoT platform designed to onboard connected devices, process real-time telemetry, monitor device health, and generate alerts using an event-driven architecture.

| Attribute | Details |
|---|---|
| **Backend** | Golang |
| **Frontend** | React, TypeScript, RxJS, Vite |
| **Database** | PostgreSQL |
| **Messaging** | Apache Kafka, MQTT |
| **Caching** | Redis |
| **Cloud** | AWS IoT Core, Cognito, API Gateway, S3 |
| **Infrastructure** | Docker, Terraform |
| **Focus** | Real-Time Processing, Device Security, Distributed Systems |

**Key Implementations**

- Developed a Go-based reactive processing engine using goroutines, channels, and worker pools.
- Implemented Filter → Transform → Aggregate → Alert telemetry processing.
- Integrated ESP32 devices with AWS IoT Core using MQTT.
- Worked on PKI-based device certificate management and secure device onboarding.
- Implemented AWS Device Shadow-based telemetry control.
- Integrated Kafka for event-driven processing.
- Implemented Amazon Cognito authentication and JWT-based authorization.
- Designed AWS API Gateway HTTP API v2 integration.
- Worked on Terraform-based AWS infrastructure automation.

**Focus:** Real-Time IoT, Cloud Architecture, Device Security, Event-Driven Systems.

</details>

<details>
<summary><b>🔹 TARA Tool – Automotive Threat Analysis and Risk Assessment</b></summary>

<br/>

An automotive cybersecurity assessment platform designed to support Threat Analysis and Risk Assessment workflows and help manage vehicle cybersecurity risks.

| Attribute | Details |
|---|---|
| **Frontend** | React, TypeScript |
| **Backend** | Java, Spring Boot |
| **Database** | PostgreSQL |
| **Architecture** | Full Stack Web Application |
| **Future Scope** | AI-Assisted Threat Analysis |
| **Focus** | Automotive Cybersecurity and Risk Assessment |

**Key Functional Areas**

- Project and vehicle asset management.
- Threat identification and damage scenario analysis.
- Attack path and attack feasibility assessment.
- Risk evaluation and risk treatment.
- Security goals and cybersecurity requirements.
- Assessment workflows and traceability.
- Future AI integration for intelligent cybersecurity analysis.

**Focus:** Automotive Cybersecurity, TARA Workflows, Enterprise Application Development.

</details>

<details>
<summary><b>🔹 IAST Quality Management Portal</b></summary>

<br/>

An enterprise web application designed to manage quality-related documents, templates, lessons learned, assessment checklists, and website analytics.

| Attribute | Details |
|---|---|
| **Backend** | Java 21, Spring Boot 3.5 |
| **Frontend** | Thymeleaf, HTML, CSS, JavaScript |
| **Database** | MySQL 8 |
| **Architecture** | MVC Web Application |
| **Storage** | MySQL LONGBLOB |
| **Focus** | Enterprise Application and Document Management |

**Key Implementations**

- Developed public and administrative portal functionality.
- Implemented Document Management System.
- Migrated filesystem-based document storage to MySQL LONGBLOB.
- Developed template and lessons-learned management.
- Implemented assessment checklist functionality.
- Worked on website analytics and application security.

**Focus:** Java Enterprise Development, Document Management, Backend Engineering.

</details>

<details>
<summary><b>🔹 SafeGuard AI – PPE Compliance Monitoring System</b></summary>

<br/>

An AI-powered machine vision platform designed to monitor workplace Personal Protective Equipment compliance.

| Attribute | Details |
|---|---|
| **Backend** | Node.js, Express.js |
| **Database** | PostgreSQL |
| **ORM** | Prisma |
| **Communication** | Socket.IO |
| **Visualization** | Chart.js |
| **Focus** | AI-Based Detection and Real-Time Monitoring |

**Key Implementations**

- Developed backend services for PPE compliance management.
- Integrated PostgreSQL using Prisma ORM.
- Implemented real-time communication using Socket.IO.
- Designed compliance dashboards and monitoring visualizations.
- Worked on application integration and data processing.

**Focus:** AI-Based Monitoring, Real-Time Communication, Workplace Safety.

</details>

<details>
<summary><b>🔹 Hostel Outpass Management System</b></summary>

<br/>



<p align="center">

<a href="https://github.com/PRABAGAR-rgb">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=PRABAGAR-rgb&repo=PROJECT_1&theme=omni&hide_border=true&bg_color=1a1b27&title_color=EF93C4"/>
</a>

<a href="https://github.com/PRABAGAR-rgb">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=PRABAGAR-rgb&repo=PROJECT_2&theme=omni&hide_border=true&bg_color=1a1b27&title_color=EF93C4"/>
</a>

</p>

---
## 💼 Experience

**Java Intern** · LIVEWIRE salem  
`Feb 2025 — Aug 2025`

  - Built a strong foundation in Core Java: OOP (inheritance, polymorphism, encapsulation, abstraction),
 collections, exception handling, multithreading, and file I/O.
  -  Developed console-based and database-driven applications using Java and JDBC with SQL.
  -  Practiced writing clean, reusable code and debugging programs to solve real-world problems.

`React.js` `Node.js` `SQL` `JDBC` `Git` `GitHub`

<br/>

**Java Web Developer** · Odugaa Tech  
`Mar 2025 — Apr 2025`

 - Engaged in learning Java programming fundamentals and Object-Oriented Programming principles.  
 - Developed a strong foundation in exception handling and problem-solving techniques.

`Java` `MySQL` `Git` `GitHub`

---
## 📜 Certifications

- **Foundations of Cybersecurity** — Coursera (2026)
- **Cloud Computing** — Microsoft (2026)
- **Foundations for Understanding AL** — IBM SkillsBuild (2026)
- **Course on Java** — LIVEWIRE salem (2025) · Credential ID: `CO250222Z447301`

---



## 🌐 Connect With Me

<p align="center">

<a href="https://www.linkedin.com/in/prabagar-c-8ab9a12a2/">
  <img src="https://img.shields.io/badge/LinkedIn-Connect-EF93C4?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>

<a href="https://www.instagram.com/xx_.mr_smoker._xx/">
  <img src="https://img.shields.io/badge/Instagram-Follow-EF93C4?style=for-the-badge&logo=instagram&logoColor=white"/>
</a>

<a href="mailto:prabha2004prabha@gmail.com">
  <img src="https://img.shields.io/badge/Email-Contact-F8BBD0?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>

</p>

---

## 📈 Contribution Activity

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=PRABAGAR-rgb&bg_color=1a1b27&color=F8BBD0&line=FF69B4&point=EF93C4&area=true&hide_border=true" width="100%" alt="Contribution Activity Graph"/>
</p>

---

## 🐍 Contribution Snake

<p align="center">
  <img src="https://raw.githubusercontent.com/PRABAGAR-rgb/PRABAGAR-rgb/output/github-contribution-grid-snake-dark.svg" alt="Contribution Snake Animation"/>
</p>

## 💭 Developer Quote

<p align="center">
  <img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=omni" alt="Random Developer Quote"/>
</p>

---

<div align="center">

###  Thanks for Visiting My Profile!

**If you like my work, consider giving my repositories a ⭐**

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&duration=3000&pause=1000&color=FF69B4&center=true&vCenter=true&width=500&lines=Keep+Learning+%F0%9F%93%9A;Keep+Building+%F0%9F%9A%80;Keep+Growing+%F0%9F%92%97" alt="Footer Typing Animation"/>

</div>

<!-- ===================================================== -->
<!--                     FOOTER                            -->
<!-- ===================================================== -->

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=120&section=footer&animation=fadeIn" width="100%" />

<p align="center">
 
</p>

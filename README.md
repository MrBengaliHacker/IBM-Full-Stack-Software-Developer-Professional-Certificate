<div align="center">

# IBM Full Stack Software Developer Professional Certificate

**Course Notes, Cheatsheets, Hands-On Labs & Capstone Projects**

[![IBM](https://img.shields.io/badge/IBM-Professional%20Certificate-0F62FE?style=flat-square&logo=ibm&logoColor=white)](https://www.coursera.org/professional-certificates/ibm-full-stack-cloud-developer)
[![Coursera](https://img.shields.io/badge/Coursera-15--Course%20Specialization-7A3FF2?style=flat-square&logo=coursera&logoColor=white)](https://www.coursera.org/professional-certificates/ibm-full-stack-cloud-developer)
[![Progress](https://img.shields.io/badge/Progress-Course%205%20%2F%2015%20(In%20Progress)-D97706?style=flat-square)](#-curriculum--progress-tracker)
[![License](https://img.shields.io/badge/License-MIT-475569?style=flat-square)](#-license)

[Overview](#-overview) •
[Curriculum & Progress](#-curriculum--progress-tracker) •
[Featured Projects & Labs](#-featured-projects--labs) •
[Tech Stack](#-technology-stack) •
[Repository Architecture](#-repository-architecture) •
[Author](#-author) •
[License](#-license)

</div>

---

## 📌 Overview

This repository serves as a structured engineering knowledge base and project archive for the **15-course IBM Full Stack Software Developer Professional Certificate**.

Rather than storing raw code dumps, every module is systematically documented with:
* **Conceptual & Architectural Notes:** Deep dives into SDLC methodologies, distributed cloud models, DOM internals, Git workflows, and component lifecycles.
* **Quick-Reference Cheatsheets & Glossaries:** Condensed syntax references and domain terminology for rapid revision.
* **Hands-On Labs & Capstone Builds:** Complete, runnable implementations spanning front-end interfaces, back-end APIs, containerized microservices, and cloud deployments.

---

## 📊 Curriculum & Progress Tracker

| # | Course | Status | Core Engineering Topics | Directory |
| :-: | :--- | :---: | :--- | :--- |
| **01** | **Introduction to Software Engineering** | ✅ Completed | SDLC phases, Agile/Scrum, software architecture patterns, deployment topologies | [`01_Introduction to Software Engineering`](./01_Introduction%20to%20Software%20Engineering) |
| **02** | **Introduction to Cloud Computing** | ✅ Completed | IaaS/PaaS/SaaS, hybrid & multi-cloud, CDNs, object/block storage, IAM & cloud security | [`02_Introduction to Cloud Computing`](./02_Introduction%20to%20Cloud%20Computing) |
| **03** | **Introduction to HTML, CSS, & JavaScript** | ✅ Completed | Semantic HTML5, responsive CSS3, Tailwind/Bootstrap, ES6 fundamentals, DOM APIs | [`03_Introduction to HTML, CSS, & JavaScript`](./03_Introduction%20to%20HTML,%20CSS,%20%26%20JavaScript) |
| **04** | **Getting Started with Git and GitHub** | ✅ Completed | Distributed version control, branching strategies, pull requests, CLI Git workflows | [`04_Getting Started with Git and GitHub`](./04_Getting%20Started%20with%20Git%20and%20GitHub) |
| **05** | **Developing Front-End Apps with React** | 🔄 In Progress | **Module 1 Complete:** JSX, Virtual DOM, ES6 modules, Class Components, State & Props | [`05_Developing Front-End Apps with React`](./05_Developing%20Front-End%20Apps%20with%20React) |
| **06** | **Developing Back-End Apps with Node.js and Express** | ⏳ Planned | Event-driven architecture, RESTful routing, middleware, JWT/session authentication | — |
| **07** | **Python for Data Science, AI & Development** | ⏳ Planned | Python data structures, OOP, REST API consumption, Pandas & NumPy | — |
| **08** | **Developing AI Applications with Python and Flask** | ⏳ Planned | Flask routing, Watson AI integration, unit testing, static code analysis & packaging | — |
| **09** | **Django Application Development with SQL and Databases** | ⏳ Planned | Relational modeling, Django ORM, MVT architecture, authentication & admin | — |
| **10** | **Introduction to Containers w/ Docker, Kubernetes & OpenShift** | ⏳ Planned | Multi-stage Dockerfiles, container orchestration, Pods, Deployments, OpenShift | — |
| **11** | **Application Development using Microservices and Serverless** | ⏳ Planned | Service decomposition, OpenAPI/Swagger, serverless functions, IBM Code Engine | — |
| **12** | **Full Stack Application Development Capstone Project** | ⏳ Planned | End-to-end full-stack architecture, CI/CD pipeline, and cloud deployment | — |
| **13** | **Full Stack Software Developer Assessment** | ⏳ Planned | Comprehensive technical verification across front-end, back-end, and cloud | — |
| **14** | **Generative AI: Elevate your Software Development Career** | ⏳ Planned | AI-assisted engineering workflows, automated test generation, architectural design | — |
| **15** | **Software Developer Career Guide and Interview Preparation** | ⏳ Planned | System design fundamentals, technical interview preparation, portfolio presentation | — |

---

## 🚀 Featured Projects & Labs

| Project / Lab | Course | Tech Stack | Description & Path |
| :--- | :---: | :--- | :--- |
| **Developer Portfolio (Single-Page Website)** | Course 03 | `HTML5` `CSS3` `JavaScript` | Responsive single-page portfolio featuring dynamic recommendation submission, skill cards, and smooth section navigation ([`View Code`](./03_Introduction%20to%20HTML,%20CSS,%20%26%20JavaScript/Module%2004%20-%20Final%20Project/singlepagewebsite)). |
| **Simple Interest Calculator** | Course 03 | `HTML5` `CSS3` `JavaScript` | Interactive financial calculator with real-time range slider synchronization, input validation, and dynamic interest projection ([`View Code`](./03_Introduction%20to%20HTML,%20CSS,%20%26%20JavaScript/Module%2004%20-%20Final%20Project/Simple-Interest-Calculator)). |
| **Unit Conversion & Responsive UI Labs** | Course 03 | `HTML5` `Tailwind` `Bootstrap` | Semantic HTML5 structural layouts and responsive multi-grid interfaces built with utility-first and component CSS frameworks ([`View Labs`](./03_Introduction%20to%20HTML,%20CSS,%20%26%20JavaScript/Module%2002%20-%20CSS%20Overview%20%26%20HTML5%20Elements)). |
| **DOM Manipulation & Form Validation Suite** | Course 03 | `JavaScript` `DOM API` | Client-side form validation, dynamic DOM node creation, and array method employee directory rendering ([`View Labs`](./03_Introduction%20to%20HTML,%20CSS,%20%26%20JavaScript/Module%2003%20-%20JavaScript%20Programming%20for%20Web%20Applications)). |
| **Content Rating React Component** | Course 05 | `React` `ES6+` `Vite` | Stateful React class component implementing event handlers and real-time like/dislike counter updates ([`View Lab`](./05_Developing%20Front-End%20Apps%20with%20React/Module%2001%20-%20Introduction%20to%20React%20and%20Class%20Components/02_Introduction%20to%20Class%20Components/Lab%20-%20Content%20Rating%20Application%20to%20Like%20or%20Dislike%20Content.md)). |

---

## 🛠️ Technology Stack

* **Front-End Engineering:** HTML5, CSS3, JavaScript (ES6+), React, Vite, Tailwind CSS, Bootstrap
* **Back-End & Databases *(Curriculum Scope)*:** Node.js, Express.js, Python, Flask, Django, SQL
* **Cloud, Containers & DevOps:** Cloud Architecture (IaaS / PaaS / SaaS), Docker, Kubernetes, OpenShift, Microservices, Serverless
* **Version Control & Tooling:** Git, GitHub, Linux CLI, VS Code, Chrome DevTools

---

## 🗂️ Repository Architecture

```text
IBM-Full-Stack-Software-Developer-Professional-Certificate/
├── 01_Introduction to Software Engineering/
│   ├── Module 01 - The Software Development Lifecycle/
│   ├── Module 02 - Introduction to Software Development/
│   ├── Module 03 - Basics of Programming/
│   ├── Module 04 - Software Architecture, Design, and Pattern/
│   ├── Module 05 - Job Opportunities and Skillsets in Software Engineering/
│   ├── Module 06 - Final Quiz and Final Project/
│   └── README.md
├── 02_Introduction to Cloud Computing/
│   ├── Module 01 - Overview of Cloud Computing/
│   ├── Module 02 - Cloud Computing Models/
│   ├── Module 03 - Components of Cloud Computing/
│   ├── Module 04 - Emergent Trends and Practices/
│   └── Module 05 - Cloud Security, Monitoring, Case Sudies, Jobs/
├── 03_Introduction to HTML, CSS, & JavaScript/
│   ├── Module 01 - HTML Overview/
│   ├── Module 02 - CSS Overview & HTML5 Elements/
│   ├── Module 03 - JavaScript Programming for Web Applications/
│   ├── Module 04 - Final Project/
│   └── images/
├── 04_Getting Started with Git and GitHub/
│   ├── Module 01 - Git and GitHub Fundamentals/
│   ├── Module 02 - Git Commands and Managing Github Projects/
│   ├── Images/
│   └── README.md
├── 05_Developing Front-End Apps with React/
│   ├── Module 01 - Introduction to React and Class Components/
│   └── images/
└── README.md
```

Each module directory follows a consistent documentation standard:
* `Notes.md` — Comprehensive lecture synthesis and architectural diagrams
* `Cheatsheet.md` & `Glossary.md` — Syntax quick-reference and key terminology
* `Practice Assignment.md` & `Graded Quiz.md` — Concept verification and assessment logs

---

## 👤 Author

**Ritam Mondal**  
*Computer Science & Engineering Student | Full-Stack Developer*

[![GitHub](https://img.shields.io/badge/GitHub-MrBengaliHacker-181717?style=flat-square&logo=github)](https://github.com/MrBengaliHacker)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ritam%20Mondal-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/ritam-mondal-677944322)

---

## 📄 License

This repository is maintained for educational reference and portfolio documentation under the [MIT License](https://opensource.org/licenses/MIT). If you find these notes or implementations helpful, consider giving the repository a ⭐!


<h1 align="center">Parv Gupta</h1>

<h3 align="center">
Applied AI & Software Engineering
</h3>

<p align="center">
Enterprise AI · Financial Intelligence · AI Agents · Backend Engineering
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-Engineering-264653?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Java-Backend-8B4513?style=flat-square&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/Generative_AI-LLMs-52796F?style=flat-square" />
  <img src="https://img.shields.io/badge/FastAPI-REST_APIs-2A9D8F?style=flat-square&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/SQL-Databases-475569?style=flat-square&logo=mysql&logoColor=white" />
</p>

<p align="center">
  <a href="mailto:parvgupta172005@gmail.com">Email</a>
  ·
  <a href="https://github.com/parvgupta1705">GitHub</a>
</p>

---

## About Me

I am a final-year Computer Science Engineering student specializing in Artificial Intelligence and Machine Learning (Honours) at Chandigarh University, graduating in 2027.

I build end-to-end AI applications and backend systems that address practical business problems, with a particular focus on enterprise operations, procurement compliance, financial risk intelligence and intelligent workflow automation.

My engineering interests lie at the intersection of artificial intelligence, software engineering, business process understanding and enterprise system integration.

I am particularly interested in developing AI-powered solutions that integrate with existing business systems, provide evidence-backed recommendations and support reliable decision-making.

**Current focus:**

- Enterprise AI engineering and AI agents
- Retrieval-Augmented Generation (RAG) and LLM applications
- Enterprise system integration and REST APIs
- Financial intelligence and procurement automation
- Data validation, AI evaluation and software testing
- End-to-end software development

---

## Selected Engineering Projects

| Project | Business Domain | Core Engineering |
| :--- | :--- | :--- |
| [ORBIT](https://github.com/parvgupta1705/Orbit) | Enterprise Operations | AI Agents, System Integration, Workflow Automation |
| [ProcureIQ](https://github.com/parvgupta1705/ProcureIQ) | Procurement & Finance | RAG, Compliance, Anomaly Detection |
| [Transaction Fraud Detection](https://github.com/parvgupta1705/Transaction_Fraud_Detection) | Financial Risk | Machine Learning, Fraud Analytics |
| LinkForge | Backend Engineering | Java, REST APIs, MySQL |
| EngineIQ | Predictive Intelligence | Machine Learning, Risk Classification |

---

## 01. ORBIT

### Enterprise AI Operations & Integration Platform

[![Source Code](https://img.shields.io/badge/Source_Code-GitHub-24292F?style=flat-square&logo=github)](https://github.com/parvgupta1705/Orbit)

**Business problem**

Enterprise operations teams often work across disconnected procurement, logistics and warehouse systems. Inconsistent records can cause delivery discrepancies, operational delays and manual reconciliation overhead.

**Engineering solution**

ORBIT is an enterprise AI portfolio application that combines system integration, deterministic validation, AI-assisted investigations and approval-based workflow automation.

### Key Capabilities

- Integrated simulated ERP and logistics systems using modular adapter contracts.
- Normalized purchase orders, warehouse receipts and shipment records into a consistent data model.
- Implemented deterministic discrepancy detection and business-rule validation.
- Developed bounded AI agents for investigating integration failures and operational exceptions.
- Integrated Gemini API with a deterministic fallback mechanism.
- Implemented human-in-the-loop approvals before executing simulated supplier communications.
- Added audit logs, correlation identifiers and workflow event tracking.
- Used Decimal arithmetic for precise currency normalization.
- Implemented failure handling, retry policies and duplicate record quarantine.
- Included backend API tests and browser smoke testing.

### Example Business Workflow

    Enterprise Data Sources
              |
              v
    Integration & Normalization
              |
              v
    Deterministic Validation
              |
              v
    AI-Assisted Investigation
              |
              v
    Human Approval
              |
              v
    Simulated Action & Audit Trail

**Technology Stack**

Python · FastAPI · Gemini API · React · TypeScript · SQLAlchemy · SQLite · Pydantic · Pytest · Playwright

**Project scope:** Portfolio MVP using synthetic enterprise data and simulated integrations. It is not a live customer deployment or production ERP implementation.

---

## 02. ProcureIQ

### Enterprise Procurement Compliance Copilot

[![Source Code](https://img.shields.io/badge/Source_Code-GitHub-24292F?style=flat-square&logo=github)](https://github.com/parvgupta1705/ProcureIQ)
[![Live Demo](https://img.shields.io/badge/Live_Demo-Visit-52796F?style=flat-square&logo=vercel)](https://procureiq-by-pg.vercel.app/)

**Business problem**

Procurement teams need to interpret internal purchasing policies, identify suspicious purchase orders and prioritize compliance risks across large volumes of financial records.

**Engineering solution**

ProcureIQ combines a Retrieval-Augmented Generation policy assistant with an unsupervised anomaly detection engine for enterprise Procure-to-Pay (P2P) workflows.

### Key Capabilities

- Implemented a policy question-answering system using Retrieval-Augmented Generation.
- Used clause-based document retrieval with TF-IDF similarity scoring.
- Integrated the Claude API for context-grounded response generation.
- Implemented citation validation to flag unsupported policy references.
- Developed an offline extractive fallback for unavailable LLM services.
- Built an Isolation Forest model for identifying anomalous purchase orders.
- Engineered domain-specific procurement features, including vendor concentration, purchase order splitting and price deviations.
- Incorporated three-way matching deviation features into compliance risk analysis.
- Provided explainable risk indicators linked to procurement policies.
- Included automated tests for core application functionality.

### Evaluation

| Evaluation Area | Reported Result |
| :--- | :--- |
| Procurement dataset | 1,000 synthetic records |
| Anomaly detection precision | 62% |
| Anomaly detection recall | 62% |
| Evaluation approach | Injected anomaly ground truth |

The evaluation demonstrates prototype performance on synthetic data rather than production procurement accuracy.

**Technology Stack**

Python · FastAPI · Claude API · RAG · TF-IDF · Isolation Forest · scikit-learn · Pandas · Streamlit · Pytest

---

## 03. Automated Transaction Fraud Detection

### Financial Risk Intelligence System

[![Source Code](https://img.shields.io/badge/Source_Code-GitHub-24292F?style=flat-square&logo=github)](https://github.com/parvgupta1705/Transaction_Fraud_Detection)
[![Live Demo](https://img.shields.io/badge/Live_Demo-Visit-52796F?style=flat-square&logo=vercel)](https://autotransactionfrauddetection.vercel.app/)

**Business problem**

Financial systems process large volumes of transactions, making manual identification of suspicious financial activity inefficient and difficult to scale.

**Engineering solution**

An applied machine learning application designed to identify potentially fraudulent transactions and present financial risk insights through an interactive interface.

### Key Capabilities

- Transaction data preprocessing and feature engineering.
- Supervised machine learning for fraud classification.
- Unsupervised anomaly detection using Isolation Forest.
- Financial transaction risk analysis.
- Integration of machine learning functionality with a web application.
- Interactive presentation of transaction-level risk information.

**Technology Stack**

Python · TensorFlow · scikit-learn · Isolation Forest · React · TypeScript · Docker

---

## 04. LinkForge

### Java Backend Engineering & Link Analytics Platform

**Business problem**

Digital campaigns and shared links require manageable URLs, reliable redirection and visibility into link engagement.

**Engineering solution**

A Java-based backend application for URL management, redirection and link analytics, designed to demonstrate API development, database integration and reliable software engineering.

### Key Capabilities

- REST API design and implementation using Java.
- URL creation and redirection workflows.
- Relational database integration using MySQL.
- Link engagement and analytics functionality.
- Backend validation and error handling.
- Automated testing and API verification.
- API documentation and local configuration management.

**Technology Stack**

Java · REST APIs · MySQL · Maven · SQL · Postman

---

## 05. EngineIQ

### Intelligent Engine Health & Risk Monitoring

**Business problem**

Raw vehicle diagnostic readings can be difficult to interpret without technical expertise, limiting their usefulness for preventive maintenance.

**Engineering solution**

A machine learning application that analyzes OBD-II vehicle diagnostic data to assess engine health and provide understandable risk insights.

### Key Capabilities

- Analysis of 13+ vehicle diagnostic parameters.
- Machine learning-based engine risk classification.
- Data preprocessing and predictive analysis.
- Flask-based application integration.
- MySQL database integration.
- Human-readable maintenance recommendations.

**Reported model accuracy:** 87.3%

**Technology Stack**

Python · Machine Learning · scikit-learn · Flask · MySQL · Pandas

---

## Technical Skills

| Domain | Technologies & Concepts |
| :--- | :--- |
| Programming Languages | Python, Java, C++, SQL |
| Generative AI | Large Language Models, RAG, Prompt Engineering, Context Grounding |
| AI Agents | Tool Execution, Bounded Agent Workflows, Human-in-the-Loop |
| LLM Integration | Gemini API, Claude API, Fallback Mechanisms |
| Machine Learning | Supervised Learning, Unsupervised Learning, Classification, Isolation Forest |
| ML Frameworks | TensorFlow, scikit-learn |
| Backend Engineering | FastAPI, Flask, REST APIs, Java Backend Development |
| Enterprise Integration | API Integration, System Adapters, Data Normalization, Workflow Automation |
| Databases | MySQL, SQLite, SQLAlchemy, Relational Database Design |
| Data Engineering | Pandas, NumPy, Feature Engineering, Data Validation |
| Frontend Development | React, TypeScript, HTML, CSS |
| Testing & Reliability | Pytest, Playwright, API Testing, Error Handling |
| Developer Tools | Git, GitHub, Docker, Maven, Postman |
| Computer Science | Data Structures, Algorithms, OOP, DBMS |

---

## Applied Engineering Capabilities

### Enterprise AI & Automation

- AI-assisted business process investigation.
- LLM integration with external tools and application services.
- Evidence-grounded AI responses.
- Retrieval and validation of domain-specific information.
- Approval-based workflow automation.

### Financial & Procurement Intelligence

- Procure-to-Pay workflow understanding.
- Purchase order compliance analysis.
- Procurement anomaly detection.
- Financial transaction risk classification.
- Cross-system operational reconciliation.
- Business-rule validation and explainable risk indicators.

### Software Engineering & Integration

- End-to-end application development.
- REST API development and integration.
- Modular backend architecture.
- Relational database management.
- Data ingestion and normalization.
- Integration failure handling and retry mechanisms.

### AI Reliability & Responsible Engineering

- Deterministic validation of business data.
- Citation grounding and unsupported-reference detection.
- Human oversight for consequential workflow actions.
- Fallback mechanisms for unavailable AI services.
- Automated software testing.
- Auditability and traceable application workflows.

---

## Engineering Approach

I approach software development by understanding the underlying business problem before selecting the technology.

My development process emphasizes:

1. Understanding the business workflow and identifying the problem.
2. Defining data requirements, system boundaries and expected outcomes.
3. Building a functional end-to-end solution.
4. Validating outputs using deterministic rules and appropriate evaluation metrics.
5. Handling failures, edge cases and unreliable external dependencies.
6. Testing and documenting the application.
7. Iterating based on observed limitations and feedback.

I am interested in building AI systems that are not only technically capable, but also understandable, testable and useful within real business workflows.

---

## Education

**Chandigarh University**

Bachelor of Engineering in Computer Science Engineering

Specialization: Artificial Intelligence & Machine Learning (Honours)

2023 – 2027 | CGPA: 7.8/10

### Relevant Coursework

- Data Structures and Algorithms
- Object-Oriented Programming
- Database Management Systems
- Artificial Intelligence
- Machine Learning
- Deep Learning
- Software Engineering

---

## Problem Solving & Achievements

- Solved 230+ algorithmic problems.
- LeetCode rating: 1683.
- Competitive programming and algorithmic problem-solving practice.
- Research publication on AI-based fake news and misinformation detection, ICDPN 2026.

---

## Certifications

- Microsoft Certified: Azure AI Fundamentals (AI-900)
- GitHub Foundations (GH-900)

---

## Professional Interests

- Applied AI Engineering
- Forward Deployed Engineering
- Enterprise AI Agents
- Financial Technology
- Intelligent Business Process Automation
- Backend Software Engineering
- Enterprise System Integration
- AI Evaluation and Reliability

---

## Connect

<p align="left">
  <a href="mailto:parvgupta172005@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact-D14836?style=flat-square&logo=gmail&logoColor=white" />
  </a>
  <a href="https://github.com/parvgupta1705">
    <img src="https://img.shields.io/badge/GitHub-Portfolio-24292F?style=flat-square&logo=github&logoColor=white" />
  </a>
</p>

<p align="center">
  <sub>Building reliable AI systems for practical business problems.</sub>
</p>

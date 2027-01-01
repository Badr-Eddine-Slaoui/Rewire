# 🚀 Rewire — Automated Grading System

## 🧠 Overview

**Rewire** is a proprietary automated grading platform prototype designed to support educators with structured, repeatable evaluation of project and algorithmic submissions. It combines a Laravel API, Nuxt interface, separate Go evaluation workers, and AI-assisted feedback. Human oversight remains important when interpreting grades.

It evaluates:

* Full project repositories (architecture + functionality)
* Algorithmic problem-solving skills
* Student progression based on defined skill levels

The platform integrates **DevOps, distributed systems, and AI-powered feedback**. This repository documents the implementation and intended infrastructure; operational reliability, grading fairness and isolation have not been independently validated.

---

## 🎯 Purpose

Traditional evaluation methods rely heavily on manual correction, which is:

* Time-consuming
* Subjective
* Not scalable

**Rewire** solves this by:

* Automating repository analysis
* Running test cases in isolated environments
* Generating structured feedback using AI
* Providing consistent, data-driven grading

---

## 🏗️ System Architecture

### ⚙️ Core Infrastructure

* **Backend**: Laravel (Octane + FrankenPHP)
* **Frontend**: Nuxt.js
* **Reverse Proxy**: Caddy
* **Database**: PostgreSQL (AWS RDS in the intended cloud architecture)
* **Event transport**: Redis Pub/Sub (AWS ElastiCache in the intended cloud architecture; not a durable queue)
* **Compute**: AWS EC2 instances (deployment target)
* **Containers**: Docker

---

### 🧩 Services

#### 1. Main Application Server

* Handles API requests
* Stores submissions
* Publishes jobs to Redis
* Sends emails & AI feedback

---

#### 2. Evaluation Workers (Go Services)

**Worker 1 — Repository Evaluation**

* Subscribes to submission events
* Clones student repository
* Spins Docker container (based on selected stack)
* Runs:

  * Architecture validation
  * Functional test cases
* Computes score (out of 10)
* Stores:

  * Missing files
  * Failed tests
  * Validation result

---

**Worker 2 — Problem Evaluation**

* Processes problem submissions
* Spins isolated containers per problem
* Executes problem test cases sequentially in the reviewed worker implementation
* Computes per-problem scores
* Stores failed test cases
* Cleans up containers after execution

*Note: The design of the problem evaluation workflow was inspired in part by concepts from the SudoCode platform developed by Houssam Mirrou.*

---

### 🤖 AI Feedback System

After evaluation:

* System aggregates:

  * Project results
  * Problem results
  * Failed test cases
  * Missing architecture elements
* Sends structured prompt to AI (Gemini API)
* Generates:

  * Motivation message
  * Weakness analysis
  * Improvement suggestions

---

## 👥 Roles & Responsibilities

### 🛠️ Admin

* Manages:

  * Academic structure (Years → Levels → Formations → Groups)
  * Users (Students / Teachers)
  * Skills & Levels
  * Sprints & Skill Mapping
  * Programming Languages (Docker Images)
  * Runners & Runner Versions
  * Tech Stacks

---

### 👨‍🏫 Teacher

* Creates:

  * Briefs (assignments)
  * Brief versions:

    * Architecture rules
    * Test configurations
  * Problems with test cases
* Links:

  * Skills → Required levels
  * Briefs → Sprints → Tech stacks

---

### 🎓 Student

* Receives assigned briefs
* Submits project repository
* Solves problems in integrated editor
* Receives:

  * Automated grading
  * Skill-based evaluation
  * AI-generated feedback

---

## 🔄 Evaluation Flow

### 📦 Project Submission

1. Student submits repository link
2. Backend stores submission
3. Job published to Redis
4. Worker evaluates:

   * Architecture
   * Test cases
5. Score generated
6. Results stored
7. Student notified

---

### 🧪 Problem Submission

1. Student submits solutions
2. Backend stores answers
3. Job published to Redis
4. Worker:

   * Iterates through the submitted problems
   * Executes all test cases
5. Scores calculated
6. Results stored

---

### 🤖 Final Feedback

1. Backend aggregates all results
2. Sends prompt to AI
3. Generates:

   * Feedback message
   * Weakness points
   * Suggestions
4. Final score calculated:

   * ≤ 7 → Invalid
   * > 7 → Valid (current controller threshold; confirm grading policy)

---

## Technology stack and architecture

| Layer | Implemented technologies |
|---|---|
| Application API | Laravel 12, PHP 8.2+, Octane, FrankenPHP, Eloquent, JWT authentication |
| Web interface | Nuxt 4, Vue 3, TypeScript, Pinia, Tailwind CSS, Markdown rendering |
| Evaluation | Two Go 1.25.7 services, Docker SDK, Git repository evaluation and problem test harness |
| Data and events | PostgreSQL 17, Redis Pub/Sub |
| AI feedback | Gemini API via the Laravel Gemini package; OpenAI client also declared as a dependency |
| Delivery | Docker Compose, Caddy, GitHub Actions, Docker Hub, blue-green release scripts |

```text
Student / Teacher / Admin → Nuxt interface → Laravel API → PostgreSQL
                                              │
                                           Redis events
                                              │
                         ┌────────────────────┴───────────────────┐
                         │                                        │
                      Go project worker                       Go problem worker
                         │                                        │
                   Container evaluation                    Container test cases
                         └────────────── Results to API ──────────┘
                                              │
                                     Gemini feedback / email
```

## Repository map

```text
Rewire/
├── backend/           # Laravel API, roles, models, migrations, AI feedback
├── frontend/          # Nuxt user, teacher and admin experiences
├── worker/            # Project-repository evaluation service
├── problems_worker/   # Algorithmic problem evaluation service
├── runners/           # Runner environment configuration
├── caddy/             # Reverse proxy
├── docs/              # Existing project documentation
├── docker-compose.yml # Local service topology
├── deploy.sh          # Release orchestration
└── LICENSE            # Existing proprietary, view-only terms
```

For authorized review only: [project documentation](docs/Rewire_Documentation.md), [backend documentation](docs/Backend_Documentation.md), [frontend documentation](docs/Frontend_Documentation.md) and [API reference](docs/API_Documentation.md). No general installation, execution or redistribution permission is implied.

## Engineering review priorities

- Establish durable, retryable and idempotent evaluation delivery; Pub/Sub alone does not provide persistent job acknowledgements.
- Validate failure cleanup, container lifecycle, runner resource limits and hostile-code containment in an isolated authorized test environment.
- Confirm role- and object-level access control and internal service authentication before shared deployment.
- Test grading boundaries, incomplete project results, duplicate completion events and AI feedback failures; keep grade calculation distinct from model-generated feedback.
- Review data minimization and retention before sending student evaluation data to external AI services.
- Add automated authorization, grading, worker, release and dependency-readiness tests. Verify staging rollback rather than claiming uninterrupted releases.

Static review of selected Laravel controllers, API routes, dependency manifests, both Go worker source trees, Compose and deployment configuration. No execution, container launch, load test, security certification or external AI requests were performed. Security-sensitive findings should be handled privately by the owner.

## 🔒 Access & License

This software is **proprietary and subject to the existing view-only access terms**, regardless of repository visibility.

* Access is granted strictly for **evaluation and review purposes**
* No rights to use, copy, modify, or distribute the code are granted
* All rights remain with the author

See the existing [LICENSE](LICENSE) file for full terms. The backend manifest contains a Laravel skeleton MIT declaration; it does not replace the project's proprietary license.

---

## 🧪 Key Features

* ⚡ Automated repository evaluation
* 🐳 Docker-based evaluation environments (isolation requires security validation)
* 📊 Skill-based grading system
* 🔄 Distributed job processing
* 🧠 AI-generated feedback
* 📈 Cloud-oriented architecture (AWS deployment target; scalability not benchmarked)

---

## 💡 Why "Rewire"?

Because it **rewires** the way education evaluates developers:

* From subjective → objective
* From manual → automated
* From slow → real-time

---

## 🤝 Acknowledgment

Part of the problem evaluation approach in **Rewire** was inspired by the work of my classmate **Houssam Mirrou** and his competitive programming platform **SudoCode**.

His contribution played an important role in shaping the evaluation logic, especially in the design of problem-based testing workflows.

🔗 GitHub: https://github.com/houssam-mirrou
🔗 Project: SudoCode (Private Repository)

This acknowledgment is made with full respect and appreciation for his work.

---

## 👤 Author

**Badr Eddine Slaoui**
Full-Stack Developer

---

## 📌 Note

This project is shared under restricted access for review and evaluation purposes only.
Any unauthorized use or reproduction is strictly prohibited.

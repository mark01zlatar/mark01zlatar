# Senior Backend Engineer
[![AWS Certified](https://img.shields.io/badge/AWS-Certified_Solutions_Architect-FF9900?style=flat&logo=amazon-aws&logoColor=white)](https://cp.certmetrics.com/amazon/en/public/verify/credential/7b466343bb7a464d8868e9c425668bc0)

**Remote (USA / EMEA hours) | B2B Contractor | Serbia**

## 🧑🏻‍💻 About
**Senior Backend Engineer and AWS Certified Solutions Architect. 7+ years taking Golang and Node.js systems from first commit to production, and running them at scale.**

- Built Golang APIs for a Visa-backed open banking platform used by 150+ fintechs, including Afterpay
- Spent 4+ years on backend and DevOps for German energy suppliers, including enercity (650,000+ customers)
- 5+ years running production AWS for products with millions of users: 50+ microservices on EKS, 2 platforms from scratch
- Took an AI SaaS from first commit to paying subscribers, building its LLM agents, multimodal analysis and RAG search
- Beyond code: led developers, shaped architecture decisions with management, and interviewed backend and DevOps hires
- High-throughput delivery with AI-assisted development, every change backed by CI tests and structured code review

## 💼 Professional Journey

### 🤖 Founding Engineer & Product Manager at [BriefOS](https://www.linkedin.com/company/briefos/)
> *Dec 2024 - Dec 2026 · UK-based · Remote*

AI creative-intelligence platform for performance-marketing teams: ad breakdowns, Meta ad sync, competitor tracking, AI briefs.

- Designed a multimodal AI ad-analysis pipeline (FFmpeg, Whisper, Gemini and Claude vision models). It turns any ad into a transcript, a scene-by-scene timeline, a labelled persuasion script and a creative taxonomy.
- Built the Meta Marketing API integration: Facebook Login account linking, a self-recovering sync engine that backfills two years of daily ad metrics, and dashboards that reproduce Ads Manager's "Results" and attribution.
- Shipped a brand-aware AI agent with 30+ tools. It reads the workspace, analyses ad performance and proposes actions the user approves (briefs, ad imports, competitor research), each run exactly once.
- Built hybrid RAG search (pgvector, Postgres full-text search and reciprocal rank fusion) over ads, briefs and files, so the agent finds them by meaning, not just keywords.
- Implemented Stripe subscription billing: tiers, paid and free trials, pay-first signup, the customer portal and signed webhooks. Clerk handles auth, and usage quotas are enforced per tenant.
- Architected the Go backend (Clean Architecture, OpenAPI-first, 130+ endpoints) and a Postgres job queue (21 job types).
- Built the AWS infrastructure from scratch in Terraform: 3-tier VPC, ECS Fargate API and auto-scaling Spot workers, RDS PostgreSQL, S3, CloudFront, ALB with Route 53 and SSL, and secrets in SSM. Reusable modules, separate state per environment, deploys with automatic rollback, and OpenTelemetry and Dash0 monitoring with alerts in Terraform.
- Built the Next.js / React web app (Meta dashboards, the rich-text brief editor, the agent chat) and the Astro marketing site, and led the other developers on both.

`Golang` `PostgreSQL` `pgvector` `River` `Echo` `GORM` `OpenAPI` `Next.js` `React` `TypeScript` `Astro` `Claude` `Gemini` `OpenAI Whisper` `OpenRouter` `RAG` `AI Agents` `Meta Marketing API` `Stripe` `Clerk` `AWS ECS Fargate` `RDS` `CloudFront` `Terraform` `Docker` `OpenTelemetry` `Grafana` `Dash0` `FFmpeg`

---

### 🧭 [AxiomQ](https://axiomq.com/), Software Development Company
> *May 2022 - Oct 2026 · Novi Sad, Serbia*

- Interviewed candidates for AxiomQ's backend and DevOps engineering roles.

#### ⚡ Senior Backend Engineer · Client: [LynqTech](https://www.lynq.tech/)
> *May 2022 - Oct 2026 · Energy SaaS · Germany-based · Remote*

- Worked across three backend squads over 4+ years on 50+ Golang microservices for German energy suppliers, including enercity, a utility serving 650,000+ customers. Covered both backend and DevOps (AWS EKS, Terraform).
- Architected the migration of the background-job layer from complex Zeebe workflows to a simpler, maintainable design.
- Spent most of my tenure in the dunning and receivables management squad, building and maintaining the Golang services that run dunning processes and handle outstanding receivables.
- Built and maintained the integration with triPica, a cloud-native billing and customer-engagement platform for utilities.
- Bootstrapped and prototyped the integration for water billing and consumption measurements.
- Drove my team's observability migration from Dynatrace to OpenTelemetry and Dash0.
- Built the unit, integration and end-to-end test suite for the dunning and receivables services and ran it in CI, where a bug means a customer gets the wrong payment reminder.
- Hardened my team's services through dependency patching, container image scanning and code-level security fixes.
- Wrote the documentation new engineers used to onboard onto the dunning domain: architecture, APIs and runbooks.

`Golang` `Microservices` `AWS EKS` `Kubernetes` `Terraform` `Docker` `CI/CD` `PostgreSQL` `Zeebe` `OpenTelemetry` `Dash0` `Dynatrace` `Prometheus` `Unit Testing` `Integration Testing` `E2E Testing` `Jira`

#### 🏥 DevOps Engineer · Client: [IQVIA](https://www.iqvia.com/)
> *Mar 2025 - Sep 2025 · Healthcare · US-based · Remote*

- Built the infrastructure for a new internal web and mobile app, from an empty AWS account to production-ready.
- Designed the system and costed it before the build, then walked management through the trade-offs.
- Split Dev, Staging/QA and Prod into separate AWS accounts under one AWS Organization to isolate costs.
- Provisioned Amazon EKS and all supporting infrastructure as code with Terraform.
- Built the GitLab CI/CD pipelines that deploy the backend and web frontend to EKS.
- Documented the infrastructure, environments and deployment process.

`AWS` `AWS Organizations` `AWS EKS` `Kubernetes` `Terraform` `GitLab CI/CD` `Docker` `Cost Estimation` `System Design`

---

### 🚀 Technical Co-Founder at [LetsGo](https://www.linkedin.com/company/app-letsgo)
> *Feb 2023 - Jun 2024*

Social media mobile app with 2,000+ users in Serbia.

- Designed and built the backend as distributed microservices on AWS ECS.
- Led backend development and owned the platform's technical direction as technical co-founder.
- Owned DevOps: CI/CD pipelines and infrastructure as code with AWS CDK.

`Microservices` `AWS ECS` `AWS CDK` `CI/CD` `Docker` `DevOps`

---

### 🏦 Backend Engineer at [Basiq](https://www.basiq.io/)
> *May 2021 - May 2022 · Open banking · Australia-based · Remote*

Visa-backed open banking API platform connecting 150+ fintechs to 100+ banks; acquired by [Cuscal](https://www.cuscal.com/) in 2023.

- Developed and maintained Golang microservices behind the API that fintechs like Afterpay used to serve millions of users.
- Built Node.js web scrapers that pulled account and transaction data from banks for fintech clients.
- Built serverless services on AWS Lambda, improved the CI/CD pipelines, and managed it all as infrastructure as code.
- Built CloudWatch dashboards, alarms and alert routing, tuned auto-scaling, and joined the weekend on-call rotation.

`Golang` `Node.js` `TypeScript` `AWS Lambda` `API Gateway` `DynamoDB` `CloudWatch` `Serverless` `Microservices` `Redis` `Docker` `CI/CD` `On-call`

---

### 🛠️ Backend Engineer at [Spartans.Tech](https://spartans.tech/)
> *Jul 2020 - May 2021*

- Broke [Arla.AI](https://arla.ai/)'s unmaintainable single-tenant monolith into multi-tenant microservices as a core engineer on the migration.
- Built core features: file uploads, real-time communication, user management and NLP-based chatbots.

`Node.js` `TypeScript` `Multi-tenant Architecture` `Microservices` `NLP` `WebSocket` `Redis` `MongoDB` `AWS S3` `Docker` `CI/CD` `Jest`

---

### 💻 Full Stack Web Developer, Freelance
> *Jan 2019 - Jul 2020*

- Built custom websites and web apps for international clients, focused on WordPress e-commerce.
- Created responsive user interfaces and managed full projects, from first client call to deployment.

`WordPress` `PHP` `JavaScript` `HTML5` `CSS3` `MySQL` `REST APIs` `Git` `jQuery` `Responsive Design` `E-commerce`

---
## 🧰 Skills/Tools Used Professionally
### Languages & Core Technologies
[![Golang](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white)](https://golang.org/) [![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)](https://www.typescriptlang.org/) [![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)](https://nodejs.org/) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript) [![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/) [![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnu-bash&logoColor=white)](https://www.gnu.org/software/bash/) [![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML) [![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS) ...
### AI & LLM
[![AI Agents](https://img.shields.io/badge/AI_Agents_&_Tool_Use-6E40C9?style=flat)](https://docs.anthropic.com/en/docs/build-with-claude/tool-use) [![MCP](https://img.shields.io/badge/MCP-Model_Context_Protocol-111111?style=flat)](https://modelcontextprotocol.io/) [![RAG](https://img.shields.io/badge/Hybrid_RAG_Search-0F766E?style=flat)](https://github.com/pgvector/pgvector) [![Claude](https://img.shields.io/badge/Claude-D97757?style=flat&logo=anthropic&logoColor=white)](https://www.anthropic.com/claude) [![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat&logo=googlegemini&logoColor=white)](https://gemini.google.com/) [![OpenAI Whisper](https://img.shields.io/badge/OpenAI_Whisper-412991?style=flat&logo=openai&logoColor=white)](https://openai.com/research/whisper) [![OpenRouter](https://img.shields.io/badge/OpenRouter-6566F1?style=flat)](https://openrouter.ai/) [![Perplexity](https://img.shields.io/badge/Perplexity-1FB8CD?style=flat&logo=perplexity&logoColor=white)](https://www.perplexity.ai/) ...
### Databases & Data Processing
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat&logo=postgresql&logoColor=white)](https://www.postgresql.org/) [![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)](https://www.mysql.com/) [![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)](https://www.mongodb.com/) [![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=flat&logo=amazon-dynamodb&logoColor=white)](https://aws.amazon.com/dynamodb/) [![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat&logo=elasticsearch&logoColor=white)](https://www.elastic.co/elasticsearch) [![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)](https://redis.io/) [![Memcached](https://img.shields.io/badge/Memcached-1E90FF?style=flat&logo=memcached&logoColor=white)](https://memcached.org/) ...
### Architecture & Design
[![Microservices](https://img.shields.io/badge/Microservices-1572B6?style=flat&logo=go&logoColor=white)](https://microservices.io/) [![Event Driven](https://img.shields.io/badge/Event_Driven_(CQRS,_Event_Sourcing)-7B1FA2?style=flat&logo=apache-kafka&logoColor=white)](https://microservices.io/patterns/data/event-sourcing.html) [![Clean Architecture](https://img.shields.io/badge/Clean_Architecture-FF6C37?style=flat)](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) [![Monolith](https://img.shields.io/badge/Monolith-555555?style=flat)](https://martinfowler.com/bliki/MonolithFirst.html) ...
### Cloud & IaC
[![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazon-web-services&logoColor=white)](https://aws.amazon.com/) [![Amazon EKS](https://img.shields.io/badge/Amazon_EKS-FF9900?style=flat&logo=amazon-aws&logoColor=white)](https://aws.amazon.com/eks/) [![ECS Fargate](https://img.shields.io/badge/ECS_Fargate-FF9900?style=flat&logo=amazon-aws&logoColor=white)](https://aws.amazon.com/fargate/) [![AWS Lambda](https://img.shields.io/badge/AWS_Lambda-FF9900?style=flat&logo=awslambda&logoColor=white)](https://aws.amazon.com/lambda/) [![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat&logo=google-cloud&logoColor=white)](https://cloud.google.com/) [![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)](https://www.terraform.io/) [![AWS CDK](https://img.shields.io/badge/AWS_CDK-232F3E?style=flat&logo=amazon-aws&logoColor=white)](https://aws.amazon.com/cdk/) [![CloudFormation](https://img.shields.io/badge/CloudFormation-FF9900?style=flat&logo=amazon-aws&logoColor=white)](https://aws.amazon.com/cloudformation/) ...
### Containers & CI/CD
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)](https://www.docker.com/) [![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)](https://kubernetes.io/) [![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)](https://git-scm.com/) [![GitLab CI/CD](https://img.shields.io/badge/GitLab_CI/CD-FC6D26?style=flat&logo=gitlab&logoColor=white)](https://docs.gitlab.com/ee/ci/) [![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)](https://github.com/features/actions) [![Drone CI](https://img.shields.io/badge/Drone_CI-212121?style=flat&logo=drone&logoColor=white)](https://www.drone.io/) ...
### Monitoring & Observability
[![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?style=flat&logo=opentelemetry&logoColor=white)](https://opentelemetry.io/) [![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)](https://grafana.com/) [![Dash0](https://img.shields.io/badge/Dash0-1F1F1F?style=flat)](https://www.dash0.com/) [![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white)](https://prometheus.io/) [![AWS CloudWatch](https://img.shields.io/badge/CloudWatch-FF4F8B?style=flat&logo=amazon-web-services&logoColor=white)](https://aws.amazon.com/cloudwatch/) [![Dynatrace](https://img.shields.io/badge/Dynatrace-1496FF?style=flat&logo=dynatrace&logoColor=white)](https://www.dynatrace.com/) [![Papertrail](https://img.shields.io/badge/Papertrail-4A154B?style=flat)](https://www.papertrail.com/) [![ELK Stack](https://img.shields.io/badge/ELK_Stack-005571?style=flat&logo=elastic&logoColor=white)](https://www.elastic.co/) ...
### Testing
[![Unit Testing](https://img.shields.io/badge/Unit_Testing-25A162?style=flat)](https://go.dev/doc/tutorial/add-a-test) [![Integration Testing](https://img.shields.io/badge/Integration_Testing-43B02A?style=flat)](https://go.dev/doc/tutorial/add-a-test) [![E2E Testing](https://img.shields.io/badge/E2E_Testing-34A853?style=flat)](https://go.dev/doc/tutorial/add-a-test) ...
### Product & Delivery
[![Roadmapping](https://img.shields.io/badge/Roadmapping_&_Specs-0E7490?style=flat)](#) [![Pricing](https://img.shields.io/badge/Pricing-0E7490?style=flat)](#) [![Agile](https://img.shields.io/badge/Agile_/_Scrum_/_Kanban-0E7490?style=flat)](https://agilemanifesto.org/) [![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat&logo=jira&logoColor=white)](https://www.atlassian.com/software/jira) [![Linear](https://img.shields.io/badge/Linear-5E6AD2?style=flat&logo=linear&logoColor=white)](https://linear.app/) ...
## 🗣️ Human Languages:
- English
- Serbian (native)
---
## 📫 Connect With Me
[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/mark01zlatar) [![X (Twitter)](https://img.shields.io/badge/X-%23000000.svg?style=flat&logo=x&logoColor=white)](https://twitter.com/mark01zlatar) [![Email](https://img.shields.io/badge/Email-%23D14836.svg?style=flat&logo=gmail&logoColor=white)](mailto:markozlatar01+github@gmail.com)

# 🎙️ ShopNova Voice AI — AWS Connect Contact Center Demo

[![Live Demo](https://img.shields.io/badge/Live%20Demo-awsconnect.bogdanistrate.ro-658C6E?style=for-the-badge&logo=amazonaws&logoColor=white)](https://awsconnect.bogdanistrate.ro/)
[![AWS Connect](https://img.shields.io/badge/AWS-Amazon%20Connect-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white)](#)
[![AWS Lambda](https://img.shields.io/badge/AWS-Lambda%20Dispatcher-FF9900?style=for-the-badge&logo=aws-lambda&logoColor=white)](#)
[![Lex V2](https://img.shields.io/badge/AWS-Lex%20V2-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)](#)
[![Amazon Q](https://img.shields.io/badge/AWS-Amazon%20Q%20In%20Connect-9333EA?style=for-the-badge&logo=amazon-aws&logoColor=white)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](#)

> [!NOTE]
> **Portfolio Repository Scope:** This public repository serves as the official portfolio, documentation, and architecture showcase for the **ShopNova Voice AI** system. The core website codebase and live infrastructure configurations are maintained in a secure, private repository to protect enterprise-level API setups, Lambda handlers, and AWS environment configurations. The live system is fully functional and can be tested via the telephony and web channels detailed below.

---

## 🌟 Project Overview

**ShopNova Voice AI** is a state-of-the-art hybrid customer service contact center. It showcases how a modern UK e-commerce brand can leverage cloud technologies to deliver low-latency, hyper-realistic, and context-aware customer service. 

By combining **deterministic Natural Language Understanding (NLU)** for transaction handling with **Generative AI** for self-service FAQ assistance, ShopNova minimizes operational overhead, handles massive concurrency, and scales seamlessly—all while providing human agents with real-time AI assistance during escalations.

### 🔗 Core Ecosystem Links
* **Live Companion Web App:** [https://awsconnect.bogdanistrate.ro/](https://awsconnect.bogdanistrate.ro/)
* **LinkedIn Creator:** [Bogdan Istrate](https://www.linkedin.com/in/bogdan-cosmin-istrate)

---

## 📞 Interactive Voice Demo

Experience the voice assistant live by dialing the dedicated UK demo number. The bot is active 24/7 and fully integrated with the online product catalog and help center policies.

### **📱 Call: `+44 20 4642 4878`**

### 💬 Scenarios You Can Test

When connected, try speaking naturally to the bot using these sample prompts:

#### 1. Deterministic E-Commerce Inquiries (Lex + Lambda)
* 📦 *"Do you have the Samsung Galaxy S25 Ultra in stock?"*
* 🎧 *"Is the Apple AirPods Pro available?"*
* 📱 *"Do you have any iPad Pro in stock?"*

#### 2. Generative Self-Service Policies (Amazon Q + S3 FAQ)
* 💳 *"Can I pay with dynamic digital wallets like Apple Pay?"*
* 🔄 *"Tell me about the refund timing."*
* ⏳ *"What items are marked as non-returnable?"*
* 🛡️ *"What product issues does your warranty cover?"*

#### 3. Intelligent Human Handoff & Sentiment Triggers (Contact Lens)
* ⚠️ *"This is not helping me, I want to complain."*
* 🧑‍💼 *"I need to speak to a human agent right now."*

#### 4. Graceful Disconnects
* 👋 *"No, that is all. Thank you, goodbye!"*

---

## 🏗️ System Architecture

ShopNova implements a highly sophisticated **hybrid AI architecture** designed for high reliability, deterministic security for transactions, and generative intelligence for conversational lookups.

```mermaid
graph TD
    %% Styling
    classDef aws fill:#FF9900,stroke:#ea7a00,stroke-width:2px,color:#FFF;
    classDef client fill:#658C6E,stroke:#4a6b52,stroke-width:2px,color:#FFF;
    classDef logic fill:#232F3E,stroke:#151e29,stroke-width:2px,color:#FFF;
    classDef ai fill:#9333EA,stroke:#6b21a8,stroke-width:2px,color:#FFF;
    
    A[Customer Voice Call] -->|Dial: +44 20 4642 4878| B[Amazon Connect]
    
    subgraph Telephony & Analytics
        B
        B <-->|Speech Analytics & Sentiment| C[Contact Lens]
        B -->|Metrics, Logs & Billing Alerts| D[CloudWatch]
        B <-->|NLU Voice Dialog / Intent Detection| E[Amazon Lex V2]
    end
    
    E -->|1. Structured Intent Routing| F[AWS Lambda Dispatcher]
    E -->|2. FAQ Fallback Routing| G[Amazon Q in Connect]
    
    subgraph Transaction Automation
        F -->|API Data Query| H[(Mock Commerce DB)]
        F -->|Resolved Response| B
    end
    
    subgraph Generative FAQ Bot
        G -->|Dynamic Semantic Search| I[(S3 Policy Storage)]
        G -->|Generated Voice Synthesis| B
    end
    
    subgraph Human Escalation
        B -->|Sentiment & Queue Handoff| J[Agent Workspace]
        G -->|Real-Time Agent Assist Suggestions| J
    end
    
    class B,C,D,E,G,I aws;
    class A client;
    class F,H logic;
    class J ai;
```

---

## 🛠️ AWS Services Breakdown

### 📞 Amazon Connect
The backbone of the voice platform.
* Manages the inbound telephony gateway, interactive call routing, queues, and agent transfers.
* Features custom IVR orchestration flows (**`ShopNova-MainFlow-Q-v10`**) designed to handle high call volumes gracefully.
* Hosts the modern **Agent Workspace** environment where agents interact with callers and view analytics.

### 🧠 Amazon Lex V2 (NLU Brain)
Ensures ultra-precise customer intent detection.
* Processes conversational streaming audio to understand what the caller wants.
* Built with custom-configured intents for commerce scenarios: tracking numbers, returns, stock checks, and escalation thresholds.
* Automatically implements slot-filling (asking clarifying questions for required data) before calling the backend.

### ⚡ AWS Lambda (Serverless Dispatcher)
Powers transaction workflows securely and deterministically.
* Uses a **dispatcher pattern** via a Python-based serverless Lambda (**`shopnova-lex-dispatcher`**).
* Connects the Lex IVR to the product database to fetch stock counts, delivery schedules, and order histories instantly.
* Ensures 100% accurate, non-hallucinated answers for business-critical transactional parameters.

### 🪄 Amazon Q in Connect (Generative AI Layer)
Unlocks natural, conversational self-service.
* Active during fallbacks and complex knowledge-seeking inquiries.
* Uses **Retrieval-Augmented Generation (RAG)** to index policies, help documents, and catalogs inside secure S3 buckets.
* Dynamically synthesizes and streams voice responses back to the customer.
* **Q Agent Assist:** Translates conversation transcripts in real-time to suggest perfect responses and articles to human agents during live transfers.

### 📊 Amazon Contact Lens & CloudWatch (Observability)
Maintains absolute visibility over security and performance.
* **Contact Lens:** Captures high-accuracy transcripts, tracks customer sentiment score on a scale of `-5` to `+5`, and fires instant routing rules when sentiment drops below `-3` (e.g., immediate human escalation).
* **CloudWatch:** Aggregates execution logs, displays real-time agent activity dashboards (**`ShopNova-Monitoring`**), and enforces strict billing alarms to prevent cost overruns.

---

## 🔒 Security & Verification Strategy

By architecture, the system is designed to showcase how client-facing static front-ends can securely represent complex cloud environments without exposing backend assets:
1. **Mock Data Seeding:** The web interface reads seed catalog data mirroring actual database collections, ensuring the portfolio is interactive even without direct AWS backend exposure.
2. **Resource Encapsulation:** Security rules, AWS credentials, custom Lex slot schemas, and proprietary Lambda handlers are securely stored on AWS, exposing only public telephone gateways and encrypted streaming channels.
3. **Budget & Limit Failsafes:** Built-in AWS budget alerts and daily API rate limiting are configured to prevent exploitation while keeping the demo accessible to global prospects.

---

## 📄 License

This portfolio repository and documentation are distributed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

## 📞 Let's Connect!

Are you interested in building robust, cost-effective, and highly intelligent voice AI solutions for your customer support workflows? Let's discuss your next project!

* **LinkedIn:** [linkedin.com/in/bogdan-cosmin-istrate](https://www.linkedin.com/in/bogdan-cosmin-istrate)
* **Live Demo Companion:** [ShopNova Web Portal](https://awsconnect.bogdanistrate.ro/)

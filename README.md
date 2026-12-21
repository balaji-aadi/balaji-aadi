# Balaji Aadesh

**Full-Stack Software Engineer** · React.js · Node.js · Express.js · MySQL · MongoDB · Docker

[![Portfolio](https://img.shields.io/badge/Portfolio-111827?style=flat-square&logo=vercel&logoColor=white)](https://balajiaadi-portfolio.netlify.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/balajiaadi2000/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:balajiaadi2000@gmail.com)

Full-Stack Software Engineer focused on building reliable, data-intensive web applications. I have engineered production **multi-tenant Real Estate ERP** and **multi-branch Sales CRM** platforms—owning everything from normalized relational schemas, ACID transactions, and webhook pipelines to state-heavy, performant React interfaces.

---

### Engineering Focus

- **Backend & Data Integrity:** Scalable Node.js/Express REST APIs, cursor-based pagination, schema validation, branch-scoped RBAC, HMAC webhook verification, and ACID-compliant MySQL transactions.
- **Frontend Architecture:** Modular React.js + Redux Toolkit applications with normalized entity state, optimistic UI updates, route-level code splitting, and memoized selectors for data-dense dashboards.
- **Concurrency & Real-Time Systems:** Pessimistic row-level database locking (`SELECT ... FOR UPDATE`), idempotent payment reconciliation, and low-latency Socket.io synchronization.

---

### Production Systems (Enterprise)

> *Proprietary production platforms engineered end-to-end (case studies available on my [Portfolio](https://balajiaadi-portfolio.netlify.app/)).*

#### Multi-Tenant Real Estate ERP Platform
`React.js` `Redux Toolkit` `Node.js` `Express.js` `MySQL` `Tailwind CSS`
- **Core Modules:** Automated property/tenant registries, lease lifecycles, recurring invoicing with localized UAE VAT (5%), and a server-authoritative quotation & pricing engine.
- **Backend & Reliability:** Integrated third-party payment gateways with cryptographic HMAC webhook verification, idempotency checks, and retry handling (**zero duplicate charges**).
- **Performance:** Replaced offset scans with cursor-based pagination, dynamic filtering, and composite MySQL indexes—**cutting list API payloads by 35%** and **initial page loads by 20%**.

#### Multi-Branch Enterprise Sales CRM
`React.js` `Redux Toolkit` `Node.js` `Express.js` `MongoDB` `Mongoose` `JWT / RBAC`
- **Core Modules:** Centralized regional branch management, staff allocation, interactive drag-and-drop Kanban pipelines, and server-validated quotation workflows.
- **Architecture & Impact:** Enforced strict branch-level data isolation via JWT-backed RBAC middleware and optimistic UI updates with deterministic rollback—**improving sales workflow efficiency by 25%**.

---

### Featured Open-Source Projects

#### [QuikInvoice](https://github.com/balaji-aadi/QuikInvoice) — Concurrency-Safe Billing & Invoice Engine
`React.js` `Node.js` `Express.js` `MySQL` `Docker` `JWT / RBAC`
- **Problem:** Simultaneous partial payments on the same invoice risk race conditions and corrupted balances, while floating-point math introduces rounding drift.
- **Architecture:** Enforces strict transactional safety using MySQL ACID transactions with `SELECT ... FOR UPDATE` row-level locking and integer-based monetary arithmetic (paise), paired with server-generated PDF invoices and Dockerized deployment.

#### [CollabSync](https://github.com/balaji-aadi/CollabSync) — Real-Time Collaborative Workspace
`React.js` `Redux Toolkit` `Node.js` `Socket.io` `MongoDB` `JWT`
- **Problem:** Multi-user document editing demands low-latency sync, conflict handling under concurrent edits, and persistence without hammering the database on every keystroke.
- **Architecture:** Delivers **<100ms** bidirectional state sync and live cursor presence via room-scoped Socket.io broadcasting, optimistic Redux updates, sequence-versioning conflict resolution, and debounced MongoDB snapshot persistence with automatic reconnect recovery.

---

### Currently Building

**Sarthi** — A full-stack DSA & coding interview preparation platform featuring a Monaco-based code editor, structured revision modules, mock tests, and company-wise problem sheets. Currently engineering the content pipeline and automated test-case evaluation workflow.

---

### Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Languages** | JavaScript (ES6+), TypeScript, SQL, Python, C++ |
| **Frontend** | React.js, Redux Toolkit, Context API, Tailwind CSS, HTML5, CSS3 |
| **Backend** | Node.js, Express.js, RESTful APIs, Socket.io, JWT / RBAC, Webhook Security |
| **Databases** | MySQL (ACID, Indexing, 3NF), MongoDB (Mongoose, Aggregations) |
| **DevOps & Tools** | Docker, Linux, Git, GitHub, Postman |

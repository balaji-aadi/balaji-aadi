# Balaji Aadesh

**Full-Stack Software Engineer** · React · Node.js · TypeScript · MySQL · MongoDB

[![Portfolio](https://img.shields.io/badge/Portfolio-111827?style=flat-square&logo=vercel&logoColor=white)](https://balajiaadi-portfolio.netlify.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/balajiaadi2000/)

Full-stack engineer focused on building reliable, data-intensive web applications. I have engineered production **multi-tenant ERP** and **sales CRM** platforms—owning everything from normalized database schemas and transactional backend APIs to performant, state-heavy React interfaces.

---

### What I Work On

- **Backend & Data Integrity:** Designing RESTful APIs with Node.js and Express, implementing role-based access control (RBAC), server-authoritative business logic, and ACID-compliant MySQL transactions.
- **Frontend Architecture:** Building scalable React applications with Redux Toolkit and Tailwind CSS, focused on predictable state management, code-splitting, and fast rendering on data-heavy views.
- **Real-Time & Concurrency:** Handling concurrent state mutations, row-level database locking, and WebSocket-based real-time synchronization.

---

### Selected Projects

#### [QuikInvoice](https://github.com/balaji-aadi/QuikInvoice) — Transactional Billing & Invoice Engine
`React` `Node.js` `Express` `MySQL` `Docker`
- **Problem:** Concurrent payment submissions against the same invoice can cause race conditions, double-spending, or corrupted balances.
- **Architecture:** Enforces transactional integrity using MySQL `SELECT ... FOR UPDATE` row-level locking and server-authoritative integer arithmetic for partial payments, outstanding balances, and PDF invoice generation.

#### [CollabSync](https://github.com/balaji-aadi/CollabSync) — Real-Time Collaborative Workspace
`TypeScript` `React` `Tiptap` `Yjs` `MongoDB`
- **Problem:** Multi-user document editing requires conflict-free merging, live presence, and reliable recovery after network drops.
- **Architecture:** Uses CRDT-based state synchronization (Yjs) for conflict-free concurrent edits and live cursor tracking, paired with debounced document snapshots persisted in MongoDB for seamless reconnection.

---

### Currently Building

**[Sarthi](https://github.com/balaji-aadi)** — A coding interview practice platform. Currently engineering the multi-language code execution judge and test-case evaluation pipeline for data structures and algorithms (arrays, linked lists, trees, and graphs).

---

### Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Languages** | JavaScript (ES6+), TypeScript, SQL, Python, C++ |
| **Frontend** | React.js, Redux Toolkit, Tailwind CSS, HTML5, CSS3 |
| **Backend** | Node.js, Express.js, REST APIs, Socket.io, JWT / RBAC |
| **Databases** | MySQL, MongoDB (Mongoose) |
| **DevOps & Tools** | Docker, Linux, Git, GitHub, Postman |

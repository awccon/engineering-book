# What's Changed

Every update to the book is logged here, newest first. Updates are proposed as pull
requests, reviewed, then merged.

## 2027-01-01

- Book V, Chapter 4: TypeScript 7.1 was released on December 17, 2026 and is the current version (stable `--target es2026`, new compiler API).
- Book VI, Chapter 4: React Router v8 (June 17, 2026) is the current major version; requires React 19.2.7+ and Node 22.22+, ESM-only, `react-router-dom` removed. The chapter's code (imports from `react-router`) runs unchanged.
- Book IX, Chapter 4: added that Azure Cache for Redis Enterprise/Enterprise Flash instances are disabled from April 1, 2027.
- Re-verified and updated the "as of" month on 10 other callouts (.NET 10/11, PostgreSQL 18/19, Node.js LTS, React 19.3, Python 3.15, Rust 2024 edition, Idempotency-Key draft, MCP 2026-07-28 spec, Agent Framework, Aspire 17).

## 2026-12-01

- Book I, Chapter 1: .NET 11 (STS, with C# 15) shipped on November 10, 2026; the book still targets .NET 10 (LTS).
- Book XIII, Chapter 7: .NET 8 and .NET 9 reached end of support on November 10, 2026; .NET 11 is supported until November 2028.
- Book IV, Chapter 3: PostgreSQL 19 was released on November 19, 2026 (REPACK CONCURRENTLY, ON CONFLICT DO SELECT, WAIT FOR LSN, JIT off by default); examples still target PostgreSQL 18.
- Book IV, Chapter 7: EF Core 11 shipped with .NET 11 and requires it; the book stays on EF Core 10.
- Book VII, Chapter 2: ASP.NET Core 11 generates OpenAPI 3.2 documents by default.
- Book XIV, Chapter 1: Aspire 17.0 (November 2026) requires .NET 10+ and deprecates `AddProject<T>` in favor of `AddDotnetProject`.
- Re-verified and updated the "as of" month on 5 other callouts (.NET support policy link, PostgreSQL 18 examples, TypeScript 7.0, React 19, Agent Framework).

## 2026-11-01

- Book V, Chapter 2: Node.js 26 is now Active LTS (since October 28, 2026); Node.js 24 is in Maintenance LTS; annual release schedule from Node.js 27.
- Book V, Chapter 3: Vite 8 (March 2026) uses Rolldown as its single bundler; previously described as "moving to" Rolldown.
- Book IX, Chapter 4: added Azure Cache for Redis retirement dates (Enterprise tiers March 31, 2027; Basic/Standard/Premium September 30, 2028).
- Book X, Chapter 1: Python 3.15 was released in October 2026 and is the current stable line.
- Book XIII, Chapter 4: MassTransit 9 has shipped under a commercial license (was "announced").
- Book XIII, Chapter 5: Azure Cosmos DB for PostgreSQL is on a retirement path; elastic clusters in Azure Database for PostgreSQL Flexible Server are the recommended scale-out option.
- Book XIV, Chapter 2: noted the MCP 2026-07-28 specification (stateless protocol, tightened authorization).
- Re-verified and updated the "as of" month on 14 other callouts (.NET 10/11 and support dates, PostgreSQL 18, TypeScript 7.0, React 19, Python free-threading, Rust, MCP, Agent Framework, Aspire 13.x, Idempotency-Key draft, OWASP Top 10).

## 2026-10-07

- Book XIV, Chapter 2: Further Projects, and the afterword. All 95 chapters are complete.
- Book XIV, Chapter 1: Capstone: The Complete Running Project.
- Book XIII, Chapter 9: System Design and Interviews. Book XIII is complete.
- Book XIII, Chapter 8: How Experienced Engineers Think.
- Book XIII, Chapter 7: Maintainability, Technical Debt and Legacy Modernization.
- Book XIII, Chapter 6: Security Engineering.
- Book XIII, Chapter 5: Scalability, Reliability and Observability.
- Book XIII, Chapter 4: Messaging and Event-Driven Architecture.
- Book XIII, Chapter 3: Distributed Systems.
- Book XIII, Chapter 2: Application Architecture.
- Book XIII, Chapter 1: Design Principles and Patterns.
- Added Book XII, Chapter 4: Concurrency, Async and Networking (code compiled and tested). Book XII is complete.
- Added Book XII, Chapter 3: Types, Traits and Error Handling (code compiled and tested).
- Added Book XII, Chapters 1–2: Why Rust, and When; Ownership, Borrowing and Lifetimes.
- Added Book XI, Chapter 11: Using AI as a Developer. Book XI is complete.
- Added Book XI, Chapters 9–10: Security, Privacy and Cost; AI in .NET and React.
- Added Book XI, Chapters 7–8: AI Agents; Evaluation and Hallucination Management.
- Added Book XI, Chapters 5–6: Embeddings and Semantic Search; Retrieval-Augmented Generation.
- Added Book XI, Chapters 3–4: Prompt Engineering; Structured Output and Tool Calling.
- Added Book XI, Chapters 1–2: How LLMs Work (for Engineers); Working with AI APIs.
- Added Book X, Chapter 3: Practical Python. Book X is complete.
- Added Book X, Chapters 1–2: Python for C# Developers; Environments and Packages.
- Added Book IX, Chapter 9: Infrastructure as Code and Deployment Strategies. Book IX is complete.
- Added Book IX, Chapters 7–8: Scaling, Availability and Cost; CI/CD.
- Added Book IX, Chapters 5–6: Networking; Monitoring and Observability.
- Added Book IX, Chapters 3–4: Compute; Data and Storage.
- Added Book IX, Chapters 1–2: Cloud Fundamentals; Identity and Security in Azure.
- Added Book VIII, Chapter 7: Troubleshooting Linux. Book VIII is complete.
- Added Book VIII, Chapters 5–6: Docker Compose, Networking and Volumes; Production Containers and Security.
- Added Book VIII, Chapters 3–4: Nginx, Reverse Proxies and TLS; Containers and Images.
- Added Book VIII, Chapters 1–2: Linux Fundamentals; Linux Services and Networking.
- Added Book VII, Chapter 3: End-to-End Testing and Environments. Book VII is complete.
- Added Book VII, Chapters 1–2: How the Pieces Fit; Contracts Between Frontend and Backend.
- Added Book VI, Chapters 6–7: Performance and Accessibility; Testing and Frontend Architecture. Book VI is complete.
- Added Book VI, Chapter 5: Authentication in the Browser.
- Added Book VI, Chapters 3–4: State Management; Routing, Forms and Data Fetching.
- Added Book VI, Chapters 1–2: How React Works; Hooks.
- Added Book V, Chapter 5: TypeScript in Depth. Book V is complete.
- Added Book V, Chapters 3–4: Modules, Tooling and the Ecosystem; TypeScript Fundamentals.
- Added Book V, Chapters 1–2: JavaScript the Language; The Event Loop and Async JavaScript.
- Fixed cursor query example in Book IV, Chapter 7.
- Added Book IV, Chapters 7–8: EF Core; Database Security and Operations. Book IV is complete.
- Added Book IV, Chapters 5–6: Transactions, Isolation and Locking; Query Optimization and Execution Plans.
- Added Book IV, Chapters 3–4: PostgreSQL Specifics; Indexes.
- Added Book IV, Chapters 1–2: Relational Thinking; SQL in Depth.
- Added Book III, Chapter 10: Diagnosing API Failures. Book III is complete.
- Added Book III, Chapters 8–9: Background Work and Real-Time; Securing a Web API.
- Added Book III, Chapters 6–7: Authentication and Authorization; Caching.
- Added Book III, Chapters 4–5: Designing REST APIs; Validation and Serialization.
- Added Book III, Chapters 1–3: HTTP from First Principles; ASP.NET Core Fundamentals; Configuration, Options and Logging.
- Added Book II — Git & Developer Workflow (all 3 chapters).
- Added Book I, Chapter 14: Testing. Book I is complete.
- Added Book I, Chapters 12–13: Reflection, Attributes and Source Generators; Dependency Injection.
- Added Book I, Chapters 10–11: Threading and Concurrency; Memory, the GC and Performance.
- Added Book I, Chapters 8–9: Exceptions and Error Handling; Async/Await from the Inside.
- Added Book I, Chapters 6–7: Delegates, Events and Lambdas; LINQ.
- Added Book I, Chapters 4–5: Generics; Collections and Data Structures.
- Added Book I, Chapters 2–3: Types, Values and References; Object-Oriented Design in C#.
- Added Book I, Chapter 1: *How Programs Run: The .NET Runtime, IL and the JIT* (targets .NET 10).
- Book created: site skeleton, master plan and chapter outline.

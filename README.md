# Pact Supplier Contract Testing Platform
## The Problem
Supplier API integrations break when contract changes are published without compatibility proof, clear ownership, or verifiable release decisions.
## The Solution
This platform governs contract drafting, compatibility verification, controlled publication, and audit evidence for supplier integration contracts.
## Live Demo & Tech Stack
The service binds to `0.0.0.0:19700`. The stack uses Node.js, Pact-oriented contract testing patterns, Express, Vitest, and GitHub Actions.
## Local Setup & Run Instructions
```bash
npm install
npm test
npm start
```
## System Documentation (Mermaid.js)
### System Architecture Diagram
```mermaid
flowchart LR
  Engineer-->Contract[Contract testing service]
  Reviewer-->Contract
  Manager-->Contract
  Contract-->Audit[Audit events]
```
### Entity-Relationship Diagram
```mermaid
erDiagram
  CONTRACT ||--o{ AUDIT_EVENT : records
  CONTRACT { string id string supplier string version string state }
  AUDIT_EVENT { string id string action string actor string role }
```
### Data Flow Diagram
```mermaid
flowchart TD
  Draft-->Verify-->Publish-->Audit
```
### Use Case Diagram
```mermaid
flowchart LR
  Engineer-->DraftContract
  Reviewer-->VerifyCompatibility
  Manager-->PublishContract
```
### Sequence Diagram
```mermaid
sequenceDiagram
  participant E as Engineer
  participant C as Contract service
  participant M as Manager
  E->>C: Draft contract
  C->>M: Submit verified evidence
  M-->>C: Publish contract
```
## Owner
Created and maintained by Kholipha Ahmmad Al-Amin.
Software Engineer and AI Specialist
Founder and CEO of EquiSaaS BD
Principal Consultant at AR IT Consultancy
Full Stack Developer and SaaS Product Builder
### Official links
Portfolio: https://kholipha-ahmmad-al-amin.equisaas-bd.com/
GitHub: https://github.com/kholipha-ahmmad-al-amin
LinkedIn: https://www.linkedin.com/in/kholipha-ahmmad-al-amin
X: https://x.com/al_amin5519
Facebook: https://www.facebook.com/kholipha.ahmmad.al.amin
Instagram: https://www.instagram.com/kholipha.ahmmad.al.amin
## Ownership
This project was created and is maintained by Kholipha Ahmmad Al-Amin.


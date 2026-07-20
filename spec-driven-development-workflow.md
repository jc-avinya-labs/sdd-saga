# Spec-Driven Development Workflow

## Three-Way Classification: Deterministic × Automation Type

| Symbol | Category | Meaning | Automation Mechanism |
|--------|----------|---------|---------------------|
| 🟠 **NDET** | **Non-Deterministic** | Human judgment, creativity, external factors; not fully automatable | Human-only |
| 🤖 **AI-DET** | **AI-Driven Deterministic** | Deterministic outcome; AI can generate/assist/automate (LLMs, agents, copilots) | AI/LLM + Tools |
| ⚙️ **SW-DET** | **Software-Driven Deterministic** | Deterministic outcome; traditional software automation (scripts, CI/CD, test runners) | Code/Tools/Scripts |

---

## Ticket Lifecycle Integration (JIRA/Linear)

Each phase now includes **ticket operations** as explicit steps. Tickets are the **saga log** — every forward action has a corresponding compensation.

| Ticket Operation | When | Compensation |
|------------------|------|--------------|
| `CREATE` | Phase entry | `DELETE` (if never started) / `CLOSE` as "Cancelled" |
| `TRANSITION: In Progress` | Work begins | `TRANSITION: Backlog` |
| `TRANSITION: In Review` | PR opened | `TRANSITION: In Progress` |
| `TRANSITION: Done` | Phase gate passed | `TRANSITION: In Progress` → `REOPEN` |
| `COMMENT` (links, evidence) | Throughout | `DELETE COMMENT` (or leave audit trail) |
| `LINK` (PR, deploy, test run) | At milestones | `UNLINK` |

---

```mermaid
flowchart TD
    %% Phase 1: Discovery & Requirements
    A[🎯 Discovery & Requirements<br/>🟠 NDET] --> B[📋 Gather Requirements<br/>🟠 NDET]
    B --> C[👥 Stakeholder Interviews<br/>🟠 NDET]
    C --> D[📝 Document Requirements<br/>🤖 AI-DET]
    D --> E[✅ Validate Requirements<br/>🟠 NDET]
    E --> T1[🎫 TICKET: Create Epic/Feature<br/>⚙️ SW-DET]
    
    %% Phase 2: Specification
    T1 --> F[📐 Specification Phase<br/>🤖 AI-DET]
    F --> G[📐 Write Specification<br/>🤖 AI-DET]
    G --> H[📋 Define Acceptance Criteria<br/>🤖 AI-DET]
    H --> I[🔍 Review & Approve Spec<br/>🟠 NDET]
    I --> J{Spec Approved?<br/>🟠 NDET}
    J -->|No| G
    J -->|Yes| K[📋 Spec Approved ✓<br/>⚙️ SW-DET]
    K --> T2[🎫 TICKET: Create Spec Sub-tasks<br/>⚙️ SW-DET]
    T2 --> T2U[🎫 TICKET: Transition Epic → In Progress<br/>⚙️ SW-DET]
    
    %% Phase 3: Design
    T2U --> L[🎨 Design Phase<br/>🟠 NDET]
    L --> M[🏗️ Architecture Design<br/>🟠 NDET]
    M --> N[🔧 Technical Design<br/>🤖 AI-DET]
    N --> O[🎨 UI/UX Design<br/>🟠 NDET]
    O --> P[🔍 Design Review<br/>🟠 NDET]
    P --> Q{Design Approved?<br/>🟠 NDET}
    Q -->|No| M
    Q -->|Yes| R[✅ Design Approved ✓<br/>⚙️ SW-DET]
    R --> T3[🎫 TICKET: Create Design Sub-tasks<br/>⚙️ SW-DET]
    T3 --> T3U[🎫 TICKET: Link Design Docs to Epic<br/>⚙️ SW-DET]
    
    %% Phase 4: Implementation (UPDATED with dual-loop + SW-DET guards)
    T3U --> S[💻 Implementation Phase<br/>🤖 AI-DET]
    S --> T[📝 Write Specs/Tests First<br/>🤖 AI-DET]
    T --> TR[🔍 Review Specs/Tests<br/>🤖 AI-DET + 🟠 NDET]
    TR --> TV{Specs Valid?}
    TV -->|No| T
    TV -->|Yes| U[💻 Implement Features<br/>🤖 AI-DET]
    U --> U1[🎫 CREATE PR + LINK<br/>⚙️ SW-DET]
    U1 --> G1[🛡️ GATE 1: Test Count Baseline<br/>⚙️ SW-DET]
    G1 --> G2[🛡️ GATE 2: Mutation Score<br/>⚙️ SW-DET]
    G2 --> G3[🛡️ GATE 3: Test Diff Integrity<br/>⚙️ SW-DET]
    G3 --> V[🧪 Run Tests<br/>⚙️ SW-DET]
    V --> W{Tests Pass?}
    W -->|No| U
    W -->|Yes| VA[✅ Validate Against Acceptance Criteria<br/>🤖 AI-DET + 🟠 NDET]
    VA --> VB{Behavior Correct?}
    VB -->|No| T
    VB -->|Yes| X[✅ Implementation Complete ✓<br/>⚙️ SW-DET]
    X --> X1[🎫 MERGE PR + TRANSITION: Code Review<br/>⚙️ SW-DET]
    
    %% Guard compensations
    G1 -.->|Fail| COMP_GUARD[💥 GUARD FAIL:<br/>Reject PR<br/>🎫 COMMENT: Test tampering detected<br/>🎫 TRANSITION: Backlog]
    G2 -.->|Fail| COMP_GUARD
    G3 -.->|Fail| COMP_GUARD
    COMP_GUARD -.-> U
    
    %% Outer loop compensation (spec validation failures)
    TV -.->|Max 3 retries| COMP_OUTER[💥 OUTER COMPENSATION:<br/>Abandon Spec Approach<br/>🎫 TRANSITION: Backlog<br/>🎫 COMMENT: Spec validation failed]
    COMP_OUTER -.-> REPLAN[📐 Re-specify from Requirements]
    REPLAN -.-> T
    
    %% Inner loop compensation (implementation failures)
    W -.->|Max 5 retries| COMP_INNER[💥 INNER COMPENSATION:<br/>AI Suggests Spec Fix<br/>Human Approves<br/>Restart Implementation]
    COMP_INNER -.-> TR
    
    %% Phase 5: Verification
    X1 --> Y[✅ Verification Phase<br/>⚙️ SW-DET]
    Y --> Z[🧪 Run Test Suite<br/>⚙️ SW-DET]
    Z --> AA[🔍 Code Review<br/>🤖 AI-DET]
    AA --> BB[✅ Acceptance Testing<br/>🟠 NDET]
    BB --> CC{All Tests Pass?<br/>⚙️ SW-DET}
    CC -->|No| U
    CC -->|Yes| DD[✅ Verified ✓<br/>⚙️ SW-DET]
    DD --> T5[🎫 TICKET: Link Test Results, Transition → Ready for Staging<br/>⚙️ SW-DET]
    
    %% Phase 6: Delivery
    T5 --> EE[🚀 Delivery Phase<br/>⚙️ SW-DET]
    EE --> FF[📦 Build & Package<br/>⚙️ SW-DET]
    FF --> GG[🚀 Deploy to Staging<br/>⚙️ SW-DET]
    GG --> T6S[🎫 TICKET: Comment Staging URL, Transition → Staging<br/>⚙️ SW-DET]
    T6S --> HH[👥 Stakeholder Demo<br/>🟠 NDET]
    HH --> II{Stakeholder Approved?<br/>🟠 NDET}
    II -->|No| COMP_DEL[💥 COMPENSATE:<br/>Rollback Staging Deploy<br/>🎫 TRANSITION: In Progress<br/>🎫 COMMENT: Rejected]
    COMP_DEL -.-> S
    II -->|Yes| JJ[🚀 Deploy to Production<br/>⚙️ SW-DET]
    JJ --> T6P[🎫 TICKET: Comment Prod URL, Transition → Done<br/>⚙️ SW-DET]
    
    %% Phase 7: Feedback Loop
    T6P --> KK[🔄 Feedback & Iterate<br/>🟠 NDET]
    KK --> LL[📊 Monitor & Measure<br/>⚙️ SW-DET]
    LL --> MM[📝 Collect Feedback<br/>🟠 NDET]
    MM --> NN{Changes Needed?<br/>🟠 NDET}
    NN -->|Yes| A
    NN -->|No| OO[✅ Cycle Complete ✓<br/>⚙️ SW-DET]
    OO --> T7[🎫 TICKET: Close Epic, Archive<br/>⚙️ SW-DET]
    
    %% Saga Compensation: Major Pivot
    NN -.->|Major Pivot| COMP7[💥 COMPENSATE:<br/>Create New Epic<br/>Link Old Epic as Superseded<br/>🟠 NDET + ⚙️ SW-DET]
    COMP7 --> A
    
    %% Styling
    classDef phase fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
    classDef decision fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    classDef success fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
    classDef process fill:#f3e5f5,stroke:#7b1fa2,stroke-width:1px
    classDef ticket fill:#e0f2f1,stroke:#00695c,stroke-width:2px,stroke-dasharray: 5 5
    classDef ndet fill:#fff3e0,stroke:#f57c00,stroke-width:2px,stroke-dasharray: 5 5
    classDef ai fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px,stroke-dasharray: 5 5
    classDef sw fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,stroke-dasharray: 5 5
    classDef comp fill:#ffebee,stroke:#c62828,stroke-width:2px,stroke-dasharray: 5 5
    classDef guard fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,stroke-dasharray: 5 5
    
    class A,F,L,S,Y,EE,KK phase
    class J,Q,W,CC,II,NN,TV,VB decision
    class K,R,X,DD,JJ,OO success
    class B,C,D,E,G,H,I,M,N,O,P,T,U,V,Z,AA,BB,FF,GG,HH,LL,MM process
    class T1,T2,T2U,T3,T3U,T4C,T4S,T4D,T4M,T5,T6S,T6P,T7 ticket
    class D,G,H,K,T,U,AA,T4C,T4S,T4D,T4M,T5,T6S,T6P,T7 ai
    class K,R,X,DD,JJ,OO,Z,CC,FF,GG,LL,V,W,T1,T2,T2U,T3,T3U,T4C,T4S,T4D,T4M,T5,T6S,T6P,T7 sw
    class A,B,C,E,F,I,J,L,M,N,O,P,Q,BB,HH,II,KK,MM,NN ndet
    class COMP_OUTER,COMP_INNER,REPLAN,COMP_DEL,COMP7,COMP_GUARD comp
    class G1,G2,G3 guard
```

## Phase Details with Ticket Operations

### 🎯 Phase 1: Discovery & Requirements
| Step | Activity | Output | Nature | Ticket Operation |
|------|----------|--------|--------|------------------|
| 1.1 | Stakeholder Interviews | Raw requirements | 🟠 NDET | — |
| 1.2 | Requirements Gathering | Documented requirements | 🟠 NDET | — |
| 1.3 | Requirements Documentation | Requirements Specification | 🤖 **AI-DET** | — |
| 1.4 | Validation & Sign-off | Approved Requirements | 🟠 NDET | — |
| **1.5** | **Create Epic/Feature Ticket** | **JIRA Epic / Linear Issue** | ⚙️ **SW-DET** | `CREATE Epic` |
| **1.6** | **Transition Epic → In Discovery** | **Status Updated** | ⚙️ **SW-DET** | `TRANSITION: In Discovery` |

### 📐 Phase 2: Specification
| Step | Activity | Output | Nature | Ticket Operation |
|------|----------|--------|--------|------------------|
| 2.1 | Write Specification | Technical Specification | 🤖 **AI-DET** | — |
| 2.2 | Define Acceptance Criteria | Acceptance Criteria Document | 🤖 **AI-DET** | — |
| 2.3 | Specification Review | Reviewed Spec | 🟠 NDET | — |
| 2.4 | Specification Approval | **Approved Specification** ✓ | ⚙️ **SW-DET** | — |
| **2.5** | **Create Spec Sub-tasks** | **Sub-tasks for each spec section** | ⚙️ **SW-DET** | `CREATE Sub-tasks` |
| **2.6** | **Transition Epic → In Specification** | **Status Updated** | ⚙️ **SW-DET** | `TRANSITION: In Specification` |

### 🎨 Phase 3: Design
| Step | Activity | Output | Nature | Ticket Operation |
|------|----------|--------|--------|------------------|
| 3.1 | Architecture Design | Architecture Document | 🟠 NDET | — |
| 3.2 | Technical Design | Technical Design Doc | 🤖 **AI-DET** | — |
| 3.3 | UI/UX Design | Design Mockups/Prototypes | 🟠 NDET | — |
| 3.4 | Design Review | Reviewed Design | 🟠 NDET | — |
| 3.5 | Design Approval | **Approved Design** ✓ | ⚙️ **SW-DET** | — |
| **3.6** | **Create Design Sub-tasks** | **Sub-tasks for each design deliverable** | ⚙️ **SW-DET** | `CREATE Sub-tasks` |
| **3.7** | **Link Design Docs to Epic** | **Traceability Established** | ⚙️ **SW-DET** | `COMMENT + LINK` |

### 💻 Phase 4: Implementation (Spec-Driven) — **Dual-Loop + SW-DET Guards**
| Step | Activity | Output | Nature | Iteration | Ticket Operation |
|------|----------|--------|--------|-----------|------------------|
| 4.1 | **Write Specs/Tests First** | Test Cases / Specs | 🤖 **AI-DET** | **Outer loop entry** | — |
| **4.2** | **Review Specs/Tests** | **Validated Specs** | 🤖 **AI-DET** + 🟠 **NDET** | **Outer loop gate** | — |
| 4.3 | {Specs Valid?} | Decision | 🤖 **AI-DET** | **Outer loop condition** | — |
| 4.4 | Implement to Spec | Working Code | 🤖 **AI-DET** | **Inner loop** | — |
| **4.5** | **Create PR + Link to Epic** | **PR Created with Traceability** | ⚙️ **SW-DET** | — | `CREATE PR` `LINK to Epic` |
| **4.6** | **🛡️ Gate 1: Test Count Baseline** | **Pass/Fail** | ⚙️ **SW-DET** | **Guard** | — |
| **4.7** | **🛡️ Gate 2: Mutation Score** | **Pass/Fail** | ⚙️ **SW-DET** | **Guard** | — |
| **4.8** | **🛡️ Gate 3: Test Diff Integrity** | **Pass/Fail** | ⚙️ **SW-DET** | **Guard** | — |
| 4.9 | Run Tests | Test Results | ⚙️ **SW-DET** | **Inner loop gate** | — |
| 4.10 | {Tests Pass?} | Decision | ⚙️ **SW-DET** | **Inner loop condition** | — |
| 4.11 | **Validate Against Acceptance Criteria** | **Behavior Verified** | 🤖 **AI-DET** + 🟠 **NDET** | **Outer loop gate** | — |
| 4.12 | {Behavior Correct?} | Decision | 🤖 **AI-DET** + 🟠 **NDET** | **Outer loop condition** | — |
| 4.13 | **Iterate Until Pass** | **Working Implementation** ✓ | ⚙️ **SW-DET** | **Both loops** | — |
| **4.14** | **Merge PR + Transition → Code Review** | **Code Integrated** | ⚙️ **SW-DET** | — | `MERGE PR` `TRANSITION: Code Review` |

#### 🔄 Dual Iteration Loops

```mermaid
flowchart TD
    subgraph "OUTER LOOP: Spec Validation"
        T[📝 Write Specs/Tests] --> TR[🔍 Review Specs/Tests]
        TR --> TV{Specs Valid?}
        TV -->|No| T
        TV -->|Yes| U[💻 Implement]
    end
    
    subgraph "INNER LOOP: Implementation"
        U --> G1[🛡️ Gate 1: Test Count]
        G1 --> G2[🛡️ Gate 2: Mutation]
        G2 --> G3[🛡️ Gate 3: Diff Integrity]
        G3 --> V[🧪 Run Tests]
        V --> W{Tests Pass?}
        W -->|No| U
        W -->|Yes| VA[✅ Validate Behavior]
    end
    
    VA --> VB{Behavior Correct?}
    VB -->|No| T
    VB -->|Yes| X[✅ Complete]
    
    classDef outer fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    classDef inner fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
    classDef gate fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
    classDef guard fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,stroke-dasharray: 5 5
    class T,TR,VA outer
    class U,V inner
    class TV,W,VB gate
    class G1,G2,G3 guard
```

#### 🛡️ Three SW-DET Guards (AI Cannot Bypass)

| Gate | Mechanism | What It Catches | Threshold |
|------|-----------|-----------------|-----------|
| **1. Test Count Baseline** | `git diff` + assertion count vs baseline | Deleted tests, commented tests, removed assertions | Assertion count ≥ baseline |
| **2. Mutation Score** | Stryker/Pitest mutant killing | Weakened assertions, missing edge cases, tautological tests | Kill rate ≥ 80% |
| **3. Test Diff Integrity** | AST compare: `before.test.ts` vs `after.test.ts` | Changed matchers, removed `expect`, added `skip`/`only` | Zero integrity violations |

#### 💥 Saga Compensation: Three Levels

| Level | Trigger | Compensation | Ticket Operations |
|-------|---------|--------------|-------------------|
| **Guard** (Test Integrity) | Any gate fails | Reject PR, comment violation, back to implementation | `COMMENT: Test tampering detected` `TRANSITION: Backlog` |
| **Inner** (Implementation) | Tests fail > 5 attempts | AI suggests spec fix → Human approves → Restart implementation | `COMMENT: Spec fix suggested` `TRANSITION: In Progress` |
| **Outer** (Spec Validation) | Specs invalid > 3 attempts | Abandon spec approach → Re-specify from requirements | `TRANSITION: Backlog` `COMMENT: Spec validation failed` `CREATE new sub-tasks` |

### ✅ Phase 5: Verification
| Step | Activity | Output | Nature | Ticket Operation |
|------|----------|--------|--------|------------------|
| 5.1 | Run Full Test Suite | Test Report | ⚙️ **SW-DET** | — |
| 5.2 | Code Review | Review Comments | 🤖 **AI-DET** | — |
| 5.3 | Acceptance Testing | Acceptance Report | 🟠 NDET | — |
| 5.4 | All Checks Pass | **Verified Build** ✓ | ⚙️ **SW-DET** | — |
| **5.5** | **Link Test Results, Transition → Ready for Staging** | **Staging Gate** | ⚙️ **SW-DET** | `COMMENT + LINK TEST RUN` `TRANSITION: Ready for Staging` |

#### 💥 Saga Compensation: Verification Failure
| Trigger | Compensation Steps | Ticket Operations |
|---------|-------------------|-------------------|
| Verification fails > 2 attempts | 1. Revert merge commit<br>2. Transition sub-tasks → Backlog<br>3. Comment failure on Epic | `REVERT MERGE` `TRANSITION: Backlog` `COMMENT` |

### 🚀 Phase 6: Delivery
| Step | Activity | Output | Nature | Ticket Operation |
|------|----------|--------|--------|------------------|
| 6.1 | Build & Package | Deployable Artifact | ⚙️ **SW-DET** | — |
| 6.2 | Deploy to Staging | Staging Deployment | ⚙️ **SW-DET** | — |
| **6.3** | **Comment Staging URL, Transition → Staging** | **Staging Ready** | ⚙️ **SW-DET** | `COMMENT + LINK STAGING URL` `TRANSITION: Staging` |
| 6.4 | Stakeholder Demo | Demo Feedback | 🟠 NDET | — |
| 6.5 | {Stakeholder Approved?} | Decision | 🟠 NDET | — |
| 6.6 | Deploy to Production | **Production Release** ✓ | ⚙️ **SW-DET** | — |
| **6.7** | **Comment Prod URL, Transition → Done** | **Release Complete** | ⚙️ **SW-DET** | `COMMENT + LINK PROD URL` `TRANSITION: Done` |

#### 💥 Saga Compensation: Stakeholder Rejection
| Trigger | Compensation Steps | Ticket Operations |
|---------|-------------------|-------------------|
| Stakeholder rejects in staging | 1. Rollback staging deploy<br>2. Transition Epic → In Progress<br>3. Comment rejection reason | `ROLLBACK DEPLOY` `TRANSITION: In Progress` `COMMENT` |

### 🔄 Phase 7: Feedback & Iterate
| Step | Activity | Output | Nature | Ticket Operation |
|------|----------|--------|--------|------------------|
| 7.1 | Monitor & Measure | Metrics & Logs | ⚙️ **SW-DET** | — |
| 7.2 | Collect Feedback | Feedback Items | 🟠 NDET | — |
| 7.3 | Prioritize Changes | Backlog Items | 🟠 NDET | — |
| 7.4 | {Changes Needed?} | Decision | 🟠 NDET | — |
| 7.5 | **Cycle Complete** | **Epic Closed** | ⚙️ **SW-DET** | `TRANSITION: Done` → `ARCHIVE` |
| **7.6** | **Close Epic, Archive** | **Ticket Lifecycle End** | ⚙️ **SW-DET** | `CLOSE EPIC` |

#### 💥 Saga Compensation: Major Pivot
| Trigger | Compensation Steps | Ticket Operations |
|---------|-------------------|-------------------|
| Major pivot required | 1. Create new Epic<br>2. Link old Epic as "Superseded by"<br>3. Close old Epic as "Superseded" | `CREATE NEW EPIC` `LINK: Supersedes` `CLOSE: Superseded` |

---

## Saga Compensation Summary Table

| Saga Boundary | Forward Action | Compensation Trigger | Compensation Actions | Ticket Compensation |
|---------------|----------------|---------------------|---------------------|---------------------|
| **Implementation (Guard)** | Code → Guards → Test | Any guard fails | Reject PR, back to implementation | Comment violation, transition Backlog |
| **Implementation (Inner)** | Code → Test → Pass | Max retries (5) | AI suggests spec fix, human approves, restart impl | Comment spec fix, transition In Progress |
| **Implementation (Outer)** | Specs → Impl → Validate | Max retries (3) | Abandon spec approach, re-specify from requirements | Transition Backlog, comment, new sub-tasks |
| **Verification** | Full suite → Review → Accept | Max retries (2) | Revert merge, reset branch | Revert merge, transition Backlog, comment |
| **Delivery (Staging)** | Deploy → Demo → Approve | Stakeholder rejects | Rollback deploy, reopen Epic | Rollback, transition In Progress, comment |
| **Feedback Loop** | Monitor → Learn → Decide | Major pivot | New Epic, supersede old | Create new Epic, link supersedes, close old |

---

## Automation Type Distribution (Updated)

```mermaid
pie title Step Classification Distribution (with Tickets + Dual Loop + Guards)
    "🟠 Non-Deterministic (Human)" : 22
    "🤖 AI-Driven Deterministic" : 28
    "⚙️ Software-Driven Deterministic" : 50
```

| Phase | 🟠 NDET | 🤖 AI-DET | ⚙️ SW-DET | Primary Automation |
|-------|---------|-----------|-----------|-------------------|
| Discovery & Requirements | 4 | 1 | 2 | AI for docs, SW for tickets |
| Specification | 2 | 2 | 2 | AI for specs, SW for tickets/gates |
| Design | 4 | 1 | 2 | AI for tech design, SW for tickets |
| **Implementation** | 0 | **5** | **10** | **AI codes/reviews specs, SW tests + tickets + guards** |
| **Verification** | 1 | 1 | **4** | **SW tests + tickets + gates** |
| **Delivery** | 1 | 0 | **6** | **Full CI/CD + ticket automation** |
| Feedback & Iterate | 3 | 0 | 3 | SW for monitoring + tickets |

---

## Key Insight: Tickets Make the Saga Real

```mermaid
flowchart LR
    subgraph "🟠 HUMAN JUDGMENT (NDET)"
        A[🎯 Discovery] --> B[📐 Specify]
        H[🔄 Learn] --> A
    end
    
    subgraph "🤖 AI AUTOMATION (AI-DET)"
        B --> C[📝 Generate Specs]
        C --> D[🧪 Generate Tests]
        D --> E[💻 Generate Code]
        E --> F[🔍 AI Code Review]
    end
    
    subgraph "⚙️ SOFTWARE AUTOMATION (SW-DET)"
        F --> G[🛡️ Guard 1: Count]
        G --> G2[🛡️ Guard 2: Mutation]
        G2 --> G3[🛡️ Guard 3: Diff]
        G3 --> I[🧪 Run Tests]
        I --> J[📦 Build]
        J --> K[🚀 Deploy]
        K --> L[📊 Monitor]
    end
    
    subgraph "🎫 TICKET SAGA LOG (SW-DET)"
        T1[CREATE Epic] --> T2[TRANSITION: In Progress]
        T2 --> T3[LINK PR]
        T3 --> T4[TRANSITION: Done]
        T4 --> T5[TRANSITION: Staging]
        T5 --> T6[TRANSITION: Done/Closed]
    end
    
    L --> H
    T6 -.->|Compensation| T2
    
    classDef ndet fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    classDef ai fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    classDef sw fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
    classDef ticket fill:#e0f2f1,stroke:#00695c,stroke-width:2px
    class A,B,H ndet
    class C,D,E,F ai
    class G,G2,G3,I,J,K,L sw
    class T1,T2,T3,T4,T5,T6 ticket
```

**The ticket system IS the saga log:**
- Every `TRANSITION` = saga step forward
- Every `COMMENT`/`LINK` = saga evidence
- Every compensation = explicit `TRANSITION` back + `COMMENT` explaining why
- **Audit trail is automatic** — no separate logging needed

---

## Legend

| Symbol | Category | Description | Examples |
|--------|----------|-------------|----------|
| 🟠 **NDET** | **Non-Deterministic** | Human judgment, creativity, accountability required | Interviews, design decisions, approvals, prioritization |
| 🤖 **AI-DET** | **AI-Driven Deterministic** | Deterministic output; AI generates/assists (LLMs, agents, copilots) | Spec writing, test generation, code implementation, code review |
| ⚙️ **SW-DET** | **Software-Driven Deterministic** | Deterministic output; traditional automation (scripts, CI/CD, runners) | Test execution, builds, deployments, monitoring, **ticket operations**, **guards**, gates |
| ✓ | **Quality Gate** | Explicit checkpoint requiring pass before proceeding | Spec approval, design approval, test pass, deploy approval |
| 🔄 | **Feedback Loop** | Returns to earlier phase based on learning | Retrospective, monitoring alerts, stakeholder feedback |
| 💥 | **Saga Compensation** | Explicit undo of forward actions + ticket reversal | Close PR, revert merge, rollback deploy, transition tickets back |
| 🛡️ | **SW-DET Guard** | Immutable integrity check AI cannot bypass | Test count, mutation score, test diff integrity |

---

*This diagram can be rendered in any Markdown viewer that supports Mermaid (GitHub, GitLab, Notion, Obsidian, VS Code with Mermaid extension, etc.)*
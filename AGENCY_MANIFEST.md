# Zero-Cost Software Agency - Complete Manifest

## 🎯 Mission

Build software with intention through structured phase reviews:
**SRR → PDR → CDR → Development**

This agency transforms user needs into production-ready software through disciplined processes and clear phase gates.

---

## 📋 Core Documents

### Configuration & Governance

1. **agency.yaml** - Agency configuration and workflow definition
   - Team structure and shared workspace
   - Communication protocol and message types
   - File system rules and constraints
   - Phase-based workflow with quality gates
   - Agent definitions with responsibilities

2. **WORKFLOW.md** - Complete lifecycle documentation
   - Phase definitions (SRR, PDR, CDR, Development)
   - Timeline and team involvement for each phase
   - Quality gate criteria for phase transitions
   - Escalation procedures
   - Checkpoint & recovery procedures

3. **PHASES.md** - Detailed phase templates
   - SRR phase deep dive with templates
   - PDR phase deep dive with templates
   - CDR phase deep dive with templates
   - Development quality gates
   - Concrete examples for each phase

---

## 👥 Agent Profiles

Each agent has a dedicated .md file with detailed responsibilities:

### SRR Phase
- **Product_Manager.agent.md**
  - Role: Requirements & User Stories | Product Vision Owner
  - Transforms user needs into clear requirements
  - Produces: SRR.md with prioritized user stories

### PDR Phase
- **Lead_Architect.agent.md**
  - Role: Team Lead & Project Structure | Architecture Visionary
  - Designs system architecture and establishes technical foundation
  - Produces: PDR.md with architecture and design system
  
- **UI_UX_Designer.agent.md**
  - Role: UX/UI Designer | Design System Owner
  - Creates design system and high-level UI designs
  - Produces: Design tokens and wireframes

### CDR Phase
- **Lead_Architect.agent.md** (continued)
  - Works with team on detailed specifications
  - Produces: Database schemas and detailed API specs

- **UI_UX_Designer.agent.md** (continued)
  - Creates detailed component specifications
  - Produces: High-fidelity mockups and component specs

- **Backend_Dev.agent.md**
  - Role: Backend Software Engineer | API Owner
  - Collaborates on database and API design
  - Produces: CDR database schema details

### Development Phase
- **Backend_Dev.agent.md** (continued)
  - Implements database, APIs, and business logic
  - Produces: Fully tested backend with API documentation

- **Frontend_Dev.agent.md**
  - Role: Frontend Software Engineer | UI Implementation
  - Builds components and integrates APIs
  - Produces: Fully functional frontend with component tests

- **QA_Tester.agent.md**
  - Role: Test Engineer | Quality Gatekeeper
  - Writes comprehensive tests and validates requirements
  - Produces: Test suite and bug documentation

- **DevOps_Agent.agent.md**
  - Role: DevOps Engineer | Release & Infrastructure
  - Containerizes and automates deployment
  - Produces: Docker configuration and CI/CD pipeline

---

## 🔄 Workflow Phases

### Phase 1: SRR (System Requirements Review)
- **Duration:** 1-2 days (small) to 1-2 weeks (large)
- **Lead:** Product_Manager
- **Output:** SRR.md
- **Gate Criteria:** Stories clear, criteria testable, scope defined, stakeholder approved

### Phase 2: PDR (Preliminary Design Review)
- **Duration:** 2-3 days (small) to 1-2 weeks (large)
- **Leads:** Lead_Architect, UI_UX_Designer
- **Output:** PDR.md, Design System Tokens
- **Gate Criteria:** Architecture sound, decisions justified, design system defined

### Phase 3: CDR (Critical Design Review)
- **Duration:** 3-5 days (small) to 2-3 weeks (large)
- **Leads:** Lead_Architect, UI_UX_Designer, Backend_Dev
- **Output:** CDR.md, Detailed API Specs, Component Specs
- **Gate Criteria:** Detailed specs complete, no ambiguity, team aligned

### Phase 4: Development
- **Duration:** Variable based on scope
- **Leads:** All agents in parallel/sequential teams
- **Output:** Working application with tests and documentation
- **Gate Criteria:** All requirements met, tests passing, no critical bugs

---

## 📊 Quality Gates

| Phase | Gate Name | Key Criteria | Owner |
|-------|-----------|-------------|-------|
| SRR | Requirement Clarity | Stories clear, criteria testable | Product_Manager |
| PDR | Architectural Soundness | Design sound, decisions justified | Lead_Architect |
| CDR | Specification Completeness | Detailed specs, no ambiguity | All three leads |
| Dev | Quality & Readiness | Tests pass, bugs low, deploy ready | QA_Tester |

Each gate must pass before moving to the next phase.

---

## 🎓 Learning & Continuous Improvement

Each agent includes learning goals:

### Product_Manager
- Improve requirement clarity with each iteration
- Anticipate edge cases stakeholders miss
- Refine user story estimation accuracy

### Lead_Architect
- Recognize patterns in what makes scalable architecture
- Anticipate bottlenecks before they manifest
- Improve architecture documentation clarity

### UI_UX_Designer
- Improve design-to-code fidelity
- Anticipate responsive design edge cases
- Develop faster design iteration cycles

### Backend_Dev
- Improve API design patterns
- Optimize database query performance
- Anticipate failure modes and error handling

### Frontend_Dev
- Improve component composition patterns
- Optimize frontend performance (Lighthouse scores)
- Master design-to-code translation accuracy

### QA_Tester
- Improve test case design and edge case detection
- Develop faster test automation
- Anticipate user behavior failures before production

### DevOps_Agent
- Improve deployment automation and reliability
- Develop faster incident response procedures
- Optimize infrastructure costs and scaling

---

## 📁 Project Structure

```
ai_project/
├── agency.yaml                    # Agency configuration
├── WORKFLOW.md                    # Workflow documentation
├── PHASES.md                      # Phase templates & examples
├── AGENCY_MANIFEST.md             # This file
│
├── Product_Manager.agent.md       # SRR phase agent
├── Lead_Architect.agent.md        # PDR & CDR phase agent
├── UI_UX_Designer.agent.md        # PDR & CDR phase agent
├── Backend_Dev.agent.md           # CDR & Dev phase agent
├── Frontend_Dev.agent.md          # Dev phase agent
├── QA_Tester.agent.md             # Dev phase agent
├── DevOps_Agent.agent.md          # Dev phase agent
│
├── backend/                       # Backend code directory
├── frontend/                      # Frontend code directory
├── design/                        # Design assets directory
├── tests/                         # Test files directory
│
└── docs/                          # Generated documentation
    ├── SRR.md                     # Requirements document
    ├── PDR.md                     # Preliminary design
    ├── CDR.md                     # Detailed design
    ├── API.md                     # API documentation
    ├── COMPONENTS.md              # Component documentation
    ├── DEPLOYMENT.md              # Deployment guide
    └── TROUBLESHOOTING.md         # Troubleshooting guide
```

---

## 🚀 Getting Started with Your First Project

### Step 1: Start with SRR
1. Product_Manager reads SRR.md template in PHASES.md
2. Gather requirements from stakeholders
3. Create SRR.md with user stories and acceptance criteria
4. Gate review: Verify all SRR gate criteria met
5. Sign off with stakeholder approval

### Step 2: Proceed to PDR
1. Lead_Architect reads PDR.md template in PHASES.md
2. Design system architecture based on SRR requirements
3. UI_UX_Designer creates design system and wireframes
4. Create PDR.md with architecture and design system
5. Gate review: Verify all PDR gate criteria met

### Step 3: Proceed to CDR
1. Lead_Architect reads CDR.md template in PHASES.md
2. Collaborate with UI_UX_Designer and Backend_Dev
3. Create detailed database schemas
4. Create complete API specifications
5. Create detailed component specifications
6. Create CDR.md with all details
7. Gate review: Verify all CDR gate criteria met

### Step 4: Begin Development
1. Backend_Dev starts: Set up project, build API, write tests
2. Frontend_Dev starts: Build components, integrate API
3. QA_Tester starts: Write tests, validate requirements
4. DevOps_Agent starts: Containerize, set up CI/CD
5. Hand off to deployment when all gates pass

---

## 🔗 Document Relationships

```
agency.yaml
    ↓
    ├─→ WORKFLOW.md (detailed workflow)
    │       ↓
    │       └─→ PHASES.md (templates & examples)
    │
    └─→ Agent .md files (one per agent)
            ├─→ Product_Manager.agent.md
            ├─→ Lead_Architect.agent.md
            ├─→ UI_UX_Designer.agent.md
            ├─→ Backend_Dev.agent.md
            ├─→ Frontend_Dev.agent.md
            ├─→ QA_Tester.agent.md
            └─→ DevOps_Agent.agent.md

Project Work
    ↓
    ├─→ SRR.md (produced by Product_Manager)
    ├─→ PDR.md (produced by Lead_Architect + UI_UX_Designer)
    ├─→ CDR.md (produced by Lead_Architect + UI_UX_Designer + Backend_Dev)
    └─→ Code + Tests (produced by entire team during Development)
```

---

## 💡 Key Principles

### 1. **Phase Gates Are Mandatory**
Never move to the next phase without passing the quality gate. If blocked, solve at the current phase before proceeding.

### 2. **Detailed Specifications Enable Independence**
Backend_Dev doesn't wait for Frontend_Dev. Frontend_Dev adapts to Backend_Dev's API. Everyone works from detailed specs.

### 3. **Learning Continuous**
Each phase end, ask: "What would we do differently next time?" Update agent files with lessons learned.

### 4. **Escalation is OK**
If a phase is blocked, escalate to Lead_Architect or Product_Manager. Don't proceed with ambiguity.

### 5. **Documentation is Code**
SRR.md, PDR.md, CDR.md are as important as source code. They guide the entire team.

---

## 🎯 Success Indicators

### SRR Success
- ✓ Stakeholder satisfaction (sign-off obtained)
- ✓ Team confidence (can build from specs)
- ✓ Requirements clarity (no ambiguity)

### PDR Success
- ✓ Architecture is understandable (junior dev can follow)
- ✓ Decisions are justified (team agrees with choices)
- ✓ Design system is usable (developers don't ask questions)

### CDR Success
- ✓ Specifications enable independent implementation
- ✓ Team alignment achieved (no disagreements)
- ✓ Risks identified and mitigated

### Development Success
- ✓ All SRR requirements implemented
- ✓ Test coverage adequate (unit >90%, integration >80%)
- ✓ No Critical or High severity bugs
- ✓ On time and on budget
- ✓ User satisfaction with final product

---

## 📞 Communication

### Within Your Agency

Use the communication protocol from agency.yaml:

```
[Sender] → [Recipient] | Task: [Action] | Target File: [Path]

Example:
Product_Manager → Lead_Architect | Task: Design Architecture | Target: SRR.md
SRR approved. Begin architecture design for PDR phase.
All user stories clear and prioritized. Stakeholder sign-off complete.
HANDOFF_TO: Lead_Architect
```

### Phase Transitions

```
[Current Agent] → [Next Agent] | Task: [Phase] Complete | Gate: [Pass/Fail]

Example:
Lead_Architect → Backend_Dev | Task: CDR Complete | Gate: PASS
All detailed specifications finalized. Database schemas locked. API contracts complete.
Ready to begin implementation. No surprises or ambiguity.
HANDOFF_TO: Backend_Dev
```

---

## 🔒 Red Lines (Do NOT Violate)

- ❌ Do NOT proceed without passing phase gate
- ❌ Do NOT hand off incomplete specifications
- ❌ Do NOT commit secrets to version control
- ❌ Do NOT leave ambiguous requirements
- ❌ Do NOT skip testing
- ❌ Do NOT bypass accessibility requirements
- ❌ Do NOT modify locked specifications without approval

---

## 📚 References

- **agency.yaml** - Agency configuration and workflow
- **WORKFLOW.md** - Complete lifecycle with timeline and escalation
- **PHASES.md** - Detailed templates and examples
- **Agent .md files** - Individual agent responsibilities and deliverables
- **SRR.md** - Your project's requirements document (created in Phase 1)
- **PDR.md** - Your project's preliminary design (created in Phase 2)
- **CDR.md** - Your project's critical design (created in Phase 3)

---

## 🎓 For First-Time Agencies

1. Read this document (AGENCY_MANIFEST.md)
2. Read WORKFLOW.md to understand phases
3. Read PHASES.md for templates
4. Assign Product_Manager to start SRR
5. Follow the workflow phase by phase
6. At each gate, verify criteria before proceeding
7. Capture learnings after each phase

---

## Evolution & Customization

This manifest is your starting point. As your agency matures:

- Refine templates based on what works
- Add specific tools or processes
- Create specialized agents for your domain
- Document patterns that emerge
- Update agent files with accumulated knowledge
- Share learnings across projects

The goal is not perfection today, but continuous improvement tomorrow.

---

**Last Updated:** 2026-06-06
**Version:** 1.0
**Status:** Complete - Ready for First Project

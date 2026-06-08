# 📚 Agency Documentation Index

## 🚀 Start Here

**New to the agency? Read these first (in order):**

1. **QUICKSTART.md** ⚡
   - 5-minute overview of the entire process
   - Perfect for first-time orientation
   - Follow the "Your First Week" section

2. **AGENCY_MANIFEST.md** 📋
   - Complete introduction to your agency
   - Mission statement and core principles
   - Document relationships and navigation

3. **README.md** 📖
   - Project overview
   - Summary of what was created
   - Getting help resources

---

## 📚 Core Documentation

### Understanding the Workflow

**WORKFLOW.md** (18KB) - *The Complete Lifecycle*
- Detailed explanation of all 4 phases
- Timeline expectations for each phase
- Quality gate criteria
- Escalation procedures
- Checkpoint and recovery procedures
- Success metrics for each phase

**PHASES.md** (19KB) - *Templates & Examples*
- SRR phase deep dive with template
- PDR phase deep dive with template
- CDR phase deep dive with template
- Development quality gates
- Concrete examples for each phase
- Gate checklists

### Configuration

**agency.yaml** (13KB) - *Agency Configuration*
- Team definition and shared workspace
- Communication protocol
- File system rules
- Directory mapping
- Execution rules
- Phase-based workflow order
- Agent definitions with capabilities

---

## 👥 Agent Profiles

Each agent has a detailed profile explaining their role, responsibilities, and how to succeed:

### SRR Phase (System Requirements Review)
**Product_Manager.agent.md** (3.7KB)
- Role: Requirements & User Stories | Product Vision Owner
- Responsibilities: Transform user needs into clear requirements
- Deliverables: SRR.md
- Learning goals: Improve requirement clarity
- Red lines: No ambiguous criteria

### PDR Phase (Preliminary Design Review)
**Lead_Architect.agent.md** (5.6KB)
- Role: Team Lead & Project Structure | Architecture Visionary
- Responsibilities: Design architecture and establish technical foundation
- Deliverables: PDR.md, Design System Tokens
- Learning goals: Recognize scalable architecture patterns
- Red lines: No ambiguous architectural decisions

**UI_UX_Designer.agent.md** (5.7KB)
- Role: UX/UI Designer | Design System Owner
- Responsibilities: Create design system and wireframes
- Deliverables: Design tokens, wireframes, style guides
- Learning goals: Improve design-to-code fidelity
- Red lines: No incomplete design systems

### CDR Phase (Critical Design Review)
*(Lead_Architect, UI_UX_Designer, Backend_Dev collaborate)*

**Backend_Dev.agent.md** (5.5KB)
- Role: Backend Software Engineer | API Owner
- Responsibilities: CDR database design, API specification
- Deliverables: Database schemas, OpenAPI specs
- Learning goals: Improve API design patterns
- Red lines: No untested database schemas

### Development Phase (All agents)
**Backend_Dev.agent.md** (continued)
- Responsibilities: Implement backend, write tests
- Deliverables: API, database, unit & integration tests

**Frontend_Dev.agent.md** (5.4KB)
- Role: Frontend Software Engineer | UI Implementation
- Responsibilities: Build components, integrate APIs
- Deliverables: Components, component tests
- Learning goals: Master design-to-code accuracy
- Red lines: Don't request API changes; adapt your code

**QA_Tester.agent.md** (5.0KB)
- Role: Test Engineer | Quality Gatekeeper
- Responsibilities: Write tests, validate requirements
- Deliverables: Test suite, bug reports
- Learning goals: Improve edge case detection
- Red lines: No handing tasks back; patch what you can

**DevOps_Agent.agent.md** (5.8KB)
- Role: DevOps Engineer | Release & Infrastructure
- Responsibilities: Containerize, automate deployment
- Deliverables: Docker config, CI/CD pipeline, runbooks
- Learning goals: Improve deployment automation
- Red lines: No secrets in version control

---

## �� Phase Guides

### Phase 1: SRR
- **Focus:** Understanding user needs
- **Lead:** Product_Manager
- **Duration:** 1-2 days (small) to 1-2 weeks (large)
- **Output:** SRR.md
- **Template:** In PHASES.md
- **Gate:** Stories clear, criteria testable, stakeholder approved

### Phase 2: PDR
- **Focus:** High-level system design
- **Leads:** Lead_Architect, UI_UX_Designer
- **Duration:** 2-3 days (small) to 1-2 weeks (large)
- **Output:** PDR.md + Design System Tokens
- **Template:** In PHASES.md
- **Gate:** Architecture sound, decisions justified

### Phase 3: CDR
- **Focus:** Detailed specifications
- **Leads:** All three leads collaborate
- **Duration:** 3-5 days (small) to 2-3 weeks (large)
- **Output:** CDR.md + API Spec + Component Specs
- **Template:** In PHASES.md
- **Gate:** Detailed specs complete, no ambiguity

### Phase 4: Development
- **Focus:** Implementation, testing, deployment
- **Leads:** All agents in parallel/sequential
- **Duration:** Varies by scope
- **Output:** Working software with tests & docs
- **Teams:** Backend, Frontend, QA, DevOps
- **Gate:** All requirements met, no critical bugs

---

## 🔍 How to Use This Documentation

### "I'm starting a new project"
1. Read QUICKSTART.md
2. Read PHASES.md (SRR section)
3. Give Product_Manager.agent.md to Product_Manager
4. Point them to SRR template in PHASES.md
5. Set gate review date

### "I need to know what agent X should do"
1. Read [Agent_Name].agent.md
2. Check their responsibilities for current phase
3. See their learning goals
4. Check their red lines (what NOT to do)

### "I need a template for [deliverable]"
1. Go to PHASES.md
2. Find the phase section
3. Look for "Template" heading
4. Copy-paste and fill in your details

### "I'm stuck and need escalation"
1. Read WORKFLOW.md "Escalation" section
2. Identify who should be escalated to
3. Document what's blocking
4. Escalate to Lead_Architect or Product_Manager

### "I want to understand the whole agency"
1. Read AGENCY_MANIFEST.md
2. Read WORKFLOW.md
3. Read agency.yaml for configuration
4. Scan all agent .md files to understand team

---

## 📋 Quality Gates at a Glance

| Phase | Gate | Key Criteria |
|-------|------|-------------|
| **SRR** | Requirement Clarity | ✓ Stories clear ✓ Criteria testable ✓ Scope defined |
| **PDR** | Architectural Soundness | ✓ Design sound ✓ Decisions justified ✓ Design system defined |
| **CDR** | Specification Completeness | ✓ Detailed specs ✓ No ambiguity ✓ Team aligned |
| **Dev** | Quality & Readiness | ✓ Tests pass ✓ No critical bugs ✓ Deploy ready |

---

## 🎓 Learning Resources

Each agent file includes:

- **Learning Goals** - What to focus on improving
- **Questions to Ask Yourself** - Reflection prompts
- **Red Lines** - What NOT to do
- **Success Criteria** - How to know you're done

Review these regularly to improve your craft!

---

## 🔗 Document Relationships

```
agency.yaml (top-level config)
    ↓
    ├─→ QUICKSTART.md (5-min intro)
    ├─→ AGENCY_MANIFEST.md (full intro)
    ├─→ WORKFLOW.md (lifecycle)
    ├─→ PHASES.md (templates)
    │
    └─→ Agent .md files:
        ├─→ Product_Manager.agent.md (SRR)
        ├─→ Lead_Architect.agent.md (PDR & CDR)
        ├─→ UI_UX_Designer.agent.md (PDR & CDR)
        ├─→ Backend_Dev.agent.md (CDR & Dev)
        ├─→ Frontend_Dev.agent.md (Dev)
        ├─→ QA_Tester.agent.md (Dev)
        └─→ DevOps_Agent.agent.md (Dev)
```

---

## 📏 Document Sizes

| Document | Size | Purpose |
|----------|------|---------|
| QUICKSTART.md | 6KB | 5-minute orientation |
| AGENCY_MANIFEST.md | 14KB | Complete introduction |
| README.md | 10KB | Project overview |
| WORKFLOW.md | 18KB | Lifecycle documentation |
| PHASES.md | 19KB | Templates & examples |
| agency.yaml | 13KB | Configuration |
| Agent files (7 total) | 37KB | Individual guidance |
| **TOTAL** | **~117KB** | Complete guidance system |

---

## ✅ Checklist for Getting Started

- [ ] Read QUICKSTART.md
- [ ] Read AGENCY_MANIFEST.md
- [ ] Understand the 4 phases (WORKFLOW.md)
- [ ] See the templates (PHASES.md)
- [ ] Assign roles to team members
- [ ] Give each agent their .md file
- [ ] Start SRR phase with Product_Manager
- [ ] Follow quality gates through each phase
- [ ] Celebrate when you reach production! 🎉

---

## 🆘 Getting Help

**"What should I read?"**
- Start with: QUICKSTART.md → AGENCY_MANIFEST.md

**"What should [agent] do?"**
- Read: [Agent_Name].agent.md

**"What's the template for [deliverable]?"**
- Find in: PHASES.md (matching phase section)

**"How do I know if I'm ready for next phase?"**
- Check: Quality gates in WORKFLOW.md

**"What if we're blocked?"**
- See: Escalation procedures in WORKFLOW.md

**"What if requirements change?"**
- See: "Handling Changes Mid-Project" in WORKFLOW.md

---

## 📞 Contact & Questions

If questions arise:
1. Check relevant .md file
2. Search WORKFLOW.md for similar scenarios
3. Review PHASES.md examples
4. Escalate to Lead_Architect or Product_Manager

---

## 🎯 Your Agency Mission

**Build software with intention through structured phase reviews:**
- SRR (System Requirements Review)
- PDR (Preliminary Design Review)
- CDR (Critical Design Review)
- Development (Build, Test, Deploy)

Each phase has clear gates. No proceeding without quality approval.

---

**Status:** ✅ Complete & Ready  
**Version:** 1.0  
**Last Updated:** 2026-06-06

---

*This index helps you navigate your comprehensive software agency documentation. 
Start with QUICKSTART.md and follow the suggestions above. Happy building!* 🚀

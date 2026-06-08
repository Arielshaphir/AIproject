# 🚀 Agency Quickstart - Your First Project

## 5-Minute Overview

Your agency follows this path:

```
┌─────────────────────────────────────────────────────────────────┐
│  SRR (Requirements)  →  PDR (Design)  →  CDR (Details)  →  Dev  │
│       ↓                    ↓                 ↓                ↓   │
│    SRR.md             PDR.md            CDR.md          Code+Tests│
│                      Design System   Detailed Specs     + Docs    │
│                      API Design      API Spec           + Deploy  │
│                                      DB Schema                    │
│                                      Component Specs              │
└─────────────────────────────────────────────────────────────────┘
```

Each phase has:
- ✓ Clear deliverables
- ✓ Quality gate criteria
- ✓ Specific agents leading
- ✓ Templates in PHASES.md

---

## Phase Quick Reference

### SRR Phase (System Requirements Review)
**Lead:** Product_Manager  
**Duration:** 1-2 days (small) to 1-2 weeks (large)  
**Output:** SRR.md

**What to do:**
1. Interview stakeholders
2. Write user stories in "As a [user], I want [feature], so that [benefit]" format
3. Write acceptance criteria for each (Gherkin: Given/When/Then)
4. Define scope explicitly (IN and OUT)
5. Get stakeholder sign-off

**Gate Criteria:**
- [ ] Every story has 3+ acceptance criteria
- [ ] All criteria are testable
- [ ] Scope boundaries clear
- [ ] Stakeholder approved

**Then hand off to:** PDR phase (Lead_Architect + Designer)

---

### PDR Phase (Preliminary Design Review)
**Leads:** Lead_Architect, UI_UX_Designer  
**Duration:** 2-3 days (small) to 1-2 weeks (large)  
**Output:** PDR.md + Design System Tokens

**What to do:**
1. Design system architecture (boxes and arrows diagram)
2. Choose technology stack (with reasoning)
3. Design high-level API endpoints
4. Create design system (colors, typography, spacing)
5. Create wireframes for key screens
6. Pre-create all directories (frontend/, backend/, design/, tests/)

**Gate Criteria:**
- [ ] Architecture diagram clear
- [ ] Technology stack justified
- [ ] API sufficient for parallel development
- [ ] Design system tokens defined
- [ ] Directory structure ready

**Then hand off to:** CDR phase (all three leads)

---

### CDR Phase (Critical Design Review)
**Leads:** Lead_Architect, UI_UX_Designer, Backend_Dev  
**Duration:** 3-5 days (small) to 2-3 weeks (large)  
**Output:** CDR.md + Detailed API Spec + Component Specs

**What to do:**
1. Design detailed database schema (ER diagram)
2. Write complete API specification (OpenAPI/Swagger)
3. Create high-fidelity mockups for every screen
4. Specify component states (default, hover, active, disabled, loading, error)
5. Document accessibility requirements (WCAG level)
6. Define security architecture
7. Establish performance benchmarks

**Gate Criteria:**
- [ ] Database schema final with ER diagram
- [ ] OpenAPI specification complete
- [ ] Component specs include all states
- [ ] Accessibility requirements specific
- [ ] Security architecture reviewed
- [ ] No ambiguity remains

**Then hand off to:** Development phase (all agents)

---

### Development Phase
**All agents working in parallel/sequential waves**

#### Backend_Dev Phase
1. Set up project structure
2. Create database and migrations
3. Implement API endpoints
4. Write business logic
5. Write unit tests (>90% coverage)
6. Write integration tests
7. Create API documentation

**Hand off:** To Frontend_Dev when API is stable

#### Frontend_Dev Phase
1. Set up project structure
2. Build components from design specs
3. Integrate with Backend API
4. Write component tests (>80%)
5. Optimize performance (Lighthouse >90)
6. Implement responsive design

**Hand off:** To QA_Tester when components complete

#### QA_Tester Phase
1. Write comprehensive test plan
2. Run all tests (unit, integration, e2e)
3. Test all SRR requirements
4. Document bugs in bug_report.log
5. Patch trivial bugs
6. Verify no critical bugs remain

**Hand off:** To DevOps_Agent when tests passing

#### DevOps_Agent Phase
1. Containerize backend and frontend
2. Create docker-compose.yml
3. Set up CI/CD pipeline
4. Configure monitoring and logging
5. Test deployment
6. Document procedures

**Done!** Application is production-ready

---

## For Each Phase - Three Simple Questions

### Before Starting Phase
- Q1: "Do we have all the prerequisites from the previous phase?"
- Q2: "Does the team understand what this phase will produce?"
- Q3: "Do we have the right people assigned?"

### During the Phase
- Q1: "Are we following the template from PHASES.md?"
- Q2: "Are we meeting the deliverables?"
- Q3: "Are we ready for gate review?"

### At Gate Review
- Q1: "Do all gate criteria have checkmarks?"
- Q2: "Is the deliverable of high quality?"
- Q3: "Do we have team buy-in to proceed?"

---

## Templates Location

All templates are in **PHASES.md**:

- **SRR.md template** - Section: "SRR Phase Deep Dive"
- **PDR.md template** - Section: "PDR Phase Deep Dive"
- **CDR.md template** - Section: "CDR Phase Deep Dive"

Just copy-paste and fill in your project details.

---

## Agent Quick Reference

| Agent | Phase(s) | Produces | Key Responsibility |
|-------|----------|----------|-------------------|
| Product_Manager | SRR | SRR.md | Clear requirements |
| Lead_Architect | PDR, CDR | PDR.md, CDR.md | Architecture & design |
| UI_UX_Designer | PDR, CDR | Design tokens, specs | Usable, beautiful UI |
| Backend_Dev | CDR, Dev | API, database, tests | Fast, tested backend |
| Frontend_Dev | Dev | UI components, tests | Works exactly like design |
| QA_Tester | Dev | Tests, bug report | Quality gatekeep |
| DevOps_Agent | Dev | Containers, deploy | Production ready |

---

## Handoff Template

When handing off between phases:

```
[SENDER] → [RECEIVER] | Task: [Phase] Complete | Gate: PASS

[Phase] is approved and locked.
Deliverable: [filename]
Key decisions: [list 3-5 key decisions made]
Blockers resolved: [if any]
Next steps: [what receiver should do first]

HANDOFF_TO: [Next Agent/Phase]
```

---

## Quality Gate Checklist

**For Each Gate:**
- [ ] All deliverables created
- [ ] All gate criteria verified
- [ ] No open questions
- [ ] Team alignment confirmed
- [ ] Stakeholder sign-off (where required)
- [ ] Proceed only if ALL checkboxes pass

**If blocked:**
- [ ] Identify the blocker
- [ ] Assign someone to fix it
- [ ] Don't proceed until fixed
- [ ] Escalate if needed

---

## Learning Moments

After each phase, capture learnings:

**What went well:**
- [List 2-3 things that worked]

**What was hard:**
- [List 2-3 things that were difficult]

**What we'd do differently:**
- [List 2-3 improvements for next time]

**Update:** Agent .md files with insights

---

## Your First Week

**Day 1-2: SRR**
- Product_Manager writes SRR.md using template
- Stakeholder interview and refinement
- Gate review and approval

**Day 3-4: PDR**
- Lead_Architect designs architecture
- UI_UX_Designer creates design system
- Gate review and approval

**Day 5-6: CDR**
- All three leads collaborate on detailed specs
- Database schema finalized
- API specification complete
- Component specs documented
- Gate review and approval

**Day 7 onwards: Development**
- All teams start building
- Follow development quality gates
- Deploy when ready

---

## Checklist for Project Start

- [ ] Read AGENCY_MANIFEST.md
- [ ] Read WORKFLOW.md
- [ ] Read PHASES.md for templates
- [ ] Assign Product_Manager to SRR
- [ ] Give them Product_Manager.agent.md
- [ ] Point them to SRR template in PHASES.md
- [ ] Set gate review date
- [ ] Get stakeholder available for sign-off

---

## Common Questions

**Q: What if we get blocked in the middle of a phase?**  
A: Stop, escalate to Lead_Architect or Product_Manager, solve the blocker, then continue.

**Q: Can we skip a phase?**  
A: No. Each phase builds on the previous one. Gate criteria ensure quality.

**Q: What if requirements change mid-project?**  
A: Document change, assess impact, update relevant phase documents, re-run gate.

**Q: How detailed should specifications be?**  
A: Detailed enough that a junior dev can build without asking questions.

**Q: Who decides if we're ready for next phase?**  
A: The agent leading that phase, verified by the team, approved at gate.

---

## You're Ready!

✅ **Start with SRR**  
✅ **Follow the phases**  
✅ **Check at each gate**  
✅ **Learn and improve**  

**Your first project begins when Product_Manager opens PHASES.md and starts writing SRR.md!**

---

**Need more detail?** → Read WORKFLOW.md  
**Need templates?** → Read PHASES.md  
**Need agent guidance?** → Read [Agent_Name].agent.md  
**Need governance?** → Read agency.yaml  

Happy building! 🚀

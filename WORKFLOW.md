# Agency Workflow: SRR → PDR → CDR → Development

## Overview

This document defines the complete software development lifecycle for the Zero-Cost Software Agency. The workflow is organized into four phases, each with specific agents, deliverables, and quality gates.

```
┌──────────────────────────────────────────────────────────────────┐
│                      PROJECT LIFECYCLE                           │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  SRR Phase          PDR Phase          CDR Phase      Dev Phase  │
│  ┌────────────┐     ┌────────────┐     ┌────────────┐ ┌──────┐ │
│  │  Product   │     │  Architect │     │  Architect │ │Back  │ │
│  │  Manager   │     │            │     │            │ │end   │ │
│  │            │────▶│  Designer  │────▶│  Backend   │ │Front │ │
│  │  (PM)      │     │            │     │            │ │end   │ │
│  │            │     │  (LA)      │     │  (LA)      │ │QA    │ │
│  └────────────┘     │            │     │            │ │DevOps│ │
│       ↓             │  (UX/UI)   │     │  (UX/UI)   │ └──────┘ │
│   SRR.md            └────────────┘     │            │           │
│                          ↓             │  (BD)      │           │
│  Gate Criteria:      PDR.md            └────────────┘           │
│  ✓ Stories clear                            ↓                   │
│  ✓ Criteria testable                    CDR.md                  │
│  ✓ Scope defined                                                │
│  ✓ Stakeholder OK                     Gate Criteria:            │
│                                       ✓ Schemas final           │
│                                       ✓ API contracts           │
│                                       ✓ Perf targets           │
│                                       ✓ Security review        │
│                                                                  │
│                                           Gate Criteria:        │
│                                           ✓ All tests pass       │
│                                           ✓ >80% coverage       │
│                                           ✓ No critical bugs    │
│                                           ✓ Deploy ready        │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

## Phase 1: SRR (System Requirements Review)

### Purpose
Capture WHAT we're building and WHY. Establish the north star that guides all downstream teams.

### Timeline
Typically 1-2 days for small projects, 1-2 weeks for large projects.

### Agents Involved
- **Product_Manager** (primary)

### Key Activities

1. **Stakeholder Interviews**
   - Understand user needs and pain points
   - Identify business goals and success metrics
   - Determine constraints (timeline, budget, technical)

2. **User Story Creation**
   - Write user stories in "As a [user], I want [feature], so that [benefit]" format
   - Prioritize using MoSCoW (Must, Should, Could, Won't Have)
   - Create 50-200 user stories depending on project scope

3. **Acceptance Criteria Definition**
   - For EVERY story, write 3+ acceptance criteria
   - Use Gherkin format (Given/When/Then)
   - Include happy path, edge cases, error scenarios

4. **Scope Management**
   - Explicitly define what's IN scope
   - Explicitly define what's OUT of scope
   - Identify dependencies and risks

### Deliverables

**SRR.md** - Contains:
```
1. Executive Summary (1 page)
2. Project Overview & Goals
3. User Personas (with behaviors & pain points)
4. Prioritized User Stories (Must, Should, Could, Won't)
5. Acceptance Criteria (Gherkin format)
6. In-Scope & Out-of-Scope Items
7. Assumptions & Risks
8. Success Metrics (specific & measurable)
9. Glossary (domain terminology)
10. Appendix (supporting documents)
```

### Quality Gate Criteria

Before proceeding to PDR, verify:
- [ ] Every user story has clear acceptance criteria
- [ ] All acceptance criteria are testable and measurable
- [ ] Scope boundaries are explicit
- [ ] Stakeholder sign-off documented
- [ ] No ambiguous or contradictory requirements
- [ ] Success metrics are quantifiable

### Handoff to PDR
When SRR gate passes, Product_Manager hands off to Lead_Architect:
```
HANDOFF_TO: Lead_Architect
SRR approved and locked. Begin architecture design for PDR.
All user stories are clear and prioritized. Scope is fixed.
```

---

## Phase 2: PDR (Preliminary Design Review)

### Purpose
Design the SYSTEM ARCHITECTURE and establish the technical foundation. High-level decisions that guide implementation.

### Timeline
Typically 2-3 days for small projects, 1-2 weeks for large projects.

### Agents Involved
- **Lead_Architect** (primary)
- **UI_UX_Designer** (supporting)

### Key Activities

1. **Architecture Design** (Lead_Architect)
   - Create system architecture diagram (components, data flow)
   - Define layers (API, business logic, data, infrastructure)
   - Choose technology stack with justifications
   - Specify deployment model (containers, cloud provider, etc.)

2. **API Design** (Lead_Architect)
   - Identify major API endpoints
   - Define request/response shapes
   - Specify authentication/authorization approach
   - Plan for API versioning

3. **Design System** (UI_UX_Designer)
   - Create color palette, typography system, spacing scale
   - Define component patterns and naming conventions
   - Document responsive breakpoints
   - Plan for dark mode (if needed)

4. **Directory Structure** (Lead_Architect)
   - Create frontend/, backend/, design/, tests/ directories
   - Define sub-directory structure
   - Pre-create template files

### Deliverables

**PDR.md** - Contains:
```
1. Executive Summary
2. System Architecture Diagram (ASCII or reference)
3. Technology Stack (with trade-off analysis)
4. High-Level API Design
5. Design System Overview (tokens, patterns)
6. Directory Structure (with rationale)
7. Development Workflow
8. Identified Risks & Tech Debt
9. Performance Targets
```

**Design System Tokens** - Created as:
```
design/tokens/
├── colors.json         (color palette with semantic names)
├── typography.json     (font families, scales, weights)
├── spacing.json        (spacing scale)
├── motion.json         (animation durations, easing)
└── README.md           (how to use tokens)
```

**Directory Structure** - Pre-created:
```
backend/
├── src/
├── tests/
└── docker/
frontend/
├── src/
├── tests/
└── docker/
design/
├── tokens/
└── README.md
tests/
└── README.md
```

### Quality Gate Criteria

Before proceeding to CDR, verify:
- [ ] System architecture is clear and documented
- [ ] Technology stack choices are justified
- [ ] API design is sufficient for parallel development
- [ ] Design system tokens are defined
- [ ] Directory structure is ready for development
- [ ] Risk assessment is complete
- [ ] Lead_Architect has buy-in from team

### Handoff to CDR
When PDR gate passes, Lead_Architect and UI_UX_Designer hand off to CDR team:
```
HANDOFF_TO: CDR Team (Architect, Designer, Backend_Dev)
PDR approved. Architecture and design system locked.
Begin detailed design for CDR. You have the framework.
```

---

## Phase 3: CDR (Critical Design Review)

### Purpose
Create DETAILED SPECIFICATIONS that developers can build from without ambiguity. Final design decisions before implementation.

### Timeline
Typically 3-5 days for small projects, 2-3 weeks for large projects.

### Agents Involved
- **Lead_Architect** (primary)
- **UI_UX_Designer** (primary)
- **Backend_Dev** (supporting)

### Key Activities

1. **Database Design** (Lead_Architect + Backend_Dev)
   - Create detailed ER diagrams
   - Define table schemas with relationships
   - Identify indexes and constraints
   - Document normalization decisions
   - Plan for scaling and sharding (if needed)

2. **Detailed API Specification** (Lead_Architect)
   - Create OpenAPI/Swagger specification
   - Document every endpoint with:
     - Request schema (query params, body, headers)
     - Response schema (success & error cases)
     - Authentication/authorization requirements
     - Rate limiting & quotas
     - Error codes and messages

3. **Component Specifications** (UI_UX_Designer)
   - Create high-fidelity mockups for every screen
   - Specify component states (default, hover, active, disabled, loading, error)
   - Document accessibility requirements (WCAG level)
   - Define responsive behavior at all breakpoints

4. **Performance & Security** (Lead_Architect)
   - Document performance targets (response times, throughput)
   - Specify caching strategy
   - Define security architecture (encryption, auth flow, data protection)
   - Identify scalability limits

5. **Integration Points** (All three)
   - Ensure component specs match API responses
   - Verify data flow through layers
   - Confirm team alignment on critical decisions

### Deliverables

**CDR.md** - Contains:
```
1. Detailed Architecture Diagrams
2. Database Schema & ER Diagrams
3. Complete OpenAPI Specification
4. Component Specifications (with all states)
5. Accessibility Audit Checklist
6. Security Architecture Review
7. Performance Benchmarks & Targets
8. Deployment & Infrastructure Plan
9. Monitoring & Observability Strategy
10. Identified Risks & Mitigation
```

**Database Schema** - Includes:
```
- ER diagrams showing all relationships
- Table definitions with:
  - Column names, types, constraints
  - Indexes and performance notes
  - Foreign keys and relationships
- Migration strategy (if evolving schema)
```

**API Specification** - OpenAPI format:
```yaml
/api/v1/users:
  POST:
    summary: Create new user
    requestBody:
      schema: { name, email, password }
    responses:
      201:
        schema: { id, name, email, created_at }
      400: { error: validation error }
      409: { error: email already exists }
```

**Component Specs** - For each component:
```
Button Component Spec:
- Size variants: small, medium, large
- Color variants: primary, secondary, danger
- States: default, hover, active, disabled, loading
- Accessibility: ARIA labels, keyboard support
- Responsive: No changes (works at all sizes)
```

### Quality Gate Criteria

Before proceeding to Development, verify:
- [ ] Database schema is normalized and optimized
- [ ] OpenAPI specification is complete and detailed
- [ ] Component specifications cover all states and variants
- [ ] Accessibility requirements are specific (WCAG level defined)
- [ ] Security architecture is reviewed and approved
- [ ] Performance benchmarks are established
- [ ] All team members have aligned on decisions
- [ ] No ambiguous specifications remain

### Handoff to Development
When CDR gate passes, all three teams hand off to development:
```
HANDOFF_TO: Development Team (Backend_Dev, Frontend_Dev, QA_Tester, DevOps_Agent)
CDR approved. All specifications are locked and detailed.
You have everything you need to build. No surprises, no ambiguity.
```

---

## Phase 4: Development

### Purpose
BUILD, TEST, and DEPLOY the software according to SRR, PDR, and CDR specifications.

### Timeline
Varies by project scope (typically 1-4 weeks for small projects, longer for large projects).

### Agents Involved
- **Backend_Dev** (builds API, database, business logic)
- **Frontend_Dev** (builds UI components, integrates API)
- **QA_Tester** (writes tests, validates against SRR)
- **DevOps_Agent** (containerizes, automates deployment)

### Workflow

#### Backend_Dev Phase
1. Set up project structure and dependencies
2. Implement database layer (models, migrations, queries)
3. Implement API layer (endpoints, validation, serialization)
4. Implement business logic (core algorithms, workflows)
5. Write unit tests (aim for >90% coverage)
6. Write integration tests
7. Create API documentation (auto-generated)
8. Hand off to Frontend_Dev

#### Frontend_Dev Phase (parallel with Backend_Dev)
1. Set up project structure and dependencies
2. Build components from design specs (using design tokens)
3. Implement layout and responsive design
4. Integrate with Backend_Dev API (adapts code to API shape)
5. Write component tests (>80% coverage)
6. Optimize performance (Lighthouse >90)
7. Document components and patterns
8. Hand off to QA_Tester

#### QA_Tester Phase
1. Create comprehensive test plan aligned with SRR
2. Run unit tests from Backend_Dev and Frontend_Dev
3. Write integration tests for API + Frontend
4. Execute end-to-end tests for user flows
5. Test edge cases and error scenarios
6. Document bugs in bug_report.log
7. Patch trivial bugs directly
8. Hand off to DevOps_Agent

#### DevOps_Agent Phase
1. Containerize backend and frontend services
2. Create docker-compose for local development
3. Set up CI/CD pipeline
4. Configure monitoring and logging
5. Document deployment procedures
6. Execute final git commit
7. Provide deployment summary

### Quality Gate Criteria

**Before Frontend_Dev starts:**
- [ ] Backend API endpoints implemented per CDR
- [ ] Unit tests >90% coverage on core logic
- [ ] All integration tests passing
- [ ] API documentation complete

**Before QA_Tester starts:**
- [ ] All components implemented from design specs
- [ ] API integration complete
- [ ] Component tests >80% coverage
- [ ] Lighthouse scores >90

**Before DevOps_Agent starts:**
- [ ] All user stories from SRR have passing tests
- [ ] No Critical or High severity bugs remaining
- [ ] Bug report complete with all issues documented
- [ ] Test coverage adequate (unit >90%, integration >80%, e2e >70%)

**Before Release:**
- [ ] All services containerized successfully
- [ ] docker-compose runs without errors
- [ ] CI/CD pipeline configured and tested
- [ ] Health checks passing
- [ ] Monitoring and logging configured
- [ ] Deployment documented and tested

### Handoff Summary

When Development complete, DevOps_Agent provides:
```
PIPELINE COMPLETE ✓

Artifacts:
- Docker images in registry: [image names]
- Source code committed to branch: [branch]
- Test results: [summary]
- Documentation in docs/ folder

Deployment:
- Command: [deployment command]
- Time to deployment: [X minutes]
- Rollback: [rollback procedure]

Monitoring:
- Dashboard: [link]
- Alerts: [configured services]
- Logs: [log aggregation link]

Support:
- Runbook: docs/TROUBLESHOOTING.md
- Incident response: docs/INCIDENT_RESPONSE.md
```

---

## Quality Gates Summary

| Phase | Gate | Criteria | Owner |
|-------|------|----------|-------|
| **SRR** | Requirement Clarity | Stories clear, criteria testable | Product_Manager |
| **PDR** | Architectural Soundness | Design sound, decisions justified | Lead_Architect |
| **CDR** | Specification Completeness | Detailed specs, no ambiguity | Lead_Architect + Team |
| **Dev** | Quality & Readiness | Tests pass, bugs low, deploy ready | QA_Tester + DevOps_Agent |

---

## Phase Transitions & Escalation

### When a Phase Gate Fails

1. **Identify the Issue** - Be specific about what's not ready
2. **Document & Assign** - Create issue in bug_report or ISSUES.md
3. **Solve at Current Phase** - Don't move forward until ready
4. **Re-run Gate** - Verify criteria met before proceeding
5. **If Blocked** - Escalate to Lead_Architect or Product_Manager

### Handling Changes Mid-Project

- **SRR Changes** - Requires stakeholder approval and scope update
- **PDR Changes** - Requires architecture review before proceeding
- **CDR Changes** - Requires detailed impact analysis; may block development
- **Dev Changes** - Bug fixes ok; feature requests require scope review

---

## Checkpoints & Recovery

At each gate, capture a checkpoint:

```
CHECKPOINT: [Phase Name]
- What was completed
- What decisions were made
- What risks remain
- What's next
```

If a phase needs to restart:
1. Review latest checkpoint
2. Identify what changed
3. Update affected specifications
4. Re-run quality gate
5. Proceed only if gate passes

---

## Success Metrics

### For Each Phase

**SRR Success:**
- [ ] Stakeholder satisfaction (sign-off obtained)
- [ ] Requirements clarity (team can build from specs)
- [ ] Scope realism (can complete in planned timeline)

**PDR Success:**
- [ ] Architecture is understandable (junior dev can follow)
- [ ] Technology choices justified (team agrees)
- [ ] Design system usable (developers don't need help)

**CDR Success:**
- [ ] Specifications are detailed enough to implement independently
- [ ] Team alignment achieved (no disagreements on approach)
- [ ] Risks identified and mitigated

**Development Success:**
- [ ] All SRR requirements implemented and tested
- [ ] Test coverage adequate (unit >90%, integration >80%)
- [ ] No Critical or High severity bugs
- [ ] On time and on budget (if applicable)
- [ ] User satisfaction with final product

---

## Related Documents

- **agency.yaml** - Agent configuration and workflow order
- **Product_Manager.agent.md** - SRR phase details
- **Lead_Architect.agent.md** - PDR & CDR phase details
- **UI_UX_Designer.agent.md** - Design specifications
- **Backend_Dev.agent.md** - API & database implementation
- **Frontend_Dev.agent.md** - UI implementation
- **QA_Tester.agent.md** - Testing strategy
- **DevOps_Agent.agent.md** - Deployment & operations

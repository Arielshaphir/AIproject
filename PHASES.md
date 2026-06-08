# Phase Definitions & Templates

## SRR Phase Deep Dive

### SRR.md Template

```markdown
# System Requirements Review (SRR)

## Executive Summary
[1 page maximum]
- What we're building (1 sentence)
- Why we're building it (business goals)
- Success definition
- Timeline and resources

## Project Overview
- Business context
- Market opportunity / problem being solved
- Relationship to other systems/projects

## User Personas
Include for each persona:
- Name and role
- Background and experience level
- Goals and motivations
- Pain points
- Technology comfort level
- Example workflows

## Prioritized User Stories

### Must Have (P0 - Critical)
```
As a [user], I want [feature], so that [benefit]

Acceptance Criteria:
- Given [context], when [action], then [result]
- Given [context], when [action], then [result]
- Edge case: [scenario and expected behavior]
```

### Should Have (P1 - High)
[Similar format]

### Could Have (P2 - Medium)
[Similar format]

### Won't Have (Out of Scope)
[List explicitly what's NOT included]

## Acceptance Criteria Format (Gherkin)

For each story, include specific criteria:

```gherkin
Scenario: User logs in with valid credentials
  Given the user is on the login page
  When the user enters a valid email and password
  And the user clicks the login button
  Then the user is redirected to the dashboard
  And a session token is stored in localStorage
  And the user remains logged in after page refresh
```

## Out of Scope Items

Explicitly list what's NOT included:
- [ ] Advanced analytics
- [ ] Mobile app (web only)
- [ ] Third-party integrations (except X)
- [ ] Offline functionality
- [ ] Multi-language support (English only initially)

## Assumptions

List assumptions that, if violated, would change the project:
- [ ] Users have modern browsers (Chrome, Firefox, Safari, Edge)
- [ ] Internet connection is stable
- [ ] Initial user base < 10,000 users
- [ ] Data will be stored in PostgreSQL
- [ ] Authentication via email/password (not SSO)

## Risks

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|-----------|
| Scope creep | 3 weeks delay | High | Weekly scope reviews |
| API integration delays | Feature blocks | Medium | Early integration testing |
| Performance issues at scale | Poor user experience | Medium | Load testing in CDR |

## Success Metrics

Be specific and measurable:
- [ ] Page load time < 2 seconds
- [ ] 95% uptime SLA
- [ ] User satisfaction > 4/5 stars
- [ ] 50% feature adoption within 3 months
- [ ] Zero critical security vulnerabilities

## Glossary

Define all domain-specific terms used throughout:
- **User**: Any person accessing the application
- **Administrator**: User with elevated permissions
- **Dashboard**: Main page showing overview
- **API**: Application Programming Interface

## Appendix
- Supporting documents
- Competitive analysis (if relevant)
- Wireframes (high-level only)
- Stakeholder feedback
```

### SRR Gate Checklist

Before signing off on SRR, verify:

- [ ] **Completeness**
  - [ ] 50+ user stories written
  - [ ] Every story has 3+ acceptance criteria
  - [ ] Out-of-scope items explicitly listed
  - [ ] Success metrics are measurable

- [ ] **Clarity**
  - [ ] No ambiguous user stories
  - [ ] No contradictory requirements
  - [ ] Technical team can understand without clarification
  - [ ] Acceptance criteria are testable

- [ ] **Scope**
  - [ ] Scope is realistic (can complete in timeline)
  - [ ] Scope is tight (no gold-plating)
  - [ ] Dependencies are identified
  - [ ] Risks are documented

- [ ] **Alignment**
  - [ ] Stakeholder sign-off obtained
  - [ ] Product_Manager can defend every story
  - [ ] No conflicting priorities

---

## PDR Phase Deep Dive

### PDR.md Template

```markdown
# Preliminary Design Review (PDR)

## System Architecture

### Architecture Diagram
[Describe or embed architecture diagram]

```
┌─────────────────────────────────────────┐
│         Client (Web Browser)            │
└──────────────┬──────────────────────────┘
               │
      ┌────────▼─────────┐
      │   Frontend SPA   │
      │  (React/Vue)     │
      └────────┬─────────┘
               │ (REST API calls)
      ┌────────▼──────────┐
      │  API Gateway      │
      └────────┬──────────┘
               │
    ┌──────────┼──────────┐
    │          │          │
┌───▼───┐ ┌───▼───┐ ┌───▼────┐
│ Auth  │ │ Users │ │ Products│
│Service│ │Service│ │ Service │
└───┬───┘ └───┬───┘ └───┬────┘
    │         │         │
    └────┬────┴────┬────┘
         │         │
    ┌────▼──────────▼─┐
    │  PostgreSQL DB  │
    │  (Shared)       │
    └─────────────────┘
```

### Technology Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| Frontend | React + TypeScript | Type safety, large ecosystem |
| Backend | Node.js + Express | JavaScript fullstack, fast prototyping |
| Database | PostgreSQL | ACID compliance, proven reliability |
| Cache | Redis | Fast session storage, pub/sub |
| Containerization | Docker | Consistent across environments |
| Orchestration | docker-compose | Local dev, simple deployments |

### Trade-offs

**Why React over Vue?**
- Pro: Larger ecosystem, more job market
- Con: Steeper learning curve for new team members

**Why PostgreSQL over MongoDB?**
- Pro: ACID transactions, complex queries, proven reliability
- Con: Less flexible schema, vertical scaling limitations

## High-Level API Design

### API Architecture
- REST API (HTTP)
- JSON request/response format
- Bearer token authentication (JWT)
- Versioning: /api/v1/

### Major Endpoints

```
Authentication:
  POST   /api/v1/auth/login         (email, password)
  POST   /api/v1/auth/register      (email, password, name)
  POST   /api/v1/auth/logout        ()
  POST   /api/v1/auth/refresh       (refresh_token)

Users:
  GET    /api/v1/users/me           (current user profile)
  PUT    /api/v1/users/me           (update profile)
  GET    /api/v1/users/:id          (get user details)
  GET    /api/v1/users              (list users - admin only)

Products:
  GET    /api/v1/products           (list with pagination)
  GET    /api/v1/products/:id       (get product details)
  POST   /api/v1/products           (create - admin only)
  PUT    /api/v1/products/:id       (update - admin only)
  DELETE /api/v1/products/:id       (delete - admin only)
```

## Design System

### Colors
```
Primary:    #0066CC (blue)
Secondary:  #00AA44 (green)
Danger:     #DD0000 (red)
Warning:    #FFAA00 (orange)
Success:    #00CC00 (green)
Gray:       #F5F5F5, #E0E0E0, #999999, #333333
```

### Typography
```
Font Family: Inter (sans-serif)
Heading 1:  32px, Bold, line-height 1.2
Heading 2:  24px, Bold, line-height 1.2
Body:       16px, Regular, line-height 1.5
Small:      12px, Regular, line-height 1.4
```

### Spacing Scale
```
4px, 8px, 12px, 16px, 24px, 32px, 48px, 64px
```

### Component Patterns
- **Button**: primary, secondary, danger variants
- **Form**: input, textarea, select, checkbox, radio
- **Cards**: container for content grouping
- **Navigation**: top nav, sidebar
- **Modal**: dialog overlays

## Directory Structure

```
backend/
├── src/
│   ├── models/          (database models)
│   ├── routes/          (API endpoints)
│   ├── middleware/      (auth, validation, logging)
│   ├── services/        (business logic)
│   ├── controllers/     (request handlers)
│   ├── utils/           (helpers, constants)
│   ├── config/          (configuration)
│   └── index.js
├── migrations/          (database migrations)
├── tests/               (test files)
├── .env.example
├── package.json
├── docker/
│   └── Dockerfile
└── README.md

frontend/
├── src/
│   ├── components/      (reusable components)
│   ├── pages/           (page-level components)
│   ├── services/        (API client)
│   ├── store/           (state management)
│   ├── hooks/           (custom hooks)
│   ├── utils/           (helpers)
│   ├── styles/          (CSS files, tokens)
│   ├── tests/           (test files)
│   ├── App.jsx
│   └── index.jsx
├── public/              (static assets)
├── package.json
├── .env.example
├── docker/
│   └── Dockerfile
└── README.md

design/
├── tokens/
│   ├── colors.json
│   ├── typography.json
│   ├── spacing.json
│   └── motion.json
├── style-guide.md
└── components.md

tests/
├── integration/
├── e2e/
└── README.md
```

## Deployment Model

- **Local**: docker-compose
- **Production**: Docker containers + cloud VM or container service
- **Database**: Managed PostgreSQL (AWS RDS or similar)
- **Static assets**: S3 or CDN

## Performance Targets

- [ ] API response time: < 200ms (p95)
- [ ] Page load time: < 2 seconds (Core Web Vitals green)
- [ ] Time to interactive: < 3 seconds
- [ ] Database query time: < 100ms average

## Identified Risks & Tech Debt

- [ ] N+1 query problem (identify in CDR)
- [ ] Authentication token management (plan in CDR)
- [ ] API versioning strategy (define in CDR)

## Next Steps

- Proceed to CDR for detailed specifications
- Begin detailed database design with Backend_Dev
- Create detailed component specifications with Designer
```

### PDR Gate Checklist

- [ ] Architecture diagram is clear
- [ ] Technology stack justified for each layer
- [ ] API design is sufficient for parallel development
- [ ] Design system tokens are defined
- [ ] Directory structure pre-created
- [ ] Deployment model identified
- [ ] Performance targets established
- [ ] Team has no objections

---

## CDR Phase Deep Dive

### CDR.md Template

```markdown
# Critical Design Review (CDR)

## Database Schema

### ER Diagram
[Include visual ER diagram]

### Table Definitions

```sql
-- Users table
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  name VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_users_email ON users(email);

-- Sessions table
CREATE TABLE sessions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  token_hash VARCHAR(255) NOT NULL,
  expires_at TIMESTAMP NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_sessions_user_id ON sessions(user_id);
CREATE INDEX idx_sessions_token_hash ON sessions(token_hash);
```

### Performance Optimizations
- [ ] Proper indexing on frequently queried columns
- [ ] Foreign key constraints for data integrity
- [ ] Partitioning strategy for large tables (if needed)
- [ ] Vacuum and analyze schedule (if using PostgreSQL)

## Complete API Specification

### OpenAPI/Swagger Format

```yaml
openapi: 3.0.0
info:
  title: API
  version: 1.0.0

servers:
  - url: https://api.example.com/api/v1

paths:
  /auth/login:
    post:
      summary: User login
      tags: [Authentication]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                email:
                  type: string
                  format: email
                password:
                  type: string
                  format: password
              required: [email, password]
      responses:
        200:
          description: Login successful
          content:
            application/json:
              schema:
                type: object
                properties:
                  access_token:
                    type: string
                  refresh_token:
                    type: string
                  user:
                    $ref: '#/components/schemas/User'
        400:
          description: Invalid email or password
        429:
          description: Too many login attempts
```

## Component Specifications

### Button Component

```
Name: Button

Variants:
- Type: primary, secondary, danger, ghost
- Size: small, medium, large
- State: default, hover, active, disabled, loading

Specifications:

Primary Button (Default State):
  - Background: #0066CC
  - Text: white, 14px
  - Padding: 8px 16px
  - Border radius: 4px
  - Cursor: pointer

Primary Button (Hover State):
  - Background: #0052A3 (darker)
  - Cursor: pointer

Primary Button (Disabled State):
  - Background: #CCCCCC
  - Text: #999999
  - Cursor: not-allowed
  - Opacity: 0.6

Primary Button (Loading State):
  - Background: #0066CC
  - Show spinner before text
  - Disabled interaction

Accessibility:
  - Focus ring: 2px solid #0066CC
  - Keyboard support: Enter to activate
  - ARIA: role="button" aria-pressed="false"
```

## Security Architecture

### Authentication & Authorization
- [ ] JWT tokens with 1-hour expiration
- [ ] Refresh tokens with 30-day expiration
- [ ] Password hashing with bcrypt (cost: 12)
- [ ] HTTPS enforced (no HTTP)
- [ ] CORS configured for frontend origin only

### Data Protection
- [ ] Passwords never logged or exposed
- [ ] Sensitive data encrypted at rest
- [ ] API rate limiting (100 requests/minute per IP)
- [ ] Input validation on all endpoints
- [ ] SQL injection prevention (parameterized queries)

### Secrets Management
- [ ] Database credentials in environment variables
- [ ] JWT secret in environment variables
- [ ] No secrets in version control
- [ ] .env file in .gitignore

## Performance Benchmarks

### Target Performance

| Metric | Target |
|--------|--------|
| API Response Time (p50) | < 100ms |
| API Response Time (p95) | < 200ms |
| Page Load Time | < 2 seconds |
| First Contentful Paint | < 1 second |
| Time to Interactive | < 3 seconds |
| Lighthouse Score | > 90 |

### Scaling Targets

- [ ] Support 10,000 concurrent users
- [ ] Handle 100,000 requests/minute
- [ ] Database: < 500ms query time for 90th percentile
- [ ] Cache hit rate target: > 80% for session data

## Monitoring & Observability

### Logging
```
All logs include: timestamp, level, message, context
Levels: DEBUG, INFO, WARN, ERROR, CRITICAL
Stored in: CloudWatch, Datadog, or similar
```

### Metrics
- [ ] API response time distribution
- [ ] Error rate by endpoint
- [ ] Database query time
- [ ] Cache hit/miss rate
- [ ] Memory and CPU usage
- [ ] Request count by endpoint

### Alerting
- [ ] Alert if error rate > 1%
- [ ] Alert if response time (p95) > 500ms
- [ ] Alert if database connection pool exhausted
- [ ] Alert if disk space < 10%
- [ ] Alert if API is down (no response)

## Deployment Architecture

### Container Structure
```
Backend Container:
- Node.js + Express
- Port 3000
- Health check: GET /health

Frontend Container:
- Nginx serving static files
- Port 80
- Health check: GET /

PostgreSQL Database:
- Port 5432 (not exposed externally)
- Volume mounted for data persistence

Redis Cache:
- Port 6379 (not exposed externally)
- Volume mounted for persistence
```

### docker-compose Structure
```yaml
services:
  backend:
    build: ./backend/docker
    ports: ["3000:3000"]
    environment:
      - DATABASE_URL=postgresql://...
      - REDIS_URL=redis://redis:6379
    depends_on:
      - db
      - redis

  frontend:
    build: ./frontend/docker
    ports: ["80:80"]
    depends_on:
      - backend

  db:
    image: postgres:14-alpine
    volumes:
      - postgres_data:/var/lib/postgresql/data
    environment:
      - POSTGRES_PASSWORD=...

  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data
```

## Accessibility Audit

### WCAG Level: AA (minimum)

- [ ] All images have alt text
- [ ] Color contrast ratio ≥ 4.5:1 for text
- [ ] Keyboard navigation works throughout
- [ ] Focus indicators visible
- [ ] Form labels associated with inputs
- [ ] Semantic HTML used (button, form, nav, etc.)
- [ ] ARIA labels where needed
- [ ] Screen reader tested

## Next Steps

- [ ] Start backend database migrations
- [ ] Start frontend component implementation
- [ ] Set up testing infrastructure
- [ ] Configure CI/CD pipeline
```

### CDR Gate Checklist

- [ ] Database schema finalized with ER diagrams
- [ ] OpenAPI specification complete for all endpoints
- [ ] Component specifications include all states
- [ ] Accessibility requirements documented
- [ ] Security architecture reviewed and approved
- [ ] Performance benchmarks established
- [ ] Monitoring strategy defined
- [ ] Deployment architecture documented
- [ ] Team alignment confirmed (no disagreements)

---

## Development Phase - Quality Gates

### Gate 1: Backend Ready
Before Frontend_Dev and QA_Tester proceed:

- [ ] All API endpoints implemented per CDR
- [ ] Database migrations created and tested
- [ ] Unit tests written with >90% coverage
- [ ] Integration tests passing (API calls end-to-end)
- [ ] API documentation generated
- [ ] Error handling consistent across API
- [ ] Logging in place

### Gate 2: Frontend Ready
Before QA_Tester proceeds:

- [ ] All components implemented from design specs
- [ ] Responsive design working at all breakpoints
- [ ] API integration complete
- [ ] Component tests >80% coverage
- [ ] Lighthouse scores >90
- [ ] No console errors/warnings

### Gate 3: QA Complete
Before DevOps_Agent proceeds:

- [ ] End-to-end tests passing for all user flows
- [ ] All SRR requirements covered by tests
- [ ] No Critical or High severity bugs
- [ ] All bugs documented in bug_report.log
- [ ] Performance tests meeting benchmarks

### Gate 4: DevOps Ready
Before release:

- [ ] All services containerized
- [ ] docker-compose runs cleanly
- [ ] CI/CD pipeline configured
- [ ] Health checks passing
- [ ] Secrets management working
- [ ] Deployment tested and documented

---

## Related Templates

- **SRR.md** - System Requirements Review document
- **PDR.md** - Preliminary Design Review document
- **CDR.md** - Critical Design Review document
- **bug_report.log** - Test failure and bug documentation

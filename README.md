# Software Development Life Cycle (SDLC)

## Overview

The **Software Development Life Cycle (SDLC)** is a structured process used by software development teams to design, develop, test, and deliver high-quality software. It provides a systematic approach that minimises risks, controls costs, and ensures the final product meets customer requirements.

---

## Phases of SDLC

### 1. Planning
The first phase defines the scope and purpose of the project.

**Key activities:**
- Identify the problem or opportunity
- Define project goals and objectives
- Estimate resources, time, and budget
- Conduct a feasibility study (technical, financial, operational)
- Create a project plan

**Deliverables:** Project plan, feasibility report, resource schedule

---

### 2. Requirements Analysis
This phase captures what the system must do from the stakeholders' perspective.

**Key activities:**
- Gather requirements through interviews, surveys, and workshops
- Analyse and document functional and non-functional requirements
- Identify system constraints and dependencies
- Validate requirements with stakeholders

**Deliverables:** Software Requirements Specification (SRS), use cases, user stories

---

### 3. System Design
The requirements are translated into a blueprint for the system.

**Key activities:**
- Define system architecture and technology stack
- Design database schemas and data models
- Create high-level design (HLD) and low-level design (LLD)
- Plan user interfaces and system interfaces
- Select design patterns and frameworks

**Deliverables:** System Design Document (SDD), architecture diagrams, data models, UI prototypes

---

### 4. Implementation (Coding)
Developers write the actual source code based on the design specifications.

**Key activities:**
- Set up the development environment
- Write clean, maintainable code following coding standards
- Conduct code reviews and pair programming
- Integrate components and modules
- Use version control systems (e.g., Git)

**Deliverables:** Source code, code review reports, build artifacts

---

### 5. Testing
The software is thoroughly tested to identify and fix defects before release.

**Key activities:**
- Develop test plans and test cases
- Perform unit, integration, system, and acceptance testing
- Conduct performance, security, and usability testing
- Track and resolve defects
- Verify fixes and perform regression testing

**Deliverables:** Test plans, test cases, defect reports, test summary report

---

### 6. Deployment
The tested software is released to the production environment.

**Key activities:**
- Prepare the production environment
- Deploy the application (manual or automated via CI/CD pipelines)
- Conduct user training and create documentation
- Perform smoke testing in production
- Communicate the release to stakeholders

**Deliverables:** Deployed application, release notes, user manuals, training materials

---

### 7. Maintenance
Ongoing support after deployment to keep the system running effectively.

**Key activities:**
- Monitor system performance and availability
- Fix bugs and security vulnerabilities reported post-release
- Release patches and minor updates
- Gather user feedback for future improvements
- Plan and implement enhancements

**Deliverables:** Patch releases, updated documentation, performance reports

---

## Popular SDLC Models

### Waterfall Model
A linear, sequential approach where each phase must be completed before the next begins.
- **Best for:** Projects with well-defined, stable requirements
- **Pros:** Simple, easy to manage, clear milestones
- **Cons:** Inflexible to changes; testing happens late in the cycle

### Agile Model
An iterative approach that delivers software in small, incremental releases called *sprints*.
- **Best for:** Projects with evolving requirements and frequent stakeholder involvement
- **Pros:** Flexible, fast feedback, promotes collaboration
- **Cons:** Requires constant customer involvement; scope can creep

### Scrum
A framework within Agile that organises work into fixed-length sprints (typically 2–4 weeks) with defined roles (Product Owner, Scrum Master, Development Team).

### Kanban
A visual workflow method that limits work-in-progress and focuses on continuous delivery.

### V-Model (Verification and Validation)
An extension of Waterfall where each development phase has a corresponding testing phase.
- **Best for:** Safety-critical projects (e.g., medical devices, aerospace)
- **Pros:** Early defect detection, clear structure
- **Cons:** Rigid; not suited for projects with changing requirements

### Spiral Model
Combines iterative development with systematic risk management. Each spiral loop covers planning, risk analysis, engineering, and evaluation.
- **Best for:** Large, complex, high-risk projects
- **Pros:** Strong risk management, flexible
- **Cons:** Can be costly; requires risk assessment expertise

### DevOps
Extends Agile by bridging development and operations teams, emphasising continuous integration, continuous delivery (CI/CD), and automation throughout the lifecycle.
- **Best for:** Teams seeking rapid, reliable releases
- **Pros:** Faster delivery, improved collaboration, automated pipelines
- **Cons:** Requires cultural shift and tooling investment

---

## Choosing the Right SDLC Model

| Factor | Recommended Model |
|---|---|
| Fixed, well-understood requirements | Waterfall, V-Model |
| Changing or unclear requirements | Agile, Scrum |
| High-risk, complex projects | Spiral |
| Rapid delivery and continuous improvement | Agile, DevOps |
| Safety-critical systems | V-Model, Spiral |
| Small teams, continuous flow | Kanban |

---

## SDLC Best Practices

- **Involve stakeholders early and often** — requirements clarity reduces rework
- **Document as you go** — keep design, code, and test documentation up to date
- **Adopt version control** — use Git or similar tools for all code and configuration
- **Automate testing** — use unit tests, integration tests, and CI pipelines to catch defects early
- **Practice code reviews** — peer reviews improve code quality and knowledge sharing
- **Apply security by design** — consider security at every phase, not just at deployment
- **Monitor in production** — use logging and monitoring tools to detect and respond to issues quickly
- **Conduct retrospectives** — regularly review what went well and what can be improved

---

## Summary

The SDLC gives software teams a proven framework for delivering reliable, high-quality software on time and within budget. By following a structured process—whether Waterfall, Agile, or DevOps—teams can manage complexity, reduce risk, and continuously improve their development practices.

The right model depends on your project's size, requirements stability, risk profile, and team structure. Regardless of the model chosen, the core phases of planning, analysis, design, implementation, testing, deployment, and maintenance remain fundamental to successful software delivery.

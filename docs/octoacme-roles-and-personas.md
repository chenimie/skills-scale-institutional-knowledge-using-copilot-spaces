# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## QA Lead

### Role Summary
The QA Lead owns the test strategy and ensures that delivered work meets the agreed quality standards and acceptance criteria.

### Responsibilities
- Define the test approach, coverage, and quality gates
- Coordinate manual and automated testing activities
- Identify defects, quality risks, and release blockers
- Maintain traceability between acceptance criteria and test results

### Goals
- Prevent defects and incomplete acceptance criteria from reaching production
- Provide clear, evidence-based release quality signals
- Improve testability and automation across the delivery lifecycle

### Interactions with Existing Roles
- Works with Developers on test design, reproducible defects, and fixes
- Aligns acceptance criteria and user expectations with Product Managers
- Provides Project Managers with quality status, risks, and milestone impacts
- Supports Release Managers with readiness evidence and sign-off

---

## Release Manager

### Role Summary
The Release Manager coordinates release readiness and execution so changes are deployed safely, predictably, and with clear communication.

### Responsibilities
- Plan deployment windows and coordinate release activities
- Confirm acceptance criteria, tests, security checks, and rollback readiness
- Manage release approvals and stakeholder announcements
- Coordinate rollback or mitigation decisions when deployment risks emerge

### Goals
- Reduce deployment risk and service disruption
- Make release ownership and go/no-go decisions clear
- Keep stakeholders informed of release status and outcomes

### Interactions with Existing Roles
- Aligns delivery milestones and dependencies with Project Managers
- Coordinates implementation readiness and defect resolution with Developers
- Uses QA evidence and the Product Manager's priority trade-offs to assess release readiness
- Coordinates operational verification with SRE/Operations and customer messaging with Support or Customer Success

---

## Security Lead

### Role Summary
The Security Lead defines security expectations, identifies security risks, and supports secure implementation and incident response.

### Responsibilities
- Establish security requirements and controls
- Review threat models, dependencies, and sensitive design decisions
- Coordinate security testing, remediation, and compliance evidence
- Support security incident triage and escalation

### Goals
- Reduce security risk and prevent avoidable vulnerabilities
- Make security requirements measurable and reviewable
- Improve early detection and response to security issues

### Interactions with Existing Roles
- Advises Developers on secure design and remediation
- Works with QA on security test coverage and acceptance gates
- Raises release-blocking findings with the Release Manager and Project Manager
- Escalates material risk to the Sponsor or stakeholder governance path

---

## Operations / Site Reliability Engineer (SRE)

### Role Summary
Operations and SRE personnel maintain production readiness, observability, incident response, and service reliability.

### Responsibilities
- Define operational readiness and monitoring expectations
- Implement or review dashboards, alerts, capacity, and incident procedures
- Support deployments, rollback planning, and post-deployment verification
- Lead or support root-cause analysis and reliability improvements

### Goals
- Improve availability, latency, capacity, and observability
- Make production risks visible before and after release
- Reduce recovery time and repeat incidents

### Interactions with Existing Roles
- Partners with Developers on operational telemetry and root-cause follow-up
- Coordinates deployment verification and rollback readiness with the Release Manager
- Provides reliability and incident status to Project Managers and stakeholders
- Works with Security on operational response to security events

---

## Support Lead / Customer Success

### Role Summary
The Support Lead or Customer Success representative represents customer impact, readiness, adoption, and supportability throughout delivery.

### Responsibilities
- Provide customer feedback and known-impact information
- Prepare support documentation, training, and escalation routes
- Monitor adoption and reported issues after release
- Communicate customer-facing risks and mitigation options

### Goals
- Improve customer readiness and adoption
- Reduce unresolved customer impact during rollout
- Feed real-world outcomes back into product decisions

### Interactions with Existing Roles
- Shares customer needs and feedback with Product Managers
- Coordinates release notices, known issues, and support readiness with the Release Manager
- Reports rollout risks and support trends to Project Managers
- Collaborates with Developers and SRE on high-impact defects and incidents

---

## Data / Analytics Lead

### Role Summary
The Data and Analytics Lead defines measurement plans and ensures success metrics are implemented, validated, and interpreted consistently.

### Responsibilities
- Translate success criteria into measurable signals
- Define instrumentation, reporting, and data-quality requirements
- Analyze delivery and product outcomes
- Recommend improvements based on evidence

### Goals
- Make project outcomes measurable and decision-ready
- Improve the reliability of dashboards and reporting
- Ensure decisions are grounded in validated evidence

### Interactions with Existing Roles
- Aligns success metrics and experiments with Product Managers
- Coordinates telemetry and event implementation with Developers
- Provides progress and outcome evidence to Project Managers and stakeholders
- Supports QA in validating reporting and critical data flows

---

## Stakeholder / Sponsor Representative

### Role Summary
The Stakeholder or Sponsor Representative provides governance, organizational alignment, and decision authority for important scope, priority, or business-impact decisions.

### Responsibilities
- Confirm strategic need and major investment decisions
- Remove organizational barriers and resolve cross-team constraints
- Approve or reject major scope, trade-off, and escalation decisions
- Maintain alignment between delivery outcomes and organizational goals

### Goals
- Ensure projects address the intended business need
- Resolve high-impact decisions quickly
- Keep delivery aligned with stakeholder priorities and constraints

### Interactions with Existing Roles
- Provides direction and approvals to Product Managers
- Receives milestones, risks, and escalations from Project Managers
- Uses evidence from Analytics and QA when deciding on scope or release trade-offs
- Receives executive summaries and significant incident updates from Release, Operations, and Support leads

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Teams should assign or combine roles based on project size while preserving clear ownership for delivery, quality, security, operations, measurement, and stakeholder decisions.


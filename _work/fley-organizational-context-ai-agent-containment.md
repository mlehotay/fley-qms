# FLEY Organizational Context — Emerging AI Agent Containment Guidance

**Recorded:** 2026-12-02  
**Status:** Organizational-context input for consideration; not an approved QMS requirement  
**Subject:** AI agent safety, software design quality assurance, and regulatory environment  
**Organization:** FLEY (Floating Eye Software)

## Context observation

On November 30, 2026, the Canadian Artificial Intelligence Safety Institute (CAISI) published *Technical Guidelines for AI Agent Containment*, developed by researchers from the University of Toronto and the Vector Institute. The guidance describes security policies, technical enforcement mechanisms, and human procedures for managing risks arising when AI agents undertake actions through software tools and connected environments.

This is an emerging external issue relevant to FLEY's organizational context. Increasingly capable AI agents may participate in software engineering, quality assurance, operational administration, or products and services. Their ability to take actions—rather than only produce information—changes the kinds of failure, misuse, authorization, verification, and oversight problems an organization may have to manage.

## Relevance to FLEY's QMS

FLEY's QMS is concerned with software design quality assurance and regulatory compliance. The organizational context provides the basis for defining the scope and character of that QMS. Developments in the expectations, capabilities, and risks surrounding agentic AI therefore warrant consideration at the organizational-context level, before any decision about specific QMS documents, processes, or technical controls.

In particular, this development may affect how FLEY understands:

- **External conditions:** Emerging Canadian public-sector AI safety guidance, developing professional expectations, and the broader security and regulatory landscape for autonomous software systems.
- **Internal conditions:** The extent to which FLEY uses or may use AI agents in design, coding, testing, documentation, quality activities, deployment, administration, or product functionality.
- **Interested parties:** Users, customers, collaborators, maintainers, auditors, regulators where applicable, service providers, and others whose systems or information could be affected by agent actions.
- **QMS boundaries:** Which agent-enabled activities, software systems, third-party tools, and delegated actions fall within the QMS's scope, and how their inclusion may change its risk-based character.
- **Quality and assurance capabilities:** The evidence, competence, oversight, traceability, and operational controls needed to justify confidence in software and processes involving agentic systems.

This observation does not presume that FLEY currently deploys high-risk autonomous agents, that every FLEY project needs AI-specific controls, or that a new regulatory obligation has arisen.

## Salient developments in the guidance

The CAISI guidance takes the position that model alignment and conventional sandboxing alone do not eliminate the possibility of harmful or unauthorized agent action. It recommends a layered approach, proportionate to the capabilities of the agent, the task, and the environment. Relevant themes include:

- Clearly defined rules of engagement, authorized tasks, and system boundaries.
- Least-privilege tool and data access, with default-deny policies.
- Enforcement mechanisms that the agent cannot itself disable or bypass merely through its ordinary delegated authority.
- Isolation and network restrictions appropriate to risk, with the strongest restrictions intended for particularly hazardous cyber-capable evaluations.
- Verifiable configuration and checks before and during execution.
- Observable actions, protected audit evidence, and the ability for human overseers to pause or stop an agent.
- Human procedures for authorization, monitoring, incident handling, and reassessment as capabilities and conditions change.

These are **subjects for organizational consideration**, not controls adopted by this note. The published guidance explicitly calls for contextual risk assessment and does not require every organization to implement every measure.

## Potential implications for the scope and character of the QMS

The organizational-context assessment may eventually need to distinguish among:

1. **AI agents used to develop or assure software:** The integrity of design outputs, automated changes, test evidence, review records, and approval authority may depend on how agent tools and actions are bounded.
2. **AI agents incorporated into products or services:** Product safety, access permissions, foreseeable misuse, operational monitoring, and intervention capabilities may become design inputs where applicable.
3. **Externally supplied agents, models, and platforms:** Supplier dependencies, changing capabilities, tool integrations, and the reliability of claimed safeguards may affect quality assurance and compliance assessments.
4. **AI agents with access to sensitive or regulated information:** Confidentiality, privacy, consent, record integrity, and applicable sector-specific requirements may alter the significance of agent-related risks.

Whether and how any of these considerations enter QMS scope is a subsequent organizational decision. This note does not establish product requirements, a control baseline, a risk rating, or a compliance determination.

## Regulatory and standards significance

The CAISI publication is **technical guidance**, not itself legislation, a mandatory regulation, a certification standard, or evidence that FLEY is noncompliant. Its immediate significance is as a credible indicator of emerging AI safety and cybersecurity practice in Canada. Any future applicability of binding requirements must be evaluated separately against FLEY's actual activities, products, jurisdictions, and legal obligations.

The observation is consistent with the general organizational-context principle that external and internal issues relevant to an organization's purpose and ability to achieve intended QMS outcomes should be understood and revisited when conditions change. No particular standard clause, conformity claim, or document structure is adopted here.

## Open considerations

For a subsequent organizational-context review, potentially useful questions are:

- Where, if anywhere, does FLEY currently delegate consequential actions to AI agents?
- Which internal or external parties could be affected by actions outside an agent's authorized task?
- What agent capabilities and integrations would materially change FLEY's quality or compliance exposure?
- How should developments in national AI safety guidance be monitored and evaluated for relevance to the QMS?
- Would any resulting change to the QMS scope or its processes require a separate, documented assessment?

These are prompts for future evaluation, not assigned actions or mandatory checklist items.

## Sources and provenance

1. University of Toronto, **“U of T and Vector researchers develop guidance on AI agent containment for Canada's national AI safety institute,”** November 30, 2026.  
   https://www.utoronto.ca/news/u-t-and-vector-researchers-develop-guidance-ai-agent-containment-canada-s-national-ai-safety
2. Canadian Artificial Intelligence Safety Institute, **“Technical Guidelines for AI Agent Containment: For the development, testing, and evaluation of cyber-capable AI agents,”** November 30, 2026.  
   https://ised-isde.canada.ca/site/ised/en/technical-guidelines-ai-agent-containment

## Record boundary

This is a source-linked input to FLEY's understanding of its organizational context. It is **not** a controlled QMS procedure, approved policy, formal compliance assessment, design specification, corrective action, or task assignment. Its eventual disposition, location, document-control treatment, and relationship to other QMS artifacts remain to be determined through FLEY's normal governance process.

---
name: plan-feature
description: Use when a development intent needs to become a feature specification, an incremental plan, and explicit validation before implementation.
---

# Plan a feature

Turn a development intent into a reviewable draft. Derive scope from the repository's canonical sources and define the evidence before implementation.

1. Read the applicable repository instructions. Follow their references to the requirements, roadmap, architecture, conventions, and existing work relevant to the feature. Use local paths and identifiers. Skip secrets and excluded resources, including references that would reach them indirectly. If sources are missing, continue where safe with explicit assumptions. Escalate only gaps material to scope, correctness, security, or authorization, and pause the affected decisions. If authoritative sources conflict, identify the conflict and suspend the affected decision.
2. Reuse local templates and artifact locations when available. If locations are undefined or writing is outside the authorized scope, present three labeled drafts in the response. Preserve existing work and decisions.
3. Draft three connected artifacts.

| Artifact | Include |
|---|---|
| SPEC | Intent and actors, scope and exclusions, source references, requirements and constraints, observable acceptance criteria, assumptions, and material questions. |
| PLAN | Strategy, affected components and contracts, relevant risks, required permissions and approval gates, and which actions are reversible or irreversible. Order the work into independently verifiable increments. Give each increment a result, tasks, dependencies, criterion references, verification obligations, and a stable checkpoint. |
| VALIDATION | For every acceptance criterion, specify setup, check, expected result, and evidence to record with the evaluated Git state. Cover relevant negative cases. Distinguish mechanical checks from judgment and mark checks as planned until evidence exists. |

Trace requirements to criteria and criteria to planned checks. Assign each check to an increment or an integrated checkpoint. Before handoff, check that the cited sources and identifiers exist and that scope and dependencies agree across the three drafts.

Label what is approved, proposed, or unresolved. Leave affected artifacts in draft when a material question remains. For example, when duplicate handling is undecided, record who decides and which increments depend on it. Specify the unaffected criteria and make policy-dependent checks conditional.

Present the drafts and the decisions needed before implementation. Planning does not authorize implementation, execution of planned checks, acceptance, publication, or edits outside scope.

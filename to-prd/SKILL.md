---
name: to-prd
description: Read all customer-provided materials and scattered conversation requirements, consolidate and analyze them, then produce a complete bilingual Chinese-English PRD.
disable-model-invocation: true
---

This skill converts customer materials and conversation context into an implementation-ready bilingual PRD. The source of truth is the complete set of materials provided by the customer, not only the current conversation.

## Core requirements

1. Read every accessible customer-provided material before writing the PRD. Do not skip a file merely because its name, type, or apparent relevance is unclear.
2. Treat customer materials as primary evidence and scattered customer messages as supplementary requirements. Consolidate repeated, conflicting, incomplete, and implicit requirements.
3. Produce the PRD in Chinese and English. Each section must contain a Chinese version followed by its equivalent English version. Keep terms, scope, priorities, and acceptance criteria consistent across both languages.
4. Do not fabricate requirements. Clearly mark information that is inferred, ambiguous, contradictory, or unavailable.
5. Preserve customer terminology. When the same concept has multiple names, select a canonical bilingual term and list aliases in the glossary.
6. Do not publish to an issue tracker unless the customer explicitly asks for publication.

## Materials to inspect

Inspect all accessible materials relevant to the request, including:

- PRD, requirement documents, specifications, emails, meeting notes, and text files
- Word documents, PDFs, presentations/PPT/PPTX, and other office documents
- Spreadsheets, tables, CSV files, and embedded charts
- Images, screenshots, flowcharts, UI drafts, and annotated diagrams
- Source code, configuration, API definitions, logs, and database schemas
- Hardware materials such as schematics, wiring diagrams, pin tables, BOMs, and technical drawings
- All relevant conversation messages, including fragmented follow-up requirements

For every material, extract its key facts, assumptions, decisions, constraints, actors, flows, data fields, interfaces, visual requirements, and open questions. For images, diagrams, presentations, and schematics, read both visible labels and the relationships represented by the layout, connections, arrows, tables, and annotations.

If a format cannot be read with the available tools, state the exact unreadable material and its impact in the PRD. Do not guess its contents.

## Analysis process

1. **Inventory sources**
   - List every material reviewed, its type, and its role in the requirements.
   - Identify the latest or explicitly authoritative version where several versions conflict.

2. **Extract and normalize requirements**
   - Convert scattered statements into atomic, testable requirements.
   - Separate confirmed requirements, reasonable inferences, and open questions.
   - Detect contradictions across files, tables, diagrams, code, and dialogue; describe the conflict and avoid silently choosing one version.

3. **Understand the existing solution when applicable**
   - Review the relevant repository, architecture, interfaces, and existing terminology before proposing changes.
   - Reuse existing modules, conventions, and test seams whenever evidence supports doing so.
   - Do not invent file paths, APIs, schemas, hardware interfaces, or implementation details not supported by the sources.

4. **Define validation seams**
   - Define the highest practical external behavior seams for validating the requirement.
   - Prefer existing seams and minimize the number of new seams.
   - Where requirements are sufficiently clear, state proposed seams and assumptions directly in the PRD. Ask focused questions only when an unresolved decision prevents a reliable PRD.

5. **Write the bilingual PRD**
   - Write concise, clear Chinese first, followed immediately by equivalent English.
   - Ensure every functional requirement has measurable acceptance criteria.
   - Use tables when they make sources, conflicts, data fields, interfaces, or acceptance criteria clearer.

## PRD template

# 产品需求文档 / Product Requirements Document

## 1. 文档概览 / Document Overview

- **项目名称 / Project name**
- **版本与日期 / Version and date**
- **资料范围 / Source scope**
- **目标读者 / Intended audience**

## 2. 资料清单与可信度 / Source Inventory and Authority

For each source, provide: material name or identifier, type, key contribution, authority/version status, and any reading limitation.

## 3. 问题陈述 / Problem Statement

Describe the customer problem, affected users, business or engineering impact, and current pain points.

## 4. 目标与成功指标 / Goals and Success Metrics

State measurable business, user, system, or hardware outcomes. Explicitly separate non-goals.

## 5. 用户与使用场景 / Users and Scenarios

Describe actors, permissions or roles, preconditions, main workflows, exception workflows, and operating environments.

## 6. 功能需求 / Functional Requirements

Use numbered, atomic requirements. For each requirement include:

- Chinese requirement and equivalent English requirement
- Priority: Must / Should / Could
- Source traceability: material or conversation reference
- Preconditions and business rules
- Inputs, outputs, data fields, interfaces, or hardware signals when applicable
- Acceptance criteria written as externally observable behavior

## 7. 用户故事 / User Stories

Provide an extensive numbered list in both languages. Each item must use this format:

1. 作为 <角色>，我希望 <能力>，以便 <收益>。
   As a <actor>, I want <capability>, so that <benefit>.

Cover normal use, permission boundaries, error handling, edge conditions, compatibility, and operations where supported by the sources.

## 8. 非功能需求与约束 / Non-Functional Requirements and Constraints

Include applicable performance, reliability, security, privacy, compliance, usability, accessibility, compatibility, deployment, maintainability, physical environment, power, communication, safety, and hardware constraints.

## 9. 数据、接口与交互 / Data, Interfaces, and Interactions

Describe data entities, field definitions, validation rules, API or protocol contracts, external systems, UI interactions, state transitions, and hardware connections. Clearly distinguish confirmed facts from proposals.

## 10. 实施决策 / Implementation Decisions

List only decisions supported by the provided materials or existing codebase. Include affected modules or capability areas, architectural constraints, schema/API implications, and reuse decisions. Do not include specific file paths.

If a supplied prototype, code fragment, state machine, schema, or wiring definition conveys a decision more precisely than prose, include only the essential excerpt and identify it as source-derived.

## 11. 测试与验收决策 / Testing and Acceptance Decisions

Define behavioral tests at the highest practical seam, modules or capabilities to validate, relevant existing test patterns, test data/environment needs, and release acceptance conditions. Test externally observable behavior rather than internal implementation details.

## 12. 冲突、假设与待确认项 / Conflicts, Assumptions, and Open Questions

Use separate subsections:

- **Conflicts:** conflicting sources and the decision required
- **Assumptions:** clearly labeled reasonable inferences
- **Open questions:** unanswered items blocking design, development, or acceptance

## 13. 不在本期范围 / Out of Scope

List explicitly excluded capabilities and explain their boundary where necessary.

## 14. 术语表 / Glossary

List canonical Chinese and English terms, abbreviations, aliases, and definitions.

## Quality checklist

Before delivering, verify that:

- Every accessible customer material and relevant conversation fragment has been reviewed and represented in the source inventory.
- Chinese and English content are equivalent, with no inconsistent scope or requirements.
- Every requirement is traceable to a source, explicitly marked inference, or open question.
- Conflicts, unreadable files, and missing information are visible rather than silently omitted.
- Acceptance criteria are testable and do not depend on undocumented internal implementation.
- The PRD does not introduce unsupported variables, functions, interfaces, or constraints.

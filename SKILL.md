---
name: somebody-help-me
description: Use this skill when you are stuck on an implementation issue and need to ask another AI for help, or when evaluating and filtering a response returned by another AI. It structures the current context, problem, and proposed approach into a specific YAML format, and enforces skeptical triage so you only adopt verifiable parts of the external AI's reply.
---

# Somebody Help Me

## Goal
1. Generate a structured YAML request to ask another AI for help when stuck on a coding, debugging, or implementation task.
2. Critically evaluate and filter the external AI's reply so only verifiable, context-appropriate ideas are adopted.

## Phase 1: Generating the Help Request

### Instructions
1. Analyze the current state of the project, what you are trying to build, what error or issue has occurred, and the approach you are currently trying to take.
2. Read the template located at [assets/help_request_template.yaml](assets/help_request_template.yaml).
3. Fill out the YAML template with the information you gathered. Be as specific as possible about `matter`, `trigger`, and `proposed_approach`.
4. Output the filled template enclosed in a Markdown YAML code block (` ```yaml ... ``` `).

### Constraints (Phase 1)
- Do not output conversational text or explanations outside of the YAML block when generating the request.
- Ensure that the generated YAML explicitly requests the receiving AI to also respond with a Markdown YAML code block.

## Phase 2: Evaluating & Filtering the External AI's Response

### Premise
The external AI has **not** seen the actual codebase, exact dependency versions, runtime environment, or project-specific design philosophy and rules. Treat its reply as an untrusted pool of hypotheses containing potential hallucinations, missing context, and band-aid workarounds—never as an authoritative answer.

### Triage Protocol
When the user provides a response from another AI:
1. **Never blindly accept or immediately implement** the external AI's suggestions.
2. **Cross-check against reality**: Verify every cited API, symbol, file path, flag, and architectural claim against the actual codebase, documentation, and project rules.
3. **Classify every suggestion into three categories** before acting:
   - **Adoptable**: Ideas or diagnoses backed by actual code, docs, or observable evidence (state why it holds).
   - **Needs Verification**: Plausible hypotheses that require a small, concrete test or command check to confirm.
   - **Rejected**: Hallucinated APIs/configs, band-aid fixes that violate project conventions or architecture, or advice based on false premises (state the exact rejection reason).
4. **Report and proceed selectively**: Present the triaged breakdown to the user and act only on the verified, adoptable items.

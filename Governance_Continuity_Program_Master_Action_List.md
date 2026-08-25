# Governance / Continuity Program — Master Action List

This is the consolidated list of work we identified in this conversation.

## 1. Reconstruct the Existing Project Portfolio

* [x] Create a complete inventory of existing projects/repositories.
  * Evidence: `reports/Local_Repository_Inventory_2026-08-23.md`, `reports/Repository_Reconciliation_Matrix_2026-08-23.md`, and `reports/Duplicate_and_Cleanup_Candidates_2026-08-23.md`.
  * Scope qualification: the August 23 inventory covered the then-known canonical repository root. Root A was identified later; the August 25 unified inventory supersedes it as the current portfolio inventory without erasing the earlier evidence.
* [ ] Separate true systems/projects from:

  * historical repositories;
  * experiments;
  * proof projects;
  * subsystems;
  * abandoned concepts;
  * duplicate/overlapping projects.
* [ ] Identify which projects have:

  * only a README;
  * substantial documentation;
  * implementation;
  * tests;
  * governance;
  * deployed/local working systems.
* [ ] Identify the historical ChatGPT conversations associated with each project.
* [ ] Recover project knowledge from chats because GitHub does **not** represent the full historical project state.
* [ ] Preserve the distinction between what was:

  * discussed;
  * proposed;
  * approved;
  * designed;
  * assigned for implementation;
  * reported implemented;
  * repository verified;
  * runtime verified;
  * tested;
  * verified working;
  * rejected;
  * superseded;
  * unresolved.

## 2. Create a Standard Historical-Chat Extraction Process

* [ ] Develop one standardized forensic extraction prompt/questionnaire for old project chats.
* [ ] Require each historical chat extraction to identify:

  * canonical project name;
  * aliases/old names;
  * mission/purpose;
  * intended users;
  * scope;
  * explicit non-scope;
  * accepted requirements;
  * changed requirements;
  * superseded requirements;
  * rejected ideas;
  * unresolved requirements;
  * architecture;
  * subsystems;
  * interfaces;
  * technology choices;
  * storage/state models;
  * dependencies;
  * important decisions;
  * rationale for decisions;
  * implementation actually performed;
  * implementation merely discussed;
  * testing performed;
  * validation evidence;
  * governance developed;
  * governance actually enforced;
  * blockers;
  * unfinished work;
  * last known state;
  * intended next step;
  * ambiguities;
  * confidence level.
* [ ] Make extraction **forensic rather than generative**: old chats should report what happened, not redesign the project.
* [ ] Allow manual copy/paste initially rather than waiting for automation.

## 3. Create a Project Reconstruction Record

For every project:

* [ ] Consolidate all relevant historical-chat extractions.
* [ ] Reconcile contradictory conversations.
* [ ] Identify superseded decisions.
* [ ] Determine the latest intended architecture.
* [ ] Compare conversational claims with repository evidence.
* [ ] Compare with local/deployed evidence where available.
* [ ] Produce a canonical Project Reconstruction Record containing:

  * identity;
  * purpose;
  * evidence sources;
  * timeline;
  * requirements;
  * architecture;
  * decisions;
  * implementation state;
  * governance state;
  * validation state;
  * dependencies;
  * working components;
  * broken/incomplete components;
  * blockers;
  * unfinished work;
  * last known state;
  * next intended milestone;
  * contradictions;
  * confidence/evidence references.

## 4. Build a Standard Project Maturity Model

Evaluate every project independently across:

* [ ] **Definition maturity**
* [ ] **Architecture maturity**
* [ ] **Implementation maturity**
* [ ] **Governance maturity**
* [ ] **Validation maturity**
* [ ] **Usability maturity**

Do **not** treat one percentage as authoritative.

Also track evidence strength:

* [ ] Description only
* [ ] Design evidence
* [ ] Source-code evidence
* [ ] Reported implementation evidence
* [ ] Test evidence
* [ ] Runtime evidence
* [ ] Real-world use evidence

## 5. Determine Actual Remaining Work

For every project determine separately:

* [ ] Conceptual work remaining
* [ ] Architecture work remaining
* [ ] Implementation work remaining
* [ ] Governance work remaining
* [ ] Testing work remaining
* [ ] Integration work remaining
* [ ] Documentation work remaining
* [ ] Usability/productization work remaining

## 6. Classify Every Project

Assign each project a disposition:

* [ ] **USE NOW**
* [ ] **FINISH NOW**
* [ ] **BUILD NEXT**
* [ ] **RECONCILE FIRST**
* [ ] **DEPENDENCY BLOCKED**
* [ ] **DEFER**
* [ ] **MERGE / SUBSYSTEM**
* [ ] **SUPERSEDED / RETIRE**

This should reduce the apparent project backlog to the projects that actually require active work.

## 7. Define a Usable Release Gate for Every Active System

Instead of trying to make every project “finished”:

* [ ] Define the smallest genuinely useful release.
* [ ] Define required capabilities.
* [ ] Define required governance.
* [ ] Define required validation.
* [ ] Define acceptance criteria.
* [ ] Define what may remain unfinished after that release.

Example principle:

> Build a usable vertical slice before attempting complete system implementation.

---

# SYSTEM-OF-SYSTEMS ARCHITECTURE

## 8. Create the Canonical System Inventory

At minimum include:

* [ ] GACP
* [ ] KGI
* [ ] CICS
* [ ] PEIS
* [ ] DAIOP
* [ ] ACMP
* [ ] BGF
* [ ] THCP
* [ ] UMB Governance Stack
* [ ] Professional Services Framework
* [ ] ChatGPT Chat
* [ ] ChatGPT Work
* [ ] Codex
* [ ] Git/GitHub
* [ ] Local machine/runtime
* [ ] Other governance/infrastructure systems discovered during portfolio reconstruction

## 9. Create a System Charter for Each System

Define:

* [ ] Purpose
* [ ] Primary responsibility
* [ ] Source-of-truth authority
* [ ] Inputs
* [ ] Outputs
* [ ] Interfaces
* [ ] Dependencies
* [ ] Persistence responsibility
* [ ] Permissions
* [ ] Governance
* [ ] Recovery behavior
* [ ] Explicit prohibited responsibilities

## 10. Establish System Boundaries

Explicitly answer:

* [ ] Who owns raw conversation evidence?
* [ ] Who retrieves chat evidence?
* [ ] Who decides what evidence becomes trusted knowledge?
* [ ] Who owns current project knowledge?
* [ ] Who owns continuity records?
* [ ] Who owns approved-artifact preservation?
* [ ] Who owns project planning?
* [ ] Who routes tasks?
* [ ] Who executes repository changes?
* [ ] Who performs deterministic local operations?
* [ ] Who governs consequential operations?
* [ ] Who controls business authority?
* [ ] Who owns migration/consumer packaging?
* [ ] Who stores audit/provenance history?

## 11. Resolve Known Boundary Overlaps

Especially:

* [ ] **KGI ↔ CICS**

  * CICS currently claims retrieval plus some continuity/project intelligence.
  * KGI claims governed knowledge, continuity, relationships and ecosystem intelligence.
  * Define the formal interface.

* [ ] **KGI ↔ GACP**

  * KGI governs evidence becoming trusted knowledge.
  * GACP governs approved artifacts becoming durable repository records.
  * Prevent GACP from becoming a general knowledge-management system.

* [ ] **PEIS ↔ DAIOP**

  * PEIS planning/orchestration.
  * DAIOP deterministic governed execution.
  * Define where planning ends and execution authority begins.

* [ ] **ACMP ↔ KGI/CICS**

  * Determine where migration ends and normal knowledge ingestion/retrieval begins.

## 12. Build a System Interaction Matrix

For every permitted system-to-system interaction record:

* [ ] Source system
* [ ] Destination system
* [ ] Information/action exchanged
* [ ] Direction
* [ ] Authority
* [ ] Allowed writes
* [ ] Allowed reads
* [ ] Prohibited operations
* [ ] Required approval/governance

## 13. Build the Dependency Graph

Determine:

* [ ] Which systems are upstream.
* [ ] Which systems consume others.
* [ ] Which systems can be completed independently.
* [ ] Which systems are blocked.
* [ ] Which systems should be merged.
* [ ] Which projects have become subsystems of later projects.

---

# CURRENT CORE-SYSTEM DIRECTION

## 14. Clarify CICS Responsibility

Likely target:

* [ ] Local-first chat corpus.
* [ ] Chat ingestion.
* [ ] Normalization.
* [ ] Chunking.
* [ ] Embeddings/vector index.
* [ ] Semantic retrieval.
* [ ] Provenance-preserving evidence lookup.
* [ ] Find relevant historical conversation evidence.
* [ ] Do **not** independently promote retrieved claims into authoritative knowledge.

## 15. Clarify KGI Responsibility

Likely target:

* [ ] Evidence governance.
* [ ] Human review.
* [ ] Promotion from evidence to accepted knowledge.
* [ ] Project Knowledge Records.
* [ ] Project Update Packets.
* [ ] Continuity Records.
* [ ] Decision Records.
* [ ] Relationship Records.
* [ ] Overlap Records.
* [ ] Ecosystem Records.
* [ ] Preserve uncertainty and provenance.

## 16. Clarify GACP Responsibility

Keep GACP narrowly focused on:

* [ ] Approved-artifact continuity.
* [ ] Correct project/repository ownership.
* [ ] Approval state.
* [ ] Artifact integrity.
* [ ] Repository placement.
* [ ] Git publication.
* [ ] Local synchronization.
* [ ] Compact governed handoffs.
* [ ] Artifact completeness auditing.
* [ ] Historical recovery only where needed to resolve approved-artifact continuity.
* [ ] Avoid becoming a general chat-memory or knowledge system.

## 17. Clarify PEIS Responsibility

Likely target:

* [ ] Personal engineering control/orchestration.
* [ ] Objective handling.
* [ ] Planning.
* [ ] Context binding.
* [ ] Capability-aware task planning.
* [ ] Task routing.
* [ ] Human approval.
* [ ] Result evaluation.
* [ ] Engineering feedback/learning.
* [ ] Consume continuity/retrieval from other systems rather than duplicate them.

## 18. Clarify DAIOP Responsibility

* [ ] Registered deterministic capabilities.
* [ ] Policy evaluation.
* [ ] Explicit authorization.
* [ ] Controlled execution.
* [ ] Audit records.
* [ ] Replay/reproducibility.
* [ ] Never treat model-generated arbitrary commands as execution authority.

## 19. Preserve ACMP's Specific Role

* [ ] Migration of externally authorized knowledge-bearing sources.
* [ ] Transformation.
* [ ] Verification.
* [ ] Consumer packaging.
* [ ] Platform-independent adapters.
* [ ] Explicit contract with KGI if integrated.
* [ ] Do not force ACMP into ordinary daily continuity workflows unless appropriate.

## 20. Preserve BGF's Specific Role

* [ ] Business constitutional governance.
* [ ] Roles.
* [ ] Authority.
* [ ] Policies.
* [ ] Operations.
* [ ] Compliance.
* [ ] AI permissions.
* [ ] Business-specific implementation governance.
* [ ] Do not make BGF the technical execution/continuity system.

---

# CHAT / WORK / CODEX / LOCAL ROUTING

## 21. Define What Belongs in Chat

Chat should primarily handle:

* [ ] Discussion
* [ ] Brainstorming
* [ ] Architecture
* [ ] Requirements
* [ ] Human decisions
* [ ] Interpretation
* [ ] Reviewing results
* [ ] Reconciliation
* [ ] Determining next actions
* [ ] Small analytical questions

## 22. Define What Belongs in Work

Determine the appropriate boundary for:

* [ ] Large-document analysis
* [ ] File-heavy operations
* [ ] Large research synthesis
* [ ] Reports
* [ ] Documents
* [ ] Spreadsheets
* [ ] Presentations
* [ ] Other artifact-heavy workloads

Also:

* [ ] Account for the fact that Work has its own usage/resource costs.
* [ ] Do not route something to Work merely because it is large.

## 23. Define What Belongs in Codex

Codex should primarily handle:

* [ ] Repository inspection
* [ ] Coding
* [ ] Refactoring
* [ ] Tests
* [ ] Builds
* [ ] Repository-level validation
* [ ] Implementation-specific Git operations where appropriate

Codex should **not** become the authority for:

* [ ] User intent
* [ ] Overall architecture governance
* [ ] Final interpretation of project state
* [ ] Grading its own work against the larger objective

## 24. Define What Must Stay Local/Deterministic

Move these out of AI processing wherever possible:

* [ ] Git status
* [ ] Branch/HEAD detection
* [ ] Hashing
* [ ] Timestamps
* [ ] Session IDs
* [ ] Schema validation
* [ ] File persistence
* [ ] Git add/commit/push
* [ ] Token estimation
* [ ] Archive compression
* [ ] Index maintenance
* [ ] Repository registration
* [ ] State pointers
* [ ] Other deterministic administrative operations

---

# GACP EFFICIENCY / TOKEN CONSERVATION

## 25. Stop Using Git as a Conversational Transport Bus

Reduce:

* [ ] Giant ChatGPT handoffs
* [ ] Giant Codex result dumps
* [ ] Repeated Git reads
* [ ] Repeated rereading of governance
* [ ] Duplicated Markdown + JSON containing essentially the same information
* [ ] Full validation logs in ordinary model context
* [ ] Copying complete implementation diffs into GACP

## 26. Implement Progressive Disclosure

Classify project state as:

### Hot state

* [ ] Compact current project state
* [ ] Current reconciliation
* [ ] Current constraints
* [ ] Next action

### Warm state

* [ ] Recent decisions
* [ ] Recent session records
* [ ] Validation summaries
* [ ] Recent task results

### Cold state

* [ ] Raw chat transcripts
* [ ] Full Codex transcripts
* [ ] Large logs
* [ ] Long validation evidence
* [ ] Historical superseded records

Rule:

* [ ] Models load cold state only when specifically necessary.

## 27. Develop Compact Handoffs

A normal continuation handoff should answer:

* [ ] What project?
* [ ] What are we doing?
* [ ] What is authoritative?
* [ ] What was just completed?
* [ ] What remains?
* [ ] What are the important constraints?
* [ ] What should happen next?
* [ ] Where is deeper evidence if needed?

Avoid replaying the complete history.

## 28. Separate Session History from Current State

* [ ] Session archive answers: **What happened?**
* [ ] Current checkpoint answers: **What is true now?**
* [ ] Do not force future sessions to process abandoned experiments unless needed.

## 29. Use Raw Chats as Provenance, Not Routine Context

* [ ] Preserve raw conversation when useful.
* [ ] Reference it from project/continuity records.
* [ ] Do not automatically ingest the entire transcript into every future Chat/Codex operation.
* [ ] Retrieve exact source material only when ambiguity requires it.

---

# CODEX SESSION CLOSEOUT

## 30. Use Codex's Existing `/archive`

* [ ] Do **not** invent another `/archive` implementation.
* [ ] Determine exactly how the existing Codex `/archive` behaves.
* [ ] Determine:

  * what it preserves;
  * where it stores state;
  * whether the transcript is retained;
  * whether it exposes identifiers;
  * whether it emits usable summary information;
  * whether archived information can later be retrieved programmatically.
* [ ] Build governance **around** native `/archive`.

## 31. Define the GACP Closeout Around Native `/archive`

Potential workflow:

* [ ] Finish bounded Codex operation.
* [ ] Capture concise execution result if native `/archive` does not provide enough information.
* [ ] Capture repository state.
* [ ] Use native `/archive`.
* [ ] Bring the necessary result back to ChatGPT.
* [ ] Reconcile Codex work against what we actually intended.
* [ ] Establish current authoritative project state.
* [ ] Persist only the necessary governed record.

## 32. Independent ChatGPT Reconciliation

At meaningful session boundaries:

* [ ] Compare our intended objective with Codex assignment.
* [ ] Compare Codex reported work with objective.
* [ ] Compare against repository/runtime evidence where necessary.
* [ ] Identify discrepancies.
* [ ] Identify unfinished work.
* [ ] Record newly accepted decisions.
* [ ] Produce current state.
* [ ] Produce next action.

Codex's own report must not automatically become authoritative project interpretation.

---

# LOCAL-FIRST GOVERNANCE / PERSISTENCE

## 33. Move Operational Governance Toward the Local System

Investigate a local governance/control layer for:

* [ ] Active project state
* [ ] Governance profiles
* [ ] Repository registry
* [ ] Session state
* [ ] Validation
* [ ] Persistence
* [ ] Local Git operations
* [ ] Context/usage monitoring
* [ ] Routing recommendations

But:

* [ ] Do not create a monolithic “GACP OS” until system boundaries establish which existing project owns each function.

## 34. Reduce Model-Performed Git Writes

Near term:

* [ ] ChatGPT generates only the needed canonical content.
* [ ] You can manually place it in the appropriate local/Git repository.
* [ ] Local Git commands perform persistence.
* [ ] Avoid making ChatGPT generate + upload + reread + verify the same document unnecessarily.

Long term:

* [ ] Local tooling writes/publishes approved content automatically after authorization.

## 35. Establish “Write Once, Read Lazily”

* [ ] Generate authoritative state once.
* [ ] Persist it locally.
* [ ] Publish it if required.
* [ ] Do not immediately make another model reread it unless necessary.
* [ ] Future agents retrieve only referenced state needed for the operation.

---

# CHAT CONTEXT / TOKEN MONITORING

## 36. Investigate a Local Session Monitor / Browser Overlay

Potential features:

* [ ] Estimate visible conversation token count locally.
* [ ] Track user vs assistant content.
* [ ] Track large Codex pastes.
* [ ] Track large artifacts/files.
* [ ] Track message count.
* [ ] Identify largest visible context consumers.
* [ ] Track last checkpoint.
* [ ] Track unreconciled Codex work.
* [ ] Track project-state changes.

## 37. Use “Session Pressure,” Not Fake Context Percentage

Because exact internal ChatGPT context is not observable:

* [ ] Clearly label measurements as estimates.
* [ ] Do not claim to know exact internal context-window utilization.
* [ ] Develop a Session Pressure score from observable signals.

## 38. Track State Delta Separately

Measure:

* [ ] New requirements
* [ ] New decisions
* [ ] Rejected/superseded decisions
* [ ] Scope changes
* [ ] Completed tasks
* [ ] Unreconciled Codex sessions
* [ ] Unpublished project state

A session could need handoff because **too much project truth changed**, even when token usage is still moderate.

## 39. Develop Handoff Recommendations

Potential thresholds:

* [ ] Continue normally
* [ ] Consider checkpoint
* [ ] Finish current work then handoff
* [ ] Strong handoff recommendation

But:

* [ ] Do not trigger only from token count.
* [ ] Consider logical work boundaries and state delta.

---

# MANUAL SYSTEM WE CAN USE NOW

## 40. Do Not Wait for Automation

Immediately use:

* [ ] Manual historical-chat extraction.
* [ ] Manual copy/paste of extraction results.
* [ ] Manual reconciliation with ChatGPT.
* [ ] Manual Git persistence where necessary.
* [ ] Existing Codex `/archive`.
* [ ] Compact Codex outputs instead of giant dumps.
* [ ] Compact project-state handoffs.
* [ ] Raw transcript only when required.

## 41. Prove the Manual Workflow Before Automating It

The manual process should become the reference specification for:

* [ ] CICS automation
* [ ] KGI processing
* [ ] GACP handoffs
* [ ] PEIS routing
* [ ] Session monitoring
* [ ] Local persistence tools

---

# PORTFOLIO IMPLEMENTATION PRIORITY

## 42. Do Not Decide Priority Solely from README or Repo Size

Priority should account for:

* [ ] Reconstructed project maturity
* [ ] Immediate usefulness
* [ ] Dependency leverage
* [ ] Implementation maturity
* [ ] Governance requirements
* [ ] Validation maturity
* [ ] Architectural uncertainty
* [ ] Remaining work
* [ ] Overlap with other projects

## 43. Complete a Portfolio-Wide First Pass Before Major Implementation

Use a fast first-pass reconstruction to identify:

* [ ] What actually exists.
* [ ] What is concept-only.
* [ ] What is nearly usable.
* [ ] What is working locally but absent from Git.
* [ ] What overlaps.
* [ ] What should merge.
* [ ] What should be deferred.
* [ ] What should be retired.

Then perform deep reconstruction only on high-priority projects.

## 44. Tentative Core Infrastructure Dependency Order

Subject to the portfolio reconstruction:

1. [ ] System boundary/integration contracts
2. [ ] CICS usable retrieval core
3. [ ] KGI usable trusted-knowledge/continuity core
4. [ ] GACP efficient artifact/handoff continuity
5. [ ] PEIS usable engineering orchestration
6. [ ] DAIOP governed deterministic execution
7. [ ] ACMP migration/packaging capabilities as needed
8. [ ] BGF business-governance implementation when needed

This order is **provisional** until the reconstruction shows what has actually already been built.

---

# FIRST END-TO-END USABLE TARGET

## 45. Prove One Complete Real Workflow

Use one active project and prove that we can:

* [ ] Identify its historical chats.
* [ ] Extract project context from those chats.
* [ ] Reconstruct authoritative current state.
* [ ] Retrieve source evidence when needed.
* [ ] Measure actual maturity.
* [ ] Identify remaining work.
* [ ] Establish a usable-release target.
* [ ] Create a compact handoff.
* [ ] Give Codex a bounded implementation task.
* [ ] Use native Codex `/archive`.
* [ ] Reconcile the result in ChatGPT.
* [ ] Persist the approved/current state.
* [ ] Start a fresh ChatGPT session.
* [ ] Resume accurately without replaying the entire history.

If this works, we have the manual reference architecture for the larger system.

---

# IMMEDIATE NEXT ACTIONS

The next concrete sequence should be:

1. [ ] Finalize the standardized historical-chat forensic extraction questionnaire.
2. [ ] Define the Project Reconstruction Record format.
3. [ ] Define the Project Maturity Record and scoring/evidence rules.
4. [x] Create the initial project inventory.
   Evidence: `reports/Local_Repository_Inventory_2026-08-23.md`, `reports/Repository_Reconciliation_Matrix_2026-08-23.md`, and `reports/Duplicate_and_Cleanup_Candidates_2026-08-23.md`.
   Scope qualification: this was the initial Root B inventory; use the August 25 unified inventory for the current two-root portfolio scope.
5. [ ] Select a small group of representative projects.
6. [ ] Run the manual reconstruction process on them.
7. [ ] Refine the process based on failures/ambiguities.
8. [ ] Run the first-pass reconstruction across the broader portfolio.
9. [ ] Build the system boundary and dependency map using the recovered evidence.
10. [ ] Determine the actual implementation priority.
11. [ ] Select the first projects for usable-release completion.
12. [ ] Only then begin significant new implementation.

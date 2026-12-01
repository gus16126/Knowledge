# PROJECT_MEMORY.md

---
title: "Project Memory"
tags: [project-memory, knowledge-vault]
updated: 2026-07-03
status: active
---

A living record of work performed on the Knowledge vault. All AI agents and team members should:
- **Read this file** at session start to understand current goals and previous context
- **Record entries** after completing significant tasks to maintain continuity
- **Reference this file** when making decisions to avoid duplicate or conflicting work

---

## Summary

**Current Goal:** Maintain a clean, well-structured Knowledge vault for CarMax leadership development. All three vault hygiene issues resolved — duplicates, PDFs, and index curation complete.

**Active Focus Areas:**
- Vault hygiene and deduplication (complete)
- PDF-to-markdown migration for searchability (complete)
- Reference material consolidation (complete)
- Index curation — CarMax Leadership (complete)
- Index curation — Training (complete)

**Repository Type:** Markdown-based Knowledge Vault using Hub & Spoke connector architecture

---

## Recent Activity


**2026-12-01 — Consolidated CarMax Dealership folder into CarMax Leadership hub**
- Actor: Codewhale
- Files: CarMax Leadership/index.md
- Summary: Consolidated CarMax Dealership folder into CarMax Leadership hub
- Notes: Per Gustavo's request: moved the 3 Role Guide Assessment originals (PDF, annotated PDF, DOCX) into CarMax Leadership, deleted the CarMax Dealership folder + its index, and linked the originals from the hub index under Performance & Evaluations.


**2026-11-25 — Installed carmax-leadership-competencies skill pack into vault .skills**
- Actor: Codewhale
- Files: .skills/carmax-leadership-competencies/SKILL.md, .skills/carmax-leadership-competencies/references/analysis-and-decision-making.md, .skills/carmax-leadership-competencies/references/communication.md
- Summary: Installed carmax-leadership-competencies skill pack into vault .skills
- Notes: Moved from D:\Downloads at Gustavo's request. Covers his two Harver opportunity areas (Analysis & Decision Making, Communication). Identical copy already existed in the stale .gemini vault (.agents/skills).


**2026-11-25 — Filed Peer Training and Self-Evaluation Summary PDF into Reference Materials/Personal**
- Actor: Codewhale
- Files: Reference Materials/Personal/Peer Training and Self-Evaluation Summary.pdf
- Summary: Filed Peer Training and Self-Evaluation Summary PDF into Reference Materials/Personal
- Notes: Moved from D:\Downloads at Gustavo's request. A 35KB .md thread/rendering of the same topic already exists in Training/ (left in place). PDF is the original document.


**2026-11-25 — Removed duplicate Copy To Matt PDFs from CarMax Dealership (byte-identical copies kept in Reference Materials/Assessments)**
- Actor: Codewhale
- Files: CarMax Dealership/index.md
- Summary: Removed duplicate Copy To Matt PDFs from CarMax Dealership (byte-identical copies kept in Reference Materials/Assessments)
- Notes: Per Gustavo's choice (option 1). SHA-256 confirmed identical to Assessments copies before deletion. CarMax Dealership now holds 3 unique files.


**2026-11-25 — Filed Logical Reasoning Test 1 (JobAssessmentHelp) PDFs into Reference Materials/Assessments**
- Actor: Codewhale
- Files: Reference Materials/Assessments/Logical Reasoning - Test 1 - JobAssessmentHelp.pdf, Reference Materials/Assessments/Logical Reasoning - Test 1 - JobAssessmentHelp (1).pdf
- Summary: Filed Logical Reasoning Test 1 (JobAssessmentHelp) PDFs into Reference Materials/Assessments
- Notes: Moved from D:\Downloads at Gustavo's request. Files were not already in the vault (only the Logical-Reasoning-Tests-Study-Guide.pdf was). The two files have different SHA-256 hashes, so both were kept.


**2026-11-25 — Filed Role Guide Assessment (Lead.IC2 2026) documents into new CarMax Dealership folder**
- Actor: Codewhale
- Files: CarMax Dealership/index.md, CarMax Dealership/Role_Guide_Assessment_Tool_Lead.IC2 2026.pdf, CarMax Dealership/Role_Guide_Assessment_Tool_Lead.IC2 2026.docx, CarMax Dealership/Role_Guide_Assessment_Tool_Lead.IC2 2026 Copy To Matt.pdf
- Summary: Filed Role Guide Assessment (Lead.IC2 2026) documents into new CarMax Dealership folder
- Notes: Moved from D:\Downloads at Gustavo's request. New top-level folder created. Git push not performed (pending user authorization).


**2026-11-25 — Refreshed IDP Tracker into MDP era**
- Actor: Codewhale
- Files: CarMax Leadership/IDP Tracker.md
- Summary: Refreshed IDP Tracker into MDP era
- Notes: MDP status (Section 1/6), section dashboard, 90-day actions; local working copy only, no GitHub push

**2026-07-23 — Pushed Loading & Unloading Job Aid and cleaned up assessment PDFs**
- Actor: Antigravity
- Files: Training/Training - Job Aid - Loading & Unloading.md, Reference Materials/Assessments/*, PROJECT_MEMORY.md
- Summary: Committed and pushed local uncommitted changes to GitHub repository.
- Notes: Added the new 2-Car Hauler loading and unloading safety job aid, and removed 4 outdated blank assessment forms.

**2026-07-04 — Commit and push latest workspace changes to GitHub**
- Actor: VaultCommander
- Files: Recognitions/Recognitions Reply.md, .obsidian/workspace.json
- Summary: Commit and push latest workspace changes to GitHub
- Notes: Updated recognitions reply and synced Obsidian workspace settings before pushing to remote repository gus16126/Knowledge.


**2026-07-03 — Rebuilt Communications, Recognitions, and Maintenance indexes**
- Actor: Hermes Agent
- Files: Communications/index.md, Recognitions/index.md, Maintenance Messages/index.md
- Summary: Curated all three remaining connector indexes. Communications: Messages to Management, Team Communications, Training Proposals. Recognitions: framework → given → received → reply cycle. Maintenance Messages: fleet log template.
- Notes: All five connector indexes now curated. Full vault hygiene pass complete.


**2026-07-03 — Rebuilt Training Index as curated table of contents**
- Actor: Hermes Agent
- Files: Training/Index.md
- Summary: Replaced flat 537-line auto-generated dump with 6-section curated index (200 lines). Organized into Peer Training Records, Team Safety Training, Loading & Vehicle Operations, Procedures & Guides, Reference Manuals, and Team Communication. Removed ~40 auto-generated image/video entries (embedded media, no navigation value).
- Notes: 56 wikilinks verified. Most dramatic reduction — 537 lines to 200. Images/videos remain in the folder as embedded media within training messages; they simply no longer clutter the index.


**2026-07-03 — Rebuilt CarMax Leadership index as curated table of contents**
- Actor: Hermes Agent
- Files: CarMax Leadership/index.md
- Summary: Replaced flat 293-line auto-generated dump with 6-section curated index (237 lines). Organized into Performance & Evaluations, Disciplinary, IDP & Development, Evidence Portfolio, Tools & Frameworks, Reference & Policy. Consolidated 8 redundant entries, rewrote 11 noise entries with useful summaries.
- Notes: 66 wikilinks verified. No files were moved — purely an index reorganization. Zero broken links.


**2026-07-03 — Eliminated SOUL.md, collapsed .agent to one-line redirect to AGENTS.md**
- Actor: Hermes Agent
- Files: SOUL.md (deleted), .agent (rewritten to 4 lines)
- Summary: SOUL.md was a triplicate of AGENTS.md — removed after confirming Hermes does not auto-read it. .agent now redirects to AGENTS.md as the single source of truth for all agents.
- Notes: AGENTS.md is now the only canonical agent instruction file. Two files instead of three — zero sync burden.


**2026-07-03 — Vault cleanup: consolidated duplicates, converted PDFs, moved reference materials**
- Actor: Hermes Agent (via Gus)
- Files: Deleted 6 duplicate notes in CarMax Leadership. Renamed 2 Code of Conduct files for clarity. Converted 22 PDFs to searchable markdown (performance reviews, STAR stories, training guides, operator manuals). Moved all 57 PDFs to new Reference Materials/ folder. Updated 24 connector links across CarMax Leadership/index.md and Training/Index.md.
- Summary: Major vault hygiene pass. CarMax Leadership went from 60+ files to ~55 clean markdown notes with zero duplicate content. All PDFs consolidated into Reference Materials/. Connector indexes now contain zero .pdf links — all active references point to searchable .md files.
- Notes: pymupdf used for PDF extraction. Remaining PDFs (49 CFR parts, CDL handbooks, personality tests, blank forms) are in Reference Materials/ with no index links — pure reference, not hub-and-spoke content. One PDF failed extraction (Time Help A Team Member — likely scanned/image-based).


**2026-07-03 — Consolidated duplicate notes in CarMax Leadership**
- Actor: Hermes Agent
- Files: CarMax Leadership/ (6 deletes, 2 renames), CarMax Leadership/index.md (8 link fixes)
- Summary: Merged 4 duplicate Performance Rating files into 1 canonical note. Merged 4 Harver Assessment files into 2 (full report + condensed). Deleted truncated self-eval duplicate. Renamed Code of Conduct files for clarity (Quick Index vs Full Text). All connector links preserved.
- Notes: No content lost — all duplicates contained identical or subset content of the canonical keepers. Commit 1a451c7.


**2026-06-30 — Updated .agent and SOUL.md profiles to match the revised AGENTS.md rules**
- Actor: VaultCommander
- Files: .agent, SOUL.md
- Summary: Updated .agent and SOUL.md profiles to match the revised AGENTS.md rules
- Notes: Aligned all agent profiles to include the latest session protocols, folder names, and communications rules.


**2026-06-30 — Updated self-evaluation draft, mapped master leadership binder file references, merged vocabulary playbook, and pushed project to GitHub**
- Actor: VaultCommander
- Files: CarMax Leadership/Gustavo Guallar-Self-Evaluation Summary - Draft.md, CarMax Leadership/CarMax Master Leadership Binder.md, CarMax Leadership/CarMax Vocabulary & Philosophy.md
- Summary: Updated self-evaluation draft, mapped master leadership binder file references, merged vocabulary playbook, and pushed project to GitHub
- Notes: Standardized terminology for Pre-Trip and Post-Trip inspections, resolved all broken links and orphan files in leadership connectors, and initialized github remote pointing to gus16126/Knowledge.


**2026-06-10 — Updated CarMax Vocabulary & Philosophy Playbook**
- Actor: VaultCommander
- Files: CarMax Leadership/CarMax Vocabulary & Philosophy.md
- Summary: Updated CarMax Vocabulary & Philosophy Playbook
- Notes: Consolidated local and downloaded copies, removing duplicates, and incorporating the official Vision/Mission, Vocabulary standards table, signature guidelines, and keeping local audience guidelines.


**2026-06-10 — Clarified communication protocols in AGENTS.md and SOUL.md**
- Actor: VaultCommander
- Files: AGENTS.md, SOUL.md
- Summary: Clarified communication protocols in AGENTS.md and SOUL.md
- Notes: Specified that CarMax values, 5-step structures, and preferred phrases apply only when drafting outbound documents, and not during direct developer/co-pilot chat communications.


**2026-06-07 — Added management communication guidelines to agent profile, vocabulary file, and project memory**
- Actor: VaultCommander
- Files: AGENTS.md, SOUL.md, CarMax Leadership/CarMax Vocabulary & Philosophy.md, PROJECT_MEMORY.md
- Summary: Added management communication guidelines to agent profile, vocabulary file, and project memory


**2026-06-07 — Completed project memory system setup** #setup #system
- Actor: AI Agent
- Files: PROJECT_MEMORY.md, .scripts/record_memory.py, .instructions.md, README.md
- Summary: Completed project memory system setup
- Notes: System fully functional: agents can now read context, record work, and maintain audit trail across sessions


**2026-06-07 — Created PROJECT_MEMORY.md and helper script** #setup #initial
- Actor: Setup Phase
- Files: PROJECT_MEMORY.md, .scripts/record_memory.py
- Summary: Created PROJECT_MEMORY.md and helper script
- Notes: Initial memory system established with security warnings

### 2026-06-07 — Setup Phase #design

**Session Start: Project Memory System Design** #design #planning
- Actor: AI Agent (initial design phase)
- Files: `PROJECT_MEMORY.md` (created), `.scripts/record_memory.py` (created)
- Summary: Designed and implemented project memory structure; created helper CLI to append entries safely
- Notes: Established that API keys should never be stored in repo files — only secure storage references in memory
- Follow-up: Test helper script and integrate with agent instructions

---

## Decisions

1. **Hub & Spoke Connector Architecture**
   - All major folders (`CarMax Leadership`, `Training`, `Communications`, `Recognitions`, `Maintenance Messages`) have central index files
   - Index files must link to all content files in that folder using `[[wiki links]]`
   - Cross-folder links only when logically necessary

2. **Local Python Environment**
   - Use `.venv` for audit and helper scripts
   - Exclude `.venv` from git via `.gitignore`
   - Python 3.14.5 (from prior setup)

3. **Security: API Keys**
   - **RULE: Never store API keys, tokens, or secrets in repo files**
   - Store secrets in system environment variables, Windows Credential Manager, or local `.env` (excluded by `.gitignore`)
   - In `PROJECT_MEMORY.md`, record only *where* the key is stored, not the value
   - Example: `"DEEPSEEK_API_KEY: stored in system env on dev machine"`

4. **Entry Format**
   - Append-only; use consistent headers
   - Include: timestamp, actor name, files changed, summary, notes, follow-ups
   - Agents call `.scripts/record_memory.py` to create validated entries

5. **Managerial Communication Tone Guidelines**
   - **Matthew Douglas (Manager):** Maintain a professional, direct, and operational tone. Focus on safety, compliance, and metrics. Never lecture or define core CarMax values (like "Doing the Right Thing") to him.

---

## Open Questions

- [ ] How frequently should AI agents record entries? (After each task? Each session?)
- [ ] Should we create a separate audit report file or keep all history in this file?
- [ ] Do we need version control/git integration for memory entries?
- [ ] How deep should agent-recorded entries be? (One-liner vs. detailed notes?)

---

## Next Actions

1. Test `.scripts/record_memory.py` helper script with sample entry
2. Add agent integration instructions to `.instructions.md` (if exists) or create `AGENT_WORKFLOW.md`
3. Document how agents should read this file at session start
4. Update `README.md` with memory usage examples
5. Run connector audit to document current state

---

## How to Use This File

### For Humans

**Recording an entry manually:**
```
### YYYY-MM-DD — Description of Work

- Actor: Your Name or Role
- Files: file1.md, file2.md
- Summary: One-line summary of what changed
- Notes: Additional context (1–2 sentences)
- Follow-up: Any pending items or next steps
```

### For AI Agents

**Reading the memory:**
1. Open this file at session start
2. Read the Summary and last 5–10 Recent Activity entries
3. Review Open Questions and Next Actions to understand context
4. Avoid duplicate work already recorded

**Recording an entry:**
```bash
python .scripts/record_memory.py \
  --actor "AgentName" \
  --action "Describe what you did" \
  --files "path1.md,path2.md" \
  --notes "Optional details"
```

**Security Reminder:**
- Never include API keys, tokens, or credentials in entries
- If referencing a secret's location, use generic language: `"stored in system env"`, `"in local .env"`

---

## Files & Tools

- **`.scripts/record_memory.py`** – CLI helper to append validated entries to this file
- **`README.md`** – Project overview and quick start
- **Connector files** (in each major folder) – Link to this memory file for context

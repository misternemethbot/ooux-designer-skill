# OOUX Designer Skill — Audit Report
> Audited against Reference A (Quick Checklist) from *The Complete Guide to Building Skills for Claude*

---

## Summary

| Category | Status | Notes |
|---|---|---|
| File & folder structure | ✅ Pass | All rules met |
| YAML frontmatter | ✅ Pass (with recommendation) | No blocking issues |
| Description quality | ✅ Pass | Strong trigger coverage |
| Instruction quality | ✅ Pass | Clear, actionable, well-structured |
| Optional fields | ⚠️ Recommendation | `license` and `metadata` absent |
| Before-upload testing | 🔲 Action required | Tests not yet run |

---

## Checklist: Before You Start

| Item | Status | Notes |
|---|---|---|
| Identified 2–3 concrete use cases | ✅ | Full ORCA phases 0–4 plus UX implementation guidance cover well-defined use cases |
| Tools identified (built-in or MCP) | ✅ | Figma MCP (`generate_diagram`), Visualizer, xlsx skill, and file outputs all referenced appropriately |
| Reviewed guide and example skills | ✅ | Applied in this audit |
| Planned folder structure | ✅ | `SKILL.md` + `references/` correctly separated |

---

## Checklist: During Development

### File & Folder

| Item | Status | Finding |
|---|---|---|
| Folder named in kebab-case | ✅ | `ooux-designer` — correct |
| `SKILL.md` exists (exact spelling) | ✅ | File present, exact case confirmed |
| No `README.md` inside skill folder | ✅ | None found — correct |

### YAML Frontmatter

| Item | Status | Finding |
|---|---|---|
| YAML frontmatter has `---` delimiters | ✅ | Opening and closing `---` present |
| `name` field: kebab-case, no spaces, no capitals | ✅ | `ooux-designer` — correct |
| `description` includes **WHAT** | ✅ | "...apply Object-Oriented UX (OOUX) methodology to a product, feature, or design problem" |
| `description` includes **WHEN** (trigger conditions) | ✅ | Explicit trigger phrases and context conditions both present |
| Description under 1024 characters | ✅ | **686 characters** — well within limit |
| No XML tags (`<` or `>`) in frontmatter | ✅ | The `>` on line 3 is YAML block scalar syntax (`description: >`), not an XML tag. No actual XML tags present. |

### Instructions

| Item | Status | Finding |
|---|---|---|
| Instructions are clear and actionable | ✅ | Each phase has explicit outputs, format requirements, and file references |
| Error handling included | ⚠️ | No dedicated error/troubleshooting section in `SKILL.md`. The Facilitation Tips and Common Mistakes sections partially cover this, but there's no guidance on what to do when a phase fails or produces ambiguous results. |
| Examples provided | ✅ | Examples are embedded in `references/examples.md` and linked correctly |
| References clearly linked | ✅ | All three reference files are listed in a table with clear "when to read" conditions |

---

## Checklist: Optional Fields (Recommendations, Not Blockers)

| Field | Status | Recommendation |
|---|---|---|
| `license` | ⚠️ Absent | Since this is intended as open source, add `license: MIT` to the frontmatter |
| `metadata` | ⚠️ Absent | Recommended additions: `author`, `version`, and `category`. See proposed frontmatter below. |
| `compatibility` | ⚠️ Absent | The skill references Figma MCP and the Visualizer tool — both Claude-specific. Adding a compatibility note would help users on other platforms know what to expect. |

### Proposed Frontmatter Addition

```yaml
---
name: ooux-designer
description: >
  Use this skill whenever the user wants to apply Object-Oriented UX (OOUX) methodology
  to a product, feature, or design problem. Trigger on phrases like "OOUX",
  "object-oriented UX", "define my objects", "ORCA", "object map", "content model",
  "design objects", "what are my core objects", "map my system", or when a user
  describes a product and wants to model its structure, relationships, or content.
  Also trigger when a user uploads a PRD, brief, or feature spec and asks for UX
  modeling, system design, or content strategy help. Use this skill proactively any
  time a user is designing a product from scratch or trying to understand the nouns
  of their system before designing UI flows.
license: MIT
compatibility: >
  Optimized for Claude.ai and Claude Code. Diagram output uses the Figma MCP
  (generate_diagram) if connected, or the Claude Visualizer as fallback.
  ORCA worksheet output requires the xlsx skill. Core ORCA phases work on any
  AI platform with system prompt access.
metadata:
  author: misternemthbot
  version: 1.0.0
  category: ux-design
  tags: [ooux, orca, ux, design, system-modeling]
---
```

---

## Checklist: Before Upload

These items require action before the skill is considered release-ready:

| Item | Status | Action |
|---|---|---|
| Tested triggering on obvious tasks | 🔲 Not yet run | Run the test queries below |
| Tested triggering on paraphrased requests | 🔲 Not yet run | Run the test queries below |
| Verified doesn't trigger on unrelated topics | 🔲 Not yet run | Run the negative test queries below |
| Functional tests pass | 🔲 Not yet run | Run a full ORCA workflow end-to-end |
| Compressed as `.zip` file | 🔲 Pending | `zip -r ooux-designer.zip ooux-designer/` |

### Suggested Triggering Tests

**Should trigger:**
```
"Help me apply OOUX to my new SaaS product"
"I need to model the objects in this PRD" [attach a doc]
"Create an ORCA diagram for an e-commerce platform"
"What are the core objects in a booking system?"
"Map my system before I start wireframing"
"Design objects for a healthcare patient portal"
"I'm building a marketplace — what should my data model look like?"
```

**Should NOT trigger:**
```
"Help me write a user story"
"What color palette should I use for my app?"
"Generate a React component for a login form"
"Summarize this research paper"
"Help me write a job description"
```

---

## Additional Observations

### Instruction Body Size
**Word count: 792 words** (body only, excluding frontmatter). The guide recommends keeping `SKILL.md` under 5,000 words and moving detail to `references/`. This skill is well within limits — no action needed.

### Progressive Disclosure
The skill correctly uses progressive disclosure: the frontmatter is lean (686 chars), the `SKILL.md` body provides workflow structure, and detailed content lives in `references/` files loaded on demand. This is exactly the three-level pattern the guide describes.

### Description Quality Assessment
The description is strong. It:
- States **what** the skill does in the opening clause
- Lists **10 specific trigger phrases** users would naturally say
- Covers **file-based triggers** (PRD uploads)
- Includes a **proactive use** case (designing from scratch)
- Avoids vague language

One minor note: the description is heavily trigger-phrase focused but doesn't mention the output types (Mermaid diagrams, database schemas, ORCA worksheets). Adding a brief capabilities line could help users understand the value before they trigger it. This is a polish item, not a fix.

### Missing Error Handling in Instructions
The guide notes that instructions should include error handling. Currently `SKILL.md` has facilitation tips and common mistakes, but no explicit guidance for Claude on what to do when:
- A user's brief is too vague to extract objects
- The references/ files aren't accessible
- The Figma MCP is not connected (though this is partially covered via "if connected")
- A user's object model has circular dependencies

Recommend adding a small `## Edge Cases` section to `SKILL.md`.

---

## Overall Assessment

This is a well-structured, production-quality skill. All blocking requirements from Reference A are met. The issues identified are polish-level recommendations, not structural problems. The skill is ready to upload and test — the primary action item is running the triggering and functional tests before publishing.

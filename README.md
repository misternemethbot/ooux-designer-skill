# 🎯 OOUX Designer Skill

> An open-source AI skill for applying **Object-Oriented UX (OOUX)** principles using the **ORCA framework** — Objects, Relationships, CTAs, and Attributes.

Built for designers, product managers, and developers who want AI-assisted system modeling before jumping into UI flows.

---

## What This Skill Does

This skill teaches AI assistants (Claude, Windsurf Cascade, and others) to:

- Identify core system objects from product briefs or PRDs
- Map relationships between objects using cardinality (1:1, 1:M, M:M)
- Define user-facing CTAs (Calls to Action) per object
- Specify object attributes that become your data model
- Generate Mermaid diagrams and database schemas
- Recommend UI structure based on object complexity

---

## The ORCA Framework

| Letter | Concept | Description |
|--------|---------|-------------|
| **O** | Objects | The "nouns" in your system — User, Product, Order, Task |
| **R** | Relationships | How objects connect — 1:1, 1:M, M:M |
| **C** | CTAs | Actions users perform — Create, Edit, Delete, Publish |
| **A** | Attributes | Object properties — name, email, created_at, status |

---

## Repo Structure

```
ooux-designer-skill/            ← Repo root (this README lives here)
├── README.md                   ← You are here (NOT inside the skill folder)
├── CONTRIBUTING.md             ← Contribution guidelines
├── ooux-designer/              ← The installable skill folder (zip this to upload)
│   ├── SKILL.md                ← Required: main skill instructions
│   └── references/             ← Loaded by Claude as needed
│       ├── orca-framework.md   ← Full ORCA methodology & step-by-step
│       ├── examples.md         ← Real-world examples (e-commerce, blog, LMS)
│       └── ux-states-reference.md ← Three UX implementation approaches
└── guides/                     ← Human-facing resources (not part of skill)
    ├── interactive-guide.html  ← Open in browser for visual walkthrough
    └── ooux-quick-reference.pdf ← Printable reference card
```

> **Note:** Only the `ooux-designer/` folder gets zipped and uploaded as a skill. `README.md`, `CONTRIBUTING.md`, and `guides/` are for human visitors only and must never be placed inside the skill folder.

---

## Installation

> **Important:** The `ooux-designer/` skill folder itself should never contain a `README.md`. This repo-level README is for human visitors only. The skill folder contains only `SKILL.md` and `references/`.

---

### Option 1 — Claude.ai (Upload via Settings)

This is the primary installation method for Claude.ai users.

1. Clone or download this repo
2. Zip the `ooux-designer/` skill folder:
   ```bash
   zip -r ooux-designer.zip ooux-designer/
   ```
3. In Claude.ai, go to **Settings → Capabilities → Skills**
4. Click **"Upload skill"** and select `ooux-designer.zip`
5. Toggle the skill on
6. Test it:
   > *"Apply OOUX principles to [your product description]"*

**For org/team admins:** Skills can be deployed workspace-wide via the Admin console — no individual installs needed.

---

### Option 2 — Claude Code

Place the skill folder directly in the Claude Code skills directory:

```bash
git clone https://github.com/misternemthbot/ooux-designer-skill.git
cp -r ooux-designer-skill/ooux-designer ~/.claude/skills/
```

Claude Code will detect and load the skill automatically on next startup.

---

### Option 3 — Windsurf / Cascade

```bash
cp -r ooux-designer/ /path/to/your/workspace/.windsurf/skills/ooux-designer/
```

The folder name must match the `name` field in the SKILL.md frontmatter (`ooux-designer`). Cascade will detect it automatically.

---

### Option 4 — API (Programmatic Use)

Use the `/v1/skills` endpoint to manage skills, then pass the skill via `container.skills` in your Messages API request.

> **Note:** Skills via API require the **Code Execution Tool beta**.

```python
import anthropic

client = anthropic.Anthropic()

# Option A: Reference a skill already uploaded to Claude Console
response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=4096,
    container={"skills": ["ooux-designer"]},
    messages=[
        {"role": "user", "content": "Apply OOUX to a freelance marketplace platform."}
    ]
)

# Option B: Pass skill content inline (for local dev / testing)
with open("ooux-designer/SKILL.md", "r") as f:
    skill_content = f.read()

response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=4096,
    system=skill_content,
    messages=[
        {"role": "user", "content": "Apply OOUX to a freelance marketplace platform."}
    ]
)
```

See the [Skills API Quickstart](https://docs.anthropic.com) and [Skills in the Agent SDK](https://docs.anthropic.com) for full implementation details.

---

### Option 5 — Any Other AI with System Prompt Access

```
1. Copy the full contents of ooux-designer/SKILL.md
2. Paste into the system prompt of your AI tool
3. Optionally append ooux-designer/references/orca-framework.md if token budget allows
```

---

## Quick Start

Once installed, invoke the skill with prompts like:

```
"Design a task management feature using OOUX principles"
"Create an ORCA diagram for a blog platform"
"Apply object-oriented UX to this e-commerce cart"
"Model the objects and relationships for [your feature]"
"What are the core objects in this PRD?" [attach a document]
```

### Example Output

```mermaid
graph LR
    User[👤 User] -->|creates many| Post[📝 Post]
    Post -->|belongs to| Category[🏷️ Category]
    Post -->|has many| Comment[💬 Comment]
    User -->|writes many| Comment
```

---

## Integration Patterns

### Database Schema

Objects and their ORCA outputs map cleanly to a relational schema:

| ORCA Element | Database Concept |
|---|---|
| Object | Table |
| Attribute | Column |
| Relationship (1:M) | Foreign Key |
| Relationship (M:M) | Junction Table |
| System Attributes | `id`, `created_at`, `updated_at` |

**Example:**
```sql
-- Object: Post
CREATE TABLE posts (
  id          UUID PRIMARY KEY,
  title       VARCHAR(255) NOT NULL,     -- Core attribute
  body        TEXT,                       -- Descriptive attribute
  status      VARCHAR(50) DEFAULT 'draft', -- State attribute
  author_id   UUID REFERENCES users(id),  -- Relational attribute
  category_id UUID REFERENCES categories(id),
  created_at  TIMESTAMP DEFAULT NOW(),    -- System attribute
  updated_at  TIMESTAMP DEFAULT NOW()
);
```

### REST API Design

| ORCA Element | API Concept |
|---|---|
| Object | Resource / Endpoint |
| CTA (Create) | `POST /objects` |
| CTA (Read) | `GET /objects/:id` |
| CTA (Update) | `PUT /objects/:id` |
| CTA (Delete) | `DELETE /objects/:id` |
| Relationship | Nested routes or join endpoints |

**Example:**
```
GET    /posts              → List Posts
POST   /posts              → Create Post
GET    /posts/:id          → View Post
PUT    /posts/:id          → Update Post
DELETE /posts/:id          → Delete/Archive Post
GET    /posts/:id/comments → List Comments on a Post
POST   /posts/:id/comments → Add Comment to Post
```

### UI Component Architecture

| ORCA Element | UI Concept |
|---|---|
| Object | Component |
| Attribute | Prop |
| CTA | Event Handler / Action |
| Relationship | Parent/Child Component tree |

**Example (React):**
```jsx
<PostCard
  title={post.title}           // Core attribute
  status={post.status}         // State attribute
  author={post.author}         // Relationship
  onEdit={() => handleEdit()}  // CTA: Update
  onDelete={() => handleDelete()} // CTA: Delete
  onPublish={() => handlePublish()} // CTA: Transition
/>
```

---

## Troubleshooting

### The AI is producing UI elements instead of objects

**Problem:** Responses include "Dashboard", "Settings Page", or "Modal" as objects.

**Fix:** Prompt more explicitly:
> *"Focus only on data objects — the nouns in the system. Ignore any UI elements like screens, modals, or dashboards."*

The skill instructs the AI to challenge UI nouns, but some models need reinforcement.

---

### Relationships feel vague or missing

**Problem:** The model lists objects but doesn't map meaningful connections.

**Fix:** Ask directly:
> *"For each object, tell me which other objects it must relate to, and what the cardinality is (1:1, 1:M, or M:M)."*

Then ask: *"Are there any isolated objects with no relationships? If so, question whether they belong."*

---

### Attributes are sparse or too generic

**Problem:** Every object just gets `id`, `name`, `created_at`.

**Fix:** Push for depth:
> *"For each object, give me attributes across all five categories: Core, Descriptive, System, Relational, and Computed."*

---

### Mermaid diagram won't render

**Problem:** The generated Mermaid code throws a syntax error.

**Common causes and fixes:**
- Node labels with spaces → wrap in quotes: `Post["Blog Post"]`
- Special characters in labels → escape or simplify
- Circular dependencies → restructure or use `graph TD` instead of `graph LR`

Validate your Mermaid at [mermaid.live](https://mermaid.live) before embedding.

---

### The skill doesn't trigger automatically in Windsurf

**Problem:** Cascade doesn't invoke OOUX even when you describe a product.

**Fix:** Check that:
1. The skill folder is at `.windsurf/skills/ooux-designer/` and contains `SKILL.md` (exact case)
2. The folder name (`ooux-designer`) matches the `name` field in the SKILL.md frontmatter
3. You're using trigger phrases from the skill description (e.g., "OOUX", "ORCA", "object map", "model the objects")

---

### Output is inconsistent across sessions

**Problem:** The skill works well once but gives shallower output later.

**Fix:** OOUX is iterative by design. Always start with:
> *"Start with Phase 0 discovery — ask me about my product before modeling any objects."*

This grounds the model and produces more accurate, tailored output.

---

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for full guidelines.

**Quick version:**
1. Fork the repo
2. Create a branch: `git checkout -b feature/my-improvement`
3. Make your changes
4. Submit a PR with a clear description of what you changed and why

Areas we especially welcome contributions:
- New real-world examples in `docs/examples.md`
- Additional UX state patterns in `docs/ux-states-reference.md`
- Translated versions of the quick reference guide
- Tested prompts for non-Claude AI tools (GPT-4, Gemini, Llama, etc.)

---

## Resources

- [OOUX Official Website](https://www.ooux.com)
- [ORCA Process by Sophia Prater](https://www.ooux.com/resources/orca)
- [Interactive Guide](./guides/interactive-guide.html) — open in any browser
- [Quick Reference PDF](./guides/ooux-quick-reference.pdf) — printable one-pager

---

## License

MIT License — free to use, fork, and contribute. See `LICENSE` for details.

---

*Made with ❤️ for the UX design community. If this helped you, star the repo and share it.*

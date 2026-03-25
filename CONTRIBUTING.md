# Contributing to OOUX Designer Skill

Thank you for wanting to improve this skill! Contributions from the design community make it more accurate, more useful, and better tested across different AI tools and contexts.

---

## Ways to Contribute

- **Add examples** — Real-world ORCA breakdowns for new domains (healthcare, fintech, gaming, etc.)
- **Improve prompts** — Better trigger phrases or clarifying instructions
- **Fix errors** — Corrections to methodology, typos, or broken diagrams
- **Add translations** — Non-English versions of the quick reference guide
- **Test on other AI tools** — Validate the skill works on GPT-4, Gemini, Llama, Mistral, etc.
- **UX state patterns** — Additional implementation approaches beyond the three in `ux-states-reference.md`

---

## Getting Started

1. **Fork** this repository
2. **Clone** your fork:
   ```bash
   git clone https://github.com/YOUR_USERNAME/ooux-designer-skill.git
   cd ooux-designer-skill
   ```
3. **Create a branch** with a descriptive name:
   ```bash
   git checkout -b feature/add-healthcare-example
   # or
   git checkout -b fix/mermaid-syntax-in-examples
   ```
4. **Make your changes**
5. **Test your changes** (see Testing section below)
6. **Submit a Pull Request**

---

## File Structure Guide

```
ooux-designer.skill.md       ← Core skill instructions. Changes here affect all AI behavior.
docs/orca-framework.md       ← ORCA methodology. Keep this accurate to Sophia Prater's process.
docs/examples.md             ← Add new examples here. Follow the existing format.
docs/ux-states-reference.md  ← UX implementation patterns. Add new approaches here.
guides/                      ← HTML and PDF guides. Update when methodology changes.
```

---

## Contribution Standards

### For Examples (`docs/examples.md`)

Each example must include:
- A named domain (e.g., "Healthcare Patient Portal")
- Object list with type (Core / Supporting / Reference)
- Relationship table with cardinality
- CTA table per object
- At least 3–5 attributes per core object
- A working Mermaid diagram

Validate your Mermaid at [mermaid.live](https://mermaid.live) before submitting.

### For Skill Instructions (`ooux-designer.skill.md`)

- Follow the existing YAML frontmatter format
- Keep trigger phrases as concise natural-language phrases
- Test changes against at least two prompts before submitting
- Don't remove existing phases — the ORCA process is methodologically sequential

### For Documentation (`docs/`)

- Write in clear, plain English
- Use second person ("you") not third person
- Keep methodology aligned with Sophia Prater's original ORCA process
- Link to official OOUX resources when citing the framework

---

## Testing Your Changes

Before submitting a PR, verify your changes against these test prompts:

**Basic object identification:**
> "I'm building a recipe app where users can save, rate, and share recipes. Apply OOUX."

**Relationship mapping:**
> "What are the relationships between objects in a project management tool like Asana?"

**CTA completeness:**
> "List all CTAs for a User object in a social media platform."

**Attribute depth:**
> "Give me full attributes for an Order object in an e-commerce system."

If you're testing on a non-Claude AI tool, note which model you used in your PR description.

---

## Pull Request Guidelines

**PR title format:**
```
[type]: short description
```

Types: `feat`, `fix`, `docs`, `example`, `test`

Examples:
- `feat: add healthcare domain example`
- `fix: correct mermaid syntax in blog example`
- `docs: add GPT-4 installation instructions`

**PR description should include:**
1. What you changed and why
2. Which test prompts you used
3. Which AI tool(s) you tested on (model name and version if known)
4. Screenshots or code snippets if relevant

---

## Code of Conduct

This is a community resource for UX practitioners. Please:

- Be respectful and constructive in all comments
- Give credit when building on others' examples or ideas
- Keep discussions focused on improving the skill
- Welcome newcomers to OOUX — not everyone is an expert yet

---

## Questions?

Open a [GitHub Discussion](https://github.com/misternemthbot/ooux-designer-skill/discussions) or file an issue with the `question` label.

---

*This skill is inspired by the OOUX methodology created by [Sophia Prater](https://www.ooux.com). Please respect the original framework when contributing.*

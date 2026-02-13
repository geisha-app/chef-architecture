# Geisha Chef architecture

Welcome! This repository is where architectural decisions for
[Geisha Chef](https://gitlab.com/geisha.app/chef) are proposed, discussed, and
recorded.

## What is Chef?

Chef is a privacy-first recipe curation and cooking guidance platform. It
brings together recipe discovery, structured authoring, step-by-step cooking
mode, technique education, and nutritional analysis — all grounded in open
standards and end-to-end encryption.

People own their recipes completely. Chef syncs across devices through multiple
backends — the hosted Geisha Chef service, self-hosted WebDAV servers
(Nextcloud, ownCloud, Synology), or Git repositories — with conflict-free
merging and zero-knowledge encryption throughout.

The name reflects the role: a chef transforms raw ingredients into something
meaningful. Chef transforms scattered recipes into a curated, searchable,
privacy-respecting culinary library that grows with each person who uses it.

## Ecosystem context

Chef operates within the broader Geisha and Naamio ecosystem:

- **Geisha Grocer** is Chef's companion for shopping and inventory. Recipes in
  Chef generate shopping lists in Grocer, and Grocer's inventory informs Chef's
  "what can I cook" suggestions. Meal plans sync bidirectionally between them.

- **Naamio Link Space** provides the federation layer — service discovery via
  `.well-known/naamio-link`, cross-instance recipe sharing, and encrypted sync
  infrastructure that Chef consumes as a client.

- **Geisha suite** encompasses privacy-first lifestyle applications (Barista,
  Chef, Grocer, Courier, Host, Guide, Aide), all governed by the Omnifi
  Foundation and built on shared Minttu design language.

## What this repository is for

This repository tracks architectural decisions using two complementary
approaches:

- **Decisions** capture internal technical and organisational choices — how
  Chef is built, structured, and maintained.

- **Comments** handle community-facing proposals — changes to public interfaces,
  features, behaviour, and integration patterns that affect how people use
  Chef.

These terms map to well-established practices — decisions are also known as
architecture decision records (ADRs), and comments are also known as requests
for comments (RFCs). We use plainer language to lower the barrier to
contribution.

Both approaches are open to everyone. You don't need to be a maintainer or a
regular contributor to submit a proposal. If you have an idea or see something
that could be improved, you're welcome here.

## How the process works

1. **Create an issue** using one of the issue templates (decision or comment) to
   signal your intent and invite early feedback.
2. **Draft a proposal** using the document templates in `templates/`.
3. **Submit a merge request** with your proposal in `decisions/` or `comments/`.
4. **Discuss** — for decisions, technical leads review over 7–14 days. For
   comments, the community discusses for a minimum of 14 days.
5. **Decision** — once consensus is reached, the proposal is merged and becomes
   part of the project's record.

The full process, including how consensus works, how disagreements are resolved,
and what happens with urgent decisions, is documented in the
[Omnifi Foundation handbook](https://handbook.omnifi.foundation/engineering/architecture/).

## Projects in scope

Proposals in this repository may affect any part of the Chef ecosystem:

**Recipe foundation**
- Recipe data model aligned with Schema.org Recipe vocabulary
- URL import with automatic structured data extraction (JSON-LD, microdata)
- Plain-text recipe parsing with ingredient and instruction detection
- Multi-format export (Schema.org JSON-LD, Cooklang, Markdown, PDF)
- Recipe scaling with automatic quantity recalculation
- Unit conversion (metric, imperial, volume, weight)

**Recipe discovery and content extraction**
- Recipe detection in visited pages via Schema.org and Open Graph
- Blog content extraction with readability analysis
- Social media recipe capture (video transcription, ingredient extraction)
- Photo-based import via optical character recognition
- Recipe quality scoring (completeness, clarity, structured data depth)
- Content deduplication via recipe hashing
- h-recipe microformats extraction for IndieWeb sites
- Feed-based recipe discovery (RSS, Atom with recipe extensions)

**Recipe authoring**
- Structured recipe editor (ingredients, steps, metadata, timing)
- Ingredient autocomplete from curated food database
- Photo upload, cropping, and per-step annotation
- Voice-to-text dictation for instructions
- Recipe validation (missing temperatures, unclear quantities)
- Version history with diff view and rollback
- Recipe forking with attribution to original author

**Collections and organisation**
- Hierarchical collections with drag-and-drop arrangement
- Multi-tag system with intelligent suggestions
- Full-text search across recipes, ingredients, and notes
- Smart collections driven by saved queries
- Seasonal and occasion-based organisation
- Content profiles (household, personal, professional)

**Cooking mode**
- Full-screen step-by-step guidance with large typography
- Voice commands for hands-free navigation
- Per-step timers with system notifications and concurrent management
- Temperature conversion inline (Celsius, Fahrenheit)
- Ingredient checklist with cross-off tracking
- Mise en place overview (ingredients, equipment, prep tasks)
- Cooking session pause and resume
- Wake lock to prevent screen dimming

**Technique library**
- Illustrated technique guides (knife skills, sauces, bread, pastry)
- Video demonstrations for complex techniques
- Difficulty ratings, prerequisites, and equipment recommendations
- Cooking science explanations (emulsions, gluten, fermentation, Maillard)
- Technique-to-recipe linking
- Skill progression tracking based on cooking history

**Nutrition and dietary management**
- Per-serving nutritional analysis (macros and micronutrients)
- Dietary profile management (vegan, keto, Mediterranean, custom)
- Allergen detection and warnings (gluten, dairy, nuts, shellfish)
- Religious dietary law support (halal, kosher)
- Medical restriction profiles (low-sodium, diabetic-friendly)
- Ingredient substitution suggestions with nutritional comparison
- Integration with open food composition databases

**Grocer integration**
- Shopping list generation from selected recipes
- Automatic ingredient categorisation (produce, dairy, pantry, protein)
- Inventory-aware recipe suggestions ("what can I cook")
- Use-up recipes for items approaching expiration
- Meal plan creation with bidirectional CRDT sync (Yjs)
- Batch cooking and meal prep workflows

**Federation and community**
- Naamio Link Space protocol discovery via `.well-known/naamio-link`
- Cross-instance recipe sharing with visibility controls (private, federated, public)
- Follow and subscribe to public recipe collections
- Collaborative cookbooks with role-based permissions
- Recipe reviews and ratings (federated, privacy-preserving)
- MLS group encryption for private shared collections (RFC 9420)
- Recipe forking with attribution chain

**Intelligence and extensibility**
- On-device recipe recommendations based on cooking history
- Seasonal and local ingredient suggestions
- Cooking skill assessment and progression pathways
- Carbon footprint estimation per recipe
- Wasm plugin interface for custom parsers, scorers, and enrichment
- Knowledge management bridges (Obsidian, Logseq, Zotero)
- W3C Web Annotation export for cooking notes

**Progressive web application**
- Deno Fresh application with Islands Architecture at `chef.geisha.app`
- Offline cooking via Service Workers and IndexedDB
- View Transitions API for smooth navigation
- Web Share Target API for recipe capture from other applications
- Responsive layout with Minttu and Geisha styling

**Native applications**
- iOS and iPadOS (Swift/SwiftUI)
- Android (Kotlin Multiplatform)
- Desktop (macOS, Windows, Linux)
- Seamless handoff between progressive web application and native apps

If your proposal spans multiple areas, note all affected projects in your
proposal so the right people can weigh in.

## Governance

Geisha Chef is governed by the
[Omnifi Foundation](https://omnifi.foundation), a community-driven organisation
that stewards open source projects. The architecture decision process — how
proposals are written, reviewed, and decided — is defined in the
[Omnifi Foundation handbook](https://handbook.omnifi.foundation/engineering/architecture/)
and applies equally to all contributors.

Decisions are made through consensus. Technical leads facilitate the process but
don't dictate outcomes. Every voice carries weight, and dissenting perspectives
are documented and valued. See the
[governance model](https://handbook.omnifi.foundation/engineering/architecture/governance/)
for full details.

## Getting started

New to the project? Here's how to get oriented:

1. **Browse existing proposals** in `decisions/` and `comments/` to see what's
   been decided and how proposals are structured.
2. **Check open merge requests** for proposals currently under discussion.
3. **Read the handbook** for
   [detailed process guidance](https://handbook.omnifi.foundation/engineering/architecture/).
4. **Open an issue** if you have questions — there are no bad questions.

## Repository structure

```
├── README.md              You are here
├── CONTRIBUTING.md        How to submit proposals
├── templates/
│   ├── decision.md        Decision template
│   └── comment.md         Comment template
├── decisions/             Accepted decisions
├── comments/              Accepted comments
└── .gitlab/
    └── issue_templates/
        ├── decision.md    Issue template for proposing a decision
        └── comment.md     Issue template for proposing a comment
```

## Code of conduct

All participation is subject to the
[Omnifi Foundation code of conduct](https://handbook.omnifi.foundation/CODE_OF_CONDUCT/).
We're committed to a welcoming, respectful, and inclusive environment.

## License

CC BY-SA 4.0 — see LICENSE for details.

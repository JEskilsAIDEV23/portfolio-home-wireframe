# Johan Eskils | Developer Portfolio

> **Project status:** Planning / homepage wireframe  
> **Target domain:** [eskils.dev](https://eskils.dev)  
> **Repository:** `portfolio-home-wireframe` (temporary GitHub username: `JEskilsAIDEV23`)

A personal software engineering portfolio connecting analytical science, information theory, AI development and independent evidence systems.

This repository starts with a **responsive homepage wireframe** and will evolve into a professional portfolio. Its primary audience is employers, engineering teams and technical collaborators. The site should communicate what Johan builds, how he reasons about systems, and what the available evidence actually supports.

## 1. Project goals

1. Present Johan Eskils as a software and AI engineer with a distinctive analytical background.
2. Make selected projects understandable in under a minute without sacrificing technical depth.
3. Give recruiters and technical reviewers different paths through the same content.
4. Explain SIRE-NG accurately as **system-independent evidence support**, not a search engine or RAG implementation.
5. Link to live demonstrations and original research while keeping the portfolio focused and accessible.
6. Make claims traceable to demonstrations, documentation or explicitly labeled design intentions.

### Non-goals

- Rebuild the Wisdom of Inference laboratory inside the portfolio.
- Claim that experimental demos establish universal validity or retrieval superiority.
- Present evidence reporting as proof of semantic truth.
- Depend on the current GitHub username in application logic or site branding.

## 2. Audience and visitor journeys

| Audience | Primary question | Preferred route |
| --- | --- | --- |
| Recruiter | What can Johan contribute? | Home → Projects → About → Contact |
| Engineering lead | How does he design and implement systems? | Projects → Engineering → Case studies |
| Research-minded reviewer | What is observable, reproducible and limited? | Projects → Research → Demonstrations |

## 3. Proposed navigation

- **Home:** concise positioning, featured projects and contact actions.
- **Projects:** case studies and live demonstrations.
- **Engineering:** architecture, information theory, evaluation and notes.
- **Research:** curated entry points to Wisdom of Inference and WoI-Lab.
- **About:** analytical chemistry → chemometrics → bioinformatics → software/AI engineering.
- **Contact:** LinkedIn, GitHub and verified contact channel.

### Homepage sections, top to bottom

1. **Header/navigation**: name or monogram, primary navigation, accessible mobile menu if needed.
2. **Hero**: “From analytical science to inspectable systems.” Short description and two calls to action: **Explore Projects** and **View Research**.
3. **Selected Projects**: SIRE-NG Evidence, Intergalactic Zoo, Intergalactic Steakhouse, Semantic Furniture Search.
4. **Engineering principles**: separation of concerns, inspectable observations, empirical evaluation.
5. **Research Lab**: brief introduction and link to WoI-Lab.
6. **About**: the continuity between scientific method validation and modern software engineering.
7. **Contact/footer**: LinkedIn, GitHub, research links and copyright.

### Suggested visual direction

- Clear, restrained engineering aesthetic; typography first.
- Responsive cards and generous spacing; strong contrast and keyboard focus states.
- Dark-first styling is a design proposal, not a requirement.
- One conceptual architecture graphic in the hero, clearly labeled **illustrative**.
- Avoid unnecessary animation, large dependencies and decorative dashboards.

## 4. Project inventory

### SIRE-NG Evidence | Core research

**Positioning:** A system-independent evidence support layer intended to report observable information relationships. It does not own retrieval, ranking or semantic interpretation.

**Case-study outline:**
- Problem and motivation
- Input/output contract (to be verified against implementation)
- Separation from upstream systems
- Evidence reporting and provenance
- Experimental observations
- Limitations and validation status

**Important distinction:** Current search demos illustrate integrations; they do not define the full scope of the evidence layer. General applicability is a design goal until independently demonstrated.

Demo: [SIRE-NG](https://sire-ng.wisdomofinference.com/)

### Intergalactic Zoo | Experimental demonstration

A purpose-built fictional Alien-language corpus demonstrating lexical retrieval and a separate frozen SIRE-NG Evidence projection. A retrieved candidate can have **no reported evidence**. Neither retrieval nor evidence is equivalent to truth.

Demo: [Intergalactic Zoo](https://zoo.wisdomofinference.com/)

### Intergalactic Steakhouse | Application demonstration

A fictional product-catalogue search experience demonstrating BM25 retrieval alongside separate observable Evidence receipts. The exact scope of the dedicated Steakhouse page should be checked before publication.

Links: [Steakhouse](https://wisdomofinference.com/steakhouse/) · [SIRE-NG catalogue demo](https://sire-ng.wisdomofinference.com/)

### Semantic Furniture Search | Earlier applied AI project

Internship work involving computer vision, vector embeddings, multimodal models and retrieval-augmented generation for furniture discovery. Document the actual contribution, architecture and validated outcomes before publishing a full case study.

## 5. Content rules

Every substantial project page should follow:

1. **Problem:** what was being addressed?
2. **Role:** what did Johan personally design or implement?
3. **Architecture:** components and system boundaries.
4. **Implementation:** technologies and engineering decisions.
5. **Evidence:** what was actually observed or measured?
6. **Limitations:** what does the experiment *not* establish?
7. **Links:** live demo, source code, documentation when available.

Use labels such as **Implemented**, **Demonstrated**, **Hypothesis**, **Planned** and **Not independently validated**. Do not turn speculative performance or generality claims into marketing facts.

## 6. Proposed repository structure

```text
portfolio-home-wireframe/
├── README.md
├── index.html                 # Initial standalone homepage wireframe
├── assets/
│   ├── images/               # Verified project screenshots and illustrations
│   └── icons/
├── styles/
│   └── main.css
├── scripts/                   # Only if interaction is necessary
├── content/
│   └── projects/              # Case-study source content
└── docs/
    ├── design-decisions.md
    ├── content-audit.md
    └── accessibility-checklist.md
```

This is a **target structure**, not a claim that the files already exist. Start with plain HTML and CSS; introduce a framework only if maintenance or content needs justify it.

## 7. Roadmap

### Phase 0: Content and scope
- [x] Establish portfolio positioning and core navigation.
- [x] Identify the initial featured projects.
- [x] Define SIRE-NG as independent evidence support rather than RAG/search.
- [ ] Verify links, project names and current demo availability.
- [ ] Collect accurate technical claims, screenshots and project outcomes.

**Exit criterion:** a source-backed content outline for each homepage section.

### Phase 1: Homepage wireframe
- [ ] Build semantic HTML for the homepage.
- [ ] Add responsive layout and basic design tokens.
- [ ] Implement project cards and clear calls to action.
- [ ] Add mobile navigation if necessary.
- [ ] Review the wireframe at narrow and wide screen sizes.

**Exit criterion:** readable, navigable prototype without build tools.

### Phase 2: Project case studies
- [ ] Publish SIRE-NG overview with explicit system boundaries.
- [ ] Publish Zoo demonstration overview and limitations.
- [ ] Publish Steakhouse demonstration overview and limitations.
- [ ] Document Semantic Furniture Search and personal contribution.
- [ ] Link every major technical claim to supporting material.

**Exit criterion:** each featured project has a consistent, evidence-aware case study.

### Phase 3: Professional presentation
- [ ] Write About page and concise professional summary.
- [ ] Add selected experience and verified credentials.
- [ ] Ensure LinkedIn and GitHub links are current.
- [ ] Add a clear contact method without exposing unnecessary personal data.
- [ ] Review copy for recruiter readability and technical precision.

**Exit criterion:** visitors can identify skills, contributions and next steps quickly.

### Phase 4: Quality and deployment
- [ ] Check keyboard navigation, focus visibility and semantic headings.
- [ ] Check responsive behavior at 320 px and common desktop widths.
- [ ] Verify contrast, alt text and reduced-motion behavior if relevant.
- [ ] Validate HTML and test all outbound links.
- [ ] Add metadata, page titles and social previews.
- [ ] Deploy to the intended domain after review.

**Exit criterion:** accessible, stable, deployable first release.

### Phase 5: Iteration
- [ ] Add deeper architecture notes and experiment summaries.
- [ ] Refine project screenshots and demonstrations.
- [ ] Track content revisions and clearly date experimental results.
- [ ] Reassess technology choices only when there is a concrete need.

## 8. Definition of done for v1

- [ ] Homepage works on desktop and mobile.
- [ ] Navigation and all visible links function.
- [ ] Featured projects distinguish application demos from the independent evidence layer.
- [ ] No unsupported scientific, performance or universality claims.
- [ ] At least one clear route to contact Johan.
- [ ] Basic accessibility and content review completed.
- [ ] Repository contains setup and maintenance instructions.

## 9. Source websites

- [Wisdom of Inference](https://wisdomofinference.com/)
- [WoI-Lab](https://lab.wisdomofinference.com/lab/)
- [SIRE-NG demonstration](https://sire-ng.wisdomofinference.com/)
- [Intergalactic Zoo](https://zoo.wisdomofinference.com/)
- [Intergalactic Steakhouse](https://wisdomofinference.com/steakhouse/)
- [Personal portfolio domain](https://eskils.dev/)

These are source/reference links. Some interactive or dynamic content may require manual browser verification.

## 10. GitHub account and migration

The repository currently lives under the student-era username `JEskilsAIDEV23`. The project identity should remain **Johan Eskils / Developer Portfolio**, independent of the GitHub handle. When the username changes, review repository links, profile links, deployment settings and any hard-coded URLs.

## 11. First implementation task

Create `index.html` with the homepage sections in §3 and style it using a small CSS file. Use real content and working anchors, but treat architecture diagrams as illustrative until verified against the implementation.

---

**Guiding principle:** Make the engineering understandable, the evidence inspectable and the limitations explicit.

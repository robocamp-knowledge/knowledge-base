# RoboCamp Knowledge Base

This repository is the public, structured knowledge hub for RoboCamp.  
It serves as the central, authoritative source of information for:

- course descriptions and curriculum structure,
- licensing plans and product metadata,
- lesson-to-standard mapping (NGSS, ISTE, CCSS, CSTA, PL),
- structured blog content (posts and chapter-level JSON),
- public FAQ inventory (one Knowledge Unit per published occurrence),
- knowledge index metadata (`metadata/knowledge_index.json`) for AI-assisted learning and semantic references,
- archived social media content,
- video metadata and transcripts,
- JSON schemas for all knowledge objects.

It supports:
- AI assistants and agents (ChatGPT, Zapier, n8n, custom GPTs),
- SEO and content publishing,
- data consistency across all RoboCamp automation systems.

---

## Repository Structure

```
.github/               # workflows and CI configuration
blog/                  # articles and structured chapters (EN/PL)
  └── articles/        # individual blog articles
    ├── 3d-printing-in-school/
    ├── lego-science-review/
    └── lego-spike-prime-review/
faq/                   # public FAQ inventory
metadata/              # automatically generated semantic indexes (e.g., knowledge_index.json)
offer/                 # product and educational offer data
  ├── catalog/         # pricing catalogs (PL/EN)
  ├── courses/         # course metadata and content
social/                # social media archive and posts
tools/                 # helper scripts, schemas and utilities
```

---

## Public FAQ Inventory

The [FAQ inventory](faq/faq_inventory.json) lists public Polish and English Q&A. The migration baseline contains 272 occurrences across 29 pages. Each occurrence has a stable ID and exactly 18 Knowledge Unit fields. Repeated questions or answers on different pages retain separate IDs.

A record reflects a Q&A confirmed in the public HTML at export time, including answers that are initially collapsed. The `status` field describes whether the content is current. A `null` value means the export did not confirm whether the content was up to date. Automatic synchronization with the website has yet to be implemented.

Integrations should read `faq/faq_inventory.json`. The [former index](https://github.com/robocamp-knowledge/knowledge-base/blob/18fd42b9b5a503187af8eadb6266c7ee0a121851/metadata/faq_inventory.json) is available in Git history. [Commit `0a19d55`](https://github.com/robocamp-knowledge/knowledge-base/commit/0a19d550160d795a6583d50d3b3fe084edecb685) removed the old path from `main`. The repository review could not confirm whether consumers outside the inspected repositories have switched paths.

---

## License

All content is licensed under **Creative Commons Attribution–NonCommercial 4.0 (CC BY-NC 4.0)**.  
Commercial use is not permitted.  
Attribution is required.  
See the `LICENSE` file for full terms.

---

## Contact

RoboCamp  
https://www.robocamp.eu  
support@robocamp.eu

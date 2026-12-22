---
name: format-note
description: >-
  Formats Obsidian notes in this Quartz + Anki Flashcards vault. Use whenever
  the user asks to format a note, clean up a note, add #card flashcards, fix
  tags or backlinks, or check whether a note belongs in a different folder.
---

# Format Note (Obsidian + Anki Flashcards + Quartz)

Apply these exact steps to every note the user asks to format. Preserve 100% of factual content, code blocks, tables, links, images, and wikilinks—restructure cleanly without deleting explanations or inventing facts.

## 1. Check Folder Placement (and Duplicates)

Match the note's primary topic against the folders under `content/`:

| Folder | Belongs here |
| --- | --- |
| `content/AI/` | AI, LLMs, RAG, MCP, prompts, agents, and agent-workflow concepts (e.g., `Session`, `Router`, `Sandbox`, `Scaffolding`, `Spec-driven-Development`) |
| `content/Architecture/` | Software architecture concepts, styles, and patterns (`Architecture`, `Architecture-Style`, `ADR`, `DDD`, `MVC`, `SOA`, `CAP-theorem`, `Clean-Architecture`, `Hexagonal-Architecture`, `Microservice-Architecture`, `Monolithic-Architecture`, `Modular-Architecture`, `Federation-Architecture`, `Event-driven-architecture`, `Big-ball-of-mud`, `Dependency-Injection`, `Separation-Of-Concerns`, `Tight-Coupling`) |
| `content/Security/` | Authentication, authorization, IAM, session security, web security & encryption (`JWT`, `OAuth`, `OIDC`, `PKCE`, `RBAC`, `SSO`, `SSO-Callback`, `SCIM`, `LDAP`, `Keycloak`, `OTP`, `JIT`, `Cookie`, `Absolute-Timeout`, `Idel-Timeout`, `CSRF`, `XSS`, `WAF`, `Encryption`) |
| `content/Backend/` | Server concepts, APIs, backend testing, DTOs |
| `content/Database/` | Databases, SQL, transactions, ACID, indexing, locks, pagination (`Cursor`, `Keyset-pagination`), pooling (`Pool`), ORMs, Redis, caching |
| `content/Network/` | Protocols & networking (`HTTP`, `HTTPS`, `SSL`, `TLS`, `TCP`, `DNS`, `VLAN`, `SSE`, `Streamable-HTTP`, `WebSocket`) |
| `content/DevOps/` | Deployment, infrastructure, reverse proxy/web server (`Nginx`), containers (`Docker` setup), observability stack (`Prometheus`, `Grafana`, `Alloy`, `OpenTelemetry`, `Log-Rotation`), clustering, load/pressure testing (`K6`) |
| `content/Frontend/` | Browser, HTML, CSS, UI/UX, Vue, Pinia, Vite, TanStack Query, forms/validation, Playwright |
| `content/Java/` | Java language, JVM, OOP in Java, Spring, Spring Boot, Hibernate |
| `content/JavaScript/` | JS/TS, Node, NestJS, Zod, pnpm workspaces, decorators |
| `content/Python/` | Python syntax, Django, venv, migrations |
| `content/PHP/` | PHP, Laravel |
| `content/Android/` / `content/Kotlin/` | Android Studio, Jetpack Compose, Kotlin |
| `content/Algorithm/` / `content/Data-Structure/` | Sorting, DP, greedy, backtracking, branch-and-bound, CLRS/Neapolitan, graphs, hash tables |
| `content/Software-Development/` | SDLC, AIDLC, TDD, SDD, MVP, CI/CD, CDN, technical debt, architecture overviews |
| `content/Project-Management/` | Git, GitLab, Git Flow, Agile, Sprint, QA, semantic versioning, changelog |
| `content/Product/` | PRD, Product Owner, product concepts |
| `content/System-Design/` | Design patterns & high-level system design |
| `content/Programming-Languages/` | Compilers, BNF, paradigms, syntax/semantics, PL theory (`Lua` included here) |
| `content/Latex/`, `content/Obsidan/`, `content/Quartz/` | Tool-specific notes |

Do NOT move or add `#card` to non-study files: `content/Hobbies/`, `content/Templates/`, `content/codeless/`, `content/index.md`, `content/list-of-unknowns.md`.

If the note is in the wrong folder:
1. Check whether a duplicate/typo note with the same concept already exists elsewhere before moving or creating a new file.
2. Move it with `git mv <old> <new>`.
3. Update its bottom folder backlink (e.g., `[[Backend]]` → `[[Network]]`).
4. Update any explicit path-qualified wikilinks across `content/` (e.g., `[[Backend/DNS]]` → `[[Network/DNS]]`).
5. Add a link to the note in the destination folder's MOC note (e.g., `content/Network/Network.md`) if missing.
6. Note to the user that moving a previously Anki-synced note changes its `obsidian://` Source path, so any orphaned old Anki card may need to be removed during sync.

## 2. Clean Frontmatter & Tags

Required frontmatter keys:
```yaml
---
title: <Concept Name>
publish: true
date created: YYYY-MM-DD
---
```

Rules:
- Use `date created:` (NOT `date:`). Keep an existing `date created:` value if already present.
- **Never** modify, invent, or delete `flashcards:` metadata or `^q-xxxx` block IDs—Obsidian manages those for Anki sync.
- **Remove duplicate tags:** any frontmatter tag whose name matches an existing note filename in `content/`—including case, hyphen/space/underscore differences, or clear abbreviations/aliases (e.g., `springboot` → `Spring-Boot`, `springframework` → `Spring-Framework`, `nodejs` → `Node-js`, `cap` → `CAP-theorem`, `gateway` → `API-GW`, `software-architecture-patterns` → `Architecture-Pattern`, plus exact matches like `backend`, `database`, `frontend`, `ai`, `agent`, `network`, `java`, `javascript`, `python`, `devops`, `git`, `acid`, `oop`, `architecture`, `test`, `software-development`, `project-management`, `api`, `product`, `orm`, `vue`, `rag`, `mcp`, `websocket`, `django`, etc.)—MUST be removed from `tags:` and represented as a `[[Wikilink]]` backlink instead (unless self-linking).
- **Keep non-note tags** that have no corresponding file (e.g., `Sah`, `Nitros`, `dba-agent`, `uni`, `log`, `hardware`, `design-pattern`, `protocol`, `book`, `team-work`, `framework`).
- If no tags remain, omit the `tags:` key completely (never leave an empty `tags:`).

## 3. Structure Headings & `#card` Flashcards

- **Redundant H1:** Remove a top `# Title` heading immediately below frontmatter when it duplicates `title:` (Quartz already renders `title:` as the page `<h1>`).
- **Level & syntax:** Every concept worth memorizing uses `## Concept Name #card`.
  - If the note starts directly with prose or `**Definition:**`, add a top `## Concept Name #card` heading.
  - Remove bold `**...**` inside headings (except literal backticked code like `` `**kwargs` ``).
  - Remove leading numbers (`1.`, `A.`) and `What is ...?` / `What are ...?` phrasing—prefer clean concept names (e.g., `## Middleware #card`, `## Middleware vs. Controller #card`).
- **Vault-wide uniqueness (prevents Anki duplicate errors):**
  - Before finalizing any `## Heading #card`, search `content/` for identical `## <Heading> #card` lines (case-insensitive).
  - If another note already uses that exact card title, disambiguate with short parenthetical context, e.g., `## Module (NestJS) #card`, `## Event (Event Streaming) #card`, `## Encapsulation (Java) #card`, `## Isolation (ACID) #card`.
- **No empty cards:** Never leave a `#card` heading with no body directly before another heading.
- **No subheadings inside cards:** Never use `###` or `####` inside a `#card` block (they can split the card).
- **Nest supporting details inside the card:**
  - Wrap examples, analogies, and short code demos in `> [!example] <Title>` callouts directly under the card.
  - **Every** line inside a callout—including blank lines—must begin with `>` (blank line = `>`).
  - Use **bold labels** (`**How it works:**`, `**Common uses:**`, `**Key points:**`) instead of subheadings.
  - Use ASCII diagrams inside ```` ```text ```` blocks when helpful.
- **Non-flashcard sections:** Leave long code walkthroughs, installation/setup guides, command cheatsheets, recap sections (`## Key Takeaways`, `## Summary`, `## In Summary`), pure link-index/MOC notes, and empty stubs as plain `## Heading` **without** `#card`.
- **Code fences:** Keep fences balanced (including inside `>` callouts). Use 4-backtick outer fences if nesting triple-backtick examples. Add language tags (e.g., `javascript`, `typescript`, `bash`, `text`, `sql`, `yaml`) to bare ```` ``` ```` fences for Quartz syntax highlighting. Never place `#card` inside a code fence.

## 4. Maintain Backlinks Footer

End every study note with a backlinks footer separated by `---`:
```markdown
---
[[Parent-Folder]]
[[Related-Concept-1]]
[[Related-Concept-2]]
```

Rules:
- Always include the parent folder link (e.g., `[[Backend]]`, `[[Database]]`, `[[Network]]`, `[[Frontend]]`, `[[AI]]`, `[[DevOps]]`).
- Add `[[Wikilinks]]` for distinct technical concepts mentioned in the note that have their own `.md` file in `content/`.
- Do **not** self-link (`[[Same-Note]]`) or add noisy generic words (e.g., `performance`, `browser`, `libraries`, `memory` when used generically).
- Remove empty template placeholder links such as `[[]]`.
- Check the parent folder's MOC note (e.g., `content/Frontend/Frontend.md`) and add `- [[<Note-Name>]]` if this is a new note not yet listed there.
- **Critical Anki rule:** If the note ends with a `^q-xxxx` block ID, insert any new `[[Wikilinks]]` **above** that `^q-xxxx` line so the block ID stays intact at the end of the file.
- Ensure any removed duplicate tag has its matching `[[Wikilink]]` in the body/footer (unless self-linking).

## 5. Website Compatibility

- Do **not** add CSS rules in `quartz/styles/custom.scss` to hide `#card`. The `StripCardTag` transformer in `quartz.config.ts` already strips standalone `#card` tags from headings during `npx quartz build` (removing them from headings, top tag list, Table of Contents, and `/tags/card`).

## 6. Validate Before Finishing

Run a quick check after editing:
1. Frontmatter starts and closes with `---`, uses `date created:`, and has no empty `tags:`.
2. Zero duplicate tags matching existing note filenames.
3. All code fences are balanced (outside and inside callouts), and no `#card` appears inside a code fence.
4. Every `#card` line matches `^##\s+.+\s+#card$`, has non-empty content below it, has no bold `**` outside backticks, and is unique across `content/` (case-insensitive).
5. Any existing `flashcards:` frontmatter and `^q-xxxx` block IDs are still present and unchanged.
6. Run `npx quartz build` when moving files, merging duplicates, or editing many notes, to confirm 0 build errors and no `tags/card` leakage in `public/`.

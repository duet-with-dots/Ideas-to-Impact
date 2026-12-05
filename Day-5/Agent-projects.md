# Agent Projects

## Day 5

### Claude Code (free)

```
curl -fsSL https://claude.ai/install.sh | bash
```

#### Configuration

```
export ANTHROPIC_BASE_URL="https://openrouter.ai/api"
export ANTHROPIC_AUTH_TOKEN="sk-or-v1-your_key_here"
export ANTHROPIC_API_KEY=""


export ANTHROPIC_DEFAULT_SONNET_MODEL="nvidia/nemotron-3-ultra-550b-a55b:free"
export ANTHROPIC_DEFAULT_OPUS_MODEL="openrouter/free"             
export ANTHROPIC_DEFAULT_HAIKU_MODEL="minimax/minimax-m3:free"  

```


#### LLM wiki

```

$ mkdir llmwiki
$ cd llmwiki

$ claude

```

Prompt: 

```

Set up an LLM Wiki knowledge base in the current directory following Andrej Karpathy's LLM Wiki pattern. Execute the following tasks step by step:

1. **Initialize Git & Workspace Config:**
   - Initialize a new git repository in the root directory if one does not already exist.
   - Create a `.gitignore` file to exclude OS-specific files (`.DS_Store`) and temporary workspace files (`.obsidian/workspace.json`).
   - If using [Obsidian](https://obsidian.md/) as the IDE, configure or document settings so attachments download locally to `raw/assets/`.

2. **Create the Three-Layer Directory Structure:**
   - `raw/` (Layer 1 — Immutable source documents: clipped articles, papers, PDFs, CSV/JSONL data files, and meeting transcripts. You read from here; never modify or delete files here.)
   - `raw/assets/` (Local images and media referenced by raw documents.)
   - `wiki/` (Layer 2 — The LLM-compiled knowledge base.)
   - `wiki/sources/` (Individual summary pages for each ingested raw source.)
   - `wiki/entities/` (Pages for specific people, organizations, tools, accounts, and projects.)
   - `wiki/concepts/` (Pages for core ideas, theories, methods, and patterns.)
   - `wiki/analyses/` (Syntheses, comparisons, Marp slide decks, and answers to complex queries filed back into the wiki.)

3. **Create the Navigation, Synthesis, and Logging Files:**
   - Create `wiki/index.md` (Content-oriented catalog): Organize entries into **Overview**, **Analyses**, **Concepts**, **Entities**, and **Sources**. Include formatting rules at the top: `- [[page-name]] — One-line summary (Updated: YYYY-MM-DD | Sources: N)`.
   - Create `wiki/log.md` (Chronological append-only record): Add an initial entry formatted with a grep-parseable prefix: `## [2026-12-05] init | Initialized LLM Wiki structure`.
   - Create `wiki/overview.md`: A living, high-level synthesis of the entire knowledge base, initialized with a placeholder noting that no sources have been ingested yet.

4. **Create `CLAUDE.md` (Layer 3 — The Schema & Operating Rules):**
   Write a complete, disciplined `CLAUDE.md` in the root directory that governs how you build and maintain this wiki. Include these exact rules and workflows:
   - **Core Philosophy & Boundaries:** The wiki is a persistent, compounding artifact—compile knowledge once and keep it current rather than re-deriving it on every query. `raw/` is strictly read-only.
   - **Formatting & Obsidian Conventions:**
     - Use standard Markdown with `[[wikilinks]]` for cross-references so Obsidian's Graph View and backlinks work cleanly.
     - Include YAML frontmatter (`title`, `type`, `tags`, `updated`, `sources`, `status`) on every wiki page so Obsidian's **Dataview** plugin can query metadata dynamically.
     - Support **Marp** frontmatter (`marp: true`) when asked to generate presentation slide decks inside `wiki/analyses/`.
   - **Precision & Provenance Rules:**
     - Cite the exact source file and page/line number (e.g., `(source-name, p. 4)`) for every factual claim.
     - Do not over-compress granular numbers, financial tables, or raw datasets into prose summaries; link directly to the underlying `raw/` file (such as CSVs or source pages) so exact values can be read at query time.
     - Never silently overwrite a changed fact—mark outdated claims as superseded (`superseded_by`) and note contradictions when a newer source overturns an older one.
     - When ingesting markdown files with local images in `raw/assets/`, read the text first and inspect referenced images separately when visual context is needed.
   - **Workflow 1 — Ingest:** When told to ingest a file from `raw/`, read it thoroughly, discuss key takeaways if requested, write a summary page in `wiki/sources/`, create or update all relevant pages in `wiki/entities/` and `wiki/concepts/` (often touching 10–15 pages per source), update `wiki/overview.md`, flag any contradictions with existing claims, update `wiki/index.md`, and append a `## [YYYY-MM-DD] ingest | <Title>` entry to `wiki/log.md`.
   - **Workflow 2 — Query:** When asked a question, read `wiki/index.md` first to locate relevant pages, read those pages, and drill down into the cited `raw/` source files whenever exact figures or granular details are needed. Synthesize an answer with citations, append a `## [YYYY-MM-DD] query | <Topic>` entry to `wiki/log.md`, and offer to save valuable syntheses, comparisons, or Marp decks as new pages in `wiki/analyses/`.
   - **Workflow 3 — Lint:** When asked to health-check the wiki, audit `wiki/` for: (a) contradictions between pages, (b) stale claims superseded by newer sources, (c) orphan pages with no inbound `[[wikilinks]]`, (d) important concepts mentioned across pages that lack their own dedicated page, and (e) missing cross-references or data gaps. Suggest new questions to investigate, report findings, fix approved issues, and append a `## [YYYY-MM-DD] lint | Health check` entry to `wiki/log.md`.
   - **Optional Search Scaling:** Note that `wiki/index.md` serves as primary navigation at moderate scale (~100 sources), and local markdown search tools like [qmd](https://github.com/tobi/qmd) (BM25 + vector + reranking via CLI/MCP) can be added later as the vault grows.

5. **Verify & Summarize:**
   - Confirm all directories and files are created cleanly.
   - Output the final directory tree and wait for my first source file in `raw/`.

   ```

Install `Markdown NodeGraph View` for visualization

### Goolge Agents

* **Shopping Agent (Notebook):** [View on GitHub](https://github.com/google/adk-docs/blob/main/examples/python/notebooks/shop_agent.ipynb)

* **Youtube shorts assistant:** [View on GitHub](https://github.com/google/adk-docs/tree/main/examples/python/agent-samples/youtube_shorts_assistant)


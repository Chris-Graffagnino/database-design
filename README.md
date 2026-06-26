# Database Design

A Claude skill: a practical operating manual for designing relational schemas and writing correct, performant SQL when building software applications.

Defaults target **PostgreSQL 16+** and **MySQL 8.0+ (InnoDB)**, with engine-specific differences called out explicitly.

## What it covers

- **Schema modeling & normalization** — representing the domain truthfully, aiming for 3NF, and denormalizing only against measured queries
- **Data types, keys & constraints** — making illegal states unrepresentable in the database, not just the app
- **Indexing & query performance** — choosing indexes for real access paths, reading `EXPLAIN (ANALYZE, BUFFERS)`, and avoiding N+1s
- **Transactions, isolation & locking** — correctness under concurrency and diagnosing deadlocks
- **Migrations & operations** — forward-only, online migrations that assume production data and live traffic
- **Postgres / MySQL gotchas & antipatterns** — what differs between engines and what to avoid

## How it's organized

| File | Purpose |
| --- | --- |
| `SKILL.md` | The index and phase checklists for Claude: **model → constrain → index → query → operate** |
| `AGENTS.md` | Cross-tool entry point for Codex and other `AGENTS.md`-aware harnesses |
| `references/schema-design.md` | Schema modeling and normalization |
| `references/indexing-and-performance.md` | Indexing strategy and query tuning |
| `references/transactions-and-concurrency.md` | Isolation, locking, and deadlocks |
| `references/migrations-and-operations.md` | Online, forward-only migrations |
| `references/postgres.md` | PostgreSQL-specific guidance |
| `references/mysql.md` | MySQL-specific guidance |
| `references/antipatterns.md` | Common mistakes to avoid |
| `references/canonical-sources.md` | Source material and further reading |

Start with `SKILL.md`, then open the matching file in `references/` for depth on any topic.

## Using the skill

This is a [Claude](https://claude.com/claude-code) skill. When loaded, it activates automatically for tasks involving database schema design, SQL, indexing, migrations, or query performance. It triggers on phrases like "design a schema", "create table", "add an index", "slow query", "EXPLAIN", "migration", "deadlock", "Postgres", and "MySQL".

### Other agents and models

The reference material is model-agnostic — only the activation layer differs by tool:

- **Codex and other `AGENTS.md`-aware harnesses** — read `AGENTS.md`, which mirrors `SKILL.md` and points at the same references. Most of these tools do not lazy-load files, so open the matching `references/*.md` when a task calls for depth.
- **Cursor / Windsurf** — copy the content into a rules file (e.g. `.cursor/rules/*.mdc`).
- **Raw model APIs with no agent loop** — inline `SKILL.md` (and the relevant references) into the system prompt, or inject them via a retrieval step. The YAML frontmatter is inert in this context and can be stripped.

## License

[MIT](LICENSE)

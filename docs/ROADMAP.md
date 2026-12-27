# bloodgram versioning roadmap (target 1.0)

Policy: Semantic Versioning. Pre-1.0 minor releases (0.N.0) may include breaking changes only when documented in CHANGELOG with migration notes; patch releases fix bugs/docs without API changes. 1.0.0 freezes the public API (deprecations follow normal semver).

Current surface: v0.1.0 released + ongoing post-release work; ~391 public fn declarations (generated Bot wrappers + helpers), 185+ meaningful tests.

| Version | Theme | Scope | Exit criteria |
| --- | --- | --- | --- |
| 0.1.0 (released) | Foundation | Generated Bot API 10.5 types/methods, HTTP transport, dispatcher/filters, FSM memory/sqlite, polling/webhook, formatting, builders | Green CI, release notes |
| 0.2.0 | Dispatcher & FSM 2.0 | Nested routers, error handlers/middleware, Redis FSM storage, SQLite TTL/migrations, scene actions/wizard, +30 meaningful tests | All items tested; >=215 tests; docs updated |
| 0.3.0 | Full Bot UX | Polls/quizzes/checklists/payments/games/inline/webapp helpers, complete media helpers, parser edge cases, fuzz/property tests, +40 tests | >=255 tests; fuzz harnesses green |
| 0.4.0 | Reliability | Rate limiting/retry/backoff tuning, long-poll robustness, memory/perf checks, examples and docs complete, +30 tests | >=285 tests; benchmarks recorded |
| 1.0.0 | API freeze | Finalize public API, 100% public docs, security review (token secrecy, signing), CI matrix, migration guide | No open roadmap blocker; >=300 tests; release approved |

Release gate for every tag: blood check/test/lint clean, examples build, CI green, CHANGELOG + DEVLOG updated, tag/release published.

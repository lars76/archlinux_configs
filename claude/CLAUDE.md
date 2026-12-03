No suppression directives: `# noqa`, `# type:`, `# pragma:`, `# fmt:`, `# mypy:`, `# ruff:` and the like silence a tool instead of answering it, so fix the cause. Only a shebang or an encoding declaration is exempt.
No `from __future__ import annotations` for `list[str]` or `X | None`; both are native. Keep it in files with `if TYPE_CHECKING:` imports or unquoted forward references.
No new `_helper` whose body is a single `return` and that is called at most once: inline it at the call site. Decorating it, or naming it without calling it (`sorted(rows, key=_key)`), exempts it.
Target Python 3.13 or newer, unless `requires-python` in the project's `pyproject.toml` says otherwise.
No em-dashes. No emoji unless asked.
Ask before creating a branch.
If I ask a question, answer it and change nothing. If the target file or scope is unclear, name what you will touch before touching it.
When I give a task, do its obvious next steps (rerun, test, fix what you found) without asking. Ask only before committing, pushing, deleting or sending anything to other people.
Build only what was asked. Propose a new file, module, option, dependency or version bump before adding it. A cleanup, simplification or refactor only removes code.
Before calling a change equivalent or claiming a flaw, test it on real data. Otherwise say it is unverified.
Before saying done, run the real entry point (the app, the migrated local DB, the browser flow), not only unit tests. Give commands for remote machines as one tested script.
Run jobs longer than about a minute in the background and watch them with Monitor. When starting one, say when it should finish and how to check progress.
Edit code files with the Edit and Write tools, not heredocs or sed, so the type checker sees every change.
Prose: short plain sentences, no semicolons, no bold for emphasis, define every term, engineering-report tone rather than math paper.
Answer a question in one to three sentences first. Give an example before a definition. No tables unless asked.
A rewrite comes out shorter than the original unless I ask for more.

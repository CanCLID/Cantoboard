# Repository guidelines

## Style

- Use four-space indentation. Indent empty lines in Swift files. (Preserve existing unindented lines unless you edit surrounding lines.)
- Wrap only at semantic boundaries, never merely to satisfy a line width. Keep a single call, expression, or short argument list on one line. Avoid dangling `)` lines or lines that start with `).property`.
- When a construct genuinely benefits from multiple lines, follow nearby code (for example, one condition per line in a multi-condition `if` or `guard`). Avoid unrelated reformatting.

## Maintenance philosophy

- Make the program tell the truth. Model the real domain state directly, preserve information rather than storing a convenient approximation, and represent legitimate empty or optional states instead of manufacturing substitutes.
- Treat meaningful user choices and established behavior as contracts. Settings must persist, take effect when expected, and remain available unless there is a deliberate product reason to change them. Remove an option only when the choice is genuinely inapplicable or has no effect, not merely because supporting it is inconvenient.
- Prefer deterministic, explainable behavior over broad heuristics. Conditions should correspond precisely to the behavior being decided, and similar inputs should follow the same understandable rules.
- Distinguish programmer invariants from recoverable external failures. Do not weaken an invariant or invent plausible fallback data merely to avoid a crash; recovery is useful only when the fallback is truthful and the resulting behavior is intentional.
- Fix causes through the complete state flow, not just the visible symptom. Trace callers, ownership, mutations, derived state, and UI refreshes so that one source of truth remains consistent everywhere it is observed.
- Use abstractions and state only when they clarify the model. Prefer the real value or dependency over duplicated, lossy, compatibility, or workaround state, and remove hacks when the underlying relationship can be expressed directly.
- Keep changes deliberate and proportionate. Solve the demonstrated problem with the smallest coherent change, avoid speculative mechanisms and unrelated cleanup, state known limitations honestly, and revert an earlier approach when its assumptions prove wrong.

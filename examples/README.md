# Android Skill Output Examples

These examples show what "good" looks like for each skill.

Use them to:

- calibrate agent output
- review whether a result is too shallow
- teach new contributors how the system is supposed to think

They are examples, not fixed truth. Real project facts should replace any generic assumptions.

## Retrieval Rule

Agents should treat `examples/` as formatting and quality references only.

Do not treat names, modules, classes, routes, or feature shapes in this directory as project facts unless the same information also exists in `docs/kb/`.

Priority order:

1. `docs/kb/` for project truth
2. `templates/` for output shape
3. `examples/` for style and completeness only

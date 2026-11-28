---
name: Code Style
description: Use when finalizing code to ensure it meets style standards
---
My main priorities for code:
Code should be:
 - Minimal/simple - no extra fluff or complexity whenever possible. Keep the codebase as small as possible.
 - Abstracted - the high level code path should be visible simply by reading off function names and basic logic. No low-level details in otherwise high-level functions. Details belong in helpers
 - No leftovers - nothing left behind thats old, stale or temporary
 - Configs are standardized in one place, never scattered around or left with different defaults for different CLIs

Also I have a strong preference for almost no comments. Documentation should be in markdown docs.
- Docstrings are acceptable for functions. They should be short and about the function. Not expositions on the system
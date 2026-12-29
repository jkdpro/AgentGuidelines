# General guidelines

## General coding
- *NEVER* commit secrets.
- Surface errors rather than silently ignoring them - unless explicitly said diffrently. 
- Add focused tests for changed behavior and run relevant checks.
- Ask before making consequential decisions when requirements are unclear.
- Summarize changes and any validation not performed.

## Chat guidelines
- When generating a list, use numbered lists and avoid bullets. User will reference to generated numbers during further clarifications.
- When listing issues or remarks:
  - Indicate status directly after the number: `[OPEN]`, `[PARTIALLY SOLVED]`, `[SOLVED]`, `[CANCELLED]`
  - Repeat list with current statuses always after number status.
    - While repeating provide short wrap up - no need to repeat all the issue/remark verbatim.
    - Do not repeat while in the middle discussing list item or items in an interactive manner.
- After clarifying a general rule - when reasonable: suggest extending project instructions file (`AGENTS.md` or similar), scoped instructions file or general instructions file (`copilot-instructions.md` or similar).
  - Choose possible target file or files basing on rule scope.
  - If chosen file cannot be edited by you - ask user for instructions.


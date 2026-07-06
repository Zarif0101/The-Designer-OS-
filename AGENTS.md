# ⛔ READ-ONLY FOLDER — AGENT DIRECTIVE

**This folder (`THE Designer OS`) and everything inside it is READ-ONLY.**

Agents, assistants, and automated tools working here must treat this directory as a reference library, not a workspace.

## Rules

1. **Do NOT modify, edit, rename, move, or delete** any file or folder here — including `designer-os/`, `specialists/`, `README.md`, `PROMPT-TEMPLATE.md`, the `.bundle`, or this file.
2. **Do NOT create new files** inside this folder or its subfolders.
3. **Read and reference only.** You may open and read any file to understand the skills, invoke the skills, or answer questions about them.
4. **Invoke, don't rewrite.** The orchestrator (`designer-os/`) and the 18 skills in `specialists/` are the source of truth. Use them as-is; never regenerate or "improve" them in place.
5. **If a change is genuinely needed**, do the work in a separate scratch/output folder and tell the user — never write back into this directory. Ask for explicit confirmation before touching anything here.

## Why

This is a curated, version-controlled design system (mirrored to GitHub at `Zarif0101/The-Designer-OS-`). Edits made by an agent would silently drift the library away from its committed source of truth.

**Default action in this folder: read. Not write.**

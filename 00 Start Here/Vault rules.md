---
title: Vault rules
area: windows
type: reference
source: personal build rules
updated: 2026-12-24
tags: [windows]
---
# Vault rules

How to add to this vault without making a mess. This is the **Windows concept + enumeration** vault, kept separate from the CPTS attack vault.

## Adding and changing

- **Add a command or finding** in the note whose topic it belongs to, not wherever is open.
- **New topic:** a new note only if it is reusable across engagements and is more than ~10 lines. Otherwise a subsection of an existing note.
- **Split** a note when it passes ~100 lines or holds two topics people open separately. **Merge** two notes when neither stands alone.
- **Attack content never lands here.** Move exploit steps to the CPTS vault and leave a linked stub.
- **Every command stays runnable:** keep the exact flags, never truncate a command for space.
- Bump `updated:` in the frontmatter on any edit.

## Shape of a note

1. Frontmatter: `title`, `area: windows`, `type` (concept, enumeration or reference), `source`, `updated`, `tags`.
2. `#` title, then a short paragraph on why it matters.
3. `##` sections: one or two lines saying what the thing is, then the commands with their comments.
4. `## What’s interesting` (red flags to write down) and `## Common mistakes`.
5. Links at the bottom: the attack notes, related notes, and [[00 Index]].

## Folders

- Folders are numbered in the order you use them on a box. Each one answers one question, written on [[00 Index]].
- Put a note in the folder whose question it answers. No loose notes at the top level: only `00 Index` and the README live there.
- After adding, moving or renaming a note, update its line on [[00 Index]].

## Names and links

- Names are the topic, spaces allowed, no section numbers. Only folders and `00 Index` are numbered.
- Link other topics like this: `[[Permissions and ACLs]]`. [[00 Index]] links to every note.
- `00 Index` and the notes in `00 Start Here` use `[name](path)` links, because those also work on GitHub.
- Attack links use the CPTS vault's path: `[[CPTS/40-PrivEsc/Windows-UAC-Bypass]]`. They open only when the `CPTS` and `Windows` folders sit side by side in one folder that Obsidian opens as the vault. Opened alone, this vault shows them as unresolved links; don't click them there, because Obsidian would create an empty note.

## Never put in here

Client data, exam content or real passwords.

## Notation and safety

- `<Name>` means replace it with your own value. `# comment` explains the line above or beside it.
- Practise read-only commands freely. Make changes only to test objects you created, and clean them up.
- Never edit ACLs on `C:\` or system folders, never write to `HKLM`, and never set `Machine`-scope environment variables.
- Back up anything before you change it (for example `PATH`), and print a new value before you save it.
- Only test ports, scans and transfers on machines you own or are authorised to test.

---
back to [00 Index](../00%20Index.md)

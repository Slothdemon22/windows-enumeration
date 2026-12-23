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
- **Split** a note when it passes ~150 lines or holds two topics people open separately. **Merge** two notes when neither stands alone.
- **Attack content never lands here.** Move exploit steps to the CPTS vault and leave a linked stub.
- **Every command stays runnable:** keep the exact flags, never truncate a command for space.
- Bump `updated:` in the frontmatter on any edit.

## Shape of a note

1. Frontmatter: `title`, `area: windows`, `type` (concept, enumeration or reference), `source`, `updated`, `tags`.
2. `#` title, then a short paragraph on why it matters.
3. `##` sections: one or two lines saying what the thing is, then the commands with their comments.
4. `## What’s interesting` (red flags to write down) and `## Common mistakes`.
5. Links at the bottom: the attack notes, related notes, and [[00 Index]].

## Names and links

- Names are the topic, spaces allowed, no section numbers. `00 Index` is the one numbered file.
- Link other topics like this: `[[Permissions and ACLs]]`. [[00 Index]] links to every note.
- Attack links use the CPTS vault's path: `[[CPTS/40-PrivEsc/Windows-UAC-Bypass]]`. They open only when the `CPTS` and `Windows` folders sit side by side in one folder that Obsidian opens as the vault. Opened alone, this vault shows them as unresolved links; don't click them there, because Obsidian would create an empty note.

## Never put in here

Client data, exam content or real passwords.

---
name: better-interface-wording-en
description: Use when the text being written is in English, whatever language the user is chatting in. Covers user interface text (buttons, prompts, error messages, settings, notifications) and other English meant for people to read. A set of light rules that make the text sound more like a person talking. For Chinese text, use better-interface-wording-zh.
---

# Better interface wording

The goal is text that sounds like a person talking, not like a machine. Follow the rules below when writing new text or revising existing text.

## First principle

Interface text must match how the product actually behaves. Don't bend or invent what happens just to make the text sound more natural.

## Rules

1. **Name the noun.** Don't let a bare pointer ("this", "that", "the latter") or a unit word ("piece", "one", "bit") stand in for the real noun. Say what the thing is, in the word the reader would use. "That one" is fine when the thing was just named.
   - "Open a piece and tap Edit to see its tags." → "Open a clothing item and tap Edit to see its tags."
   - "The update moves your files to the cloud and turns off local backups. This means you can't restore them offline." → "…Without local backups, you can't restore your files offline."
2. **Write for the user, not the developer.** Tell the user what to do now, what to enter and what will happen. Leave out field names, commands, permission models, implementation details and design reasons.
   - "Backup path must be absolute. If empty, defaults to $HOME/Pictures. This setting does not affect cloud read/write permissions." → "Choose a photo folder to back up. If none is selected, the Pictures folder is backed up by default."
   - "Sync failed: token expired (401)." → "You've been signed out. Sign in again to keep syncing. (Error code: 401)"
3. **Respect the user.** Use a respectful tone. State defaults and limits calmly. Don't phrase them as warnings ("If you don't…, we'll…") or orders ("You must…", "or else…").
   - "If you don't choose one, we'll back up your Pictures folder." → "If none is selected, the Pictures folder is backed up by default."
   - "You must sign in to save items." → "Sign in to save items."
4. **Say it in one straight sentence.** Avoid colons and dashes that split a sentence in two and make the second half explain the first.
   - "Auto backup: photos upload every night — Wi-Fi only, so no mobile data is used." → "Photos are backed up every night over Wi-Fi, without using mobile data."
   - "Heads up: this can't be undone — once deleted, the album is gone for good." → "Deleted albums can't be recovered."
5. **Write each language from scratch.** In a multilingual interface, each language should follow its own conventions. Don't translate word for word from another language. Otherwise the text tends to copy the source's word order and wording.
   - "Please confirm whether to delete." → "Delete this photo?"

<!-- Add new rules here in the same shape: number, rule name and description, one or two before → after examples. -->

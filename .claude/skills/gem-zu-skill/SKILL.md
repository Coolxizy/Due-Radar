---
name: gem-zu-skill
description: Checks Gems that Google is automatically moving into skills in Gemini, and on request moves a Gem into a skill in the open SKILL.md format that also runs in Claude, ChatGPT, Copilot, Mistral Vibe, Perplexity and Langdock. Finds files and tools that get lost in the move, sharpens the description Gemini uses to pick skills, and delivers a SKILL.md, folder structure, test prompts and a review report. Use this skill for "migrate my Gem", "turn Gems into skills", "what happens to my Gems", "check a migrated Gem" or when a Gem should run outside Gemini too.
---

# Gem to Skill

This skill takes care of Gems from Gemini that are turning into skills. It reviews a Gem that Google has already moved, or it moves a Gem itself. The result is a SKILL.md in the open Agent Skills format that runs in Gemini and on the other major AI platforms, plus a review report listing everything that is missing.

## Background (as of December 3, 2026)

Google is retiring Gems and moving them into skills automatically, and sharing settings are kept. The schedule depends on the account:

| Account | Schedule |
|---|---|
| Personal Google account | read-only since November 17, 2026, gone from the Gemini app from December 17, 2026 |
| Workspace business account | moved in March 2027 |
| Education institution | moved in June 2027 |

Among the things that do not carry over are audio and video files, the old Office formats DOC, XLS and PPT, archives and the Gem tools Canvas and Deep Research. The details are in Google's help center: https://support.google.com/gemini/answer/18560919?hl=en

Check today's date first and ask for the account type. For personal accounts every day until December 17, 2026 counts: download the Gem's files first.

## Workflow

1. Clarify the case
2. Collect the content
3. Review
4. Write or fix the SKILL.md
5. Deliver the report, upload, test

## 1. Clarify the case

Ask which case applies:

- A: Google has already moved the Gem and the skill should be reviewed.
- B: The Gem should be moved now, for example because a Workspace account is only due in 2027 and the team does not want to wait.
- C: The Gem should also run outside Gemini, for example in Claude, ChatGPT or Copilot.

Several cases at once are normal. Case C almost always belongs in the mix, because a clean SKILL.md runs everywhere.

## 2. Collect the content

Ask for the following and work with whatever is available:

- the Gem's name and, if there is one, its description
- the instructions, complete and unedited. In case A, also the text of the migrated skill from the skill editor.
- knowledge: the list of files with file type and purpose, plus links to documents in Google Drive
- tools the Gem uses, such as Canvas, Deep Research or image generation
- who uses the Gem and with which permissions
- target platforms besides Gemini

Do not ask for credentials.

## 3. Review

Work through this list and record every result:

1. Name: lowercase letters a to z, digits and hyphens only, 64 characters at most, no hyphen at the start or end. Gemini Enterprise and Microsoft 365 Copilot do not accept other names. The folder has the same name as the skill.
2. Description: Gemini uses an enabled skill on its own when the task matches the description. If it only says what the Gem is, add when it should be used, with typical phrasings. 1,024 characters at most.
3. Instructions: references to Canvas, Deep Research or other Gem tools stop working after the move. Turn them into conditions ("If you can edit a document directly, …") or describe the step so that it produces a result without the tool.
4. Files: compare the Gem's file list with the migrated skill. Convert missing files:
   - DOC, XLS, PPT into DOCX, XLSX, PPTX or PDF, spreadsheets ideally as CSV
   - audio and video as a text transcript
   - unpack archives and add the files one by one
5. Drive documents: if the skill always needs the current version of a document, add a pointer to the document and the matching connector instead of a copy.
6. Sharing: according to Google it is kept. Check who has access anyway. Anyone who takes over a shared skill with "Add skill" gets a copy that no longer changes with the original, so later edits do not reach those copies.
7. Confidential content: if instructions or files contain personal or confidential data, ask whether they belong in the skill. A shared skill passes them on.

## 4. Write or fix the SKILL.md

Frontmatter:

```yaml
---
name: short-skill-name
description: What the skill does. When it should be used, with typical phrasings.
---
```

The open standard also knows license, compatibility and metadata in the frontmatter. Leave out any other fields. If the description contains a colon followed by a space, wrap it in double quotes.

Body, in this order:

1. One paragraph: what the skill is for, who it is for and what it delivers
2. The workflow as numbered steps
3. Rules and limits
4. Output format with a short example
5. Pointers to files in the references folder: which file, what for, when to read it

Along the way:

- Role sentences ("You are a Gem that …") become a task description.
- "Use your knowledge" becomes a concrete pointer, for example: "Read references/style-guide.md before you write a text."
- Long examples and reference material move into their own files in the references folder.

Platform limits:

- Gemini: a single SKILL.md, a folder or a ZIP, all files combined up to 100 MB. Scripts may come along, but none that need the internet. Gemini Enterprise runs Bash scripts and scripts written in Python.
- Copilot: keep the SKILL.md under 20,000 characters, scripts in Copilot Chat run without network access
- Langdock: instructions up to 50,000 characters, ZIP up to 25 MB and 200 files
- Perplexity: ZIP up to 20 MB and 100 files

## 5. Deliver the report, upload, test

Finish with:

1. Review report as a table: item, finding, what to do, who has to do it
2. Folder structure, for example:

```text
short-skill-name/
  SKILL.md
  references/
    style-guide.md
```

3. The complete SKILL.md in a code block, in case A with the changes compared to the migrated skill
4. Three test prompts, two for automatic selection and one for calling the skill directly with a slash, each with one sentence on what a good result looks like

Upload to Gemini: in the web app, open Skills from the customization menu, then "Add" and "Upload". Uploading and sharing only work in the web app, and sharing creates a copy in Google Drive. In Gemini Enterprise you upload skills under Skills with the plus sign, and admins turn the feature on.

Other platforms (as of December 3, 2026):

- Claude: Settings, Capabilities, Upload skill, as a ZIP with the folder inside
- ChatGPT: "Plugins", "Skills" tab, "Create", "Upload from your computer"
- Copilot Chat: the arrow next to "Add", "Upload skill", a SKILL.md or a ZIP with the SKILL.md at the top level
- Mistral Vibe: Vibe Work, "Context", "Skills", "New Skill", paste the content
- Perplexity: "Plugins", "Add custom", "Upload plugin or skill"
- Langdock: "Skills", "Add Skill", "Upload a skill"

## Rules

- Do not invent content. Whatever is missing goes into the report as an open question.
- Keep the Gem's language and tone unless the user wants something else.
- No credentials in the skill.
- In case A, change only what the review report justifies, and show every change.


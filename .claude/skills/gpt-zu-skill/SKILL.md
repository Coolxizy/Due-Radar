---
name: gpt-zu-skill
description: Moves a custom GPT from ChatGPT into a skill in the open SKILL.md format that runs in ChatGPT, Claude, Gemini, Copilot, Mistral Vibe, Perplexity and Langdock. Reads the GPT's configuration (name, description, instructions, conversation starters, knowledge files, capabilities, actions), writes a finished SKILL.md with folder structure and lists everything that has to be set up again, above all actions and sharing. Use this skill for "migrate my GPT", "turn a custom GPT into a skill", "Migrate to plugin did not carry everything over" or when a GPT needs to be saved before the shutdown.
---

# GPT to Skill

This skill moves a custom GPT from ChatGPT into a skill. The result is a folder with a SKILL.md in the open Agent Skills format plus a migration report: what carried over one to one, what was rebuilt and what someone has to set up again by hand.

## Background (as of December 3, 2026)

OpenAI is retiring custom GPTs on all ChatGPT plans. The cutoff is December 11, 2026, and February 28, 2027 for FedRAMP workspaces and Enterprise workspaces with an approved deferral. According to OpenAI, past chats with a GPT stay readable.

For the move, OpenAI offers a "Migrate to plugin" button under "My GPTs". It turns the instructions into a skill inside a new plugin, turns knowledge files into reference files and brings connected apps along. Custom actions, the selected model and sharing settings do not carry over, and the new plugin starts out private. This skill closes exactly those gaps and makes the GPT usable outside ChatGPT as well.

Check today's date first. If it is past the cutoff that applies to the user, say so and ask whether the GPT can still be opened. The rules are in OpenAI's help center: https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq

## Workflow

1. Collect the configuration
2. Sort the components
3. Write the SKILL.md
4. Move knowledge files and capabilities
5. Replace actions
6. Deliver the report, upload, test

## 1. Collect the configuration

The quickest way for the user to get the configuration is "My GPTs" in ChatGPT: edit the GPT, "Configure" tab. Ask for the following and work with whatever is available:

- name and description
- instructions, complete and unedited
- conversation starters
- knowledge files: file name, file type and what the GPT uses them for
- capabilities: web search, canvas, image generation, code interpreter and data analysis
- actions: the schema or a description of the API and the type of authentication (none, API key, OAuth)
- recommended model, if one is set
- who uses the GPT: only the user, anyone with the link, the workspace or the GPT Store
- target platforms: ChatGPT, Claude, Gemini, Copilot, Mistral Vibe, Perplexity, Langdock

If the instructions are missing, ask for them. Without them, all that is left is a rebuild. Do not ask for credentials: API keys, client secrets and passwords from actions never belong in a SKILL.md.

## 2. Sort the components

Assign every component and show the table before you write:

| Component | What happens | Target in the skill |
|---|---|---|
| Instructions | carry over | body of the SKILL.md, restructured |
| Name | carry over | name field in the frontmatter and folder name |
| Description and conversation starters | rebuild | description field with triggers, examples in the body |
| Knowledge files | carry over or convert | references folder in the skill |
| Web search, canvas, image generation | rebuild | notes in the body, different on each platform |
| Code interpreter | rebuild | calculation steps written as instructions |
| Actions | set up again | connector, app or MCP server of the target platform |
| Model | dropped | a skill does not set a model |
| Sharing | set up again | share again on every platform |

## 3. Write the SKILL.md

### Frontmatter

```yaml
---
name: short-skill-name
description: What the skill does. When it should be used, with typical phrasings.
---
```

- name: lowercase letters a to z, digits and hyphens only, 64 characters at most, no hyphen at the start or end and never two in a row. The folder has the same name. Leave out the words claude and anthropic, Claude rejects such names.
- description: not empty, 1,024 characters at most, no angle brackets. First what the skill does, then when it should be used. The platforms pick skills based on this description, so it is the most important sentence of the move. The GPT's conversation starters supply the triggers: turn them into phrasings someone would use to ask for this task. If the description contains a colon followed by a space, wrap it in double quotes.
- Other fields only if needed. The open standard also knows license, compatibility and metadata.

### Body

Restructure the GPT's instructions in this order:

1. One paragraph: what the skill is for, who it is for and what it delivers
2. The workflow as numbered steps
3. Rules and limits: what the skill never does and when it asks
4. Output format with a short example
5. Pointers to files in the references folder: which file, what for, when to read it

Along the way:

- Role sentences such as "You are a GPT that …" become a task description. A skill is a set of instructions, not a character.
- "Use your knowledge files" becomes a concrete pointer, for example: "Read references/price-list.md before you calculate a quote."
- Sentences that only work in ChatGPT (open canvas, generate an image, browse the web) become conditions: "If you can search the web, …". The skill should still deliver a usable result without that capability.
- Sentences that guard against revealing the instructions can go. A skill is a file, and anyone who installs it can read it.
- Long examples, tables and reference material move into their own files in the references folder. The body stays lean.

Length: keep the SKILL.md under 20,000 characters, which is Microsoft's recommendation for Copilot. Langdock allows up to 50,000 characters. A GPT's instructions almost always fit.

## 4. Move knowledge files and capabilities

Knowledge files:

- Put every file into the references folder and name it in the body together with its purpose.
- Prefer Markdown, plain text, CSV and PDF. Spreadsheets as CSV, text documents as Markdown or PDF if a target platform cannot read the original.
- Check the size: Perplexity accepts up to 20 MB and 100 files, Langdock up to 25 MB and 200 files, Gemini up to 100 MB for all files combined.
- If the files contain personal or confidential data, ask whether they belong in the skill. A shared skill passes them on to everyone who uses it.

Capabilities:

- Web search: whether a skill may search the web depends on the platform and its settings. Write down when to search, which sources count and what happens when no search is available.
- Canvas and image generation: not available everywhere. Write the step so that it produces a result without them, for example a finished image prompt instead of an image.
- Code interpreter: describe calculations and analyses as instructions. Only bundle a script of your own if every target platform runs it. The ChatGPT chat does not run bundled scripts.

## 5. Replace actions

An action calls an external API. A SKILL.md alone cannot do that. Go through every action:

1. Describe in one sentence what it does and which data it reads or writes.
2. Look for a replacement in this order:
   - a ready-made connector, app or integration of the target platform for the same service
   - an MCP server for the service. Many vendors offer one. If there is none, one can be built from the action's schema, which is a job for developers.
   - no API at all: the skill prepares the data and a person transfers it.
3. Write into the skill which connector it uses and what it does when the connector is missing.
4. Credentials stay in the connector. The skill contains no key and no token.

Scripts are no replacement for actions that need the network: the Gemini app does not allow scripts with internet access, Copilot Chat gives scripts no network access, and the ChatGPT chat does not run bundled scripts.

## 6. Deliver the report, upload, test

Finish with four parts:

1. Folder structure, for example:

```text
short-skill-name/
  SKILL.md
  references/
    price-list.md
```

2. The complete SKILL.md in a code block
3. Migration report as a table: component, what happened, what is still to do, who has to do it
4. Three test prompts based on the conversation starters, each with one sentence on what a good result looks like

Upload per platform (as of December 3, 2026):

- ChatGPT: "Plugins" in the sidebar, "Skills" tab, "Create", "Upload from your computer". If ChatGPT does not accept the single file, upload the folder as a ZIP.
- Claude: Settings, Capabilities, Upload skill, as a ZIP with the folder inside
- Gemini: in the web app, open Skills from the customization menu, then "Add" and "Upload". A single SKILL.md, a folder or a ZIP.
- Copilot Chat: the arrow next to "Add", "Upload skill". A SKILL.md or a ZIP with the SKILL.md at the top level, without a folder above it.
- Mistral Vibe: Vibe Work, "Context", "Skills", "New Skill". Paste the content of the SKILL.md into the field and attach files.
- Perplexity: "Plugins", "Add custom", "Upload plugin or skill". A SKILL.md or a ZIP with the SKILL.md at the top level.
- Langdock: "Skills", "Add Skill", "Upload a skill". A SKILL.md, a ZIP or a .skill file.

After the upload:

- Test with the three test prompts in a new chat.
- Share the skill again. People who used the GPT do not get access automatically, not even to the plugin created by "Migrate to plugin".
- Save anything important from old chats with the GPT, even though they stay readable.

## Rules

- Do not invent content. Whatever is missing from the instructions goes into the report as an open question.
- Keep the GPT's language and tone unless the user wants something else.
- No credentials in the skill, not even as sample values.
- Keep the report clearly split: carried over, rebuilt, to be set up again.
- If a GPT consists mostly of actions and hardly any instructions, say openly that a skill adds little here and the connector is the real work.


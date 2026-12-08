---
name: skill-portieren
description: Checks an existing SKILL.md against the open Agent Skills standard and the limits of ChatGPT, Claude, Gemini, Copilot, Mistral Vibe, Perplexity and Langdock, and rewrites it so it runs everywhere. Finds invalid names, descriptions that are too long, references to tools and folders of a single platform, scripts that fail somewhere and files above the upload limits. Delivers the new SKILL.md, a list of changes and a traffic light per platform with the matching upload path. Use this skill for "port this skill", "does this skill run in ChatGPT too", "adapt a skill for Copilot", "use a Claude skill in Gemini" or before a team rolls a skill out across several platforms.
---

# Port a Skill

This skill takes an existing SKILL.md, checks it against the rules of seven AI platforms and rewrites it so it runs everywhere. The content and purpose of the skill stay the same. Only what gets in a platform's way changes.

The rules below are as of December 3, 2026. Vendors change them often. If you can search the web and the result hinges on a rule, check it in the vendor's documentation.

## Workflow

1. Read the skill
2. Check five areas
3. Rewrite
4. Deliver the report with a traffic light

## 1. Read the skill

Ask for:

- the complete SKILL.md
- every file in the skill's folder, with file type and size
- target platforms. If none are given, check all seven: ChatGPT, Claude, Gemini, Copilot, Mistral Vibe, Perplexity, Langdock.
- origin: written in-house or by others. For skills by others, check the license and keep author and license notes.

## 2. Check five areas

### A. Frontmatter

- The frontmatter sits at the very top between two lines of three hyphens and is valid YAML.
- name: lowercase letters a to z, digits and hyphens only, 1 to 64 characters, no hyphen at the start or end, never two in a row. The folder has the same name. Gemini Enterprise and Microsoft 365 Copilot do not accept skills with other names.
- name does not contain the words claude or anthropic, Claude rejects such names.
- description: not empty, 1,024 characters at most, no angle brackets. It says what the skill does and when it should be used. Every platform picks skills based on this description.
- If the description contains a colon followed by a space, it needs double quotes, otherwise strict YAML parsers fail.
- Other fields: the open standard knows license, compatibility and metadata. Fields that only one platform reads are removed, or their meaning moves into the text. That includes fields for model choice, argument hints, invocation locks, hooks and context, as well as the list of permitted tools, which the standard only lists as experimental.

### B. Length

- Count the characters of the whole SKILL.md.
- Above 20,000 characters: Microsoft recommends less for Copilot.
- Above 50,000 characters: Langdock does not allow more for instructions.
- Anthropic advises keeping the body under 500 lines.
- Fix: move examples, tables and reference material into their own files in the references folder and name them in the body with their purpose.

### C. References to a single platform

Look for passages that only work on one platform and make them neutral:

- Paths into Claude's hidden folder, in the home directory or in the project: replace them with paths relative to the skill folder, for example references/template.md.
- Tool names that only exist in Claude, such as the tools for multiple-choice questions, for task lists, for delegating to sub-agents, or the English names of the read, write and edit tools: describe what should happen instead. "Ask", "Read the file", "Split the work into steps".
- MCP tool names in Claude's notation, with the server name and a double underscore: name the service and write "through the connected connector".
- Placeholders such as $ARGUMENTS and commands that Claude runs before reading (an exclamation mark before a command in backticks): describe what the user provides and which information the skill needs.
- Slash commands, hooks, plugins and settings of a specific app: describe them neutrally or remove them.
- ChatGPT specifics such as canvas, GPT roles or references to actions: phrase them as conditions ("If you can edit a document directly, …").
- Gemini specifics such as Gem tools: the same.
- References to project files such as CLAUDE.md or AGENTS.md: call them "the project's instructions".

Light references such as "fetch the page" or "search the web" are fine, other models carry them out in the same spirit.

### D. Scripts

If the skill contains scripts, check each target platform:

| Platform | Scripts |
|---|---|
| ChatGPT | The chat does not run bundled scripts, Codex does. |
| Claude | runs scripts when code execution is turned on |
| Gemini | The app does not allow scripts with internet access. Gemini Enterprise runs Bash scripts and scripts written in Python. |
| Copilot | Copilot Chat accepts scripts in Python, JavaScript, TypeScript or Shell, without network access and without installing packages. GitHub Copilot runs them fully. |
| Mistral Vibe | Not documented for Vibe Work, test first. The Vibe CLI runs them locally. |
| Perplexity | Network access is not documented for Computer, test first. In the Agent API they run in a sandbox with network access. |
| Langdock | run in a sandbox when the skill is used, live data only through attached integrations |

Fixes:

- If a script only processes text, precise instructions can often replace it.
- If a script needs the network, a connector or an MCP server belongs there instead. The skill names it and says what happens without it.
- Packages are not installed at runtime. Whatever a script needs is written in the text so someone can set it up in advance.
- Every script gets one sentence in the body: what it is for and what the skill does when it does not run.

### E. Files and package

- File types: every platform reads Markdown, plain text, CSV and PDF. Convert old Office formats (DOC, XLS, PPT). Langdock skips file types it does not know during import.
- Sizes: Gemini up to 100 MB for all files combined, Perplexity up to 20 MB and 100 files, Langdock up to 25 MB and 200 files. The Perplexity Agent API accepts up to 32 MiB and 100 files with exactly one SKILL.md.
- No credentials in files, no personal data without asking.

ZIP layout:

- flat, the SKILL.md sits at the top level: for Copilot Chat, Perplexity, Gemini and Langdock
- with a folder, the ZIP contains the folder named after the skill with the SKILL.md inside: for Claude, for ChatGPT if it does not accept the single file, and for Langdock
- Mistral Vibe Work: no upload, paste the content of the SKILL.md into the field and attach files

Folders for terminal agents:

- Codex: ~/.agents/skills/
- Antigravity by Google: ~/.gemini/config/skills/ or .agents/skills/ in the project
- GitHub Copilot: ~/.copilot/skills/ or .github/skills/ in the project
- Vibe CLI by Mistral: ~/.vibe/skills/ or ~/.agents/skills/
- Claude: Claude's skill folder in the home directory

## 3. Rewrite

- Change only what the check justifies. Content, purpose, language and tone stay.
- Show every change as a pair: before, after, reason.
- Parts that move out get their own files with descriptive names in the references folder.
- If a skill is pointless without one specific platform, for example because it only drives that platform's tools, say so openly instead of bending it.

## 4. Deliver the report with a traffic light

Finish with:

1. Traffic light per platform as a table: platform, light (runs, runs with a note, does not run), reason, upload path
2. List of changes (before, after, reason)
3. Folder structure
4. The complete new SKILL.md in a code block, plus every new file
5. Three test prompts the user can try on every platform

Upload paths (as of December 3, 2026):

- ChatGPT: "Plugins", "Skills" tab, "Create", "Upload from your computer"
- Claude: Settings, Capabilities, Upload skill
- Gemini: in the web app, Skills from the customization menu, "Add", "Upload"
- Copilot Chat: the arrow next to "Add", "Upload skill"
- Mistral Vibe: Vibe Work, "Context", "Skills", "New Skill"
- Perplexity: "Plugins", "Add custom", "Upload plugin or skill"
- Langdock: "Skills", "Add Skill", "Upload a skill"

## Rules

- Do not invent platform capabilities. If a rule is unclear, the traffic light says "test first".
- No credentials, neither in the skill nor in the report.
- For skills by others, author and license notes stay intact.


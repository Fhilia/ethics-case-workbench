# Ethics Case Workbench: Fukushima Daiichi

A browser tool that walks you through a full ethics case analysis of the 2011 Fukushima Daiichi accident, one step at a time. It helps you structure your own reasoning and never writes the analysis for you.

Built for a group assignment in ENGR4960J (Global Engineering Ethics).

**Live demo:** https://fhilia.github.io/ethics-case-workbench/

<!-- Add a screenshot as docs/screenshot.png, then replace this line with: ![Ethics Case Workbench](docs/screenshot.png) -->

## What it is

One HTML file. No libraries, no server, no account. Open it in a browser and it works, even offline. Everything you type is saved in your own browser and never sent anywhere.

The method follows the ten step ethical analysis process from the course textbook (section 2.3). Each step has a plain language guide, guiding questions and a short list of what you need to finish it.

## The ten steps

| Step | What you produce |
| --- | --- |
| 1. Identify issues | Ethical issues, each written as a question |
| 2. Narrow the focus | One or two focus issues, with reasons |
| 3. Relevant facts | A fact board (material, individual, organizational) and a list of missing facts |
| 4. Assumptions | An assumption log where each assumption has a justification |
| 5. Definitions | A glossary of value loaded words and how you use them |
| 6. Ethical analysis | Principles that apply, conflicts between them, and a ranking |
| 7. Review the process | A checklist for missed facts, unclear terms and bias, with a loop back to steps 3 to 6 |
| 8. Resolve the issue | Conclusions with short justifications |
| 9. Practical constraints | Excusing or mitigating conditions people faced |
| 10. Avoid the problem | A prevention plan with at least three concrete ways |

## Other features

1. **Case briefing.** A side panel with the timeline, key figures (for example the 5.7 m design basis against a tsunami of roughly 13 to 15 m) and sources, always one click away.
2. **Reflect.** A rule based reader that looks at what you wrote and points out gaps, contradictions, loaded words and steps that do not match each other. It gives prompts to think about, not corrections.
3. **AI log.** A place to record where AI helped, what it contributed and how you checked it. The tool flags entries accepted without checking.
4. **Summary and export.** Print or save as PDF (A4 or US Letter), copy as plain text, copy as LaTeX, or download a .txt file. You choose which steps to include.
5. **Backup.** Save your work as a .json file and load it on another computer.
6. **Dark and light mode**, and an option to turn animations off.

## How the feedback works

The "Reflect" panel is not a language model. It is a set of plain JavaScript rules that read your text and check things like: an issue that does not say who acts, a fact with no source, a loaded word with no definition, or principles that all come from the same group. It never writes analysis for you.

## What it cannot do

1. It cannot verify facts or sources. You must check every reference yourself.
2. It cannot tell you whether an ethical conclusion is correct.
3. It cannot grade your work.

## Run it

1. Open the live demo link above, or
2. Download `index.html` and double click it.

## How it is built

Plain HTML, CSS and JavaScript in one file, with the fonts (IBM Plex and Source Serif) embedded so it works offline. State is kept in a single object and autosaved to `localStorage`. Pages are switched with a hash router.

## AI statement

This program was built with AI assistance (vibe coding). The case facts come from public sources listed inside the tool (IAEA, TEPCO, World Nuclear Association, Japan Ministry of the Environment and others). Check them before relying on them.
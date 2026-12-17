# Presentation Cue Cards

Turn a technical report and a slide deck into notes you can use while presenting: short cues to keep you on track, plus a separate guide to help you prepare for questions.

Presentation Cue Cards is a reusable skill for AI agents. It is designed around security and technical findings, but can adapt to other subjects. Give your agent the source material and the context for your presentation; the skill guides it through selection, synthesis, and preparation.

## Install

```sh
npx skills add nilsonpmjr/cue-cards-presentation --skill presentation-cue-cards
```

The skill follows the [Agent Skills](https://agentskills.io/) format. The CLI installs it for supported agents; document-reading capabilities depend on your agent and its environment.

## What you get

**Cue cards** are brief, scannable prompts in the presentation language. With a PowerPoint deck, they follow the actual slide order, including opening and closing slides. Without a deck, they are organized into proposed presentation blocks. They leave room to speak naturally instead of prescribing a script.

**A preparation guide**, written in English, holds the supporting detail: relevant definitions, background, questions you might be asked, unresolved points, and references to the source material. Its contents adapt to the presentation rather than following a fixed template.

Both deliverables are separate Markdown files: `cue-cards.md` and `preparation-guide.md`. The agent does not edit the presentation. See the [fictional example](examples/example-output.md) for an illustration.

## How it works

1. **Provide your sources.** Use one or more Markdown, Word (`.docx`), or PowerPoint (`.pptx`) files. A deck can provide the structure while a report supplies supporting detail.
2. **Set the context.** Share your audience, presentation language, available time, and any constraints. The agent asks for consequential details that are missing.
3. **Choose the findings.** The agent asks how many findings to present and confirms the selection. For security reports, it suggests critical and high findings first; medium and low findings can be included as appropriate. If a deck already contains findings, it checks whether those are the final selection.
4. **Review the materials.** The agent creates the two Markdown files, flags gaps or conflicting information, and identifies source locations where available. Check the output against the original material before presenting.

The skill preserves the severity assigned in the report and does not invent missing evidence, impact, or technical explanations. If the agent cannot read a file or inspect a slide element, it should tell you what it could not verify. For other subjects, the selection step adapts to the main topics or conclusions.

## Example prompt

> Use `security-report.docx` and `results-deck.pptx` to prepare cue cards for a 20-minute presentation to a non-technical client. Present in English. Suggest the four findings we should cover, then wait for my selection. Create a separate preparation guide with likely questions and any points I should check with the assessor.

You can also supply only a report, request another presentation language, or specify your selection upfront. The guide remains in English; the cue cards follow the presentation language.

## Privacy and limitations

Your source material may contain sensitive information. Use an agent and tools appropriate for your organization's handling requirements. This skill does not require an upload or a hosted service, but the tools and model you choose may process data outside your machine.

The skill is a set of instructions, not a standalone parser or executable program. Its ability to read Word files, slide images, diagrams, and other embedded content depends on the tools available to your agent. It cannot replace validation by the people who performed the work.

## Project structure

```text
skills/presentation-cue-cards/SKILL.md  Skill instructions
examples/example-output.md              Fictional output example
```

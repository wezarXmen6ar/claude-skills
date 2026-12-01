---
name: design-decision
description: Explain one design question in plain language, as how it works today and the recommended design, each with its own diagram, in one fixed familiar structure, so the user can make a strategic decision. Use when the user gives a question (usually from a grilling session) and asks for "design decision", the current vs proposed design, or a plain-language explanation of a choice.
---

# Design decision

The user gives you one design question, usually a numbered question from a grilling session (e.g. "Q12"). Explain it so a non-technical decision-maker can decide in a minute.

## Before writing

Find the facts yourself; never ask the user for them. Use the conversation (including anything the user has since added to the question), the issue, the domain glossary, the ADRs, the features doc and the code to understand exactly how the app behaves today and what the recommendation changes. The code is only your source: none of it reaches the answer.

**Confirm every Today box in the code before drawing it.** Earlier findings in the conversation, the issue, docs and ADRs tell you where to look, but they are not proof: open the code (or have a sub-agent read it) and check that each box and arrow in the Today diagram, and each line of "What you see", is what the code actually does now. If the code disagrees with the issue or the docs, draw what the code does and say so in "The problem" in one plain line. If something truly can't be confirmed in the code (it depends on a person's habit, or the code can't be found), still draw it but end its box label with "(unconfirmed)" and use the `classDef unconfirmed fill:#F1EFE8,stroke:#888780,stroke-dasharray:4 3` style. The Recommended diagram is the proposed design, so it needs no code check.

## Hard rules for the answer

- **No technical words.** No code, file names, line numbers, function or variable names, module, view, core, markup, attribute, CSS, test, seam, interface, ADR numbers. Say what the person sees and does: "the slide", "while editing", "while presenting", "the list you pick from".
- **Plain, short sentences.** Explain as you would to a manager standing at a whiteboard.
- **Use the app's own words** for things on screen (including its Arabic labels), and show a tiny concrete example (a list, a slide line) when it makes the difference obvious.
- **One question per answer.** Don't drift into other questions.

## The structure (always the same)

Every answer has these seven parts, in this order, with these headings. A part never disappears: when it doesn't apply, keep its heading and write one short line saying so ("None.", "No change — same picture."). This sameness is the point: the user should always know where to look.

```
## Q<n>: <everyday title>

**The question:** <what the user is deciding, in one sentence>

### What it's about
<1–2 sentences: which part of the app, and when the situation comes up>

### Today
**What you see:** <each situation that matters, e.g. while editing / while presenting>

<DIAGRAM: today — trouble spot marked red>

**The problem:** <why it causes trouble, in user terms>

### Recommended
**What you'd see:** <the same situations as Today, in the same order>

<DIAGRAM: recommended — same layout as today, changed parts green>

**What stays the same:** <anything deliberately left alone, or "Nothing else changes.">

### Weighing it up
**Why:**
- <benefit>
- <benefit>

**What you'd notice:** <the visible change, honestly, including any downside>

**Small choice:** <leftover sub-decision with your pick and a one-line reason, or "None.">

### Your decision
<one yes/no question>, with my recommendation: **<Yes / No>**.
```

## Diagram slots

The two diagram slots sit exactly where marked above: today's inside **Today**, between "What you see" and "The problem"; the recommended one inside **Recommended**, between "What you'd see" and "What stays the same". Never move them or put both at the end.

What fills each slot depends on the question:

| Kind of question | Today slot | Recommended slot |
|---|---|---|
| The design changes | Diagram | Diagram |
| Small tweak | Diagram | One line: "Same picture, except <box> changes." |
| Keep it as it is | Diagram | One line: "No change — same picture." |
| Only a wording or label choice | A tiny before example (a list, a slide line) | The matching after example |

How to draw:

- **Same plain language as the text.** Boxes are things the person knows: "you type the title", "the slide while presenting", "the list you pick from", "four dots", "faint word «العنوان»". No code, file or technical names.
- **Small:** 3–7 boxes, arrows read as everyday steps. Red marks the problem in today's diagram, green the changed parts in the recommended one; gray for everything else; amber only for a warning or a stop.
- **Same layout in both,** so the user can compare at a glance.
- **Tool: one piece, no drawing steps.** Write the whole answer as a single final message, after any fact-finding, with each diagram as a fenced `mermaid` flowchart (`flowchart LR`) inside its slot. Never draw diagrams with a separate tool call (e.g. `show_widget`) between parts of the answer: the app treats text written between tool calls as working notes and shrinks it, so whole parts (like "The problem" and "Recommended") get lost.
- **Mermaid style:** short quoted labels (`A["You open a group<br>while presenting"]`), and colour with `classDef problem fill:#FCEBEB,stroke:#A32D2D,color:#791F1F`, `classDef changed fill:#EAF3DE,stroke:#3B6D11,color:#27500A`, `classDef stop fill:#FAEEDA,stroke:#854F0B,color:#633806`; leave everything else default (gray).
- **Plan B**, only if the user says the flowcharts show as plain text: write the whole answer (text and diagrams together) as one HTML page in the session's folder and send it to the user to open, rather than splitting it into steps.

## Length

Keep it brief: the whole answer should read in about a minute. Always end with the **Your decision** part.

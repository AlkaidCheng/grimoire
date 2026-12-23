---
name: presentation-slides
description: Use whenever the user asks to plan, outline, make, extend, edit, shorten or review slides or speaker notes for a presentation, in any format ("make slides from these results", "add a slide on the calibration", "a deck for the group meeting"), when the user says that a slide being prepared is unclear, and when results, notes or a report are turned into a talk. Covers the types of slides and what each is for, how the slides connect, the wording, figures and color, and how to revise a slide after a comment, with a section for research talks. Not for explaining a finished slide to someone who only wants to understand it. How to operate a slide format or tool belongs to that tool's own skill or documentation; code and its docstrings belong to code-polishing, and commit and PR text to code-delivery.
---

# Presentation slides

A presentation tells a story to people who usually hear it once. Each slide has a purpose in that story, and the purpose decides what belongs on the slide. Settle it before writing. A slide without a purpose can be removed.

Most of this guide applies to any presentation. The section on research talks adds what a scientific audience expects. Apply all of it with judgment, and first consider who will attend, what they already know and how much time there is. A weekly update needs less than a conference talk.

## Types of slides

A talk is usually built from the types below, roughly in this order. Few talks need all of them.

### Introduction

An introductory slide gives the background of the problem, the project or the field. It helps the audience see the big picture and where the talk fits in. Leave technical details for later.

### Motivation

A motivation slide answers the question "why": why the problem is worth pursuing, what makes it interesting, and which issue the work addresses.

It belongs in a talk about new research, and in one that sums up a piece of work, finished or not. A regular progress report usually does not need one, unless it proposes a new strategy or direction.

### Explanation

An explanation slide makes a concept, an idea or a method clear. These slides often take up a large part of the talk. How much to explain depends on what the audience already knows:

- **Known material.** If it comes from an earlier talk, or from literature that most of the audience has read, recap it briefly and point to the source for the rest.
- **New material.** Explain it simply, with an illustration where one helps. Use short bullet points that carry one idea each, or two at most.

### Results

A result slide shows what the study found, what it means and why it matters. It holds the key plot, number or table, which is what the audience will take away.

- Give each main result its own slide, with one or two bullet points that interpret it.
- Add context if the result would be confusing without it, such as what was measured and what it is compared with.
- Make every plot understandable at first glance. Label the axes with their units, say what each marker or line is, and keep the text large enough to read. Mark the feature that matters if it is easy to miss.
- Avoid packing many plots onto one slide. Show the one that makes the point, or two side by side when the comparison is the point. Give the others their own slides or move them to the appendix.

### Conclusion and future work

The conclusion states the main takeaways and says what comes next. Keep it concise but complete: someone who reads only this part should miss nothing major.

### Appendix

The appendix comes after the end of the main slides. It holds supplementary material that is too detailed or technical for the talk, and answers to specific questions that are not its main concern.

## Connecting the slides

The slides form one line of thought, in which each one follows from the slide before it.

- Explain a topic before relying on it. Describe a problem before showing its effect, and describe how a comparison was made before giving its result. A surprising observation can still come first, if it raises the question that the next slides answer.
- Give each slide a title that says what it is about, not a generic one such as "Results".
- When the topic changes, make clear why the next one follows. A transition slide or a well-chosen title is often enough.
- After adding or moving slides, correct the outline and any reference to another slide.

## Writing a slide

Content comes before design. Explain things clearly, precisely and concisely.

- Keep the text short. Long paragraphs and dense text lose the audience, and what the speaker will say belongs in the notes.
- Do not assume that the audience knows what the slide is about. Say things plainly and leave out unnecessary complexity.
- Use words that the audience uses. Keep jargon for the places where it makes the text easier to follow.
- Define an acronym before using it, unless almost everyone knows it, such as CPU or GPU. Do not use a label that only the people who did the work would recognize.
- Call each thing by the same name in the text, the figures and the speaker notes.
- When a piece of information has a source, name the source on the slide and link to it.
- Remove anything that tells the audience nothing: filler sentences, flowery words, vague descriptions.
- Write for people to read, and avoid the phrasing typical of generated text ("a robust framework that leverages"). Category 10 of [`code-polishing`](../code-polishing/SKILL.md) lists common cases.
- Use the symbols that the content needs, with real subscripts and superscripts instead of `x^2` or `p_T`, and check that the font shows them. The ASCII rule for committed files does not apply to slides. Em-dashes are fine too, where they read naturally and are used sparingly.
- Never mention on a slide or in the notes how the slides were made: the review, the conversation or the assistant (Rule 1 of [`../_shared/human-facing-artifacts.md`](../_shared/human-facing-artifacts.md)).

Text that is clear to its author can still puzzle everyone else. These examples come from an invented study of battery cells with and without a protective coating:

| On the slide | What the audience asks | Clearer |
|---|---|---|
| Capacity loss +5% | Of which cells? Compared with what? | After 500 cycles, uncoated cells have lost 5% more capacity than coated ones |
| Stable after conditioning | What is conditioning? How stable? | After three slow charge cycles, the capacity changes by less than 0.2% per cycle |
| The coating buys headroom at high current | What is gained, and how much? | At twice the normal current, coated cells heat up by 3 C less |

## Illustrations, emphasis and color

- Use illustrations and diagrams freely. A good one explains an idea without dense text. A concrete example is easier to follow than an abstract diagram, and details that the talk does not discuss only distract.
- Highlight the few words or numbers that matter most. When too much is highlighted, nothing stands out.
- Color can help the audience tell concepts apart, but it is optional. Keep one palette for the whole presentation, and give each concept the same color throughout.
- Avoid glaring color combinations and light or faint colors. Everyone in the room, older members of the audience included, should be able to read the slide in comfort.
- In a plot, use different markers or line styles as well as colors. Some people cannot tell certain colors apart, and projectors wash them out.
- Keep the design simple, so that it never draws attention away from the content.

## Research talks

A research talk is about the science. Leave out the technical implementation, such as the code, unless it is what the talk discusses, as in a bug report or a technical investigation.

**Citations.** When a slide mentions the work of others, cite it there, with the authors, the identifier of the paper or preprint, and a link. Never guess an identifier or a link: look it up, or ask for it.

**Equations.** Define every symbol, unless it is obvious to this audience. A letter with several common meanings, such as T or p, is not obvious. Show only the formulas that the talk needs, since nobody can take in many of them in a short time. A derivation can go in the appendix.

**Numbers.** Give a measured value with its uncertainty, and say which sample it comes from. State any limitation that changes how the result is read, with its size if known. If a difference is not understood, say so and name the possible causes that the work has identified. Do not make up others.

**Comparisons.** For methods, or versions of a program, say what each one does, which one is the reference and, where it is known, which is more accurate. Name each curve or table row by what differs, such as "coated" and "uncoated".

**Supporting details.** How a figure was made, internal cross-checks and similar details go in the speaker notes or the appendix, unless the audience needs them to interpret the result.

**People.** Credit collaborators by name. Present what their work achieved before discussing its problems. Prefer neutral wording to "we" and "our", which can leave open whose work is meant. Naming the person, the group or the study avoids stiff passive sentences.

**Cover.** Give the title, the event and date, the authors, and the logos of the institutions. Underline the presenter if there are several authors. Take the logos from official files; without a file, write the name of the institution. Draw a logo only on request, for example to design one for the project.

## Revising a slide after a comment

A question about a slide usually shows where the audience would stumble too. Find what caused the confusion, and put what the audience needs on the slide. The answer to the person goes in the reply.

If a sentence was not understood, rewrite the explanation from the start. Replacing one word seldom helps. Then look for the same problem on the other slides.

## Before handing over

1. Read the titles in order. They should outline the story.
2. Read each slide as someone who has seen only the slides before it. Its purpose should be clear, and every term should be familiar to the audience or explained by then.
3. Compare the numbers and citations with their sources.
4. Look at every slide as the audience will see it, in the program that will show it or in an exported PDF, and check that nothing is missing, cut off or too small to read. If that is not possible, tell the user.
5. If the user may be editing the same file, read its current version just before replacing it, so that no edit is lost.

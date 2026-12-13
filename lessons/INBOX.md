# Lessons inbox

Every use of the kit appends here when the user corrects a text or an explanation. Newest first. Status: `open` (waiting for a decision, or specific to one context) or `promoted → ID` (written into a rule). Keep entries free of personal and confidential data; those go to the private inbox of your profile.

Format:

```text
## YYYY-MM-DD · <scope tag> · <open | promoted → ID>
What was wrong, in one or two lines (quote the user when possible).
The rule it suggests, in one line.
```

Scope tags: `all`, `reports`, `coursework`, `academic-english`, `explaining`, `latex`, `professional`.

---

## 2026-12-13 · coursework · open
An answer to be pasted into a learning platform's plain text box contained Markdown headings, backticks and a table, which would show as raw symbols. The user wanted the comparison kept but readable as pasted.
When a deliverable goes into a plain text field, use no Markdown: numbered plain headings, and render a table as one "Criterion: A …; B …" line per row.

## 2026-12-12 · coursework · open
Answer cells of a notebook report went out without the style loop: passives ("labels cannot be evaluated", "values were recalculated"), "X, not Y" ("recalculated here, not re-counted"), "rather than", and process notes ("No new program needed") that only describe how the answer was built. The user: answers sound robotic; the kit exists, so these mistakes should not happen.
Run the full loop (check_style, opener and 5-gram scans, a read-through) on the prose of every notebook Markdown cell before saving, exactly as for a PDF; extract the prose lines first, since tables and display math confuse the scanner.

## 2026-12-11 · coursework · open
A "from your own life" exercise was built from a planning document without checking the user's other files, so the options were not the user's real ones, and test preference values looked like the user's. The user: "Make it grounded. Make sure that everything is true. If you lack some information, you tell me."
Before modelling the user's own situation, search the whole project for the real data; ask for every preference or value that only the user knows, and never present test values as the user's.

## 2026-11-30 · course summaries · coursework · open
A weekly deliverable lost the fixed AI-use statement that every earlier one in the series ended with.
In a recurring deliverable, copy the fixed blocks (AI-use statement, header, sign-off) from the previous instance and check the new one's ending against it.

## 2026-11-12 · coursework · open
A quiz answer packed its working into slash lists ("x1: 65 / [35] / 75 → C2") and gave only the merge order of an iterative algorithm; the user: give "a more rigorous demonstration", "even if it takes more space", and "show how the similarity matrix evolves".
In a worked answer, name the function or notation once, show each computed value expanded, highlight the value chosen at each step, and show every intermediate state of an iterative algorithm (one small matrix per step, several per row). Open: it pulls against "keep it short" when the brief says nothing.

## 2026-11-11 · coursework · open
After "do the reports", a deliverable came back as a "draft" covering only the explicit tasks, with a placeholder box and a list of open questions; the user: "I don't want the draft. I want the final full version."
When the user asks for a deliverable, hand in a complete final version covering every part of the source, with no placeholders; list the uncertain points in the reply, not in the document.

## 2026-11-06 · reports · open
A report said a method "gives the best recall and MRR" meaning best within one subgroup of a table, while the source marked other rows as best overall; the reader took it as false.
A "best", "highest" or "worst" claim names its comparison set in the same sentence ("among the 100-unit networks"), and never contradicts what the source marks as best.

## 2026-10-27 · explaining · open
Follow-up answers in a chat explanation grew into tables, recaps and side notes; reply: "too much blah blah. Try to be concise, try to be direct."
In follow-up questions during an explanation, answer the exact question in a few lines, with one small example at most; no restating, no extra tables.

## 2026-10-25 · academic-english · open
Asked to "correct and complete" the author's own handwritten draft; the first pass rewrote it into polished prose. Reply: "keep my style".
When correcting the author's own draft, keep their wording and sentence shapes; fix only grammar, the genre's rules and facts, list each fix, and write additions in their voice.

## 2026-10-20 · course book · promoted → E16
A new chapter was sized against the older chapters again (week 3 at 2.4× its slides while E16 allows 0.5×); bringing every chapter under the limit then showed that TikZ code alone exceeded it and that quiz solutions were counted as content. The user: "remove the quiz answers from the calculation… only the actual course content is concerned."
Count only course content: exclude assignment solutions and figure code from the chapter, and assignment files from the sources; run check_length.py before the first build.

## 2026-10-20 · explaining · open
Quiz answers were written from the slides' extracted text only; the user objected that the answers must be given "in the context of the slides". Looking at the rendered slides changed the framing (the slides' lattice names, column order of the viewed table, row order of the result tables).
Before answering from a deck, look at the rendered pages, and phrase answers in the deck's own notation, labels and conventions.

## 2026-10-16 · course book · promoted → E16
The user asked for a general check that a course book is shorter than its sources and each chapter shorter than its source by a factor depending on its importance, measured in a unit other than pages (the margin column and boxes inflate pages).
Cap each chapter's word share of its source (default 50 %, lower for less important sources); check with tools/check_length.py.

## 2026-10-16 · course book · promoted → E15
Two clarifications (TF-IDF log, word present in every document) were written into the course book unasked: "don't add things to the course book without telling me".
Answer in chat; add to the user's study document only after asking.

## 2026-10-16 · course book · promoted → E10 (revised)
The compact rewrite cut week 3 from 15 to 7 pages but dropped worked-example arithmetic, four figures, a code listing and the intuition boxes; asked "are you losing detail?", the user chose to restore all of them.
Compress prose, not content; check word share against the source and lost numbers with check_numbers before delivering.

## 2026-10-16 · course book · promoted → E10
A chapter for an 18-page lecture filled 15 pages, as long as the two previous chapters together; the user asked why a summary is that long and asked for "compact phrases" that keep the necessary detail.
Write a chapter in compact phrases (fragments, symbols, one-line bullets) instead of full prose; no roadmap, no reproduced code listing, no exam-question list that repeats the traps; a chapter stays well under the source's length.

## 2026-10-11 · explaining · promoted → E10
Course books "should start from all of previous weeks" and stay "as short as possible without losing any of the important information".
Every week from the first; complete content, each thing said once.

## 2026-10-11 · explaining · promoted → E1–E9
Explanations showed a widget before explaining the mechanism, used terms such as n-gram or Transformer undefined, needed three attempts at a coefficient until formula, symbols and meaning were given in text, and kept the full content out of the user's reach.
Build from zero, define every term, formula then meaning in words, text when text is asked for, complete content available.

## 2026-10-09 · coursework · promoted → R6, O4, O5, W11, S11, W12, T1, T5, P2, P3, C4
Lecture summaries that passed every automatic scan were rejected as "AI slop"; a report draft used the first person and question headings.
State content directly, one example per point, synthesis, connected reasoning, noun-phrase headings, impersonal voice; scans are not enough.

## 2026-10-14 · course book · promoted → X5
A plain `tabular` (isolation-level table) ran under the margin glossary notes; the build had been delivered with 3 overfull boxes left.
Size every course-book table with `tabularx` at `\linewidth`, and deliver only at 0 overfull boxes (X4).

## 2026-10-14 · explanation · promoted → E11
A tree / fat-tree explanation drew the networks as ASCII art in code blocks; the user rejected them and asked for real graphs.
Draw a structure (network, tree, pipeline, memory layout) as a rendered figure: SVG widget in chat, TikZ in a course book. Never ASCII art.

## 2026-10-14 · course book · promoted → E12, E13
A chapter pointed to the slides in nearly every paragraph ("(slide 10)") and explained a hash file, joins and recovery with text and tables only.
A course book replaces the slides: present every example in full, never refer the reader to a slide, and draw each mechanism on a small concrete instance.

## 2026-10-14 · course book · promoted → E14
Push-down was defined by its purpose ("move selections close to the table"); the reader could not apply it and did not see how an operator tree computes.
Define a transformation by its equivalence and condition, give numbered steps, and run them on a toy instance showing each intermediate result.

## 2026-10-17 · course book · covered by E16
A new chapter ran at 0.83 of its source because the book's older chapters (1.1 to 1.4) were taken as the norm.
Size a chapter with `check_length.py` against E16 before the first build, never against neighbouring chapters.

## 2026-10-17 · explaining / course book · promoted → E17
A prediction formula was written with a bare $\sum_v$; the reader could not tell which users were summed and asked why one user (a negative-similarity one) was left out.
Write the index set under every sum ($\sum_{v\in N_i(u)}$), as the source does, and say in one line who is excluded and why.

## 2026-11-06 · explaining / course book · promoted → E18
A step figure of a gated unit drew the value as flowing through the gate box and left out the old state; the reader could not follow it. Side-by-side figures of the plain and the gated unit, one shared layout, the extra memory path highlighted, made it click, with an analogy carried through the text.
Wire a figure exactly like its formula (each term an arrow into the operator that uses it, control signals from the side, carried state as its own line), and draw variants of one mechanism side by side in one layout with the differing element highlighted.

## 2026-11-11 · paper review · promoted → V21
A fact check of a one-page paper review found the summary stronger than the paper: "most" for "lots of", "disliked rather than unknown" for a comparison between items, "the dominant approach" for one of two, a dataset called "private" though the paper never says so, and a reviewer objection that ignored the paper's own second argument. The author: stay inside what the paper states.
Report a source only as far as it goes; reword an unstated inference as what can be checked, or drop it; give the paper's counter-argument before objecting.

## 2026-11-22 · explaining / course book · new
Asked to "formalize a way of understanding every technicality" of a project, the assistant wrote a standalone HTML page; the user wanted the kit's course book, which exists for exactly that.
When the user wants to learn a body of material in depth (a course, or a project's architecture), build or extend a course book with the course-book skill, not an ad-hoc page.

## 2026-11-22 · explaining / course book · new
A course book for interview prep on one project reached 53 pages: every chapter had a source card, intuition, worked example, Say it and traps box, plus 85 Q&A. The user: far too big. Rewritten to 28 pages: one compact section per part, one Say it box each, 30 short questions, figures only where they carry the mechanism.
For a prep book on a single project, size it to what can be reread before the interview (about 20 pages of content): drop per-chapter cards and trap boxes, merge small chapters, keep one Say it per chapter and only the likely questions.

## 2026-11-22 · spoken text · new
A pitch to be said aloud was delivered as five numbered sections with headings and timings; the user wanted one cohesive speech running 7 to 8 minutes. It also stated, from secondary project notes, that salespeople already wrote their reports in the car; the user, who knows the domain, said that was false (the car is what the product makes possible).
Write a speech as one continuous text with spoken transitions, sized to the stated duration (about 130 to 140 words a minute). A claim about how the user's own domain works comes from the user or a primary source, never from a summary note alone.

## 2026-12-07 · formulas in a Word deliverable · promoted → G15
A quiz answer filled into a .docx wrote every formula as plain text, in paragraphs and table cells (`Q(C1) = 14/24 − (16/24)² = …`, `3 / (√3 × √5) = 0.77`). The user found it readable but hard on a grader who reads many papers, and asked for LaTeX-quality math.
Typeset every formula: Markdown with LaTeX math, converted by pandoc into native Word equations, spliced into the document; tables get explicit column widths; check the rendered PDF.

## 2026-12-09 · math typesetting covers every quantity · open
A quiz answer typeset its formulas but left timestamps, sums, set contents and final results as plain text, so equations and prose looked mismatched. The user asked for full LaTeX.
In a math-heavy answer, every quantity goes in math: values, timestamps, sets, the final results (one display equation, not a bold text line). When a question hides a trap (duplicate timestamps, a boundary case), the answer names it and shows the check, not only the chat.

- 2026-12-09: for an algorithm in a course book, the reader asked for (1) nested dash lists with a distinct dash per level rather than dense prose, (2) each improvement stated as problem → fix → numeric example → why it is safe, (3) each rule as a case saying when it fires, followed by a trace and the reason the rule is not some simpler alternative. Questions like "why subtract?" or "why inherit a value that is not its own?" mark the reason that was missing.

## 2026-12-11 · heading templates read as generated · promoted → T10
A course report used "From prediction to decision", "Modelling as the main difficulty" and "Course selection as an integer program" as headings. The user said no human writes them: each dresses a claim or a slogan as a title. The report had also been written without rereading the rule index first.
Name the topic of the section in a plain noun phrase ("Optimization models and problem classes", "Challenges of industrial optimization projects"). Never "From X to Y", "X as the main Y" or "X as a Y". Before any rewrite, reread the whole rule index and open every module whose rules the document touches.

## 2026-12-12 · name the known math first · open
An explanation of a projection model went through triangles, a dome analogy and a lens cross-section before the reader recognised it as spherical coordinates with the radius dropped. The reader said that framing alone would have saved most of the time.
When a new model is a standard math object in disguise (spherical or polar coordinates, similar triangles, a change of basis), say so in the first sentence and map each symbol to it. Analogies and physical pictures come after, only if still needed.

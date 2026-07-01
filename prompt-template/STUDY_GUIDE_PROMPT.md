# Interactive Study Guide — Prompt Template

**A reusable system for generating beautiful, exam-ready interactive HTML study guides from lecture notes using Claude.**

> Originally proven on an undergraduate Software Engineering course (12 lecture files → a 2,892-line interactive guide covering 9 modules)

---

## Table of Contents

1. [What This Is](#what-this-is)
2. [How It Works](#how-it-works)
3. [Quick Start (3 Steps)](#quick-start-3-steps)
4. [The Master Prompt Template](#the-master-prompt-template)
5. [Subject-Specific Add-Ons](#subject-specific-add-ons)
6. [Color Palette Options](#color-palette-options)
7. [Workflow Best Practices](#workflow-best-practices)
8. [Troubleshooting & Follow-ups](#troubleshooting--follow-ups)
9. [Feature Reference](#feature-reference)
10. [Future Improvements](#future-improvements)

---

## What This Is

A field-tested prompt template that turns any pile of lecture notes, slides, or handouts into a **single self-contained HTML study guide** with:

- Comprehensive exam-ready notes covering every concept
- Interactive sidebar navigation, live search, progress tracking
- Flashcards, Q&A drawers, dark mode, print-to-PDF
- Mermaid diagrams, comparison tables, exam-flag highlights
- Works offline, no installation, just double-click the `.html` file

Use it for any subject — CS, engineering, math, business, humanities — by swapping a few fields.

---

## How It Works

The template has **two phases** built into one prompt:

**Phase 1 — Content extraction**
Claude reads every uploaded file, extracts all academic content, and writes structured notes with explanations, reasoning, examples, mnemonics, comparison tables, and self-check questions.

**Phase 2 — Interactive HTML build**
Claude generates a single `.html` file with embedded CSS and JavaScript implementing 12 interactive features, ready to open in any browser.

The two phases are described in one prompt so Claude knows the full scope upfront — but for very large subjects, you can ask Claude to do them in two separate turns for better depth.

---

## Quick Start (3 Steps)

1. **Open a new Claude conversation** (Sonnet 4.5 or Opus recommended) or a Cowork project for larger subjects.
2. **Attach all course files** — lecture PDFs, slides (PPTX), handouts, scanned notes (text-based PDFs work best).
3. **Copy the master prompt below**, fill in the bracketed fields, paste, and send.

That's it. Claude will produce the topic outline first, then the notes, then the HTML file (or split across turns for large subjects).

---

## The Master Prompt Template

Copy everything between the lines, replace the `[BRACKETED FIELDS]`, and paste into Claude.

---

```
I am [STUDENT NAME], a [EDUCATION LEVEL e.g. undergraduate Computer Science] student
preparing for my [SUBJECT NAME] course exams. I'm uploading my lecture notes, slides,
and class handouts. Please transform this material into a comprehensive, exam-ready
interactive study guide. Follow these instructions carefully.

Subject-specific focus areas to emphasize: [LIST KEY TOPICS, comma-separated].
Give these topics extra depth, more worked examples, and more exam-style questions
than other sections.

**Part 1: Content extraction & study notes**

Read every uploaded file thoroughly and extract all academic content. Produce
detailed, structured study notes that:

- Cover every concept, definition, model, formula, diagram, and example in the
  source material — do not skip or oversimplify anything important.
- Explain each concept in clear, plain language while preserving technical accuracy.
- Provide the reasoning and intuition behind each concept — explain *why* it exists,
  what problem it solves, and when it is appropriate to apply.
- Draw connections between related concepts across topics, showing how ideas build
  on or relate to one another.
- Include worked examples, edge cases, and common pitfalls wherever applicable.
- For any formulas, derivations, algorithms, or step-by-step procedures, walk
  through the logic with clear annotations.
- Recreate diagrams from the notes using clean ASCII art, Mermaid syntax, or
  detailed textual descriptions.
- Add memory aids — mnemonics, analogies, or visual metaphors — for difficult or
  abstract concepts.
- Include comparison tables wherever multiple related items can be contrasted
  (methods, models, types, approaches).
- Organize content hierarchically: Module/Chapter → Topic → Subtopic → Concept → Details.
- At the end of each major section, include a "Key Takeaways" summary and 3–5
  self-check questions with answers (mix conceptual, scenario-based, and definition
  questions).
- Flag exam-favorite topics — concepts, comparisons, or problem types that
  frequently appear in exams for this subject.

**Part 2: Interactive web-based study platform**

Build a single self-contained HTML file (with embedded CSS and JavaScript, no
external dependencies except CDN links for fonts, icons, and Mermaid) that runs
by simply double-clicking it.

**Design & aesthetics:**
- Background: [BACKGROUND COLOR NAME] (`[HEX CODE]`) — easy on the eyes for long
  study sessions.
- Key terms, definitions, and important terminology highlighted in
  [HIGHLIGHT COLOR NAME] (background `[HIGHLIGHT BG HEX]`, text `[HIGHLIGHT TEXT HEX]`).
- Clean, modern typography — pair a readable serif or sans-serif font via Google
  Fonts (e.g., Inter, Lora, or Source Sans Pro).
- Generous whitespace, line-height 1.7+, max content width around 800px for readability.
- Elegant accent colors that complement the palette — soft beige, muted gold, or
  subtle gray for borders and headers.
- Smooth transitions and subtle hover effects throughout.

**Interactive features (all must work):**
1. Sticky sidebar / table of contents with smooth scroll-to-section navigation
   and active-section highlighting.
2. Collapsible sections — each topic and subtopic expandable/collapsible;
   "Expand All" / "Collapse All" buttons.
3. Tooltips on key terms — hovering reveals a short definition popup.
4. Live search bar at the top that filters and highlights matching content as
   the user types.
5. Progress tracker — checkboxes next to each section to mark topics as studied;
   progress saved in localStorage.
6. Dark mode toggle — preserve the chosen aesthetic in light mode, switch to a
   warm dark theme in dark mode; preference saved in localStorage.
7. Flashcard mode — clickable flip-cards for key terms (definition on flip).
8. Self-check Q&A drawers — click question to reveal answer.
9. Mermaid.js integration via CDN to render diagrams interactively.
10. Comparison tables styled cleanly with row-hover highlighting.
11. "Back to top" floating button that appears after scrolling.
12. Print-friendly mode — a "Print / Save as PDF" button that triggers a clean
    printable layout with sidebars hidden.

**Code quality:**
- Well-organized, commented HTML/CSS/JS.
- Mobile-responsive layout.
- Accessible (semantic HTML, ARIA labels, keyboard-navigable).
- All JavaScript must work offline once the file is opened locally (except
  CDN-loaded fonts and Mermaid).

[ADDITIONAL SUBJECT-SPECIFIC REQUIREMENTS — see add-ons section]

**Deliverables:**
1. The complete `.html` file ready to open in any browser.
2. At the top of your response, a brief outline of the modules and topics you
   extracted, so I can confirm nothing was missed.
3. A short "How to use this guide" section explaining the features.

**Workflow note:** If the content is too large to fit in one response along with
the HTML, first show me the topic outline and study notes summary, then in your
next response build the complete HTML file. Prioritize depth and accuracy over
brevity — this is for serious exam preparation.

If any uploaded file is unclear or has missing context, mention it but still
produce the best possible notes from the available material.
```

---

## Subject-Specific Add-Ons

Add these to the `[ADDITIONAL SUBJECT-SPECIFIC REQUIREMENTS]` section of the master prompt depending on what subject you're studying.

### Software Engineering

```
Render UML diagrams (use case, class, sequence, activity, state) using Mermaid syntax.
Include process model comparison tables (Waterfall vs Agile vs Spiral vs RAD etc.).
For design patterns, show before/after code examples illustrating the principle.
Cover SDLC, requirements engineering, design principles (SOLID, GRASP),
testing strategies, and project management (COCOMO, PERT/CPM).
Flag exam-favorite topics like model comparisons and advantages/disadvantages lists.
```

### Operating Systems

```
Include animated or step-by-step visualizations for process scheduling algorithms
(FCFS, SJF, Round Robin, Priority, Multilevel Queue) with Gantt charts.
Add interactive page-replacement algorithm walkthroughs (FIFO, LRU, Optimal, Clock).
Cover process synchronization (semaphores, mutex, monitors) with classic problems
(producer-consumer, readers-writers, dining philosophers).
Include deadlock detection/prevention/avoidance with Banker's algorithm worked examples.
Memory management: paging, segmentation, virtual memory with address translation examples.
File systems: allocation methods, directory structures, journaling.
```

### Database Systems

```
Include an interactive SQL playground using sql.js loaded from CDN, with sample
tables for each query example so I can run and modify queries.
Render ER diagrams and relational schemas using Mermaid syntax.
Cover normalization (1NF through BCNF) with step-by-step decomposition examples.
Include transaction concepts (ACID, isolation levels, locking protocols, deadlocks).
Indexing structures: B+ trees, hashing, with visualizations.
Query optimization: cost-based vs rule-based, execution plans.
NoSQL comparison: document, key-value, column-family, graph databases.
```

### Computer Networks

```
Include OSI and TCP/IP layer model visualizations with protocols at each layer.
Add a subnet calculator widget that takes IP and CIDR and outputs network, broadcast,
host range, and usable hosts.
Visualize packet flow through routing tables and switching tables.
Cover TCP three-way handshake, congestion control (slow start, AIMD), and reliability
mechanisms with timing diagrams.
Routing algorithms: distance vector (RIP), link state (OSPF), path vector (BGP).
Include common protocol headers (IP, TCP, UDP, Ethernet) as labeled diagrams.
```

### Theory of Computation / Automata

```
Render DFA, NFA, PDA, and Turing machine state diagrams using Mermaid syntax.
For each automaton example, include an interactive input-trace walker that shows
state transitions step by step for a given input string.
Cover regular expressions, pumping lemma proofs (with template), context-free grammars,
parse trees, Chomsky/Greibach normal forms.
Include decidability and complexity hierarchy with examples of problems in each class
(P, NP, NP-Complete, undecidable).
```

### Algorithms & Data Structures

```
Visualize sorting algorithms (bubble, insertion, merge, quick, heap) with step-by-step
array states.
Render tree and graph structures using Mermaid (BST, AVL, Red-Black, heaps,
adjacency lists, adjacency matrices).
Include complexity analysis tables (time + space, best/average/worst) for every
algorithm.
Show recursion trees for divide-and-conquer algorithms with the Master Theorem applied.
Cover dynamic programming with memoization vs tabulation examples (knapsack, LCS, edit
distance, matrix chain multiplication).
Graph algorithms: BFS, DFS, Dijkstra, Bellman-Ford, Floyd-Warshall, Kruskal, Prim
with worked examples on small graphs.
```

### Mathematics (Linear Algebra, Calculus, Discrete Math, Statistics)

```
Render all mathematical formulas using KaTeX loaded via CDN for crisp typography.
Include step-by-step derivations for every theorem and proof — never just state results.
For Linear Algebra: matrix operation examples, eigenvalue calculations,
vector space visualizations.
For Calculus: limit/derivative/integral worked examples, geometric interpretations.
For Discrete Math: truth tables, set operation diagrams, graph theory proofs.
For Statistics: probability distribution plots, hypothesis test walkthroughs with
real numbers.
Add interactive sliders for graphable functions where possible (e.g., adjust
parameters and see curve changes using Chart.js or D3).
```

### Artificial Intelligence / Machine Learning

```
Cover search algorithms (BFS, DFS, A*, alpha-beta pruning) with step-by-step trees.
Render neural network architectures using Mermaid or SVG.
Include worked examples for gradient descent, backpropagation, decision trees,
k-means clustering, KNN, Naive Bayes.
For each algorithm, show: intuition, math, pseudocode, complexity, and a worked example
on small data.
Cover overfitting, regularization, cross-validation with visual examples.
Include common loss functions and activation functions with their formulas and plots.
```

### Non-Technical Subjects (Economics, History, Law, Biology, etc.)

```
For chronological content, include interactive timeline visualizations.
Use comparison matrices for competing theories, schools of thought, or frameworks.
Break down case studies into structured analysis: context → issue → analysis → outcome → takeaway.
Highlight cause-effect relationships explicitly.
For terminology-heavy subjects, prioritize the flashcard section with 50+ cards.
Include essay-style discussion questions in addition to factual Q&A.
```

---

## Color Palette Options

Pick a background + highlight pair that fits the subject's mood.

| Mood | Background | Background Hex | Highlight | Highlight BG | Highlight Text |
|------|-----------|---------------|-----------|-------------|----------------|
| Calm classic | Cream / off-white | `#FBF8F1` | Light green | `#C8E6C9` | `#2E7D32` |
| Warm earthy | Warm beige | `#F4F1EA` | Warm amber | `#FFE0B2` | `#E65100` |
| Cool focused | Soft blue-gray | `#F0F4F8` | Soft blue | `#BBDEFB` | `#0D47A1` |
| Soft elegant | Sand | `#F7F2EC` | Dusty pink | `#F8BBD0` | `#880E4F` |
| Clean minimal | Pure white | `#FFFFFF` | Lavender | `#D1C4E9` | `#311B92` |
| Vintage paper | Solarized light | `#FDF6E3` | Pastel yellow | `#FFF59D` | `#F57F17` |

**Tip:** Stick to one palette across all subjects to make your study guides feel like a unified library. Cream + light green has tested well for long study sessions.

---

## Workflow Best Practices

### Before sending the prompt

- **Use text-based PDFs, not scanned images.** Scanned PDFs without OCR mean Claude can't read the content. Convert with any OCR tool first.
- **Attach all files at once** before sending the prompt — don't drip-feed them across messages.
- **Name files clearly** — `Lecture-03-Process-Models.pdf` is much better than `Scan_001.pdf`. Helps Claude organize content.
- **For large subjects (15+ files)** use a Cowork project instead of regular chat — it handles bigger context and lets you iterate over time.

### After receiving the output

1. **Verify the topic outline first** — Claude lists modules and topics at the top. Confirm nothing is missing before generating the HTML.
2. **Test every interactive feature** locally: sidebar nav, search, dark mode, progress checkboxes, flashcards, Q&A, print preview.
3. **Spot-check diagrams** against your original slides — complex ones may be simplified.
4. **Test on mobile** by opening the file on your phone.

### Iterating on the guide

Treat the first output as a strong draft. Follow up with specific requests like:

- "Expand Module 4 with more worked examples and 5 more exam-style questions."
- "The dark mode background is too dark — use a warm brown like `#3E2D1F` instead."
- "Add a quiz mode with 20 randomized MCQs pulled from the existing Q&A."
- "The Spiral model diagram is wrong — should have 4 quadrants, not 3."
- "Add a 'My Notes' textarea per module that saves to localStorage."

---

## Troubleshooting & Follow-ups

| Problem | Fix |
|---------|-----|
| Response gets cut off mid-HTML | Reply "continue" or "finish the HTML file" |
| Some topics feel thin | "Expand [topic] with more depth, worked examples, and exam-style questions" |
| Diagram is incorrect | Describe what it should look like, ask Claude to fix the Mermaid syntax |
| HTML file too large for one response | Ask Claude to do Phase 1 (notes) first, then Phase 2 (HTML) in next turn |
| Features not working in browser | Open browser console (F12), share the error with Claude, ask for a fix |
| File missed | "I forgot to mention [file] also covers [topic] — please add a section for it" |
| Want a specific feature added | "Add [feature] — when user does [action], it should [result]" |
| Mermaid diagrams not rendering | Confirm the Mermaid CDN script is included; ask Claude to verify syntax |

---

## Feature Reference

The 12 interactive features baked into every guide:

1. **Sticky sidebar navigation** — smooth scroll, active-section highlight
2. **Collapsible sections** — expand/collapse all
3. **Term tooltips** — hover over key terms for quick definitions
4. **Live search** — instant filter + highlight as you type
5. **Progress tracker** — localStorage-saved checkboxes per section
6. **Dark mode** — preference-saved toggle, warm theme variant
7. **Flashcards** — flip-card key terms
8. **Q&A drawers** — click question to reveal answer
9. **Mermaid diagrams** — CDN-rendered UML/flowcharts
10. **Comparison tables** — row-hover highlights
11. **Back-to-top button** — appears after scroll
12. **Print mode** — clean PDF export, sidebars hidden

---

## Future Improvements

Ideas to evolve the template as you use it more:

- **Quiz mode** — timed MCQ with score tracking
- **Spaced repetition** — flashcards resurface based on confidence rating
- **Cross-subject linking** — references between related topics in different guides
- **Audio mode** — text-to-speech for passive listening during commutes
- **Cloud sync** — progress + notes synced across devices (would need a backend)
- **Collaborative annotations** — multiple students adding notes to the same guide
- **AI tutor button** — link back to Claude with the topic preloaded for follow-up questions
- **Past paper integration** — upload past papers, get topic-tagged practice sets
- **Personal style profile** — track which features each student uses most, auto-tune the next guide

---

## Credits & Origin

Originally built for a Software Engineering exam-prep guide. The first output compiled 12 lecture files into a 2,892-line single-file HTML covering 9 modules: Intro to SE, SDLC & Framework, Process Models, Agile/XP/Scrum, Requirements Engineering, Testing, Project Management, PERT/CPM, and COCOMO. See the [live example](https://khawar89.github.io/Software_Engineering_Summary_html/) in this repo.

If this template helps you ace an exam, pay it forward — share it with a classmate.

Questions or feedback? [khawar89@gmail.com](mailto:khawar89@gmail.com) · [LinkedIn](https://www.linkedin.com/in/khawar-naeem-203a6524/)

---

*Last updated: May 2026*
*Template version: 1.0*

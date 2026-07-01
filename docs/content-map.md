# Content Map

What's covered in `index.html`, module by module.

## Module Summary

| Module | Topics |
|--------|--------|
| M1 — Intro to SE | Software crisis (1968), IEEE/Bauer/Schach definitions, good software attributes (MDEA), balancing act, professional ethics |
| M2 — SDLC & Framework | Construction vs management, SE framework (Process/Methods/Tools/Quality Focus), 4 fundamental activities, SDLC phases |
| M3 — Process Models | Build-and-Fix, Waterfall, Prototyping, Incremental, Spiral, RAD — comparison table |
| M4 — Agile / XP / Scrum | Agile manifesto (4 values, 5 principles), XP 10 practices, CRC cards, Scrum roles/events/artifacts, user stories, velocity |
| M5 — Requirements Eng. | RE process (Elicit → Analyse → Validate → Manage), functional vs non-functional, 9 elicitation techniques, ethnography, verification vs validation |
| M6 — Software Testing | Error/Fault/Bug/Failure, testability, STLC, black box vs white box, unit/integration/system testing, Alpha/Beta/Acceptance |
| M7 — Project Management | PM activities, planning, Gantt charts, Brooks's Law, PMBOK 9 areas, EVM, risk management |
| M8 — PERT / CPM | Forward/backward pass, ES/EF/LS/LF, Float formula, critical path, worked ABC Associates example |
| M9 — COCOMO | 3 categories (Organic/Semi-Detached/Embedded), 3 levels (Basic/Intermediate/Detailed), formulas + constants table, worked 32 KLOC example |

Content is aligned with Sommerville's *Software Engineering* textbook.

## Key Formulas (Quick Reference)

**COCOMO Basic:**
```
E = a × (KLOC)^b        [Person-Months]
D = c × (E)^d           [Months]
P = E / D               [People]
```

| Type | a | b | c | d |
|------|---|---|---|---|
| Organic | 2.4 | 1.05 | 2.5 | 0.38 |
| Semi-Detached | 3.0 | 1.12 | 2.5 | 0.35 |
| Embedded | 3.6 | 1.20 | 2.5 | 0.32 |

**CPM:**
```
EF  = ES + Duration
LS  = LF − Duration
Float = LF − ES − Duration   (zero float = critical activity)
```

## Guide Features

- **Dark mode** — toggle top-right; preference saved automatically
- **Live search** — highlights matching text across all modules
- **Progress tracker** — check off modules; persisted in browser localStorage
- **Collapsible sections** — expand/collapse any module
- **Flashcards** — 35 cards covering all key terms (click to flip)
- **Q&A drawers** — 20+ self-check questions with model answers
- **Mermaid diagrams** — SDLC, Waterfall, RE process, Scrum cycle, Testing levels, CPM
- **Print / PDF mode** — clean printable layout via the Print button

## Possible future additions

- Module 10: UML diagrams (use case, class, sequence, activity, state)
- Design Patterns (SOLID / GRASP / GoF)
- Software Architecture
- Configuration Management

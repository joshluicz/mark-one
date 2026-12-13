# State

**Phase:** Stage 0 at the bench. On the study track, Nand2Tetris Part I and the CS50P final project.

> 📍 **Where progress is marked: the Workbench** (https://joshuas-workbench.pages.dev). Joshua ticks things done there.
> This file is a summary refreshed from his reports, so it can be behind the Workbench. ⛔ Before telling him something
> is not done, ask him or check the Workbench. On 2026-11-28 a session told him the program counter and shirtificate were
> still open: both were finished and marked, and the 2026-11-17 update saying so had sat on an unmerged branch for 11 days.

*(Refreshed 2026-11-28 from Joshua's report that day. The 2026-11-17 update from branch `claude/vigilant-albattani-mpijzj`
and the 2026-11-15 program-counter screenshots from `claude/focused-darwin-qlo8xu` were merged in the same change.)*

| Project | Phase | Next action | Blocked on |
|---|---|---|---|
| **Bench to Flight** (main track) | ⬜ Stage 0. Kit arrived 2026-10-30; first multimeter reading (9.63 V on the 9 V battery) and one LED burnt out straight across the battery (`journal/2026-11-02.md`). ⬜ Whether S0.1 is finished isn't recorded anywhere: ask before assuming either way. No build-log entry yet, so the record shows 0 hours | Put that first session in the build log (dictated is fine) → **S0.1**, then S0.2–S0.3 | — |
| Study track | 🟢 **Nand2Tetris Part I**: ✅ **projects 1–3 done**, the program counter included (1–2 on 2026-10-14, `journal/2026-10-14.md`; project 3 reported 2026-11-17, and again 2026-11-28 as done and marked complete on the Workbench; the passing test is in `study/photos/2026-11-15-pc-3-test-passed.png`) · **CS50P** second pass: ✅ **problem sets 0–8 done, shirtificate included** (reported 2026-11-17 and 2026-11-28); ▶️ **on the final project, JF-TC1** (his words, 2026-11-28: *"I'm currently on the final project"*; see Ruled 2026-11-23) · ⏸️ **18.01 and CS50x paused**, his call on 2026-11-19 (*"we will hold cs50x and 18.01"*). Where 18.01 stopped: the Unit 1 exam was done cold (reported 2026-11-16), photographed with his red-ink marking in `study/photos/2026-11-16-1801-exam1-q1…q5.jpg` (Q6's page wasn't photographed); his words: *"don't know how to do qn 3 5 6"*, and the paper marks Q4 *"heavily assisted"*. ⚠️ Claude, 2026-11-16: worked Q3 and Q5 through in chat before Joshua said the marking was his, so his re-take of those two has seen a solution | JF-TC1, from its M1 (the Python is his; code help is the CS50 Duck, per CS50's honesty page) · Nand2Tetris projects 4–6 · ⬜ the 23 Nov order put Nand2Tetris 4–6 *before* JF-TC1; he is now on JF-TC1, so whether that order still holds is his to say · 18.01 picks up at quest `j-calc-ex1` (sort every problem ✅/🟡/❌, error log, re-take the misses) when he restarts it | ⚠️ `study/nand2tetris.md` (last entry 2026-10-04) and `study/cs50p.md` (2026-10-08) are behind: his to write or dictate |
| **Retention** (new 2026-10-08) | 🟡 Running (`curriculum/RETENTION.md` → Recall log). XOR: ✅ 2026-11-17 and ✅ 2026-11-23, next due **2026-11-30**. Python: ✅ 2026-11-17, due since 2026-11-20. Integration by parts: 🟡 2026-11-02, due since 2026-11-03 | Python check (overdue) · XOR on 30 Nov · ⬜ integration by parts: keep it due while 18.01 is paused, or hold it until 18.01 restarts (his call) · ⬜ **Rule on the keep list** (still Claude's draft) · ⬜ idea: a maths/physics-heavy stretch after the CPU (analog / control) | — |
| **Alarm clock** (first applied build) | ⏳ **Lined up 2026-12-13, not started.** A bedside alarm clock that is hard to switch off half-asleep, so no phone is needed in the bedroom. Joshua's own problem (*"something that I want to solve on my end"*). He put it above the bird frame | — until the current focus (JF-TC1, Nand2Tetris 4–6, Stage 0) has run. Then he writes the spec himself, before any parts are bought | Not started on purpose (his words: *"may not take priority immediately"*) |
| RC car · irrigation · handheld · RC plane | ⏸️ parked | — | Superseded as the starting slate by Bench to Flight (see `PROJECTS.md`) |

## Ruled 2026-12-13
- **The alarm clock is the first applied build, lined up behind the current focus** (Joshua, 2026-12-13: *"This is something that I definitely would put over the bird frame"*; *"this build may not take priority immediately"*). It is not the Bench to Flight capstone. Nothing has been built, bought or logged. When it starts, Joshua writes the spec sheet himself; Claude reviews it after his first draft.

## Ruled 2026-11-28
- **The focus: build it yourself** (Joshua, 2026-11-28: *"I agree on the focus... let's zoom in and really keep it to that"*). Three things run: **JF-TC1**, **Nand2Tetris Part I** (Projects 4 to 6) and **the bench** (Stage 0 to the logic probe, then the Stage 1 CPU). The rule: **do it, or do more of it**. More hours, more depth, the next stage or filming the build count; a new course, source or track does not. 18.01 and CS50x stay paused. The Workbench opens on the same focus (workbench PR #33).
- The 23 Nov order below (Nand2Tetris 4 to 6 before JF-TC1) no longer gates JF-TC1: he is already on it. Both run.

## Ruled 2026-11-23
- **CS50P final project: JF-TC1, the SAP toolchain** (Joshua, 2026-11-23: *"toolchain is pretty much locked. I really like the toolchain idea"*). It's an assembler, a micro-step emulator and a microcode-ROM generator for the Stage 1 breadboard CPU, with the instruction set kept in one data file so it carries over to his own ISA in M1.6. Spec sheet and live demo, written by Claude: https://claude.ai/artifact/R4g79e2rrWF6ASJqk2akHt (private link). Claude wrote the spec and a JavaScript demo; **the Python is Joshua's**, and he writes it without reading the demo's source.
- **Order: finish Nand2Tetris Part I first** (projects 4–6: machine language, the computer, the assembler), then JF-TC1 from its M1. Project 6 is the practice run for the assembler.
- ⬜ Whether CS50P has a deadline that this order runs into: not checked.

## Ruled 2026-10-10
- **Brother's role:** apprentice who is briefed on the plan and contributes ideas, credited in the
  log (`CLAUDE.md`). Joshua still does the build.
- **YouTube:** a **shared Google account** for the channel; Joshua is the main presenter, his
  brother appears as a regular guest. ⬜ Channel name: Joshua to decide before the local session.
  - *Changed in the local session, 2026-10-10:* channel name **Joshua's Forge, @joshuasforge**. For
    now everything (YouTube, Supabase, Cloudflare) sits on Joshua's **personal** accounts, not the
    shared Google account; move only if the channel gets traction. Not a commercial project.
- **Workbench site** (learning site for both of them, built by Claude, credited): planned, not built.
  Runbook and spec in `docs/local-session/`. Built in a local session on Joshua's computer.
  - 🟢 **Live: https://joshuas-workbench.pages.dev** (repo `joshluicz/workbench`, private; every push
    to `main` deploys). Local session 2026-10-10: B1-B4 ✅ · B5 ✅ function deployed, Joshua's key
    stored, **first real entry not sent yet** · B6 ✅ content seeded (Stage 0, study, recall items,
    20 questions) · B7 ✅ Cloudflare Pages on Joshua's personal account · row-level security tested
    at database and API level (13/13 pass). Redesigned the same day through the studio-agents design
    pipeline, fully AI (`workbench/docs/DESIGN.md`).
    **Next:** send the first entry from the Write page (B5's check) · finish B8 on a phone · B9
    YouTube channel · the learner's notes repo and key (his quests walk him through it). Joshua's
    own to-dos are a track inside the site ("Workbench to-do").
- **Guides are textbook-style for a human reader**: terms built up before use, questions written
  out in full (`CLAUDE.md` → Writing guides). All of Stage 0 rewritten to that pattern the same day.

## Ruled 2026-10-03
- ⭐ **Joshua does the work and the research**; Claude coaches (`CLAUDE.md`). Guides hide answers in hints.
- **Stages 0–1 stay as written** (probe, CPU) — the foundations.
- **The Stage 3 capstone is open and problem-driven**: find a real problem, then decide what to build.
  ⏸️ **The problem study comes later**, once there are more tools in the toolbox — momentum first.
- **This is Joshua's personal repo.** His brother helps at the bench for exposure, isn't a
  co-builder or collaborator, and gets his own repo later (`CLAUDE.md`).
- **Records:** one file per build-log entry (`projects/<name>/log/`), notebook by stage
  (`notebook/`), study notes per source (`study/`); dictation allowed (`EVIDENCE.md`).

## Open
- ⬜ **Budget cap?** None set. ⛔ Don't assume one. Spend is tracked in `BUDGET.md` (S$, paid by
  Joshua). Stage 0 can start on ~S$80–120 (see `curriculum/stage-0/README.md`).
- ✅ **Bench: bedroom desk alcove** (2026-10-04), silicone mat on the wood. **Ventilation plan for S0.6:** carbon-filter fume extractor at the joint + bedroom window open with a fan blowing out + room door ajar; desk fan and aircon off. Toilet route ruled out (window kept shut). Air the room after each session.
- ⬜ **Before S0.1:** the kit's resistors are 1% metal film. Do 1% resistors use the same number of colour bands as the guide assumes? (Parked 2026-10-04, Joshua's to research.)
- 🚩 **Blocker for S0.6: the soldering station (Delixi 8586D) ships with a China plug** — seller refused a UK plug (2026-10-04). Before first use: an IEC inlet + local cord, or a rewired SG Safety Mark 13A plug done with his mother and meter-checked (earth to chassis, no L/N–E short), correct fuse from the rating label. ⛔ No travel adapter. Hot-air side stays off in Stage 0.
- ⬜ **YouTube channel**: **Joshua's Forge, @joshuasforge**, on Joshua's personal account for now (2026-10-10); not created yet (Workbench session B9). Raw build logs; editing time is not curriculum time.
